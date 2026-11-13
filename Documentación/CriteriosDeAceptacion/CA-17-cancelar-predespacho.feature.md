# CA-17 Cancelar un predespacho

Historia: HU-17. Requerimientos: RF-53, RNF-09, RNF-14.

```gherkin
# language: es
Característica: Cancelar un predespacho

  Escenario: Cancelar uno pendiente
    Dado que el predespacho está "Pendiente"
    Cuando lo cancelo
    Entonces su estado queda "Cancelado"
    Y la observación dice "Cancelado por" seguido de mi nombre

  Escenario: No se cancela uno confirmado
    Dado que el predespacho está "Confirmado"
    Cuando intento cancelarlo
    Entonces sigue "Confirmado"
    Y el stock descontado no se revierte por esta acción
```
