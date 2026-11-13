# CA-14 Importar predespachos

Historia: HU-14. Requerimientos: RF-39 a RF-45, RNF-09, RNF-19, RNF-22.

```gherkin
# language: es
Característica: Importar predespachos

  Escenario: Archivo válido crea un lote pendiente
    Dado que tengo un cliente en sesión
    Y puedo descargar la plantilla de predespachos
    Cuando cargo un ".xlsx" o ".xls" con columnas "code" y "quantity"
    Y la referencia existe para el cliente con stock suficiente
    Y la cantidad es mayor que cero
    Entonces se crea un lote con consecutivo "PRE-" y cuatro dígitos
    Y el consecutivo continúa después del último lote
    Y cada fila válida queda en estado "Pendiente"
    Y el predespacho apunta al producto más antiguo de esa referencia
    Y la cantidad solicitada es la del Excel

  Escenario: Archivo vacío
    Cuando cargo un archivo sin filas con datos
    Entonces la importación se rechaza

  Escenario: Fila inválida
    Dado que una fila no trae referencia o la cantidad no es mayor que cero
    Cuando importo
    Entonces esa fila se rechaza
    Y el mensaje indica el número de fila

  Escenario: Sin stock suficiente
    Dado que la referencia existe pero el stock total es menor que lo solicitado
    Cuando importo esa fila
    Entonces se rechaza
    Y el mensaje indica disponible y solicitado

  Escenario: Referencia inexistente para el cliente
    Dado que la referencia no existe para el cliente en sesión o no tiene stock
    Cuando importo esa fila
    Entonces se rechaza

  Escenario: Mezcla de filas buenas y malas
    Dado que unas filas son válidas y otras no
    Cuando termina la importación
    Entonces las válidas se conservan
    Y al volver a movimientos veo la lista de errores

  Escenario: Ninguna fila válida
    Dado que todas las filas fallan
    Cuando termina la importación
    Entonces no se crea lote
```
