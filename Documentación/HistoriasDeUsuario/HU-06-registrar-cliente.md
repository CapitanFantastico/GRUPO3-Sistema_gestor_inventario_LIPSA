# HU-06 Registrar cliente

**Épica:** E03 Clientes  
**Actor:** Usuario autenticado  
**Job story:** JS-06  
**Criterios:** CA-06  
**Requerimientos:** RF-16, RF-17, RNF-07, RNF-08

## Historia

Como usuario autenticado, quiero registrar un cliente con nombre y NIT, para poder seleccionarlo y cargar su inventario.

## Notas

- Nombre y NIT son obligatorios y únicos.
- El nombre admite hasta 255 caracteres.
- Al guardar, se vuelve a la selección de cliente y se confirma el registro.
- Un producto pertenece a un BL y un BL pertenece a un cliente. Borrar el cliente elimina sus BL; borrar un BL elimina sus productos (RNF-07).
