# HU-18 Mensajes, navegación y respaldo

**Épica:** E08 Navegación y operación  
**Actor:** Usuario autenticado, y operación técnica para el respaldo  
**Job story:** JS-18  
**Criterios:** CA-18  
**Requerimientos:** RF-54, RF-55, RNF-02, RNF-15, RNF-16, RNF-21, RNF-23

## Historia

Como operador, quiero un menú entre referencias, movimientos y predespachos, y un aviso claro cuando algo sale bien o mal, para seguir la jornada sin perder el cliente en sesión.

## Notas

- En varias pantallas el aviso de éxito se oculta a los 5 segundos.
- El menú también permite volver a la selección de cliente y cerrar sesión.
- La interfaz está en español, con el logo y los datos de contacto de LIPSA.
- Los formularios que modifican datos envían el token CSRF.
- Inicios de sesión, importaciones y errores de importación o despacho quedan en el log.
- El comando `backup:run` genera un volcado SQL con `mysqldump`, con nombre fechado, en el almacenamiento local. En esta versión no sube el archivo a Google Drive y el respaldo no está programado.
