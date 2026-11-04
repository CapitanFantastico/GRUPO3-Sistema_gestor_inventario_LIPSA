# Proceso, paso a paso

Cada paso deja un resultado usable. Los pasos 3 a 5 se detallan en [02-eventos-comandos-y-agregados.md](02-eventos-comandos-y-agregados.md). Del 6 al 10, cada uno tiene su archivo.

## Paso 1. Exploración caótica de eventos

Se nombran hechos que el negocio ya no puede deshacer, en pasado, sin pensar todavía en pantallas.

Resultado del tablero:

- `SesionIniciada`
- `SesionCerrada`
- `UsuarioRegistrado`
- `UsuarioEliminado`
- `ClienteRegistrado`
- `ClienteSeleccionado`
- `BlAbierto`
- `BlReutilizado`
- `ReferenciaIngresada`
- `EntradaRegistrada`
- `InventarioActualizado`
- `UbicacionAsignada`
- `ActualizacionDeInventarioRechazada`
- `LoteDePredespachoAbierto`
- `PredespachoDejadoPendiente`
- `FilaDePredespachoRechazada`
- `RepartoPorBlCalculado`
- `PredespachoConfirmado`
- `StockDescontado`
- `SalidaRegistrada`
- `ConfirmacionRevertida`
- `PredespachoCancelado`
- `RespaldoSqlGenerado`

Hot spots marcados en este paso:

- Sumar inventario de una referencia repetida sin que el operador acepte.
- Descontar stock y dejar el predespacho a medias si la confirmación falla.
- Operar referencias de un cliente con la sesión apuntando a otro.

## Paso 2. Línea de tiempo

Se ordenan los eventos en tres narrativas. No son tres sistemas: son tres historias del mismo día de bodega.

### Narrativa A. Entrar y preparar el turno

1. `SesionIniciada`
2. `ClienteRegistrado`, solo si la empresa es nueva
3. `ClienteSeleccionado`

En paralelo, cuando un administrador da de alta personal: `UsuarioRegistrado`. Al irse: `SesionCerrada`.

### Narrativa B. Ingresar mercancía

1. `BlAbierto` o `BlReutilizado`
2. Si la referencia es nueva: `ReferenciaIngresada`, `EntradaRegistrada`, `InventarioActualizado`
3. Si la referencia ya estaba: el operador acepta y ocurren `EntradaRegistrada` e `InventarioActualizado`, o rechaza y ocurre `ActualizacionDeInventarioRechazada`
4. Más tarde, si la mueven de lugar: `UbicacionAsignada`

### Narrativa C. Despachar

1. `LoteDePredespachoAbierto`
2. Por cada fila válida: `PredespachoDejadoPendiente`
3. Por cada fila inválida: `FilaDePredespachoRechazada`
4. Al confirmar: `RepartoPorBlCalculado` y, si hay stock y el operador acepta, `StockDescontado`, `SalidaRegistrada`, `PredespachoConfirmado`
5. Si no hay stock o el proceso falla: no hay descuento; si falló a mitad, `ConfirmacionRevertida`
6. Si el pedido se cae antes de salir: `PredespachoCancelado`

La consulta de movimientos no crea un hecho nuevo. Lee entradas y salidas que las narrativas B y C ya grabaron.

## Paso 3. Actores y comandos

Se coloca, a la izquierda de cada evento, quién lo provoca.

| Actor | Comando | Evento que provoca |
| --- | --- | --- |
| Cualquier cuenta | `IniciarSesion` | `SesionIniciada` |
| Usuario autenticado | `CerrarSesion` | `SesionCerrada` |
| Administrador | `RegistrarUsuario` | `UsuarioRegistrado` |
| Administrador | `EliminarUsuario` | `UsuarioEliminado` |
| Usuario autenticado | `RegistrarCliente` | `ClienteRegistrado` |
| Usuario autenticado | `SeleccionarCliente` | `ClienteSeleccionado` |
| Operador con cliente | `ImportarExcelDeProductos` | `BlAbierto` o `BlReutilizado`, `ReferenciaIngresada`, `EntradaRegistrada` |
| Operador con cliente | `ConfirmarSumaDeExistentes` | `EntradaRegistrada`, `InventarioActualizado` |
| Operador con cliente | `RechazarSumaDeExistentes` | `ActualizacionDeInventarioRechazada` |
| Operador con cliente | `UbicarEnBodega` | `UbicacionAsignada` |
| Operador con cliente | `ImportarExcelDePredespacho` | `LoteDePredespachoAbierto`, `PredespachoDejadoPendiente`, `FilaDePredespachoRechazada` |
| Operador con cliente | `PrevisualizarReparto` | `RepartoPorBlCalculado` |
| Operador con cliente | `ConfirmarPredespacho` | `StockDescontado`, `SalidaRegistrada`, `PredespachoConfirmado` |
| Operador con cliente | `CancelarPredespacho` | `PredespachoCancelado` |
| Operación | `GenerarRespaldo` | `RespaldoSqlGenerado` |

Los comandos de solo lectura (`ConsultarReferencias`, `FiltrarReferencias`, `ConsultarMovimientos`, `FiltrarMovimientos`, `ConsultarPredespachos`) no producen evento de dominio. Alimentan modelos de lectura.

## Paso 4. Agregados

El agregado es quien puede decir que no.

| Agregado | Protege | Se niega cuando |
| --- | --- | --- |
| `Cuenta` | Correo, documento, teléfono y contraseña únicos; no borrarse a sí misma | Falta un dato obligatorio, el dato ya existe, o el actor no es administrador |
| `Cliente` | Nombre y NIT únicos | Falta nombre o NIT, o ya existen |
| `BillOfLading` | Un número de BL dentro del cliente | Se intenta abrir otro BL con el mismo número para ese cliente |
| `Referencia` | Stock visible igual al inventario; ubicación no vacía y de hasta 255 caracteres | Se ubica en blanco, o se suma stock sin aceptación cuando ya existía |
| `LoteDePredespacho` | Consecutivo `PRE-` de cuatro dígitos, solo si hay al menos una fila válida | El archivo viene vacío o todas las filas fallan |
| `Predespacho` | Estado `Pendiente`, `Confirmado` o `Cancelado` | Se confirma o se cancela uno que ya no está pendiente, o no hay stock |

## Paso 5. Políticas, lecturas y externos

### Políticas

- Si no hay sesión, cualquier comando de bodega se rechaza y se vuelve al login.
- Si no hay cliente en sesión, referencias, movimientos y predespachos no se abren.
- Si la fila de productos no trae referencia, se omite.
- Si la referencia y el BL ya existen, no se suma hasta `ConfirmarSumaDeExistentes`.
- Si una fila de predespacho no tiene referencia, cantidad mayor que cero o stock suficiente, se rechaza esa fila y se conservan las demás.
- Si ninguna fila de predespacho es válida, no nace el lote.
- Al confirmar, el stock sale del BL más antiguo al más reciente, solo de esa referencia y de ese cliente.
- Si la confirmación falla, stock y salidas vuelven al estado anterior.
- Borrar un cliente elimina sus BL y los productos de esos BL.

### Modelos de lectura

- Selección de cliente: nombre y NIT.
- Referencias: paginadas de 5, ordenadas por referencia, con filtros.
- Movimientos: entradas y salidas, de la fecha más reciente a la más antigua, de 5 en 5.
- Predespachos pendientes: por consecutivo o todos.

### Externos

- El navegador.
- El archivo Excel (`.xlsx`, `.xls`) y sus dos plantillas.
- El log de la aplicación.
- `mysqldump`, invocado a mano por `backup:run`. En esta versión no hay calendario ni subida a Google Drive.

El paso 6 empieza en [03-bounded-contexts.md](03-bounded-contexts.md).
