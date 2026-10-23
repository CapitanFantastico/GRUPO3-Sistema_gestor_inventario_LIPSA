# Requerimientos de SICALP Bodega

Describe el comportamiento que esa versión implementa. No incluye el detalle de cliente al confirmar un despacho, la recuperación de contraseña, el historial ni el dashboard.

## 1. Propósito

SICALP Bodega es la aplicación web de inventario de LIPSA. Permite a un usuario autenticado trabajar sobre un cliente, cargar referencias desde Excel, consultar entradas y salidas, ubicar mercancía y preparar despachos (predespachos) que descuentan el stock por BL, del más antiguo al más reciente.

## 2. Actores

| Actor | Qué puede hacer |
| --- | --- |
| Usuario (`user`) | Iniciar sesión, elegir cliente, consultar e importar referencias, consultar movimientos, importar y gestionar predespachos, y cerrar sesión. |
| Administrador (`admin`) | Lo mismo que el usuario, más registrar usuarios con rol Usuario y eliminar usuarios que no sean desarrolladores ni él mismo. |
| Desarrollador (`developer`) | Lo mismo que el administrador, más registrar usuarios con rol Administrador y eliminar usuarios con rol Desarrollador. |

El autorregistro público está deshabilitado. Los usuarios los crea un administrador o un desarrollador.

## 3. Requerimientos funcionales

### 3.1 Acceso y sesión

- **RF-01.** La raíz de la aplicación redirige al inicio de sesión.
- **RF-02.** El usuario ingresa con correo y contraseña. Puede marcar “recordarme”.
- **RF-03.** Si las credenciales son válidas, el sistema abre la pantalla de selección de cliente.
- **RF-04.** Al cerrar sesión se invalida la sesión, se regenera el token de seguridad y se vuelve al inicio de sesión, con un mensaje de confirmación.
- **RF-05.** Las pantallas de operación exigen un usuario autenticado. Sin sesión, el acceso se devuelve al inicio de sesión.

### 3.2 Administración de usuarios

- **RF-06.** El enlace “Administrar usuarios” solo aparece para administrador.
- **RF-07.** Registrar un usuario exige nombre, apellido, tipo de identificación (cédula de ciudadanía o pasaporte), número de documento, fecha de nacimiento, correo, teléfono y contraseña con confirmación. Barrio, ciudad y dirección se pueden omitir en la validación del servidor.
- **RF-08.** El número de documento, el correo y el teléfono deben ser únicos. La contraseña debe tener al menos 8 caracteres y coincidir con la confirmación. La fecha de nacimiento debe ser anterior a hoy y no anterior a 100 años.
- **RF-09.** El rol asignable por un administrador es Usuario y Admin.
- **RF-10.** Un usuario que no sea administrador no puede registrar usuarios.
- **RF-11.** La lista de usuarios muestra nombre, apellido, correo y roles, y permite eliminar.
- **RF-12.** No se puede eliminar el propio usuario.
- **RF-13.** La contraseña se guarda cifrada. Tras un alta o una baja, el sistema muestra un mensaje de resultado.

### 3.3 Clientes

- **RF-14.** Después de autenticarse, el usuario ve los clientes registrados y elige uno por nombre y NIT. La selección queda en la sesión.
- **RF-15.** Sin un cliente en sesión no se pueden ver referencias, movimientos ni predespachos. El sistema devuelve a la selección de cliente e indica que debe elegirse uno.
- **RF-16.** Registrar un cliente exige nombre y NIT. Ambos son obligatorios y únicos. El nombre admite hasta 255 caracteres.
- **RF-17.** Al guardar el cliente, el sistema vuelve a la selección de cliente y confirma el registro.

### 3.4 Referencias e inventario

- **RF-18.** La pantalla de referencias muestra las del cliente en sesión: referencia, descripción, unidad de medida, categoría, ubicación e inventario actual.
- **RF-19.** La lista se ordena por referencia y se pagina de 5 en 5. El cambio de página no recarga toda la pantalla.
- **RF-20.** Se puede filtrar por fecha de inicio, fecha fin, referencia (coincidencia parcial) y BL. “Limpiar” quita los filtros.
- **RF-21.** El encabezado identifica al cliente activo con su nombre y NIT.
- **RF-22.** Cada referencia tiene la acción “Ubicar en bodega”. El usuario escribe la ubicación; el campo es obligatorio y admite hasta 255 caracteres. El valor se guarda y la celda se actualiza sin recargar la página.
- **RF-23.** Si no hay referencias, la tabla lo indica.

### 3.5 Importación de referencias

- **RF-24.** El usuario carga un archivo Excel (`.xlsx` o `.xls`) o descarga la plantilla de productos.
- **RF-25.** Cada fila usa las columnas `numero_bl`, `referencia`, `descripcion`, `unidad_medida`, `categoria`, `almacen` e `inventario`. Las filas sin referencia se omiten.
- **RF-26.** El BL se crea si no existe, asociado al cliente en sesión, o se reutiliza si el número de BL ya está registrado.
- **RF-27.** Antes de guardar, el sistema revisa si la referencia ya existe para ese BL. Si existe, muestra la descripción, el inventario actual y el inventario resultante, y pregunta si se actualizan las cantidades.
- **RF-28.** Si el usuario confirma, la cantidad del Excel se suma al stock y queda una entrada con la observación “Importación realizada por” y el nombre de quien importa.
- **RF-29.** Si el usuario no confirma, la importación se cancela y no se modifican esas referencias.
- **RF-30.** Si la referencia no existe para ese BL, el sistema crea el producto, una entrada por la cantidad importada y el inventario inicial. El stock mínimo queda en 0.
- **RF-31.** El stock del producto queda igual al stock registrado en inventario. La operación de cada fila se confirma o se revierte junta.
- **RF-32.** Sin cliente en sesión, o si el archivo no es Excel, la importación se rechaza y se informa el motivo. Durante la carga el botón queda deshabilitado e indica “Importando...”.

### 3.6 Movimientos

- **RF-33.** La pantalla de movimientos une las entradas y las salidas del cliente en sesión.
- **RF-34.** Cada fila muestra fecha, referencia, descripción, cantidad, tipo (Entrada o Salida), observaciones y número de BL.
- **RF-35.** Se puede filtrar por rango de fechas, referencia (coincidencia parcial), BL y tipo. El tipo permite ver solo entradas, solo salidas o ambas.
- **RF-36.** El resultado se ordena de la fecha más reciente a la más antigua y se pagina de 5 en 5.
- **RF-37.** Si no hay movimientos, la tabla lo indica.
- **RF-38.** Desde esta pantalla se importa el Excel de predespacho y se accede a la lista de predespachos.

### 3.7 Predespachos

- **RF-39.** El archivo de predespacho es Excel (`.xlsx` o `.xls`) y usa las columnas `code` (referencia) y `quantity` (cantidad). Hay una plantilla descargable.
- **RF-40.** Un archivo vacío, o sin filas con datos, se rechaza.
- **RF-41.** Una fila es inválida si no trae referencia o si la cantidad no es mayor que cero. El sistema indica el número de fila.
- **RF-42.** La referencia debe existir para el cliente en sesión y tener stock disponible. Si el stock total de esa referencia es menor que lo solicitado, la fila se rechaza indicando disponible y solicitado.
- **RF-43.** Las filas válidas se agrupan en un lote con consecutivo `PRE-` seguido de cuatro dígitos (`PRE-0001`, `PRE-0002`, …). El consecutivo continúa a partir del último lote.
- **RF-44.** Cada fila válida crea un predespacho en estado Pendiente, con la cantidad solicitada, el cliente en sesión y el producto más antiguo de esa referencia. Si ninguna fila es válida, no se crea lote.
- **RF-45.** Si algunas filas fallan y otras no, las válidas se conservan y los errores se listan al volver a movimientos.
- **RF-46.** La lista de predespachos muestra solo los pendientes del cliente: consecutivo, referencia, descripción, cantidad solicitada, ubicación, stock total de la referencia en bodega y estado.
- **RF-47.** Se puede filtrar la lista por consecutivo pendiente o ver todos los pendientes.
- **RF-48.** Al confirmar, el sistema muestra los BL que se usarían: número de BL, cantidad actual, cantidad a usar y cantidad resultante. El reparto recorre el stock de esa referencia de mayor a menor antigüedad del BL.
- **RF-49.** Si el stock no alcanza, la confirmación se detiene y no se descuenta nada.
- **RF-50.** Si el usuario acepta el reparto, el sistema descuenta el stock en orden FIFO por fecha de creación del BL, registra una salida por cada producto afectado y actualiza el inventario y el stock del producto. La observación de la salida identifica a quien confirmó.
- **RF-51.** El predespacho pasa a Confirmado. Un predespacho que ya no está pendiente no se vuelve a procesar.
- **RF-52.** La confirmación es transaccional: si ocurre un error, el stock y las salidas quedan como estaban.
- **RF-53.** Cancelar un predespacho pendiente lo pasa a Cancelado y deja la observación “Cancelado por” con el nombre del usuario. Un predespacho ya confirmado no se puede cancelar.

### 3.8 Mensajes y navegación

- **RF-54.** Las operaciones muestran mensajes de éxito o error. En varias pantallas el aviso de éxito se oculta a los 5 segundos.
- **RF-55.** El menú permite ir entre referencias, movimientos y predespachos, volver a la selección de cliente y cerrar sesión.

## 4. Requerimientos no funcionales

### 4.1 Seguridad

- **RNF-01.** Las contraseñas no se almacenan en texto plano.
- **RNF-02.** Los formularios y las peticiones que modifican datos envían el token CSRF.
- **RNF-03.** Cerrar sesión invalida la sesión del servidor y el token CSRF.
- **RNF-04.** Las altas y bajas de usuarios respetan el rol de quien ejecuta la acción.
- **RNF-05.** Las respuestas HTTP llevan cabeceras para no almacenarse en caché del navegador (`Cache-Control: no-cache, no-store`, `Pragma: no-cache` y expiración inmediata).

### 4.2 Aislamiento e integridad de datos

- **RNF-06.** Referencias, movimientos y predespachos se limitan al cliente guardado en la sesión.
- **RNF-07.** Un producto pertenece a un BL y un BL pertenece a un cliente. Borrar un cliente elimina sus BL; borrar un BL elimina sus productos.
- **RNF-08.** Nombre de cliente, NIT, correo, número de documento y teléfono no se pueden repetir.
- **RNF-09.** El estado de un predespacho solo puede ser Pendiente, Confirmado o Cancelado. Nace en Pendiente.
- **RNF-10.** Confirmar un predespacho y crear o actualizar una referencia se hacen en transacción. Un fallo revierte los cambios de esa operación.
- **RNF-11.** El stock que ve el usuario en el producto coincide con el stock de inventario después de cada importación o despacho.
- **RNF-12.** El descuento de un despacho confirmado sigue FIFO por la fecha de creación del BL. No se usa stock de otra referencia ni de otro cliente.

### 4.3 Trazabilidad

- **RNF-13.** Cada entrada y cada salida guarda la fecha, la cantidad, el usuario y una observación.
- **RNF-14.** Confirmar o cancelar un predespacho deja en observaciones el nombre de quien lo hizo.
- **RNF-15.** Inicios de sesión, importaciones y errores de importación o despacho quedan en el log de la aplicación.

### 4.4 Usabilidad

- **RNF-16.** La interfaz está en español y usa el logo y los datos de contacto de LIPSA.
- **RNF-17.** Las tablas se muestran en un contenedor con desplazamiento horizontal cuando no caben en la pantalla.
- **RNF-18.** Las confirmaciones de importación, ubicación y despacho se presentan en un cuadro de diálogo, con opción de cancelar.
- **RNF-19.** Las plantillas de Excel de productos y de predespachos se pueden descargar desde la pantalla donde se usan.
- **RNF-20.** Referencias y movimientos se paginan de 5 registros.

### 4.5 Compatibilidad y operación

- **RNF-21.** La aplicación es web. El inicio de sesión y las pantallas de bodega se usan desde el navegador.
- **RNF-22.** Los archivos de carga aceptados son Excel `.xlsx` y `.xls`.
- **RNF-23.** El comando `backup:run` genera un volcado SQL de la base con `mysqldump` y lo guarda en el almacenamiento local de la aplicación, con nombre fechado. En esta versión la subida a Google Drive de ese comando está desactivada y el respaldo no está programado.
