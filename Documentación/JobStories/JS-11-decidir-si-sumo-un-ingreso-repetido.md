# JS-11 Decidir si sumo un ingreso repetido

**Historia:** HU-11  
**Épica:** E05 Importación de referencias  
**Actor:** Operador con cliente en sesión

## Job story

Cuando el Excel trae una referencia que ya está en ese BL, quiero ver cuánto hay y cuánto quedaría, para sumar la cantidad solo si yo lo acepto.

## Situación

La previsualización encontró referencias existentes.

## Motivación

Evitar que un archivo repetido cambie el inventario en silencio.

## Resultado

Si acepto, el stock sube, queda una entrada a mi nombre y el stock visible coincide con el inventario. Si no acepto, esas referencias no cambian.
