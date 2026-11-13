# CA-07 Consultar referencias

Historia: HU-07. Requerimientos: RF-18, RF-19, RF-21, RF-23, RNF-06, RNF-17, RNF-20.

```gherkin
# language: es
Característica: Consultar referencias

  Escenario: La tabla del cliente activo
    Dado que el cliente en sesión tiene referencias
    Cuando abro referencias
    Entonces veo referencia, descripción, unidad de medida, categoría, ubicación e inventario actual
    Y el orden es por referencia
    Y el encabezado muestra el nombre y el NIT del cliente
    Y no veo referencias de otro cliente

  Escenario: Paginación de cinco sin recargar toda la pantalla
    Dado que hay más de cinco referencias
    Cuando paso a la siguiente página
    Entonces veo los cinco registros de esa página
    Y el resto de la pantalla no se recarga por completo

  Escenario: No hay referencias
    Dado que el cliente no tiene referencias
    Cuando abro referencias
    Entonces la tabla indica que no hay referencias

  Escenario: La tabla puede desplazarse de lado
    Dado que la tabla no cabe en el ancho de la pantalla
    Entonces puedo desplazarla en horizontal
```
