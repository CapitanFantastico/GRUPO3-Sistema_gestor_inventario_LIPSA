# Paso 7. Microservicios candidatos

El commit `c6dd44a` no está partido en microservicios. Esta lista dice qué podría desplegarse aparte y qué no conviene separar en el primer corte.

## Candidatos

| Candidato | Contextos que carga | ¿Separarlo ya? | Por qué |
| --- | --- | --- | --- |
| `svc-identidad` | Identidad y acceso | Sí | Cambia por cuentas y roles, no por el Excel de bodega. Publica “esta sesión eligió este cliente”. |
| `svc-clientes` | Catálogo de clientes | Sí | El alta de nombre y NIT no necesita el stock. El borrado sí avisa a bodega. |
| `svc-bodega` | Bodega + Despacho + Lectura operativa | Sí, como un solo servicio | Confirmar, descontar FIFO y registrar la salida son una transacción (RF-52, RNF-10, RNF-12). Partirlos obliga a un saga para no dejar stock a medias. |
| `svc-despacho` | Solo Despacho | Candidato posterior | Solo cuando el volumen de pedidos lo justifique y exista una saga con compensación. Hoy el stock vive en bodega. |
| `svc-lectura` | Lectura operativa | Candidato posterior | Las listas de 5 registros no justifican otra base. Puede ser un módulo de consulta dentro de `svc-bodega`. |
| `worker-excel` | Importación de productos y de predespachos | Candidato posterior | El botón “Importando...” hoy espera la misma petición. Un worker ayuda si los archivos crecen; la regla de negocio sigue en bodega. |
| `job-respaldo` | `backup:run` | No es un microservicio de negocio | Es un comando operativo manual. No tiene lenguaje de dominio ni API de usuario. |

## Corte recomendado

Tres servicios desplegables y la aplicación web como cliente:

1. `svc-identidad`
2. `svc-clientes`
3. `svc-bodega`, dueño de BL, referencias, inventario, entradas, salidas, lotes y predespachos

La web no habla con tres bases. Habla con los tres servicios. `svc-bodega` resuelve solo lo que pertenece al `clienteId` que la sesión le pasa.

## Qué no se extrae

- Un servicio de “historial” o de “dashboard”: están fuera del documento base.
- Un servicio de “detalle de cliente”: también está fuera.
- Un servicio de “recuperación de contraseña”: no forma parte de esta versión.

## Regla para aceptar un nuevo corte

Se separa un candidato de `svc-bodega` solo si se puede responder, sin stock a medias:

- ¿Qué pasa si el despacho confirma y el descuento no llega?
- ¿Quién revierte la salida?
- ¿El operador sigue viendo un solo resultado de éxito o error?
