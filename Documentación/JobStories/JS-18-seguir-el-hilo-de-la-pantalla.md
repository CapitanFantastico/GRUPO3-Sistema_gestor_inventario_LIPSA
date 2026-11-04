# JS-18 Seguir el hilo de la pantalla

**Historia:** HU-18  
**Épica:** E08 Navegación y operación  
**Actor:** Usuario autenticado

## Job story

Cuando paso de referencias a movimientos o a predespachos, quiero un menú claro y un aviso de si la acción sirvió, para no quedarme preguntando si el cliente en sesión sigue siendo el mismo.

## Situación

La jornada salta entre pantallas y a veces una importación o un despacho falla.

## Motivación

Leer el resultado en español, volver a elegir cliente o salir, y saber que el intento quedó registrado.

## Resultado

El menú conecta referencias, movimientos, predespachos, la selección de cliente y el cierre de sesión. El éxito se oculta a los 5 segundos en las pantallas que lo hacen. Los errores de importación o despacho, igual que el inicio de sesión, quedan en el log. El respaldo de esta versión es un SQL local, manual, con `backup:run`.
