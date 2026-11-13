# CA-06 Registrar cliente

Historia: HU-06. Requerimientos: RF-16, RF-17, RNF-07, RNF-08.

```gherkin
# language: es
Característica: Registrar cliente

  Escenario: Alta con nombre y NIT nuevos
    Dado que inicié sesión
    Cuando registro un cliente con nombre de hasta 255 caracteres y un NIT que no existe
    Entonces el cliente queda guardado
    Y vuelvo a la selección de cliente
    Y veo la confirmación del registro

  Escenario: Nombre o NIT repetidos
    Dado que ya existe un cliente con ese nombre o ese NIT
    Cuando intento registrar otro con el mismo dato
    Entonces el alta se rechaza

  Escenario: Nombre y NIT son obligatorios
    Cuando intento registrar un cliente sin nombre o sin NIT
    Entonces el alta se rechaza

  Escenario: Borrar el cliente arrastra sus BL y sus productos
    Dado que el cliente tiene un BL y ese BL tiene productos
    Cuando se borra el cliente
    Entonces se eliminan sus BL
    Y se eliminan los productos de esos BL
```
