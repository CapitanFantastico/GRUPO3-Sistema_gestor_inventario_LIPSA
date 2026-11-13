# CA-10 Importar referencias nuevas

Historia: HU-10. Requerimientos: RF-24, RF-25, RF-26, RF-30, RF-31, RF-32, RNF-10, RNF-11, RNF-13, RNF-19, RNF-22.

```gherkin
# language: es
Característica: Importar referencias nuevas

  Escenario: Descargar la plantilla y cargar un Excel válido
    Dado que tengo un cliente en sesión
    Entonces puedo descargar la plantilla de productos
    Cuando cargo un archivo ".xlsx" o ".xls"
    Y una fila trae "numero_bl", "referencia", "descripcion", "unidad_medida", "categoria", "almacen" e "inventario"
    Y esa referencia no existe en ese BL
    Entonces se crea el BL para el cliente si el número no existía
    Y se crea la referencia con stock mínimo 0
    Y queda una entrada por la cantidad importada
    Y queda el inventario inicial
    Y el stock del producto coincide con el inventario

  Escenario: El BL ya existe
    Dado que el número de BL ya está registrado
    Cuando importo una referencia nueva con ese número
    Entonces se reutiliza ese BL
    Y no se crea otro BL con el mismo número

  Escenario: Fila sin referencia
    Dado que una fila del Excel no trae referencia
    Cuando importo el archivo
    Entonces esa fila se omite

  Escenario: Sin cliente o archivo que no es Excel
    Dado que no hay cliente en sesión o el archivo no es ".xlsx" ni ".xls"
    Cuando intento importar
    Entonces la importación se rechaza
    Y se informa el motivo

  Escenario: El botón avisa mientras carga
    Cuando empieza la importación
    Entonces el botón queda deshabilitado
    Y su texto es "Importando..."

  Escenario: Una fila que falla no deja esa fila a medias
    Dado que una fila no puede guardarse
    Cuando termina el intento sobre esa fila
    Entonces no queda una referencia sin su entrada o sin su inventario
```
