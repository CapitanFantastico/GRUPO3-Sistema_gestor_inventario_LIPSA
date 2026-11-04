# HU-14 Importar predespachos

**Épica:** E07 Predespachos  
**Actor:** Usuario con cliente en sesión  
**Job story:** JS-14  
**Criterios:** CA-14  
**Requerimientos:** RF-38, RF-39, RF-40, RF-41, RF-42, RF-43, RF-44, RF-45, RNF-09, RNF-19, RNF-22

## Historia

Como operador, quiero cargar el Excel del pedido del cliente, para dejar predespachos pendientes agrupados en un consecutivo, solo con las referencias que sí tienen stock.

## Notas

- Columnas: `code` (referencia) y `quantity` (cantidad). Hay plantilla.
- Un archivo vacío se rechaza.
- Una fila sin referencia o con cantidad no mayor que cero es inválida y se indica el número de fila.
- La referencia debe existir para el cliente y tener stock. Si no alcanza, la fila se rechaza con disponible y solicitado.
- Las filas válidas van a un lote `PRE-` de cuatro dígitos, continuando el último lote. El estado nace en Pendiente.
- El predespacho apunta al producto más antiguo de esa referencia.
- Si ninguna fila es válida, no se crea lote.
- Si unas filas fallan y otras no, las válidas se conservan y los errores se listan al volver a movimientos.
