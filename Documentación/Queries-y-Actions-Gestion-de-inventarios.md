# LIPSA Bodega — Queries y Actions

Documento elaborado a partir de los requerimientos funcionales y no funcionales de SICALP Bodega. Describe las operaciones que se desprenden del documento de requerimientos; los nombres de las operaciones y las rutas HTTP incluidas son propuestas de documentación y deben cotejarse con la implementación real antes de presentarse como endpoints existentes.

## Convenciones

- **Query:** consulta información sin modificar el estado del sistema.
- **Action:** ejecuta una operación que produce un efecto en el sistema.
- Los parámetros marcados como opcionales pueden omitirse.
- Los identificadores de rutas como `:id` son marcadores de posición.


---

# 1. Queries

## Query 1: Consultar sesión del usuario

**Descripción:** Consulta el estado de la sesión autenticada y los datos necesarios para identificar al usuario y su rol.

**Input:**
- Sesión o cookie de autenticación vigente.

**Response:**
- Estado de autenticación.
- Datos básicos del usuario.
- Rol del usuario (`user`, `admin` o `developer`), si corresponde.

**Requerimientos relacionados:** RF-02, RF-03, RF-05.

## Query 2: Listar usuarios

**Descripción:** Obtiene la lista de usuarios registrados para la pantalla de administración.

**Input:**
- Usuario autenticado con permisos de administración.

**Response:**
- Lista de usuarios con nombre, apellido, correo y roles.

**Requerimientos relacionados:** RF-06, RF-11.

## Query 3: Consultar clientes

**Descripción:** Obtiene los clientes registrados para que el usuario seleccione uno después de iniciar sesión.

**Input:**
- Usuario autenticado.

**Response:**
- Lista de clientes con nombre y NIT.

**Requerimientos relacionados:** RF-14.

## Query 4: Consultar referencias del cliente

**Descripción:** Obtiene las referencias asociadas al cliente seleccionado en la sesión, ordenadas por referencia y paginadas de cinco en cinco.

**Input:**
- Cliente seleccionado en sesión.
- `pagina`: página solicitada.
- `fecha_inicio`: fecha inicial del filtro (opcional).
- `fecha_fin`: fecha final del filtro (opcional).
- `referencia`: texto de búsqueda parcial (opcional).
- `bl`: número de BL (opcional).

**Response:**
- Lista de referencias con referencia, descripción, unidad de medida, categoría, ubicación e inventario actual.
- Información de paginación.
- Indicador o lista vacía cuando no existen referencias.

**Requerimientos relacionados:** RF-15, RF-18, RF-19, RF-20, RF-21, RF-23.

## Query 5: Consultar movimientos del cliente

**Descripción:** Obtiene las entradas y salidas del cliente seleccionado, ordenadas de la fecha más reciente a la más antigua y paginadas de cinco en cinco.

**Input:**
- Cliente seleccionado en sesión.
- `pagina`: página solicitada.
- `fecha_inicio`: fecha inicial (opcional).
- `fecha_fin`: fecha final (opcional).
- `referencia`: texto de búsqueda parcial (opcional).
- `bl`: número de BL (opcional).
- `tipo`: entrada, salida o ambos (opcional).

**Response:**
- Lista de movimientos con fecha, referencia, descripción, cantidad, tipo, observaciones y número de BL.
- Información de paginación.
- Resultado vacío cuando no existen movimientos.

**Requerimientos relacionados:** RF-33, RF-34, RF-35, RF-36, RF-37.

## Query 6: Listar predespachos pendientes

**Descripción:** Consulta los predespachos pendientes que pertenecen al cliente seleccionado.

**Input:**
- Cliente seleccionado en sesión.
- `consecutivo`: consecutivo de predespacho para filtrar (opcional).

**Response:**
- Lista de predespachos pendientes con consecutivo, referencia, descripción, cantidad solicitada, ubicación, stock total de la referencia en bodega y estado.

**Requerimientos relacionados:** RF-46, RF-47.

## Query 7: Consultar detalle y reparto de un predespacho

**Descripción:** Calcula y presenta los BL que se utilizarían para satisfacer un predespacho, siguiendo el orden de antigüedad del BL, antes de que el usuario confirme.

**Input:**
- Identificador o consecutivo del predespacho.
- Cliente seleccionado en sesión.

**Response:**
- BL que se usarían.
- Cantidad actual por BL.
- Cantidad a usar por BL.
- Cantidad resultante por BL.
- Resultado de validación de disponibilidad.

**Requerimientos relacionados:** RF-48, RF-49.

## Query 8: Descargar plantilla de productos

**Descripción:** Entrega la plantilla Excel utilizada para importar referencias al inventario.

**Input:**
- Solicitud de descarga de la plantilla de productos.

**Response:**
- Archivo Excel descargable compatible con `.xlsx` o `.xls`, según la plantilla disponible.

**Requerimientos relacionados:** RF-24, RNF-19.

## Query 9: Descargar plantilla de predespachos

**Descripción:** Entrega la plantilla Excel para cargar solicitudes de predespacho.

**Input:**
- Solicitud de descarga de la plantilla de predespachos.

**Response:**
- Archivo Excel descargable con las columnas `code` y `quantity`.

**Requerimientos relacionados:** RF-39, RNF-19.

---

# 2. Actions

## Action 1: Iniciar sesión

**Descripción:** Autentica al usuario mediante correo y contraseña, con opción de recordar la sesión.

**Input:**
- `correo`: correo del usuario.
- `password`: contraseña.
- `recordarme`: indicador para recordar la sesión (opcional).

**Expected outcome:**
- Se validan las credenciales.
- Si son correctas, se inicia la sesión y se dirige al usuario a la selección de cliente.
- Si son incorrectas, se informa el error de autenticación.

**Response (opcional):**
- Resultado de autenticación y mensaje correspondiente.

**Requerimientos relacionados:** RF-01, RF-02, RF-03.

## Action 2: Cerrar sesión

**Descripción:** Finaliza la sesión autenticada del usuario.

**Input:**
- Sesión vigente.
- Token CSRF cuando corresponda a la petición.

**Expected outcome:**
- Se invalida la sesión del servidor.
- Se regenera el token de seguridad y se invalida el token CSRF.
- El usuario vuelve al inicio de sesión y recibe un mensaje de confirmación.

**Response (opcional):**
- Confirmación de cierre de sesión.

**Requerimientos relacionados:** RF-04, RNF-03.

## Action 3: Registrar usuario

**Descripción:** Crea un usuario nuevo mediante un administrador o desarrollador autorizado.

**Input:**
- `nombre`.
- `apellido`.
- `tipo_identificacion`: cédula de ciudadanía o pasaporte.
- `numero_documento`.
- `fecha_nacimiento`.
- `correo`.
- `telefono`.
- `password`.
- `confirmar_password`.
- `barrio`: opcional.
- `ciudad`: opcional.
- `direccion`: opcional.
- `rol`: rol permitido según el actor que registra.

**Expected outcome:**
- Se verifica que el actor tenga permisos.
- Se validan los campos obligatorios, la unicidad del documento, correo y teléfono, la longitud mínima de contraseña y su confirmación.
- Se valida que la fecha de nacimiento sea anterior a hoy y no tenga más de 100 años.
- Se almacena la contraseña de forma segura, no en texto plano.
- Se muestra un mensaje con el resultado.

**Response (opcional):**
- Confirmación y datos básicos del usuario creado, sin incluir la contraseña.

**Requerimientos relacionados:** RF-06, RF-07, RF-08, RF-09, RF-10, RF-13.

## Action 4: Eliminar usuario

**Descripción:** Elimina un usuario cuando el rol del actor y las reglas de protección lo permiten.

**Input:**
- `usuario_id`: identificador del usuario que se desea eliminar.
- Actor autenticado.

**Expected outcome:**
- Se valida que el actor tenga permisos para eliminar ese rol.
- No se permite eliminar al propio usuario.
- Se respetan las restricciones para no eliminar usuarios protegidos por rol.
- Se muestra un mensaje de resultado.

**Response (opcional):**
- Confirmación de eliminación o mensaje de error.

**Requerimientos relacionados:** RF-11, RF-12, RNF-04.

## Action 5: Registrar cliente

**Descripción:** Registra un cliente nuevo para su uso en las operaciones de bodega.

**Input:**
- `nombre`: nombre del cliente, obligatorio, máximo 255 caracteres.
- `nit`: NIT del cliente, obligatorio.

**Expected outcome:**
- Se valida que nombre y NIT no estén registrados previamente.
- Se guarda el cliente.
- El sistema vuelve a la selección de cliente y confirma el registro.

**Response (opcional):**
- Confirmación y datos del cliente registrado.

**Requerimientos relacionados:** RF-16, RF-17, RNF-08.

## Action 6: Seleccionar cliente

**Descripción:** Establece el cliente activo con el que trabajará el usuario durante la sesión.

**Input:**
- `cliente_id`: identificador del cliente seleccionado.
- Usuario autenticado.

**Expected outcome:**
- El cliente seleccionado queda asociado a la sesión.
- Las consultas y operaciones posteriores de referencias, movimientos y predespachos quedan limitadas a ese cliente.

**Response (opcional):**
- Confirmación del cliente activo con nombre y NIT.

**Requerimientos relacionados:** RF-03, RF-14, RF-15, RNF-06.

## Action 7: Actualizar ubicación de referencia

**Descripción:** Guarda la ubicación física de una referencia en bodega.

**Input:**
- `referencia_id`: identificador de la referencia.
- `ubicacion`: ubicación escrita por el usuario, obligatoria, máximo 255 caracteres.
- Cliente seleccionado en sesión.
- Token CSRF.

**Expected outcome:**
- Se valida la ubicación.
- Se guarda el nuevo valor para la referencia correspondiente al cliente activo.
- La celda de ubicación se actualiza sin recargar toda la pantalla.

**Response (opcional):**
- Confirmación y ubicación actualizada.

**Requerimientos relacionados:** RF-22, RNF-02, RNF-06.

## Action 8: Importar referencias desde Excel

**Descripción:** Procesa un archivo Excel con referencias e inventario para el cliente seleccionado.

**Input:**
- `archivo`: archivo `.xlsx` o `.xls`.
- Columnas por fila: `numero_bl`, `referencia`, `descripcion`, `unidad_medida`, `categoria`, `almacen`, `inventario`.
- Usuario autenticado.
- Cliente seleccionado en sesión.
- Token CSRF.

**Expected outcome:**
- Se rechaza la importación si no hay cliente seleccionado o el archivo no es Excel.
- Se omiten las filas sin referencia.
- Se crea el BL asociado al cliente si no existe, o se reutiliza si ya está registrado.
- Si la referencia ya existe para el BL, se muestra la descripción, el inventario actual y el inventario resultante, y se solicita confirmación para actualizar cantidades.
- Si el usuario confirma, la cantidad importada se suma al stock y se registra una entrada con la observación “Importación realizada por” y el nombre del usuario.
- Si el usuario cancela, no se modifican las referencias afectadas por esa confirmación.
- Si la referencia no existe para ese BL, se crea el producto, su entrada y el inventario inicial; el stock mínimo queda en cero.
- La operación de cada fila se confirma o revierte en conjunto y el stock del producto queda sincronizado con el inventario.
- Durante la carga, el botón se deshabilita y muestra “Importando...”.

**Response (opcional):**
- Mensaje de resultado, detalles de referencias creadas o actualizadas y errores de importación.

**Requerimientos relacionados:** RF-24 a RF-32, RNF-10, RNF-11, RNF-13, RNF-15.

## Action 9: Crear lote de predespachos desde Excel

**Descripción:** Importa un archivo Excel con referencias y cantidades solicitadas para crear predespachos pendientes.

**Input:**
- `archivo`: archivo `.xlsx` o `.xls`.
- Columnas: `code` (referencia) y `quantity` (cantidad).
- Cliente seleccionado en sesión.
- Usuario autenticado.
- Token CSRF.

**Expected outcome:**
- Se rechaza un archivo vacío o sin filas con datos.
- Se marcan como inválidas las filas sin referencia o con cantidad menor o igual a cero, indicando el número de fila.
- Se valida que la referencia exista para el cliente activo y tenga stock disponible suficiente.
- Si el stock total es insuficiente, se informa la cantidad disponible y la solicitada.
- Las filas válidas se agrupan en un lote con consecutivo `PRE-` y cuatro dígitos, continuando desde el último lote.
- Cada fila válida crea un predespacho en estado Pendiente, asociado al cliente y al producto más antiguo de esa referencia.
- Si hay filas válidas e inválidas, se conservan las válidas y se muestran los errores.
- Si ninguna fila es válida, no se crea lote.

**Response (opcional):**
- Consecutivo del lote creado, predespachos pendientes y errores por fila.

**Requerimientos relacionados:** RF-38 a RF-45.

## Action 10: Confirmar predespacho

**Descripción:** Confirma un predespacho pendiente y descuenta la cantidad solicitada de los BL de la referencia siguiendo FIFO por antigüedad del BL.

**Input:**
- `predespacho_id`: identificador del predespacho pendiente.
- Confirmación explícita del usuario.
- Cliente seleccionado en sesión.
- Usuario autenticado.
- Token CSRF.

**Expected outcome:**
- Antes de confirmar, se presenta el reparto por BL con cantidad actual, cantidad a usar y cantidad resultante.
- Si el stock disponible ya no alcanza, se detiene la confirmación sin descontar existencias.
- Si el usuario acepta, se descuenta stock en orden FIFO por fecha de creación del BL.
- Se registra una salida por cada producto afectado y se actualizan el inventario y el stock del producto.
- La observación de cada salida identifica al usuario que confirmó.
- El predespacho cambia a estado Confirmado y no se procesa de nuevo.
- Toda la operación es transaccional: si ocurre un error, se revierten los cambios de stock y las salidas.

**Response (opcional):**
- Confirmación del despacho y resumen de BL y cantidades utilizadas, o mensaje de error si no puede completarse.

**Requerimientos relacionados:** RF-48 a RF-52, RNF-09 a RNF-14.

## Action 11: Cancelar predespacho pendiente

**Descripción:** Cancela un predespacho que aún se encuentre pendiente.

**Input:**
- `predespacho_id`: identificador del predespacho.
- Usuario autenticado.
- Cliente seleccionado en sesión.
- Token CSRF.

**Expected outcome:**
- Solo se permite cancelar un predespacho Pendiente.
- El estado cambia a Cancelado.
- Se registra en observaciones “Cancelado por” junto con el nombre del usuario.
- Un predespacho Confirmado no puede cancelarse.

**Response (opcional):**
- Confirmación de cancelación o mensaje explicando por qué no se permite.

**Requerimientos relacionados:** RF-53, RNF-09, RNF-14.

---

# 3. Reglas transversales aplicables a Queries y Actions

1. **Autenticación:** las pantallas de operación requieren un usuario autenticado.
2. **Cliente activo:** referencias, movimientos y predespachos solo pueden consultarse y modificarse dentro del cliente de la sesión.
3. **Autorización:** las operaciones de administración de usuarios dependen del rol.
4. **CSRF:** los formularios y las peticiones que modifican datos deben enviar el token CSRF.
5. **Integridad del inventario:** después de una importación o despacho, el stock del producto debe coincidir con el stock de inventario.
6. **Transacciones:** crear o actualizar referencias durante una importación y confirmar un predespacho deben revertir sus cambios ante un fallo.
7. **Trazabilidad:** cada entrada y salida guarda fecha, cantidad, usuario y observación. Los inicios de sesión, importaciones y errores de importación o despacho quedan en el log de la aplicación.
8. **Mensajes:** las operaciones muestran mensajes de éxito o error.
9. **Paginación:** referencias y movimientos se presentan en páginas de cinco registros.
10. **Límites del alcance:** el documento de requerimientos indica que recuperación de contraseña, historial y dashboard no están incluidos en la versión descrita. No se documentan aquí como funcionalidades confirmadas.

