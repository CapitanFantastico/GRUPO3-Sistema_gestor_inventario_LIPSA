# CA-01 Iniciar sesión

Historia: HU-01. Requerimientos: RF-01, RF-02, RF-03, RF-05, RNF-01, RNF-05.

```gherkin
# language: es
Característica: Iniciar sesión

  Escenario: La raíz lleva al inicio de sesión
    Cuando abro la raíz de la aplicación
    Entonces veo el formulario de inicio de sesión

  Escenario: Credenciales válidas abren la selección de cliente
    Dado que existe una cuenta con correo "ana@lipsa.com" y una contraseña cifrada
    Y el autorregistro público está deshabilitado
    Cuando ingreso ese correo y esa contraseña
    Y confirmo el ingreso
    Entonces la sesión queda autenticada
    Y veo los clientes para elegir uno

  Escenario: El usuario puede pedir que el navegador lo recuerde
    Dado que estoy en el inicio de sesión
    Cuando marco "recordarme" e ingreso con credenciales válidas
    Entonces la sesión puede recordarse en este navegador

  Escenario: Una pantalla de operación sin sesión vuelve al login
    Dado que no tengo sesión
    Cuando intento abrir referencias, movimientos o predespachos
    Entonces vuelvo al inicio de sesión

  Escenario: La respuesta no queda en la caché del navegador
    Cuando cualquier pantalla responde
    Entonces la respuesta incluye "Cache-Control" con "no-cache, no-store"
    Y incluye "Pragma" con "no-cache"
    Y la expiración es inmediata
```
