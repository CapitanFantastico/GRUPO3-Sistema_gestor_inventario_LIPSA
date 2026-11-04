# JS-07 Ver qué hay en bodega

**Historia:** HU-07  
**Épica:** E04 Referencias e inventario  
**Actor:** Operador con cliente en sesión

## Job story

Cuando necesito saber qué mercancía tiene el cliente, quiero ver sus referencias de cinco en cinco, para leer descripción, unidad, categoría, ubicación e inventario sin mezclar otra empresa.

## Situación

Ya hay un cliente en la sesión. Puede haber muchas referencias o ninguna.

## Motivación

Recorrer la lista ordenada por referencia y saber de quién es el inventario que estoy viendo.

## Resultado

La tabla muestra solo ese cliente, con su nombre y NIT en el encabezado. Cambiar de página no recarga toda la pantalla. Si no hay datos, la tabla lo dice.
