# CA-12 Consultar movimientos

Historia: HU-12. Requerimientos: RF-33, RF-34, RF-36, RF-37, RF-38, RNF-13, RNF-20.

```gherkin
# language: es
Característica: Consultar movimientos

  Escenario: Entradas y salidas del cliente
    Dado que el cliente en sesión tiene entradas y salidas
    Cuando abro movimientos
    Entonces veo ambas en la misma lista
    Y cada fila muestra fecha, referencia, descripción, cantidad, tipo "Entrada" o "Salida", observaciones y número de BL
    Y el orden es de la fecha más reciente a la más antigua
    Y veo cinco registros por página

  Escenario: Cada movimiento recuerda quién y cuánto
    Dado que existe una entrada o una salida
    Entonces guarda fecha, cantidad, usuario y una observación

  Escenario: No hay movimientos
    Dado que el cliente no tiene entradas ni salidas
    Cuando abro movimientos
    Entonces la tabla indica que no hay movimientos

  Escenario: Desde movimientos se prepara el despacho
    Dado que estoy en movimientos
    Entonces puedo importar el Excel de predespacho
    Y puedo abrir la lista de predespachos
```
