# JS-16 Confirmar usando el BL más antiguo

**Historia:** HU-16  
**Épica:** E07 Predespachos  
**Actor:** Operador con cliente en sesión

## Job story

Cuando la mercancía sí va a salir, quiero ver qué BL se gastarían y aceptar el reparto, para descontar del más antiguo al más reciente y dejar la salida a mi nombre.

## Situación

El predespacho está pendiente y la referencia puede estar repartida en varios BL.

## Motivación

No despachar de más, no mezclar otra referencia ni otro cliente, y poder arrepentirme antes de aceptar.

## Resultado

Si acepto y hay stock, el predespacho queda Confirmado, hay una salida por cada producto afectado y el inventario coincide con el stock. Si no alcanza o la operación falla, no queda un descuento a medias. Si ya no está pendiente, no se procesa otra vez.
