# CA-13 Filtrar movimientos

Historia: HU-13. Requerimientos: RF-35.

```gherkin
# language: es
Característica: Filtrar movimientos

  Escenario: Ver solo entradas
    Dado que hay entradas y salidas
    Cuando filtro por tipo "Entrada"
    Entonces veo solo entradas

  Escenario: Ver solo salidas
    Cuando filtro por tipo "Salida"
    Entonces veo solo salidas

  Escenario: Fechas, referencia parcial y BL
    Cuando indico un rango de fechas, un texto parcial de referencia y un BL
    Entonces veo solo los movimientos que cumplen esos criterios

  Escenario: Ver ambos tipos
    Cuando dejo el tipo en todos
    Entonces veo entradas y salidas
```
