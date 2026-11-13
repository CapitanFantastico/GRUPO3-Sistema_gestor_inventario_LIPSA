# CA-08 Filtrar referencias

Historia: HU-08. Requerimientos: RF-20.

```gherkin
# language: es
Característica: Filtrar referencias

  Escenario: Filtrar por fechas, texto y BL
    Dado que hay referencias del cliente en sesión
    Cuando indico fecha de inicio, fecha fin, un texto parcial de referencia y un BL
    Entonces veo solo las referencias que cumplen esos criterios

  Escenario: Limpiar los filtros
    Dado que apliqué un filtro
    Cuando elijo "Limpiar"
    Entonces vuelvo a ver las referencias sin ese filtro
```
