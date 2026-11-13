# JS-14 Volver un pedido en predespachos

**Historia:** HU-14  
**Épica:** E07 Predespachos  
**Actor:** Operador con cliente en sesión

## Job story

Cuando el cliente manda el pedido en Excel, quiero convertirlo en predespachos pendientes con un consecutivo, para separar lo que sí se puede despachar de lo que no tiene stock.

## Situación

El archivo trae `code` y `quantity`. Algunas líneas pueden estar vacías, repetidas o por encima del stock.

## Motivación

No crear un despacho imposible y no perder las líneas que sí alcanzan.

## Resultado

Las filas válidas quedan en estado Pendiente, en un lote `PRE-` de cuatro dígitos, apuntando al producto más antiguo. Las inválidas se listan al volver a movimientos. Si ninguna sirve, no nace el lote.
