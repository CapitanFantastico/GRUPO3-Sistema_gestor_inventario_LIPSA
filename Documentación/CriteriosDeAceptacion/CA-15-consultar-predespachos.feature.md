# CA-15 Consultar predespachos pendientes

Historia: HU-15. Requerimientos: RF-46, RF-47, RNF-06, RNF-09.

```gherkin
# language: es
Característica: Consultar predespachos pendientes

  Escenario: Solo pendientes del cliente
    Dado que el cliente tiene predespachos pendientes, confirmados y cancelados
    Cuando abro la lista
    Entonces veo solo los pendientes de ese cliente
    Y cada fila muestra consecutivo, referencia, descripción, cantidad solicitada, ubicación, stock total de la referencia y estado

  Escenario: Filtrar por consecutivo
    Cuando elijo un consecutivo pendiente
    Entonces veo solo los predespachos de ese lote

  Escenario: Ver todos los pendientes
    Cuando pido todos los pendientes
    Entonces veo los pendientes de todos los consecutivos del cliente
```
