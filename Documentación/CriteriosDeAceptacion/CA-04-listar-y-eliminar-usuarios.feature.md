# CA-04 Listar y eliminar usuarios

Historia: HU-04. Requerimientos: RF-11, RF-12, RF-13, RNF-04.

```gherkin
# language: es
Característica: Listar y eliminar usuarios

  Escenario: La lista muestra los datos de la cuenta
    Dado que soy administrador
    Cuando abro la administración de usuarios
    Entonces veo nombre, apellido, correo y roles
    Y puedo eliminar una cuenta

  Escenario: No puedo eliminarme
    Dado que soy administrador
    Y estoy viendo mi propio usuario
    Cuando intento eliminarlo
    Entonces mi cuenta sigue existiendo

  Escenario: La baja confirma el resultado
    Dado que soy administrador
    Y existe otro usuario
    Cuando lo elimino
    Entonces ese usuario ya no puede usarse
    Y veo un mensaje de resultado
```
