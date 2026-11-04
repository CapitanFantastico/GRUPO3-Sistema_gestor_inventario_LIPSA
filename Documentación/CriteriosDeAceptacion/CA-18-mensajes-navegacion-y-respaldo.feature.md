# CA-18 Mensajes, navegación y respaldo

Historia: HU-18. Requerimientos: RF-54, RF-55, RNF-02, RNF-15, RNF-16, RNF-21, RNF-23.

```gherkin
# language: es
Característica: Mensajes, navegación y respaldo

  Escenario: Aviso de éxito y de error
    Dado que ejecuto una operación
    Entonces veo un mensaje de éxito o de error
    Y en las pantallas que ocultan el éxito, el aviso desaparece a los 5 segundos

  Escenario: Menú de la jornada
    Dado que tengo sesión
    Entonces puedo ir a referencias, a movimientos y a predespachos
    Y puedo volver a la selección de cliente
    Y puedo cerrar sesión

  Escenario: Formularios protegidos
    Cuando envío un formulario que modifica datos
    Entonces la petición incluye el token CSRF

  Escenario: La interfaz identifica a LIPSA
    Cuando uso la aplicación en el navegador
    Entonces los textos están en español
    Y veo el logo y los datos de contacto de LIPSA

  Escenario: Lo importante queda en el log
    Cuando inicio sesión, importo o ocurre un error de importación o de despacho
    Entonces ese hecho queda en el log de la aplicación

  Escenario: Respaldo local manual
    Cuando se ejecuta el comando "backup:run"
    Entonces se genera un volcado SQL con "mysqldump"
    Y el archivo queda en el almacenamiento local con la fecha en el nombre
    Y no se sube a Google Drive
    Y el respaldo no está programado
```
