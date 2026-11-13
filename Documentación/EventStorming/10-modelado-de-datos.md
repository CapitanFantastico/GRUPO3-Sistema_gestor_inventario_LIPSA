# Modelado de datos

Cada servicio es dueño de sus tablas. Los otros guardan identificadores, no copian columnas para decidir.

El detalle de cliente (sucursal, ciudad, dirección) no se modela: el documento base lo excluye. La salida sí existe, porque confirmar un predespacho la registra.

## `Lipsa-auth`

### Cuenta

| Campo | Regla |
| --- | --- |
| id | Identificador |
| nombre, apellido | Obligatorios |
| tipo_identificacion | Cédula de ciudadanía o pasaporte |
| numero_documento | Único |
| fecha_nacimiento | Anterior a hoy y no anterior a 100 años |
| correo | Único |
| telefono | Único |
| barrio, ciudad, direccion | Opcionales en la validación |
| contrasena | Cifrada, mínimo 8 caracteres, confirmada en el alta |
| rol | `user` o `admin` cuando lo asigna un administrador |

## `Lipsa-catalog`

| Campo | Regla |
| --- | --- |
| id | Identificador |
| cliente_id | Dueño. Viene del catálogo; no se revalida el NIT en cada fila |
| numero_bl | Si no existe para el cliente, se abre. Si existe, se reutiliza |
| creado_en | Fecha de creación. El FIFO de despacho ordena por esta fecha |

## `Lipsa-inventory`

| Campo | Regla |
| --- | --- |
| id | Identificador |
| bl_id | BL dueño |
| referencia | Código |
| descripcion, unidad_medida, categoria | Datos de la fila Excel |
| almacen | Ubicación. Si se edita, obligatoria y de hasta 255 caracteres |
| stock_minimo | 0 en un alta por importación |
| stock_actual | Igual al inventario después de cada ingreso o despacho |

La misma referencia puede existir en BL distintos. “Ya existe” significa la misma referencia en el mismo BL.

## `Lipsa-import`

| Campo | Regla |
| --- | --- |
| referencia_id | Qué ingresó |
| fecha | Cuándo |
| cantidad | Lo sumado |
| usuario_id | Quién importó |
| observaciones | “Importación realizada por” y el nombre |

## `Lipsa-audit`

| Campo | Regla |
| --- | --- |
| referencia_id | Qué salió. Puede haber una salida por cada producto afectado |
| fecha | Cuándo |
| cantidad | Lo descontado de ese producto |
| usuario_id | Quién confirmó |
| observaciones | Identifican a quien confirmó |
| predespacho_id | El despacho que la originó |

## `Lipsa-notifications`

| Campo | Regla |
| --- | --- |
| id | Identificador |
| lote_id | Consecutivo al que pertenece |
| cliente_id | El de la sesión al importar |
| referencia_apuntada | El producto más antiguo de esa referencia |
| cantidad_solicitada | `quantity` del Excel |
| estado | `Pendiente`, `Confirmado` o `Cancelado`. Nace pendiente |
| observaciones | En la cancelación: “Cancelado por” y el nombre |

## `Lipsa-reports`

| Archivo | Columnas que importan |
| --- | --- |
| Productos | `numero_bl`, `referencia`, `descripcion`, `unidad_medida`, `categoria`, `almacen`, `inventario` |
| Predespacho | `code`, `quantity` |

Formatos aceptados: `.xlsx` y `.xls`.
