# HU-10 Importar referencias nuevas

**Épica:** E05 Importación de referencias  
**Actor:** Usuario con cliente en sesión  
**Job story:** JS-10  
**Criterios:** CA-10  
**Requerimientos:** RF-24, RF-25, RF-26, RF-30, RF-31, RF-32, RNF-10, RNF-11, RNF-13, RNF-19, RNF-22

## Historia

Como operador, quiero cargar la plantilla Excel de productos, para crear el BL, la referencia, la entrada y el inventario del cliente que tengo en sesión.

## Notas

- Se aceptan `.xlsx` y `.xls`. Hay plantilla descargable.
- Columnas: `numero_bl`, `referencia`, `descripcion`, `unidad_medida`, `categoria`, `almacen`, `inventario`.
- Las filas sin referencia se omiten.
- Si el número de BL no existe, se crea asociado al cliente en sesión. Si ya existe, se reutiliza.
- El stock mínimo de una referencia nueva queda en 0.
- Cada fila se confirma o se revierte junta.
- Sin cliente, o con un archivo que no es Excel, la importación se rechaza.
- Durante la carga el botón queda deshabilitado y dice “Importando...”.
