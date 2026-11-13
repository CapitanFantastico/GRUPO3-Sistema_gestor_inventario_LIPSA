# Paso 6. Bounded contexts

## Contextos

### 1. Gestión de usuarios y autenticación

Se encarga de controlar el acceso al sistema y administrar usuarios, roles y permisos.

•	Inicio y cierre de sesión.

•	Validación de credenciales.

•	Administración de usuarios.

•	Gestión de roles y permisos.

•	Control de sesiones y tokens.


### 2. Gestión de clientes

Administra los clientes registrados y permite asociar las operaciones al cliente seleccionado.

•	Registrar, consultar y seleccionar clientes.

•	Administrar la información del cliente.

•	Mantener el aislamiento de la información por cliente.


### 3. Gestión del catálogo de productos

Administra la información descriptiva de los productos que forman parte del inventario.
•	Registrar y editar productos o referencias.
•	Activar o desactivar productos.
•	Administrar categorías y unidades de medida.
•	Administrar datos de catálogo y ubicaciones relacionadas.


### 4. Gestión de inventario y movimientos

Controla las existencias y registra las operaciones que modifican las cantidades disponibles.

•	Registrar entradas, salidas y ajustes.

•	Consultar existencias e historial de movimientos.

•	Evitar que el stock sea negativo.

•	Mantener trazabilidad y consistencia transaccional.

•	Considerar reglas de descuento FIFO cuando apliquen al flujo de predespacho documentado.


### 5. Gestión de importaciones

Procesa cargas masivas de información mediante archivos Excel.

•	Gestionar plantillas de Excel.

•	Recibir y validar datos importados.

•	Identificar filas o formatos inválidos.

•	Delegar el procesamiento al catálogo o inventario.


### 6. Gestión de reportes

Permite consultar y generar información consolidada del inventario y sus operaciones.

•	Consultar inventario y movimientos.

•	Generar reportes y consultas de Kardex cuando corresponda.

•	Identificar productos con stock bajo.

•	Generar reportes en Excel.



### 7. Gestión de auditoría

Conserva el registro de operaciones y eventos importantes generados por los servicios.

•	Registrar quién realizó una operación y cuándo.

•	Conservar eventos de cambios y acciones.

•	Permitir consultar registros de auditoría.

•	Apoyar la trazabilidad del sistema.


### 8. Gestión de notificaciones y alertas

Contexto planteado para una etapa posterior, encargado de informar sobre eventos importantes.

•	Notificar situaciones como stock bajo.

•	Informar sobre importaciones fallidas u otros eventos relevantes.

•	Gestionar el estado de las notificaciones.













