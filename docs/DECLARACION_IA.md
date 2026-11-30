
Cada punto tiene cuatro partes:

1. **Prompt y archivo real.** Prompt realizado para pedir la funcionalidad y el archivo donde vive en el proyecto.
2. **Motivo técnico.** Por qué es difícil y qué se rompe si se hace de la forma ingenua.
3. **Extracto del código.** El fragmento real que resuelve el problema.
4. **Explicación breve.** Qué hay que entender para poder defenderlo frente al jurado.

# Parte 1. Backend (Express + PostgreSQL)

## BE-1. Registrar una venta en una sola transacción

**Integrante:**  Méndez

### 1. Prompt de ejemplo y archivo real

> «Necesito el endpoint para cobrar un pedido en el POS. Tiene que validar que el turno esté abierto y sea del cajero, que el cliente tenga NRC si es CCF, tomar los precios desde la base de datos, descontar el inventario según la receta, generar el correlativo y guardar la venta con su detalle. Si cualquier paso falla, no debe quedar nada guardado.»

**Archivo:** `backend/src/modules/ventas/service.js`, funciones `registrarVenta` y `confirmar`.

### 2. Motivo técnico

Una venta toca siete tablas (`turnos_caja`, `cliente`, `platillos`, `inventario_sucursal`, `ventas`, `detalle_venta` y `movimientos_inventario`). Si se guardan por separado y falla el paso 4, queda una factura sin descuento de inventario, o inventario descontado sin factura. Todo debe ocurrir dentro de un mismo `BEGIN … COMMIT` y, ante cualquier error, hacer `ROLLBACK`.

### 3. Extracto del código

```js
export async function registrarVenta(user, pedido) {
  const items = normalizarItems(pedido.items);
  const datos = { ...pedido, items };
  // …
  const venta = await withTransaction((client) => confirmar(client, user, datos, hash));
  // …
}

async function confirmar(client, user, pedido, hash) {
  // 1. Turno abierto del propio cajero, en una sucursal permitida.
  const turno = await cajaRepo.lockTurno(client, pedido.turnoId);
  if (!turno) throw notFound('El turno no existe.');
  exigirAccesoSucursal(user, turno.sucursalId);
  if (turno.usuarioId !== user.id) throw forbidden('El turno pertenece a otro cajero.');
  if (turno.estado !== 'ABIERTO') {
    throw new AppError(409, 'TURNO_CERRADO', 'El turno está cerrado. Abrí un turno nuevo para cobrar.');
  }
  // 2. Cliente fiscal: obligatorio para CCF y con NRC.
  // 3. Productos activos y precios desde la BD (nunca desde el navegador).
  // 4. Consumo agrupado por insumo, bloqueo ordenado y verificación.
  // 5. Importes: precio al público con IVA incluido.
  // 6. Correlativo bajo bloqueo y registro.
  const numero = await repo.siguienteNumero(client, sucursalId, pedido.tipoDoc);
  const ventaId = await repo.insertVenta(client, { /* … */ });
  await repo.insertDetalle(client, ventaId, lineas);
  await inventarioRepo.registrarMovimientos(client, { sucursalId, tipo: 'VENTA', usuarioId: user.id, ventaId }, salidas);
  // …
}
```

### 4. Explicación breve

`withTransaction` abre una transacción con un único `client` del pool. Todas las funciones del repositorio reciben ese mismo `client`, por eso forman parte de la misma transacción. Cualquier `throw` (turno cerrado, falta de stock, cliente sin NRC) termina en `ROLLBACK`. Otro detalle importante es que los precios se leen de la tabla `platillos` y no del cuerpo de la petición, así el navegador no puede cambiar el precio. `normalizarItems` une renglones repetidos del mismo platillo y los ordena por id antes de empezar.

---

## BE-2. Concurrencia y orden de bloqueos

**Integrante:**  Peraza

### 1. Prompt de ejemplo y archivo real

> «Dos cajeros de la misma sucursal pueden cobrar al mismo tiempo pedidos que usan la misma leche. Quiero que no se vendan más unidades de las que hay y que nunca se produzca un deadlock en PostgreSQL.»

**Archivos:** `backend/src/modules/ventas/repository.js` (`lockStock`) y el comentario de orden de bloqueos en `ventas/service.js`.

### 2. Motivo técnico

Si dos transacciones leen el stock (por ejemplo, 1 litro), ambas creen que alcanza y ambas descuentan. Para evitarlo se bloquean las filas con `FOR UPDATE`. Pero si la venta A bloquea leche y luego café, y la venta B bloquea café y luego leche, cada una espera a la otra: es un **interbloqueo (deadlock)**. La solución es que **todas** las transacciones bloqueen en el mismo orden.

### 3. Extracto del código

```js
/**
 * Orden de bloqueos (igual en todas las ventas, evita interbloqueos):
 *   turno → filas de stock por insumo_id → sucursal (correlativo).
 */

export async function lockStock(client, sucursalId, insumoIds) {
  const { rows } = await client.query(
    `SELECT insumo_id AS "insumoId", stock_actual AS "stockActual"
     FROM inventario_sucursal
     WHERE sucursal_id = $1 AND insumo_id = ANY($2::int[])
     ORDER BY insumo_id
     FOR UPDATE`,
    [sucursalId, insumoIds],
  );
  return rows;
}
```

### 4. Explicación breve

`FOR UPDATE` hace que la segunda transacción espere hasta que la primera confirme y luego lea el stock ya descontado. `ORDER BY insumo_id` asegura que todas las ventas bloqueen las filas en orden ascendente, así nunca se forma un ciclo de espera. El orden general es siempre turno, luego stock y luego sucursal. La anulación (BE-6) y el cierre de turno (BE-11) respetan el mismo orden porque también empiezan bloqueando el turno.

---

## BE-3. Descuento de inventario por receta

**Integrante:**  Arana

### 1. Prompt de ejemplo y archivo real

> «Cuando se vende un Latte Grande hay que descontar café, leche, vaso, tapadera y viñeta según su receta. Si en el mismo pedido hay dos bebidas que usan leche, sumá la leche antes de comparar con el stock. Si falta algo, devolvé la lista de faltantes.»

**Archivo:** `backend/src/modules/ventas/repository.js`, funciones `consumoPorInsumo` y `descontarStock`; verificación en `ventas/service.js`.

### 2. Motivo técnico

Si se revisa el stock producto por producto, un pedido con un latte y un cappuccino podría pasar la verificación de leche dos veces por separado aunque no alcance para ambos. Hay que **agrupar el consumo por insumo** antes de verificar. Además, hacerlo con una consulta por insumo sería lento. Por eso se usa SQL con arreglos.

### 3. Extracto del código

```js
export async function consumoPorInsumo(client, items) {
  const { rows } = await client.query(
    `SELECT r.insumo_id AS "insumoId", i.nombre, i.unidad,
            sum(r.cantidad * x.cantidad) AS requerido
     FROM unnest($1::int[], $2::int[]) AS x(platillo_id, cantidad)
     JOIN recetas r ON r.platillo_id = x.platillo_id
     JOIN insumos i ON i.id = r.insumo_id
     GROUP BY r.insumo_id, i.nombre, i.unidad
     ORDER BY r.insumo_id`,
    [items.map((i) => i.platilloId), items.map((i) => i.cantidad)],
  );
  return rows;
}

export async function descontarStock(client, sucursalId, consumo) {
  const { rows } = await client.query(
    `UPDATE inventario_sucursal inv
     SET stock_actual = inv.stock_actual - c.requerido
     FROM unnest($2::int[], $3::numeric[]) AS c(insumo_id, requerido)
     WHERE inv.sucursal_id = $1 AND inv.insumo_id = c.insumo_id
     RETURNING inv.insumo_id AS "insumoId", (-c.requerido) AS cantidad,
               inv.stock_actual AS "stockResultante"`,
    [sucursalId, consumo.map((c) => c.insumoId), consumo.map((c) => c.requerido)],
  );
  return rows;
}
```

### 4. Explicación breve

`unnest` convierte los dos arreglos (ids y cantidades) en una tabla temporal con una fila por producto del pedido. Se une con `recetas`, se multiplica la cantidad de la receta por la cantidad vendida y `GROUP BY insumo_id` suma lo que piden varias bebidas. En `service.js` se compara ese total con el stock bloqueado y, si falta algo, se lanza `STOCK_INSUFICIENTE` con la lista de faltantes. Después, un solo `UPDATE … FROM unnest(…)` descuenta todo, y `RETURNING` devuelve los saldos para escribir el kardex (`movimientos_inventario`). Los productos empacados (`REVENTA`) tienen una receta de un solo insumo, así que se descuentan por unidad con el mismo mecanismo.

---

## BE-4. Correlativo de factura y CCF sin duplicados

**Integrante:**  Peraza

### 1. Prompt de ejemplo y archivo real

> «Cada sucursal lleva su propio correlativo de facturas y otro de CCF. Aunque dos cajeros cobren en el mismo segundo, no puede haber dos comprobantes con el mismo número.»

**Archivo:** `backend/src/modules/ventas/repository.js`, función `siguienteNumero`.

### 2. Motivo técnico

`SELECT max(numero) + 1` no basta: dos transacciones leen el mismo máximo y ambas generan el mismo número. No se puede bloquear "la fila que todavía no existe", así que hay que bloquear algo que sí exista y que todas las ventas de la sucursal compartan: la fila de la sucursal.

### 3. Extracto del código

```js
/**
 * Siguiente correlativo por sucursal y tipo de documento. Primero se bloquea
 * la fila de la sucursal: dos ventas simultáneas no pueden leer el mismo
 * máximo. FOR NO KEY UPDATE no choca con las llaves foráneas que apuntan a
 * la sucursal (compras, turnos…).
 */
export async function siguienteNumero(client, sucursalId, tipoDoc) {
  await client.query('SELECT id FROM sucursales WHERE id = $1 FOR NO KEY UPDATE', [sucursalId]);
  const { rows } = await client.query(
    'SELECT COALESCE(max(numero), 0) + 1 AS numero FROM ventas WHERE sucursal_id = $1 AND tipo_doc = $2',
    [sucursalId, tipoDoc],
  );
  return rows[0].numero;
}
```

### 4. Explicación breve

La fila de `sucursales` funciona como un "candado" del correlativo: la segunda venta espera hasta que la primera haga `COMMIT` y entonces ya ve el número nuevo. Se usa `FOR NO KEY UPDATE` y no `FOR UPDATE` porque este último también bloquearía las inserciones en otras tablas con llave foránea hacia `sucursales` (turnos, compras), lo que frenaría operaciones que no tienen nada que ver con el correlativo. `COALESCE(…, 0) + 1` hace que la primera factura de una sucursal sea la número 1. El bloqueo de sucursal va al final del orden de bloqueos (BE-2) para no retener el candado durante toda la venta.

---

## BE-5. Idempotencia del cobro

**Integrante:**  Méndez (se complementa con FE-2, Bonilla)

### 1. Prompt de ejemplo y archivo real

> «Si el cajero hace doble clic en Cobrar o se corta la red y el navegador reintenta, no quiero dos ventas. El frontend va a mandar una clave de operación. Si llega la misma clave con el mismo pedido, devolvé la venta ya registrada. Si llega con un pedido distinto, rechazala.»

**Archivo:** `backend/src/modules/ventas/service.js`, funciones `huella`, `resolverReintento` y el `catch` de `registrarVenta`.

### 2. Motivo técnico

La red puede fallar **después** de que el servidor guardó la venta pero **antes** de que la respuesta llegue al navegador. El cajero ve un error, vuelve a cobrar y se duplica la venta. Además, dos envíos casi simultáneos pueden pasar la verificación inicial a la vez, así que la base de datos debe tener la última palabra.

### 3. Extracto del código

```js
/** Huella del contenido del pedido, para reconocer reintentos. */
function huella(pedido) {
  const contenido = JSON.stringify([
    pedido.turnoId, pedido.tipoDoc, pedido.metodoPago, pedido.clienteId ?? null,
    pedido.items.map((i) => [i.platilloId, i.cantidad]),
  ]);
  return createHash('sha256').update(contenido).digest('hex');
}

async function resolverReintento(user, clave, hash) {
  const previa = await repo.findByClave(clave);
  if (!previa) return null;
  const venta = await repo.findComprobante(previa.id);
  if (previa.hash !== hash || venta.usuarioId !== user.id) {
    throw conflict('CLAVE_REUTILIZADA', 'Esa clave de operación ya se usó con otro pedido.');
  }
  return venta;
}

// dentro de registrarVenta:
  } catch (error) {
    // Dos envíos simultáneos con la misma clave: el segundo choca con el
    // índice único y devuelve la venta que confirmó el primero.
    if (error.code === '23505' && error.constraint === 'ventas_clave_operacion_key') {
      const existente = await resolverReintento(user, pedido.claveOperacion, hash);
      if (existente) return { venta: existente, repetida: true };
    }
    throw error;
  }
```

### 4. Explicación breve

Hay dos capas. Primero, antes de abrir la transacción, se busca la clave: si ya existe y la huella SHA-256 coincide, se devuelve la misma venta (`repetida: true`) sin cobrar de nuevo. Segundo, si dos peticiones pasan esa revisión a la vez, el índice único `ventas_clave_operacion_key` hace fallar la segunda con el código `23505` (violación de unicidad) y el `catch` la convierte en "devolvé la venta del primero". La huella evita que alguien reutilice una clave con otro pedido.

---

## BE-6. Anulación de ventas

**Integrante:**  López

### 1. Prompt de ejemplo y archivo real

> «El gerente tiene que poder anular una venta del turno abierto indicando un motivo. Hay que devolver al inventario exactamente lo que se descontó, conservar el número del comprobante y que la venta anulada deje de contar en el arqueo.»

**Archivos:** `backend/src/modules/ventas/service.js` (`anularVenta`) y `ventas/repository.js` (`salidasDeVenta`, `devolverStock`).

### 2. Motivo técnico

La tentación es recalcular lo que hay que devolver usando la receta actual. Pero si la receta cambió después de la venta (por ejemplo, el latte ahora usa más leche), se devolvería una cantidad distinta a la que se descontó y el inventario quedaría descuadrado. Además, la anulación no puede cruzarse con un cobro ni con el cierre del turno.

### 3. Extracto del código

```js
export async function anularVenta(user, id, motivo) {
  return withTransaction(async (client) => {
    const previa = await repo.findComprobante(id, client);
    if (!previa) throw notFound('La venta no existe.');
    exigirAccesoSucursal(user, previa.sucursalId);

    const turno = await cajaRepo.lockTurno(client, previa.turnoId);
    const venta = await repo.lockVenta(client, id);
    if (venta.anuladaEn) throw conflict('VENTA_YA_ANULADA', 'La venta ya estaba anulada.');
    if (turno.estado !== 'ABIERTO') {
      throw conflict('TURNO_CERRADO', 'Solo se anulan ventas de un turno abierto; el arqueo de este turno ya se cerró.');
    }

    const salidas = await repo.salidasDeVenta(client, id);
    // … lockStock, devolverStock y kardex ANULACION_VENTA
    await repo.marcarAnulada(client, id, user.id, motivo);
    // …
  });
}

export async function salidasDeVenta(client, ventaId) {
  const { rows } = await client.query(
    `SELECT insumo_id AS "insumoId", sum(-cantidad) AS cantidad
     FROM movimientos_inventario
     WHERE venta_id = $1 AND tipo = 'VENTA'
     GROUP BY insumo_id
     ORDER BY insumo_id`,
    [ventaId],
  );
  return rows;
}
```

### 4. Explicación breve

Lo que se devuelve sale del **kardex** (`movimientos_inventario`), no de la receta: es la fotografía de lo que se descontó en ese momento. La venta no se borra, se marca con `anulada_en`, `anulada_por` y `motivo_anulacion`, así el correlativo no tiene huecos. Se bloquea primero el turno (mismo orden que BE-2) para que la anulación no se mezcle con un cobro o un cierre, y luego la venta con `FOR UPDATE` para que dos gerentes no la anulen a la vez. Un turno cerrado no se toca porque su arqueo ya quedó firmado.

---

## BE-7. Dinero e IVA en centavos enteros

**Integrante:**  Bonilla (se conecta con el cálculo del vuelto en FE-2)

### 1. Prompt de ejemplo y archivo real

> «Los precios del menú ya incluyen el IVA del 13 %. Necesito una utilidad que desglose subtotal e IVA sin errores de redondeo de JavaScript, trabajando en centavos.»

**Archivo:** `backend/src/lib/money.js`.

### 2. Motivo técnico

En JavaScript, `0.1 + 0.2` da `0.30000000000000004`. Con muchas ventas, esos errores se acumulan y el arqueo deja de cuadrar. Además, PostgreSQL devuelve los `NUMERIC` como texto (`"3.50"`), así que hay que convertir texto a centavos sin pasar por `parseFloat`.

### 3. Extracto del código

```js
export const IVA_TASA_BP = 1300; // 13 % en puntos básicos

export function toCents(value) {
  const text = String(value).trim();
  const match = /^(-)?(\d+)(?:\.(\d{1,2}))?$/.exec(text);
  if (!match) throw new Error(`Monto inválido: ${text}`);
  const [, sign, units, decimals = ''] = match;
  const cents = Number(units) * 100 + Number(decimals.padEnd(2, '0'));
  return sign ? -cents : cents;
}

// División entera redondeando la mitad hacia arriba (enteros no negativos).
function divRound(numerator, denominator) {
  return Math.floor((2 * numerator + denominator) / (2 * denominator));
}

/**
 * Desglose de un total con IVA incluido (precio al público).
 * subtotal = total / 1.13 redondeado a centavos; IVA = total - subtotal.
 * Ej.: 1130 → { subtotal: 1000, iva: 130, total: 1130 }.
 */
export function desglosarIva(totalCents) {
  const subtotal = divRound(totalCents * 10000, 10000 + IVA_TASA_BP);
  return { subtotal, iva: totalCents - subtotal, total: totalCents };
}
```

### 4. Explicación breve

`toCents` interpreta el texto con una expresión regular: `"3.5"` se convierte en `350`. Todo el cálculo se hace con enteros. El 13 % se expresa como 1300 puntos básicos para no usar decimales: dividir entre 1.13 equivale a multiplicar por 10000 y dividir entre 11300. `divRound` redondea la mitad hacia arriba solo con enteros. El IVA se calcula como **total − subtotal** y no como subtotal × 0.13, así subtotal + IVA siempre da exactamente el total cobrado. `fromCents` convierte de vuelta a texto (`"11.30"`) para guardar en la BD.

---

## BE-8. Autenticación y sesiones

**Integrante:**  Méndez (se complementa con FE-1, Barrera)

### 1. Prompt de ejemplo y archivo real

> «Quiero login con JWT de corta duración en cookie HttpOnly y un refresh token que rote en cada uso. Si alguien reutiliza un refresh token viejo, se debe cerrar la sesión por seguridad, pero sin romper el caso de dos pestañas que renuevan casi al mismo tiempo. Agregá protección CSRF y que desactivar a un empleado lo saque de inmediato.»

**Archivos:** `backend/src/modules/auth/service.js` (`login`, `refresh`), `backend/src/middleware/auth.js` (`requireAuth`) y `backend/src/middleware/csrf.js`.

### 2. Motivo técnico

Un JWT por sí solo no se puede revocar hasta que vence. Un refresh token largo, si se roba, da acceso indefinido. La rotación resuelve el robo, pero genera falsos positivos cuando dos pestañas renuevan casi a la vez. Además, al usar cookies el navegador las envía solo, lo que abre la puerta a ataques CSRF desde otros sitios.

### 3. Extracto del código

```js
/**
 * Canjea el refresh token por un JWT nuevo y rota el refresh token.
 * - Token vigente: rota y entrega ambos.
 * - Token recién rotado (otra pestaña renovó hace < 30 s): entrega solo un JWT
 *   nuevo; el navegador ya guardó el refresh nuevo.
 * - Token rotado hace más tiempo: posible robo. Se revoca la sesión.
 */
export async function refresh(refreshToken) {
  if (!isWellFormedRefreshToken(refreshToken)) throw unauthorized();
  const hash = hashToken(refreshToken);

  return withTransaction(async (client) => {
    const session = await repo.lockSessionByRefreshHash(client, hash);
    if (!session || session.revocada || session.vencida) throw unauthorized();

    const isCurrent = session.refreshHash === hash;
    if (!isCurrent && !session.renovadaRecien) {
      await repo.revokeSession(session.id, client);
      return { reused: true };
    }
    // … rota si isCurrent y firma un JWT nuevo
  }).then((result) => {
    // La revocación ya quedó confirmada; recién ahora se informa el 401.
    if (result.reused) throw unauthorized('La sesión se cerró por seguridad. Iniciá sesión de nuevo.');
    return result;
  });
}
```

```js
// middleware/auth.js
export async function requireAuth(req, _res, next) {
  const token = req.cookies?.[COOKIES.access];
  const claims = token ? verifyAccessToken(token) : null;
  if (!claims) return next(unauthorized());

  const user = await authRepository.findActiveSessionUser(claims.sub, claims.sid);
  if (!user) return next(unauthorized('Tu sesión terminó. Iniciá sesión de nuevo.'));

  req.user = user;
  next();
}
```

```js
// middleware/csrf.js
const sign = (nonce) => createHmac('sha256', env.csrfSecret).update(nonce).digest('base64url');

export function requireCsrf(req, _res, next) {
  if (SAFE_METHODS.has(req.method)) return next();
  const nonce = req.cookies?.[COOKIES.csrf];
  const header = req.get('X-CSRF-Token');
  const valid =
    typeof nonce === 'string' && NONCE.test(nonce) &&
    typeof header === 'string' && header.length <= 128 &&
    sameText(header, sign(nonce));
  if (!valid) {
    return next(new AppError(403, 'CSRF_INVALIDO', 'La sesión de seguridad expiró. Recargá la página.'));
  }
  next();
}
```

### 4. Explicación breve

En la BD solo se guarda el **hash** del refresh token. Al renovar, hay tres casos: token vigente (se rota), token anterior usado hace menos de 30 s (otra pestaña, se entrega solo un JWT nuevo) y token anterior usado después (posible robo, se revoca la sesión). La revocación se confirma dentro de la transacción y el 401 se lanza **después** del `COMMIT`, porque si se lanzara adentro el `ROLLBACK` desharía la revocación. `requireAuth` consulta en cada petición que la sesión siga activa, así que desactivar a un empleado o cambiarle el rol tiene efecto inmediato. El CSRF usa doble envío firmado: la cookie lleva un nonce y React envía `HMAC(secreto, nonce)` en la cabecera; otro sitio no puede calcularlo. En el login, el `DUMMY_HASH` hace que un correo inexistente tarde lo mismo que uno real.

---

## BE-9. Permisos por rol y sucursal

**Integrante:**  Serrano (se complementa con FE-6)

### 1. Prompt de ejemplo y archivo real

> «Hay un administrador central sin sucursal que ve todo, gerentes con rol ADMIN que solo ven su sucursal, personal de RR. HH. y empleados. Necesito un helper que decida a qué sucursal accede cada petición y que en RR. HH. nadie pueda crear un ADMIN o una cuenta sin sucursal si no es la administración central.»

**Archivos:** `backend/src/middleware/sucursal.js` (`resolverSucursal`, `exigirAccesoSucursal`), `backend/src/middleware/auth.js` (`isAdminCentral`) y `backend/src/modules/nomina/service.js` (`validarAsignacion`).

### 2. Motivo técnico

Hay dos dimensiones distintas que se confunden con facilidad: el **rol** (permisos: ADMIN, RRHH, EMPLEADO) y el **cargo** (puesto laboral: CAJERO, BARISTA, GERENTE). Además, "ADMIN" significa dos cosas según tenga o no sucursal. Si un endpoint olvida la verificación, un gerente de una sucursal podría ver o modificar datos de otra cambiando un `sucursalId` en la URL.

### 3. Extracto del código

```js
export const isAdminCentral = (user) => user.rol === 'ADMIN' && user.sucursalId === null;

export function resolverSucursal(user, solicitada, { obligatoria = true } = {}) {
  const pedida = solicitada === undefined || solicitada === null ? null : Number(solicitada);

  if (isAdminCentral(user)) {
    if (pedida === null && obligatoria) {
      throw badRequest('SUCURSAL_REQUERIDA', 'Indicá la sucursal (sucursalId).');
    }
    return pedida;
  }

  if (user.sucursalId === null) throw forbidden('Tu usuario no tiene una sucursal asignada.');
  if (pedida !== null && pedida !== user.sucursalId) {
    throw forbidden('No tenés acceso a los datos de otra sucursal.');
  }
  return user.sucursalId;
}

// nomina/service.js
function validarAsignacion(actor, { rol, sucursalId }) {
  const central = isAdminCentral(actor);
  if (rol === 'ADMIN' && !central) {
    throw forbidden('Solo la administración central puede asignar el rol ADMIN.');
  }
  if (sucursalId === null && !central) {
    throw forbidden('Solo la administración central puede crear cuentas sin sucursal.');
  }
  if (sucursalId === null && rol !== 'ADMIN') {
    throw badRequest('SUCURSAL_REQUERIDA', 'Solo un administrador puede no tener sucursal.');
  }
}
```

### 4. Explicación breve

`resolverSucursal` se usa cuando la petición **pide** una sucursal (listados, reportes): el admin central elige, y cualquier otro usuario recibe siempre la suya o un 403. `exigirAccesoSucursal` se usa cuando el recurso **ya está cargado** (una venta, un turno) y hay que comprobar que pertenezca a la sucursal del usuario. `validarAsignacion` impide escalar privilegios: un gerente no puede crear otro ADMIN ni una cuenta sin sucursal. `actualizarEmpleado` además impide desactivarse o cambiarse el rol a uno mismo. Nota: la regla de abrir caja usa el **cargo** (`CARGOS_CAJA` en `caja/service.js`), no el rol.

---

## BE-10. Planilla quincenal (ISSS, AFP y renta)

**Integrante:**  Arana

### 1. Prompt de ejemplo y archivo real

> «Generá la planilla quincenal de El Salvador: ISSS laboral 3 % con tope, AFP 7.25 % y retención de renta por tramos sobre el salario menos ISSS y AFP. Todo en centavos, y si se vuelve a generar la misma quincena no se deben duplicar los pagos.»

**Archivos:** `backend/src/modules/nomina/calculo.js` y la inserción en `nomina/repository.js`.

### 2. Motivo técnico

El orden de los cálculos importa: la renta se calcula **después** de restar ISSS y AFP. El ISSS tiene tope y la AFP no. La tabla de renta tiene tramos con "exceso sobre" y "cuota fija", y es fácil equivocarse en el límite de un tramo. Un error de un centavo por empleado se nota en el total. Además, generar dos veces no puede pagar dos veces.

### 3. Extracto del código

```js
export const PARAMETROS = Object.freeze({
  isssPorcentajeBp: 300, // 3 % en puntos básicos
  isssTopeQuincenal: toCents('500.00'), // $1,000 mensuales / 2
  afpPorcentajeBp: 725, // 7.25 %
  rentaQuincenal: Object.freeze([
    // hasta (inclusive), exceso sobre, porcentaje (bp), cuota fija
    { hasta: toCents('275.00'), exceso: 0, porcentajeBp: 0, cuota: 0 },
    { hasta: toCents('447.62'), exceso: toCents('275.00'), porcentajeBp: 1000, cuota: toCents('8.83') },
    { hasta: toCents('1019.05'), exceso: toCents('447.62'), porcentajeBp: 2000, cuota: toCents('30.00') },
    { hasta: Infinity, exceso: toCents('1019.05'), porcentajeBp: 3000, cuota: toCents('144.28') },
  ]),
});

// Redondeo a centavos, mitad hacia arriba (igual que ROUND de PostgreSQL).
const porcentaje = (cents, bp) => Math.floor((2 * cents * bp + 10000) / 20000);

export function calcularRenta(gravableCents) {
  const tramo = PARAMETROS.rentaQuincenal.find((t) => gravableCents <= t.hasta);
  if (tramo.porcentajeBp === 0) return 0;
  return porcentaje(gravableCents - tramo.exceso, tramo.porcentajeBp) + tramo.cuota;
}

export function calcularQuincena(salarioBaseMensual) {
  const bruto = Math.floor((toCents(salarioBaseMensual) + 1) / 2);
  const isss = porcentaje(Math.min(bruto, PARAMETROS.isssTopeQuincenal), PARAMETROS.isssPorcentajeBp);
  const afp = porcentaje(bruto, PARAMETROS.afpPorcentajeBp);
  const renta = calcularRenta(bruto - isss - afp);
  const neto = bruto - isss - afp - renta;
  // … devuelve los montos como texto con fromCents
}
```

```sql
-- nomina/repository.js (inserción masiva)
INSERT INTO … SELECT x.usuario_id, $1, $2, $3, x.bruto, x.isss, x.afp, x.renta, x.neto
FROM unnest($4::int[], $5::numeric[], …) AS x(usuario_id, bruto, isss, afp, renta, neto)
ON CONFLICT (usuario_id, anio, mes, quincena) DO NOTHING
```

### 4. Explicación breve

El bruto quincenal es la mitad del salario mensual, redondeada hacia arriba si sobra un centavo. El ISSS se calcula sobre `min(bruto, tope)`, la AFP sobre el bruto completo y la renta sobre `bruto − ISSS − AFP`. `calcularRenta` busca el primer tramo cuyo `hasta` cubra el monto y aplica "porcentaje sobre el exceso + cuota fija". `porcentaje` redondea la mitad hacia arriba igual que `ROUND` de PostgreSQL, para que la API y la BD den el mismo centavo. La restricción única `(usuario_id, anio, mes, quincena)` con `ON CONFLICT DO NOTHING` hace que generar la planilla dos veces no duplique pagos. Los parámetros legales están en un solo objeto congelado y hay que verificarlos con fuentes oficiales antes de usar salarios reales.

---

## BE-11. Arqueo del cierre de turno

**Integrante:**  López

### 1. Prompt de ejemplo y archivo real

> «Al cerrar el turno, el cajero declara cuánto tiene en efectivo, tarjeta y Bitcoin. El sistema debe calcular lo esperado por medio de pago, sumando el fondo inicial solo al efectivo, sin contar las ventas anuladas, y mostrar la diferencia. El cierre no se puede cruzar con un cobro en curso.»

**Archivos:** `backend/src/modules/caja/service.js` (`calcularArqueo`, `cerrarTurno`) y `caja/repository.js` (`totalesPorMetodo`).

### 2. Motivo técnico

Si el fondo inicial se suma a todos los medios de pago, la tarjeta aparece con sobrante. Si se cuentan las anuladas, el efectivo aparece con faltante. Si un cobro termina justo mientras se cierra el turno, la venta queda fuera del arqueo. Y un medio de pago sin ventas debe aparecer como `$0.00`, no desaparecer.

### 3. Extracto del código

```js
/**
 * Arqueo del turno. Solo el efectivo incluye el fondo inicial.
 * diferencia = declarado − esperado (negativo = faltante).
 * Ej.: fondo $20, ventas en efectivo $10, conteo $29 → diferencia −$1.00.
 */
export function calcularArqueo(turno, totales) {
  const esperado = {
    EFECTIVO: toCents(turno.montoInicial) + toCents(totales.EFECTIVO.total),
    TARJETA: toCents(totales.TARJETA.total),
    BITCOIN: toCents(totales.BITCOIN.total),
  };
  // … declarado (solo si el turno está CERRADO) y diferencia por medio
}

export async function cerrarTurno(user, id, conteos) {
  return withTransaction(async (client) => {
    const turno = await repo.lockTurno(client, id);
    // … dueño del turno o gerente de la sucursal / admin central
    if (turno.estado !== 'ABIERTO') throw new AppError(409, 'TURNO_CERRADO', 'El turno ya está cerrado.');
    await repo.cerrarTurno(client, id, conteos);
    return resumen(id, client);
  });
}
```

```sql
-- caja/repository.js, totalesPorMetodo
SELECT m.metodo, COALESCE(sum(v.total), 0)::numeric(12,2) AS total, count(v.id)::int AS ventas
FROM unnest(ARRAY['EFECTIVO', 'TARJETA', 'BITCOIN']) AS m(metodo)
LEFT JOIN ventas v ON v.metodo_pago = m.metodo AND v.turno_id = $1 AND v.anulada_en IS NULL
GROUP BY m.metodo
UNION ALL
SELECT 'ANULADAS', COALESCE(sum(total), 0)::numeric(12,2), count(*)::int
FROM ventas WHERE turno_id = $1 AND anulada_en IS NOT NULL
```

### 4. Explicación breve

La consulta parte de una lista fija de medios de pago con `unnest` y hace `LEFT JOIN` a las ventas, así un medio sin ventas aparece con total 0. La condición `anulada_en IS NULL` excluye las anuladas, que se informan aparte. `calcularArqueo` es una función pura (fácil de probar): suma el fondo solo al efectivo y calcula `declarado − esperado` en centavos. `cerrarTurno` bloquea el turno con `FOR UPDATE`. Como cada cobro también empieza bloqueando el turno (BE-1), el cierre espera a que termine cualquier cobro en curso, y un cobro que llegue después ve el turno `CERRADO` y responde `TURNO_CERRADO`.

---

# Parte 2. Frontend (React + Vite + Tailwind)

## FE-1. Interceptores de Axios (renovación de sesión y CSRF)

**Integrante:**  Barrera (se complementa con BE-8, Méndez)

### 1. Prompt de ejemplo y archivo real

> «Configurá Axios para que, si una petición recibe 401, se renueve la sesión una sola vez aunque fallen varias peticiones a la vez, y luego se repita la petición original. Si llega un 403 de CSRF, pedí un token nuevo y reintentá una vez. Las respuestas que lleguen de una sesión anterior se deben ignorar.»

**Archivo:** `frontend/src/api/axios.js`.

### 2. Motivo técnico

Al cargar una pantalla salen varias peticiones a la vez. Si el JWT venció, todas reciben 401. Si cada una pide su propia renovación, el refresh token rota varias veces y el backend lo interpreta como reutilización (robo) y cierra la sesión (BE-8). También hay que evitar bucles infinitos de reintento y no mezclar respuestas de un usuario que ya cerró sesión con el usuario nuevo.

### 3. Extracto del código

```js
let csrfToken = null;
let sessionGeneration = 0;

// Se llama en cada cambio de sesión: login, logout, expiración.
export function invalidateSession() {
  csrfToken = null;
  sessionGeneration += 1;
}

let refreshHandler = null;
let refreshPromise = null;

function refreshOnce() {
  refreshPromise ??= refreshHandler().finally(() => {
    refreshPromise = null;
  });
  return refreshPromise;
}

api.interceptors.response.use(
  (response) => response,
  async (error) => {
    const config = error?.config;

    if (isCsrfRejection(error)) {
      config._csrfRetried = true;
      if (csrfToken === config._csrfToken) csrfToken = null;
      return api(config);
    }

    const canRefresh =
      error?.response?.status === 401 && config && !config.skipRefresh &&
      !config._retried && refreshHandler && targetsApi(config) &&
      config.sessionGeneration === sessionGeneration;

    if (canRefresh) {
      config._retried = true;
      let renewed = false;
      try {
        await refreshOnce();
        renewed = true;
      } catch {
        // Sin renovación posible: sigue el manejo de sesión vencida.
      }
      if (renewed) return api(config);
    }
    // … si sigue en 401 y es de la sesión actual, llama a unauthorizedHandler
    return Promise.reject(error);
  },
);
```

### 4. Explicación breve

`refreshOnce` guarda una sola promesa con `??=`: la primera petición que falla la crea y las demás esperan **la misma**. Al terminar, `finally` la limpia. Las marcas `_retried` y `_csrfRetried` garantizan un solo reintento por petición y evitan bucles. `sessionGeneration` se guarda en cada petición al salir. Si cuando vuelve la respuesta la generación ya cambió (hubo logout o login de otro usuario), el error se ignora. En CSRF, el token solo se descarta si es el mismo que llevó la petición, porque otra petición concurrente pudo haberlo renovado ya. `targetsApi` evita mandar el token CSRF a dominios externos.

---

## FE-2. Pantalla del POS (flujo de cobro)

**Integrante:**  Bonilla (se complementa con BE-5, Méndez)

### 1. Prompt de ejemplo y archivo real

> «En el POS, el botón Cobrar no debe enviar dos veces aunque hagan doble clic. Generá una clave de operación por pedido y reutilizala si se reintenta el mismo pedido. Calculá el vuelto en centavos, bloqueá el cobro si es CCF sin cliente o sin NRC y, según el código de error de la API, recargá el turno o el menú.»

**Archivo:** `frontend/src/pages/Caja/PosPage.jsx`, componente `OrderPanel` y función `charge`.

### 2. Motivo técnico

`useState` no alcanza para bloquear el doble clic, porque el nuevo estado no está disponible hasta el siguiente render y dos clics rápidos ven `busy === false`. La clave de operación tiene que ser estable mientras el pedido no cambie, pero nueva si el pedido cambia. Y cada error de la API exige una reacción distinta.

### 3. Extracto del código

```jsx
const lock = useRef(false);
// Una clave por pedido: se reutiliza al reintentar el MISMO pedido (p. ej.
// tras un corte de red) para que Express no registre dos ventas.
const keyRef = useRef({ signature: null, key: null });

const cashCents = isValidAmount(recibido) ? toCents(recibido) : null;
const change = order.metodoPago === "EFECTIVO" && cashCents !== null ? cashCents - totals.total : null;

const blocker = !order.items.length
  ? "Agregá al menos un producto."
  : missingClient
    ? "Seleccioná o registrá el cliente para el CCF."
    : missingNrc
      ? "Completá el NRC del cliente antes de cobrar."
      : null;

async function charge() {
  if (lock.current || blocker) return;
  lock.current = true;
  setBusy(true);
  setError(null);

  const payload = { turnoId: turno.id, tipoDoc: order.tipoDoc, metodoPago: order.metodoPago,
    clienteId: isCcf ? order.cliente.id : undefined,
    items: order.items.map((i) => ({ platilloId: i.platilloId, cantidad: i.cantidad })) };
  const signature = JSON.stringify(payload);
  if (keyRef.current.signature !== signature) keyRef.current = { signature, key: newOperationKey() };

  try {
    const venta = await registrarVenta({ ...payload, claveOperacion: keyRef.current.key });
    keyRef.current = { signature: null, key: null };
    clearOrder();
    // … recarga turno y menú, toast y navega al comprobante
  } catch (err) {
    const code = errorCode(err);
    setError(err);
    if (code === "TURNO_CERRADO") turnoRes.reload();
    if (code === "PLATILLO_NO_DISPONIBLE" || code === "STOCK_INSUFICIENTE" || code === "RECETA_VACIA") menu.reload();
    if (code === "CLAVE_REUTILIZADA") keyRef.current = { signature: null, key: null };
  } finally {
    lock.current = false;
    setBusy(false);
  }
}
```

### 4. Explicación breve

`useRef` cambia al instante sin esperar un render, por eso `lock.current` frena el segundo clic. La "firma" es el pedido serializado: si es igual a la anterior (reintento tras error de red), se reutiliza la misma clave y la API devuelve la venta ya registrada (BE-5). Si el pedido cambió, se genera una clave nueva. El vuelto y la estimación se calculan en centavos, igual que el backend (BE-7), pero el comprobante muestra siempre los importes que confirma la API. Los errores se traducen en acciones concretas: un turno cerrado recarga el turno, la falta de stock recarga el menú y una clave reutilizada se descarta. El pedido no se borra cuando el cobro falla.

---

## FE-3. Estado compartido de Caja (`CajaProvider`)

**Integrante:**  Brito

### 1. Prompt de ejemplo y archivo real

> «Quiero que el pedido en curso del POS no se pierda al navegar entre Turno, POS y Comprobantes, ni cuando falla un cobro. El administrador central no tiene sucursal, así que debe elegir en cuál operar antes de ver turno y menú; si cambia de sucursal, el pedido se vacía.»

**Archivo:** `frontend/src/pages/Caja/CajaProvider.jsx` (y `cajaContext.js`).

### 2. Motivo técnico

Si el pedido vive en el `useState` de `PosPage`, se pierde al desmontar la página. Si vive en un estado global de toda la app, se mezcla entre usuarios o sucursales. Además, el turno y el menú dependen de la sucursal, que para el admin central es una elección y para los demás es fija.

### 3. Extracto del código

```jsx
const EMPTY_ORDER = Object.freeze({ items: [], tipoDoc: "FACTURA", metodoPago: "EFECTIVO", cliente: null });

export default function CajaProvider() {
  const { user } = useAuth();
  const ownBranch = user?.branchId ?? null;

  // La administración central no tiene sucursal: elige en cuál operar.
  const [pickedBranch, setPickedBranch] = useState(null);
  const branchId = ownBranch ?? pickedBranch;

  const turno = useResource(
    (signal) => getTurnoActual({ sucursalId: ownBranch ? undefined : branchId, signal }),
    branchId ? `turno-${branchId}` : null,
  );

  const [order, setOrder] = useState(EMPTY_ORDER);

  const addItem = useCallback((platillo) => {
    setOrder((prev) => {
      const existing = prev.items.find((item) => item.platilloId === platillo.id);
      const items = existing
        ? prev.items.map((item) =>
            item.platilloId === platillo.id ? { ...item, cantidad: Math.min(item.cantidad + 1, 999) } : item,
          )
        : [...prev.items, { platilloId: platillo.id, nombre: platillo.nombre, precio: platillo.precio, cantidad: 1 }];
      return { ...prev, items };
    });
  }, []);

  const selectBranch = useCallback((id) => {
    setPickedBranch(id ? Number(id) : null);
    setOrder(EMPTY_ORDER);
  }, []);
  // … value con useMemo
  return (
    <CajaContext.Provider value={value}>
      <Outlet />
    </CajaContext.Provider>
  );
}
```

### 4. Explicación breve

`CajaProvider` es una ruta "layout": envuelve con `<Outlet />` las pantallas de Caja, así el estado vive mientras el usuario se mueva dentro de `/caja/*` y desaparece al salir. `branchId` es la sucursal propia o, para el admin central, la elegida. Con `null` como clave, `useResource` no pide nada hasta que haya sucursal. Las funciones usan la forma `setOrder((prev) => …)` para no depender de un estado viejo, y `useCallback` y `useMemo` evitan que todos los consumidores del contexto se vuelvan a renderizar en cada cambio. Cambiar de sucursal vacía el pedido, porque los precios y el stock son de otra sucursal.

---

## FE-4. Carga de datos con `useResource`

**Integrante:**  Brito

### 1. Prompt de ejemplo y archivo real

> «Necesito un hook genérico para cargar datos de la API con `data`, `error`, `loading` y `reload`. Si cambia el parámetro (por ejemplo, la sucursal), debe cancelar la petición anterior y no mostrar datos de la consulta vieja. Mientras recarga, que no parpadee la tabla.»

**Archivo:** `frontend/src/hooks/useResource.js`.

### 2. Motivo técnico

Si el usuario cambia de la sucursal 1 a la 2 y la respuesta de la 1 llega después, la pantalla muestra datos de la sucursal equivocada (condición de carrera). Además, poner `data = undefined` al recargar hace que la tabla desaparezca y reaparezca.

### 3. Extracto del código

```js
export function useResource(load, key) {
  const [state, setState] = useState({ key: null, data: undefined, error: null });
  const [nonce, setNonce] = useState(0);
  const requestKey = key === null || key === undefined ? null : `${key}#${nonce}`;

  const run = useEffectEvent((signal) => load(signal));

  useEffect(() => {
    if (requestKey === null) return undefined;
    const controller = new AbortController();
    run(controller.signal).then(
      (data) => {
        if (!controller.signal.aborted) setState({ key: requestKey, data, error: null });
      },
      (error) => {
        if (!controller.signal.aborted) {
          setState((prev) => ({ key: requestKey, data: prev.data, error }));
        }
      },
    );
    return () => controller.abort();
  }, [requestKey]);

  const reload = useCallback(() => setNonce((n) => n + 1), []);
  const settled = state.key === requestKey;

  return {
    data: state.data,
    error: settled ? state.error : null,
    loading: requestKey !== null && !settled,
    reload,
  };
}
```

### 4. Explicación breve

Cada consulta tiene una clave (`requestKey`) que combina la `key` del llamador y un contador `nonce`. `reload` solo incrementa el contador, lo que cambia la clave y dispara el efecto. Al cambiar la clave, React ejecuta la limpieza del efecto anterior, que hace `controller.abort()`: la petición vieja se cancela y, aunque llegue, se ignora por `signal.aborted`. Los datos anteriores se conservan mientras se carga (no hay parpadeo), y `loading` se deriva de comparar la clave guardada con la pedida. `useEffectEvent` permite usar siempre la versión más reciente de `load` sin incluirla en las dependencias del efecto.

---

## FE-5. Formularios grandes: menú y recetas

**Integrante:**  Barrera

### 1. Prompt de ejemplo y archivo real

> «Hacé el formulario de producto del menú con nombre, categoría (existente o nueva), precio y tipo. Si es elaborado, debe permitir agregar varios insumos con su cantidad. Si es empacado, exactamente un insumo. Validá en el cliente lo mismo que valida la API y mostrá el error junto al campo.»

**Archivos:** `frontend/src/pages/Inventario/MenuPage.jsx` (`PlatilloForm`, 484 líneas) y, con el mismo patrón, `InventarioPage.jsx` (510 líneas) y `Compras/ComprasPage.jsx`. Las reglas espejo están en `backend/src/modules/inventario/service.js` (`validarReceta`).

### 2. Motivo técnico

Una receta es una **lista dinámica** de filas, cada una con sus propios errores. Las reglas del cliente deben coincidir con las de Express (insumos sin repetir, cantidades positivas con hasta 3 decimales, empacado con un único insumo); si no coinciden, el usuario ve un formulario "válido" que la API rechaza. Además, editar un producto implica dos llamadas: datos del producto y reemplazo de receta.

### 3. Extracto del código

```jsx
function validate() {
  const next = {};
  if (!form.nombre.trim()) next.nombre = "Ingresá el nombre.";
  if (nuevaCategoria && !form.categoria.trim()) next.categoria = "Escribí el nombre de la nueva categoría.";
  if (categoriaDuplicada) next.categoria = "La categoría ya existe.";
  if (!isValidAmount(form.precio)) next.precio = "Precio inválido (hasta 2 decimales).";
  receta.forEach((r, i) => {
    if (!r.insumoId) next[`receta.${i}.insumoId`] = "Elegí el insumo.";
    if (!isValidAmount(r.cantidad, 3) || Number(r.cantidad) <= 0) next[`receta.${i}.cantidad`] = "Cantidad inválida.";
  });
  const ids = receta.map((r) => r.insumoId).filter(Boolean);
  if (new Set(ids).size !== ids.length) next.receta = "Cada insumo puede aparecer una sola vez.";
  if (form.tipo === "REVENTA" && receta.length !== 1) next.receta = "Un producto empacado descuenta un único insumo por unidad.";
  setErrors(next);
  return Object.keys(next).length === 0;
}

async function handleSubmit(event) {
  event.preventDefault();
  if (busy || categoriaDuplicada) return;
  if (!validate()) {
    focusFirstInvalid(event.currentTarget);
    return;
  }
  // …
  try {
    if (isNew) {
      await crearPlatillo({ ...body, receta: items });
    } else {
      await actualizarPlatillo(platillo.id, body);
      await reemplazarReceta(platillo.id, items);
    }
    // …
  } catch (err) {
    setErrors(fieldErrors(err));
    setFormError(apiMessage(err, "No se pudo guardar el producto."));
  }
}
```

### 4. Explicación breve

Los errores se guardan en un objeto con claves como `receta.2.cantidad`, así cada fila sabe cuál es su error. Las cantidades se manejan como texto en el formulario y se validan con `isValidAmount` (hasta 3 decimales en recetas, 2 en precios) para no perder precisión con números de coma flotante. `new Set(ids).size !== ids.length` detecta insumos repetidos. `focusFirstInvalid` mueve el foco al primer campo con error, por accesibilidad. Si la API igual rechaza el envío, `fieldErrors(err)` convierte su respuesta en errores por campo, de modo que el usuario ve el error en el mismo lugar venga del cliente o del servidor.

---

## FE-6. Control de acceso en el cliente

**Integrante:**  Serrano (se complementa con BE-9)

### 1. Prompt de ejemplo y archivo real

> «Centralizá en un solo archivo las reglas de qué ve cada rol: secciones del menú lateral, rutas protegidas, botones de edición y la pantalla de inicio después del login. Tienen que coincidir con las reglas de Express, incluido el caso del administrador central.»

**Archivos:** `frontend/src/auth/access.js` y `frontend/src/context/ProtectedRoute.jsx`.

### 2. Motivo técnico

Si cada pantalla decide por su cuenta quién puede verla, las reglas se desincronizan: el menú muestra un enlace que la ruta rechaza o la API responde 403 a un botón visible. Además, hay casos especiales que dependen de dos datos a la vez, como la planilla, que es solo para RR. HH. o el admin central y no para un gerente con sucursal.

### 3. Extracto del código

```js
// Se decide con `user.role` (rol de acceso: ADMIN, RRHH, EMPLEADO), nunca con
// `user.cargo` (puesto laboral: CAJERO, BARISTA, GERENTE, RRHH).
// Express vuelve a validar todo: esto solo evita mostrar lo que no corresponde.

export const isAdminCentral = (user) =>
  user?.role === ROLES.ADMIN && (user.branchId === null || user.branchId === undefined);

export const SECTIONS = Object.freeze({
  // …
  planilla: {
    path: "/planilla",
    aliases: ["/nomina"],
    label: "Planilla",
    icon: FileText,
    group: "rrhh",
    roles: [ROLES.RRHH, ROLES.ADMIN],
    // Express: solo RR. HH. y la administración central (un gerente con
    // sucursal recibe 403).
    extra: (user) => user.role === ROLES.RRHH || isAdminCentral(user),
  },
});

export function canAccess(user, sectionKey) {
  const section = SECTIONS[sectionKey];
  if (!section || !hasRole(user, ...section.roles)) return false;
  return section.extra ? section.extra(user) : true;
}

/** Sección a la que pertenece una ruta (la de prefijo más largo). */
export function sectionForPath(pathname) {
  let match = null;
  let matchLength = 0;
  for (const [key, section] of Object.entries(SECTIONS)) {
    for (const base of [section.path, ...(section.aliases ?? [])]) {
      const fits = pathname === base || pathname.startsWith(`${base}/`);
      if (fits && base.length > matchLength) {
        match = key;
        matchLength = base.length;
      }
    }
  }
  return match;
}
```

### 4. Explicación breve

`SECTIONS` es la única fuente de verdad: el menú lateral (`navigationFor`), la protección de rutas (`canOpenPath`) y la pantalla inicial (`homePathFor`) leen las mismas reglas. `extra` permite condiciones que el rol solo no expresa, como la planilla. `sectionForPath` elige el prefijo más largo para que `/caja/pos` sea la sección "pos" y no "caja". `ProtectedRoute` muestra "Verificando sesión…" mientras se restaura la sesión y, si no hay sesión, redirige a `/login` guardando la ruta de origen, salvo después de un logout voluntario, para que el siguiente usuario no aparezca en la pantalla del anterior. Lo más importante para la defensa es que esto es **solo de interfaz**: la seguridad real la aplica Express (BE-9).
