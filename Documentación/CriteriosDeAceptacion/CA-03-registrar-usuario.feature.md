# CA-03 Registrar un usuario

Historia: HU-03. Requerimientos: RF-06, RF-07, RF-08, RF-09, RF-10, RF-13, RNF-01, RNF-04, RNF-08.

```gherkin
# language: es
Característica: Registrar un usuario

  Escenario: Solo el administrador ve el enlace
    Dado que inicié sesión como administrador
    Entonces veo el enlace "Administrar usuarios"
    Dado que inicié sesión como usuario
    Entonces no veo el enlace "Administrar usuarios"

  Escenario: Alta válida con rol Usuario
    Dado que soy administrador
    Cuando registro nombre, apellido, tipo de identificación "cédula de ciudadanía" o "pasaporte", número de documento, fecha de nacimiento, correo, teléfono y contraseña con confirmación
    Y elijo el rol "Usuario"
    Y el número de documento, el correo y el teléfono no existen
    Y la contraseña tiene al menos 8 caracteres y coincide con la confirmación
    Y la fecha de nacimiento es anterior a hoy y no anterior a 100 años
    Entonces la cuenta queda creada
    Y la contraseña se guarda cifrada
    Y veo un mensaje de resultado

  Escenario: El administrador también puede asignar el rol Admin
    Dado que soy administrador
    Cuando registro un usuario y elijo el rol "Admin"
    Entonces el usuario queda con ese rol

  Escenario: Datos repetidos
    Dado que ya existe el correo, el documento o el teléfono
    Cuando intento registrar otro usuario con ese mismo dato
    Entonces el alta se rechaza

  Escenario: Barrio, ciudad y dirección no son obligatorios en el servidor
    Dado que soy administrador
    Cuando registro un usuario sin barrio, sin ciudad y sin dirección
    Y el resto de datos obligatorios es válido
    Entonces la cuenta queda creada

  Escenario: Quien no es administrador no registra
    Dado que soy usuario
    Cuando intento registrar una cuenta
    Entonces el sistema no crea el usuario
```
