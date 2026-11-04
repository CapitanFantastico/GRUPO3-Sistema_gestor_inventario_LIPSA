# Paso 10. Implementación de microservicios

Plan de implementación del corte de [04-microservicios-candidatos.md](04-microservicios-candidatos.md). No reemplaza el monolito del commit `c6dd44a` hasta que cada paso de abajo esté cubierto por los criterios CA-01 a CA-18.

## 1. Frontera y dueño de datos

Se crean tres bases. Ningún servicio lee las tablas de otro.

- `svc-identidad`: cuentas y sesiones.
- `svc-clientes`: clientes.
- `svc-bodega`: BL, referencias, inventario, entradas, salidas, lotes y predespachos.

La aplicación web conserva la interfaz en español, el logo de LIPSA, los diálogos de confirmación y el menú entre referencias, movimientos, predespachos, selección de cliente y salida.

## 2. Contratos sincronos

Los comandos y las consultas que el operador espera en la misma pantalla se exponen como API del servicio dueño. La web envía el token de sesión y, cuando ya hay turno, el `cliente_id`.

| Servicio | Operaciones que expone |
| --- | --- |
| `svc-identidad` | Iniciar sesión, cerrar sesión, registrar usuario, listar usuarios, eliminar usuario |
| `svc-clientes` | Listar clientes, registrar cliente, comprobar que un id existe |
| `svc-bodega` | Referencias, filtros, paginación, ubicar, importar productos, aceptar o rechazar suma, movimientos, filtros, importar predespacho, listar pendientes, previsualizar reparto, confirmar, cancelar |

Cada respuesta de error usa el motivo que el criterio de aceptación ya nombra: dato repetido, sin cliente, archivo que no es Excel, fila y cantidades disponible/solicitado, stock insuficiente, estado que ya no es pendiente.

## 3. Reglas que se implementan dentro de `svc-bodega`

No se reparten entre procesos:

- Fila de producto sin referencia: se omite.
- BL nuevo o reutilizado por número.
- Referencia nueva: entrada, inventario y stock mínimo 0, en una transacción de fila.
- Referencia existente: no escribir hasta la aceptación; la entrada dice “Importación realizada por” y el nombre.
- Predespacho: validar fila a fila, crear lote solo con al menos una válida, estado inicial Pendiente, apuntar al producto más antiguo.
- Confirmar: recomprobar stock, FIFO por `creado_en` del BL, una salida por producto afectado, igualar stock e inventario, estado Confirmado, o no cambiar nada.
- Cancelar: solo pendiente, observación “Cancelado por” y el nombre.

## 4. El único aviso entre servicios

`svc-clientes`, después de borrar un cliente, publica `ClienteEliminado` con el id. `svc-bodega` elimina los BL de ese id y los productos de esos BL.

Ese aviso se publica cuando el borrado del cliente ya quedó comprometido. `svc-bodega` procesa el id una sola vez. Si el consumidor se cae, el aviso se reintenta. No se usa este canal para confirmar despachos.

`ClienteSeleccionado` no necesita un bus: `svc-identidad` guarda el id en la sesión después de una respuesta sincrónica de `svc-clientes`.

## 5. Identidad en cada llamada de bodega

1. La web llama a `svc-identidad` y obtiene la sesión.
2. Sin sesión, `svc-bodega` no se llama: la web vuelve al login.
3. Con sesión y sin `cliente_id`, la web solo puede listar o registrar clientes.
4. Con `cliente_id`, `svc-bodega` filtra todas las lecturas y rechaza un comando cuyo cliente no coincida.

Así se cumple el aislamiento sin compartir la tabla de sesiones.

## 6. Lectura y paginación

Dentro de `svc-bodega`, las consultas de referencias y de movimientos devuelven páginas de 5. La de referencias permite pedir la siguiente página sin reconstruir toda la pantalla. Movimientos ordena por fecha descendente. Predespachos devuelve solo `Pendiente`, todos o uno por consecutivo.

No se crea `svc-lectura` en esta implementación.

## 7. Importación y el botón “Importando...”

La primera implementación deja la importación en la misma petición de `svc-bodega`, porque las reglas de filas válidas y de lote vacío viven ahí. La web deshabilita el botón y muestra “Importando...”.

El `worker-excel` queda descrito como candidato y no se despliega ahora.

## 8. Respaldo

`backup:run` sigue siendo un comando del entorno de `svc-bodega` y, si la operación lo pide, de las otras bases: volcado SQL local con `mysqldump` y nombre fechado. No se programa y no se envía a Google Drive. No tiene API pública.

## 9. Observabilidad mínima

Cada servicio escribe en su log, como mínimo:

- Inicio de sesión, en `svc-identidad`.
- Importaciones aceptadas y rechazadas, en `svc-bodega`.
- Errores de importación y de confirmación de despacho, en `svc-bodega`.

## 10. Orden para construirlo sin perder las reglas

1. Extraer `svc-identidad` y dejar que la web inicie y cierre sesión contra él. Cubrir CA-01, CA-02, CA-03 y CA-04.
2. Extraer `svc-clientes`. La sesión guarda el id que ese servicio reconoce. Cubrir CA-05 y CA-06.
3. Mover BL, referencias, inventario, entradas, salidas, lotes y predespachos a `svc-bodega` en un solo despliegue. Cubrir CA-07 a CA-17 y CA-RNF.
4. Dejar menú, mensajes, CSRF de la web, log y respaldo. Cubrir CA-18.
5. Solo después, volver a evaluar `svc-despacho` o `worker-excel` con la pregunta del archivo de candidatos: qué se revierte si una de las dos mitades falla.

Hasta cerrar el paso 3, bodega y despacho no se separan.
