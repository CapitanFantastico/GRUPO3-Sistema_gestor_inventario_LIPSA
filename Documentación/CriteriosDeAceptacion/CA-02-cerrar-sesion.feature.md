# CA-02 Cerrar sesión

Historia: HU-02. Requerimientos: RF-04, RNF-03.

```gherkin
# language: es
Característica: Cerrar sesión

  Escenario: Salir invalida la sesión y el token
    Dado que tengo una sesión autenticada
    Cuando cierro la sesión
    Entonces la sesión del servidor queda invalidada
    Y el token CSRF anterior deja de servir
    Y veo el inicio de sesión
    Y veo un mensaje de confirmación del cierre
```
