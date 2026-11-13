# Patrones de interacción

Cómo se hablan la web y los tres servicios del corte recomendado. El patrón sale de la regla de negocio, no de una preferencia técnica.

## 1. Petición y respuesta sincrónica

Lo usa casi toda la jornada, porque el operador espera el mensaje de éxito o error en la misma pantalla.

- Iniciar y cerrar sesión.
- Registrar usuario, cliente o ubicación.
- Consultar y filtrar referencias, movimientos y predespachos.
- Previsualizar el reparto por BL.

La web no espera eventos para pintar esas pantallas. El aviso de éxito puede ocultarse a los 5 segundos; eso es presentación, no otro canal.

## 2. Consulta de lectura conformista

`Lipsa-inventory` responde las listas ya filtradas por `cliente_id`. La web no recorre las tablas ajenas. Paginación de 5 en referencias y movimientos. Cambiar de página de referencias no recarga toda la pantalla: la interacción es una consulta parcial, no una navegación completa.

## 3. Transacción local en bodega

Confirmar un predespacho es un solo compromiso:

1. Verificar que sigue `Pendiente` y que el stock alcanza.
2. Descontar FIFO por fecha de creación del BL.
3. Registrar una salida por cada producto afectado.
4. Igualar el stock visible con el inventario.
5. Pasar el predespacho a `Confirmado`.

Si algo falla, no queda descuento ni salida.

La importación de una fila nueva de producto usa el mismo patrón en menor escala: referencia, entrada e inventario se confirman o se revierten juntos.

## 4. Aviso entre servicios, después de comprometido

Cuando un hecho ya se guardó y otro servicio solo necesita enterarse:

| Hecho | Quién lo publica | Quién lo escucha |
| --- | --- | --- |
| `ClienteSeleccionado` | `Lipsa-auth` guarda el id en la sesión después de que confirma que existe | La web lo manda en las llamadas siguientes |
| `ClienteEliminado` | `Lipsa-auth` | `Lipsa-inventory` elimina BL y productos de ese cliente |
| `UsuarioEliminado` | `Lipsa-auth` | Nadie de bodega. Las entradas y salidas conservan el nombre ya escrito en la observación |

El aviso no sirve para el FIFO. Si se usara un evento para descontar, el operador podría ver “confirmado” antes de que el stock bajara.

## 5. Rechazo parcial dentro de un comando

Importar predespachos acepta el archivo como una unidad de transporte y las filas como unidades de negocio. Las filas válidas se conservan. Las inválidas vuelven en la lista de errores, con el número de fila y, si aplica, disponible y solicitado. Si ninguna fila es válida, no hay lote: el comando termina sin agregado nuevo.

