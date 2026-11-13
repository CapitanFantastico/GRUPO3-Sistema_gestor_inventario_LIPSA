# Paso 7. Microservicios candidatos

Los microservicios candidatos son posibles servicios independientes que agrupan responsabilidades relacionadas. La guía de arquitectura de LIPSA propone los siguientes servicios:

## Candidatos

| Candidato | Se encarga de | Justificación |
| --- | --- | --- |
| `lipsa-auth ` | Identidad y acceso | Gestiona el acceso al sistema, credenciales, usuarios, roles y permisos. Su responsabilidad es validar que las personas puedan realizar únicamente las operaciones autorizadas. |
| `lipsa-catalog ` | Catálogo | Administra la información descriptiva de productos, referencias, categorías, unidades de medida y datos relacionados del catálogo. |
| `lipsa-inventory ` | Bodega + Despacho + Lectura operativa | Controla las cantidades disponibles y registra entradas, salidas y ajustes. Debe mantener la consistencia de las operaciones y evitar existencias negativas. |
| `lipsa-import ` | Validación de datos | Gestiona plantillas y cargas masivas mediante Excel, valida los datos y delega las operaciones correspondientes a catálogo o inventario. |
| `lipsa-reports ` | Lectura operativa | Se encarga de las consultas y generación de reportes. La guía contempla un modelo de lectura para apoyar estas consultas y la generación de archivos Excel. |
| `lipsa-audit ` | Mensajería y eventos | Registra eventos relevantes de los demás servicios para permitir la trazabilidad. La guía lo presenta como un servicio recomendado. |
| `lipsa-notifications ` | Mensajería y eventos | Gestiona alertas derivadas de eventos del sistema. La guía lo contempla como una incorporación posterior. |
