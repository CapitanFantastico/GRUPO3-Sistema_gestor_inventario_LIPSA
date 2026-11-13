# CA-11 Actualizar referencias ya existentes

Historia: HU-11. Requerimientos: RF-27, RF-28, RF-29, RNF-11, RNF-13.

```gherkin
# language: es
Característica: Actualizar referencias ya existentes

  Escenario: Avisar antes de sumar
    Dado que la referencia ya existe en ese BL
    Cuando previsualizo la importación
    Entonces veo la descripción, el inventario actual y el inventario resultante
    Y el sistema pregunta si actualizo las cantidades

  Escenario: Confirmar la suma
    Dado que acepto actualizar una referencia existente
    Cuando termina la importación
    Entonces la cantidad del Excel se suma al stock
    Y queda una entrada con la observación "Importación realizada por" y mi nombre
    Y el stock visible coincide con el inventario

  Escenario: No confirmar
    Dado que no acepto actualizar
    Cuando termina la importación
    Entonces esas referencias conservan el inventario anterior
```
