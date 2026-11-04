# JS-02 Cerrar la jornada

**Historia:** HU-02  
**Épica:** E01 Acceso y sesión  
**Actor:** Usuario autenticado

## Job story

Cuando termino o dejo el equipo, quiero cerrar la sesión de verdad, para que la siguiente persona no herede mi cliente ni un token viejo.

## Situación

Hay una sesión activa en un navegador compartido de la bodega.

## Motivación

Cortar el acceso de inmediato y recibir la confirmación de que salí.

## Resultado

La sesión y el token CSRF quedan invalidados. La pantalla vuelve al inicio de sesión.
