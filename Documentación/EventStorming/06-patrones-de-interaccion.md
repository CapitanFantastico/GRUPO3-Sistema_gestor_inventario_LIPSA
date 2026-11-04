# Paso 9. Patrones de interacción

Cómo se hablan la web y los tres servicios del corte recomendado. El patrón sale de la regla de negocio, no de una preferencia técnica.

## 1. Petición y respuesta sincrónica

Lo usa casi toda la jornada, porque el operador espera el mensaje de éxito o error en la misma pantalla.

- Iniciar y cerrar sesión.
- Registrar usuario, cliente o ubicación.
- Consultar y filtrar referencias, movimientos y predespachos.
- Previsualizar el reparto por BL.

La web no espera eventos para pintar esas pantallas. El aviso de éxito puede ocultarse a los 5 segundos; eso es presentación, no otro canal.

## 2. Consulta de lectura conformista

`svc-bodega` responde las listas ya filtradas por `cliente_id`. La web no recorre las tablas ajenas. Paginación de 5 en referencias y movimientos. Cambiar de página de referencias no recarga toda la pantalla: la interacción es una consulta parcial, no una navegación completa.

## 3. Transacción local en bodega

Confirmar un predespacho es un solo compromiso:

1. Verificar que sigue `Pendiente` y que el stock alcanza.
2. Descontar FIFO por fecha de creación del BL.
3. Registrar una salida por cada producto afectado.
4. Igualar el stock visible con el inventario.
5. Pasar el predespacho a `Confirmado`.

Si algo falla, no queda descuento ni salida. Por eso este patrón no es un conjunto de llamadas sueltas entre `svc-despacho` y `svc-bodega`. Vive dentro de `svc-bodega`.

La importación de una fila nueva de producto usa el mismo patrón en menor escala: referencia, entrada e inventario se confirman o se revierten juntos.

## 4. Decisión humana en dos pasos

Dos flujos no se completan con el primer comando:

- Importar productos: si la referencia ya existe en el BL, el servicio devuelve descripción, stock actual y stock resultante. Solo `ConfirmarSumaDeExistentes` escribe. `RechazarSumaDeExistentes` no escribe.
- Confirmar despacho: `PrevisualizarReparto` devuelve BL, cantidad actual, cantidad a usar y cantidad resultante. Solo `ConfirmarPredespacho` escribe. Cancelar el diálogo no escribe.

Es un patrón de reserva de decisión, no una reserva de stock. Entre la previsualización y la aceptación el stock puede cambiar; por eso la confirmación vuelve a comprobar que alcanza.

## 5. Aviso entre servicios, después de comprometido

Cuando un hecho ya se guardó y otro servicio solo necesita enterarse:

| Hecho | Quién lo publica | Quién lo escucha |
| --- | --- | --- |
| `ClienteSeleccionado` | `svc-identidad` guarda el id en la sesión después de que `svc-clientes` confirma que existe | La web lo manda en las llamadas siguientes |
| `ClienteEliminado` | `svc-clientes` | `svc-bodega` elimina BL y productos de ese cliente |
| `UsuarioEliminado` | `svc-identidad` | Nadie de bodega. Las entradas y salidas conservan el nombre ya escrito en la observación |

El aviso no sirve para el FIFO. Si se usara un evento para descontar, el operador podría ver “confirmado” antes de que el stock bajara.

## 6. Rechazo parcial dentro de un comando

Importar predespachos acepta el archivo como una unidad de transporte y las filas como unidades de negocio. Las filas válidas se conservan. Las inválidas vuelven en la lista de errores, con el número de fila y, si aplica, disponible y solicitado. Si ninguna fila es válida, no hay lote: el comando termina sin agregado nuevo.

## 7. Trabajo operativo fuera de la petición web

`backup:run` no lo dispara la pantalla. Un operador técnico lo ejecuta. Genera un SQL local con `mysqldump` y nombre fechado. No hay programación ni entrega a otro sistema. El patrón es un comando de administración, no una integración.

## Secuencia de confirmar

```mermaid
sequenceDiagram
  participant Op as Operador
  participant Web as Aplicación web
  participant Bod as svc-bodega

  Op->>Web: Confirmar predespacho
  Web->>Bod: PrevisualizarReparto
  Bod-->>Web: BL, cantidades, orden FIFO
  Op->>Web: Acepta el diálogo
  Web->>Bod: ConfirmarPredespacho
  alt Hay stock y sigue pendiente
    Bod->>Bod: Descuenta, registra salidas, confirma
    Bod-->>Web: Éxito
  else No alcanza o ya no está pendiente
    Bod-->>Web: Error, sin cambios
  end
```
