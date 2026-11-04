# CA-RNF Criterios no funcionales transversales

Estos escenarios cruzan varias historias. El detalle de cada flujo está en CA-01 a CA-18.

```gherkin
# language: es
Característica: Requisitos no funcionales transversales

  Escenario: Contraseñas cifradas
    Dado que se registra un usuario
    Entonces la contraseña persistida no es el texto que la persona escribió

  Escenario: Aislamiento por cliente en sesión
    Dado que la sesión tiene un cliente
    Cuando consulto referencias, movimientos o predespachos
    Entonces solo aparecen datos de ese cliente

  Escenario: Integridad del stock
    Dado que importé una referencia o confirmé un despacho
    Entonces el stock que veo en el producto es el mismo stock del inventario

  Escenario: FIFO no cruza referencia ni cliente
    Dado que confirmo un predespacho
    Entonces el descuento usa los BL de esa referencia y de ese cliente
    Y el orden es la fecha de creación del BL

  Escenario: Estados del predespacho
    Entonces un predespacho solo puede estar "Pendiente", "Confirmado" o "Cancelado"
    Y al crearse está "Pendiente"
```
