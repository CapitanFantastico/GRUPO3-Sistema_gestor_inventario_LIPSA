# JS-10 Ingresar mercancía desde Excel

**Historia:** HU-10  
**Épica:** E05 Importación de referencias  
**Actor:** Operador con cliente en sesión

## Job story

Cuando llega un ingreso con muchas líneas, quiero cargar el Excel de productos, para crear el BL, la referencia, la entrada y el inventario de una sola vez.

## Situación

Hay cliente en sesión y una plantilla `.xlsx` o `.xls` con `numero_bl`, `referencia`, `descripcion`, `unidad_medida`, `categoria`, `almacen` e `inventario`.

## Motivación

No digitar fila por fila y no dejar una referencia a medias si una fila falla.

## Resultado

Lo nuevo queda creado para ese cliente. El BL se crea o se reutiliza. El stock del producto coincide con el inventario. Las filas sin referencia se omiten. Sin cliente, o con un archivo que no es Excel, la carga se rechaza y el botón muestra “Importando...”.
