# Documentación de SICALP Bodega

Base: `REQUERIMIENTOS SOFTWARE DE GESTIÓN DE INVENTARIOS.md`, extraído del commit `c6dd44a6cf1f85cf3f471c7705db3980cd568559` (19 de junio de 2025).

Esta carpeta no describe el sistema actual de producción. Describe esa versión, con el mismo alcance del documento base.

## Fuera de alcance

- Detalle de cliente al confirmar un despacho (sucursal, ciudad y dirección).
- Recuperación de contraseña.
- Historial de movimientos y su gráfico.
- Dashboard.

## Contenido

| Carpeta | Qué hay |
| --- | --- |
| `Epicas` | Ocho épicas que agrupan los RF-01 a RF-55 y los RNF relacionados. |
| `HistoriasDeUsuario` | Una historia por archivo, con el vínculo a su épica y a sus requerimientos. |
| `CriteriosDeAceptacion` | Los mismos identificadores, en Gherkin (`# language: es`). |
| `JobStories` | Una job story por archivo. |
| `EventStorming` | El proceso paso a paso, los bounded contexts, los microservicios candidatos, el modelo de datos, los patrones de interacción y la implementación. |

## Mapa

| Épica | Historia | Job story | Criterios | Requerimientos |
| --- | --- | --- | --- | --- |
| E01 Acceso y sesión | HU-01, HU-02 | JS-01, JS-02 | CA-01, CA-02 | RF-01 a RF-05, RNF-01, RNF-03, RNF-05 |
| E02 Administración de usuarios | HU-03, HU-04 | JS-03, JS-04 | CA-03, CA-04 | RF-06 a RF-13, RNF-01, RNF-04, RNF-08 |
| E03 Clientes | HU-05, HU-06 | JS-05, JS-06 | CA-05, CA-06 | RF-14 a RF-17, RNF-06, RNF-08 |
| E04 Referencias e inventario | HU-07, HU-08, HU-09 | JS-07, JS-08, JS-09 | CA-07, CA-08, CA-09 | RF-18 a RF-23, RNF-17, RNF-18, RNF-20 |
| E05 Importación de referencias | HU-10, HU-11 | JS-10, JS-11 | CA-10, CA-11 | RF-24 a RF-32, RNF-10, RNF-11, RNF-13, RNF-19, RNF-22 |
| E06 Movimientos | HU-12, HU-13 | JS-12, JS-13 | CA-12, CA-13 | RF-33 a RF-38, RNF-13, RNF-20 |
| E07 Predespachos | HU-14, HU-15, HU-16, HU-17 | JS-14 a JS-17 | CA-14 a CA-17 | RF-39 a RF-53, RNF-09 a RNF-12, RNF-14, RNF-18 |
| E08 Navegación y operación | HU-18 | JS-18 | CA-18, CA-RNF | RF-54, RF-55, RNF-15, RNF-16, RNF-21, RNF-23 |

## Cómo se construyó el event storming

No hubo un taller presencial. Los eventos, comandos, agregados y contextos se reconstruyeron desde el documento de requerimientos, en el orden de un event storming de big picture y luego de diseño.
