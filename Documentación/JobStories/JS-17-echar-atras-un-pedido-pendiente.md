# JS-17 Echar atrás un pedido pendiente

**Historia:** HU-17  
**Épica:** E07 Predespachos  
**Actor:** Operador con cliente en sesión

## Job story

Cuando el pedido ya no se va a entregar y todavía no salió, quiero cancelarlo, para que nadie lo confirme después y quede mi nombre en la observación.

## Situación

El predespacho sigue en Pendiente.

## Motivación

Sacarlo de la cola sin tocar el stock, porque todavía no se ha descontado.

## Resultado

El estado pasa a Cancelado y la observación dice “Cancelado por” más el nombre. Uno ya confirmado no se cancela por aquí.
