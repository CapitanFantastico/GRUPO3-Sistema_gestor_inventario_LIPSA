# HU-03 Registrar un usuario

**Épica:** E02 Administración de usuarios  
**Actor:** Administrador  
**Job story:** JS-03  
**Criterios:** CA-03  
**Requerimientos:** RF-06, RF-07, RF-08, RF-09, RF-10, RF-13, RNF-01, RNF-04, RNF-08

## Historia

Como administrador, quiero registrar a otra persona con sus datos, una contraseña y el rol Usuario o Admin, para que pueda entrar a la bodega sin autorregistrarse.

## Notas

- El enlace “Administrar usuarios” solo aparece para el administrador (RF-06).
- Quien no es administrador no puede registrar usuarios (RF-10).
- La tabla de actores del documento base sigue diciendo que el desarrollador puede registrar administradores. El criterio comprobable de esta historia es el RF-09 y el RF-10: el administrador asigna Usuario o Admin, y un no administrador no registra.
- Barrio, ciudad y dirección pueden omitirse en la validación del servidor.
- La contraseña se guarda cifrada, mínimo 8 caracteres, y debe coincidir con la confirmación.
