# CA-09 Ubicar en bodega

Historia: HU-09. Requerimientos: RF-22, RNF-18.

```gherkin
# language: es
Característica: Ubicar en bodega

  Escenario: Guardar una ubicación
    Dado que veo una referencia del cliente en sesión
    Cuando elijo "Ubicar en bodega"
    Y escribo una ubicación de hasta 255 caracteres
    Y confirmo el cuadro de diálogo
    Entonces la ubicación queda guardada
    Y la celda muestra el nuevo texto sin recargar la página

  Escenario: La ubicación es obligatoria
    Cuando intento guardar la ubicación vacía
    Entonces no se actualiza la referencia

  Escenario: Cancelar el diálogo
    Cuando abro "Ubicar en bodega" y cancelo
    Entonces la ubicación anterior se conserva
```
