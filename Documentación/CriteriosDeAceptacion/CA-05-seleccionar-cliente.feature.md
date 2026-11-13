# CA-05 Seleccionar cliente

Historia: HU-05. Requerimientos: RF-14, RF-15, RNF-06.

```gherkin
# language: es
Característica: Seleccionar cliente

  Escenario: Elegir cliente después de autenticarse
    Dado que inicié sesión
    Y existen clientes con nombre y NIT
    Cuando elijo uno
    Entonces ese cliente queda guardado en la sesión
    Y las referencias, movimientos y predespachos siguientes son solo de ese cliente

  Escenario: Operar sin cliente en sesión
    Dado que inicié sesión
    Y no hay un cliente en la sesión
    Cuando intento ver referencias, movimientos o predespachos
    Entonces vuelvo a la selección de cliente
    Y el sistema indica que debo elegir uno
```
