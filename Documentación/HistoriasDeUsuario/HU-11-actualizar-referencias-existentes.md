# HU-11 Actualizar referencias ya existentes

**Épica:** E05 Importación de referencias  
**Actor:** Usuario con cliente en sesión  
**Job story:** JS-11  
**Criterios:** CA-11  
**Requerimientos:** RF-27, RF-28, RF-29, RNF-11, RNF-13

## Historia

Como operador, quiero que el sistema me avise si la referencia ya existe en ese BL y me deje decidir si sumo la cantidad, para no cambiar el inventario sin darme cuenta.

## Notas

- El aviso muestra descripción, inventario actual e inventario resultante.
- Si se confirma, la cantidad del Excel se suma al stock y queda una entrada con la observación “Importación realizada por” y el nombre de quien importa.
- Si no se confirma, esas referencias no se modifican.
- Después de importar, el stock visible del producto coincide con el inventario.
