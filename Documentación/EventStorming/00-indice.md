# Event storming de SICALP Bodega

Reconstrucción a partir de los requerimientos del commit `c6dd44a`. No es la minuta de un taller presencial. El sistema de esa versión es una aplicación web monolítica. Los contextos y los microservicios de esta carpeta son el corte candidato, no la arquitectura que ese commit ejecuta.

Fuera del tablero: detalle de cliente al confirmar, recuperación de contraseña, historial y dashboard.

## Pasos

| Paso | Pregunta | Archivo |
| --- | --- | --- |
| 1 | ¿Qué hechos de negocio ya ocurrieron? | [01-proceso-paso-a-paso.md](01-proceso-paso-a-paso.md) |
| 2 | ¿En qué orden ocurren? | [01-proceso-paso-a-paso.md](01-proceso-paso-a-paso.md) |
| 3 | ¿Quién da la orden y con qué comando? | [02-eventos-comandos-y-agregados.md](02-eventos-comandos-y-agregados.md) |
| 4 | ¿Qué agregado decide? | [02-eventos-comandos-y-agregados.md](02-eventos-comandos-y-agregados.md) |
| 5 | ¿Qué políticas y qué lecturas reaccionan? | [02-eventos-comandos-y-agregados.md](02-eventos-comandos-y-agregados.md) |
| 6 | ¿Dónde está el límite de cada lenguaje? | [03-bounded-contexts.md](03-bounded-contexts.md) |
| 7 | ¿Qué se podría desplegar aparte? | [04-microservicios-candidatos.md](04-microservicios-candidatos.md) |
| 8 | ¿De qué datos es dueño cada contexto? | [05-modelado-de-datos.md](05-modelado-de-datos.md) |
| 9 | ¿Cómo se hablan? | [06-patrones-de-interaccion.md](06-patrones-de-interaccion.md) |
| 10 | ¿Cómo se implementaría ese corte? | [07-implementacion-de-microservicios.md](07-implementacion-de-microservicios.md) |

## Imágenes

Cada fase es un tablero. El color es el del estándar: naranja para eventos, azul para comandos, amarillo para actores, rosa para sistemas externos y púrpura para hotspots.

| Archivo | Fase | Qué muestra |
| --- | --- | --- |
| `01-fase-0-actores.png` | 0 | Usuario, administrador y desarrollador. |
| `02-fase-0-sistemas-externos.png` | 0 | Navegador, Excel, log y `mysqldump`. |
| `03-fase-1-eventos.png` | 1 | Eventos de dominio, en pasado, uno por sticky. |
| `04-fase-2-linea-de-tiempo.png` | 2 | Esos eventos ordenados de antes a después. |
| `05-fase-2-hotspots.png` | 2 | Preguntas que el tablero deja abiertas. |
| `06-fase-3-comandos.png` | 3 | Comandos, en presente, que provocan los eventos. |
| `07-fase-3-hotspots.png` | 3 | Las mismas preguntas, para el seguimiento. |

## Leyenda del tablero

| Color | Elemento | Ejemplo |
| --- | --- | --- |
| Naranja | Evento de dominio, en pasado | Sesión Iniciada |
| Azul | Comando, en presente | Iniciar Sesión |
| Amarillo | Actor | Usuario |
| Rosa | Sistema externo | Archivo Excel |
| Púrpura | Hotspot, una pregunta | ¿Qué pasa si la confirmación falla y el stock queda a medias? |
