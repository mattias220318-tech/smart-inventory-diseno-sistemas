# Smart Inventory — arquitectura integral y gestión del proyecto

**Deber 2 · Diseño de Sistemas · Universidad San Francisco de Quito — Colegio Politécnico**

Smart Inventory es una plataforma de inventario por lote, reposición, fulfillment con FEFO y operación logística (AMR, camiones y muelles), con un dashboard en vivo. Este repositorio contiene el **paquete de diseño**: límites de servicio, propiedad de datos, C4, flujos UML, requisitos de calidad, patrones, SOLID, ADR, gestión de sprints y versionamiento. La implementación real (APIs, mensajes, pruebas y CI/CD) corresponde a Desarrollo de Software Moderno; para ver el diseño funcionando, el repositorio incluye un **prototipo navegable**.

**Prototipo navegable:** https://mattias220318-tech.github.io/smart-inventory-diseno-sistemas/prototipo/ · [código](prototipo/index.html) · [cómo usarlo](prototipo/README.md)

## Equipo

| Integrante | Rol |
|---|---|
| Briana Palacios | Product Owner — visión, MVP, backlog, criterios de aceptación, Flujo B |
| Ramsés Díaz | Scrum Master — tablero, ceremonias, riesgos, Flujo A, estados, telemetría, informe |
| Sebastián Granja | Líder de arquitectura — límites, C4, ADR, revisión integral |
| Mattias Carvajal | Diseño — requisitos de calidad, patrones, SOLID, seguridad, Flujo C, analítica |
| José Rosero | Diseño — repositorio, propiedad de datos, interacciones, versionamiento, dashboard |

Los roles y el plan se acordaron en equipo. Los artefactos fueron redactados por Mattias Carvajal, siguiendo esos roles; cada archivo indica en su encabezado el rol responsable y quién lo elaboró.

## Entregables del enunciado → dónde están

| # | Entregable | Artefactos |
|---|---|---|
| 1 | Repositorio con README, tablero/backlog, historial de cambios, ramas y releases | Este README · [tablero](docs/sprints/tablero.md) · [backlog](docs/backlog/backlog.md) · [CHANGELOG](CHANGELOG.md) · etiquetas `diseno-v0.1` a `diseno-v1.1` · ramas `sprint-1` a `sprint-4` ([ver ramas](https://github.com/mattias220318-tech/smart-inventory-diseno-sistemas/branches)) |
| 2 | Visión, interesados, MVP, épicas, historias y criterios de aceptación | [Visión](docs/vision/vision.md) · [MVP y épicas](docs/vision/mvp.md) · [Backlog](docs/backlog/backlog.md) |
| 3 | Registro de cuatro sprints | [Gestión de sprints](docs/sprints/README.md) · [S1](docs/sprints/sprint-1/sprint-1.md) · [S2](docs/sprints/sprint-2/sprint-2.md) · [S3](docs/sprints/sprint-3/sprint-3.md) · [S4](docs/sprints/sprint-4/sprint-4.md) · [Riesgos](docs/sprints/riesgos.md) |
| 4 | Documento de arquitectura: límites, propiedad de datos, C4, flujos UML, requisitos de calidad y ADR | [Documento de arquitectura](docs/arquitectura/README.md) · [Límites](docs/arquitectura/limites.md) · [Propiedad de datos](docs/arquitectura/propiedad-datos.md) · [Flujos A, B y C](docs/arquitectura/flujos.md) · [Estados](docs/arquitectura/estados.md) · [Requisitos de calidad](docs/calidad/requisitos.md) · [Seguridad](docs/calidad/seguridad.md) · [ADR](docs/adr/) |
| 5 | Matriz de interacciones | [Matriz de interacciones](docs/interacciones/matriz.md) |
| 6 | Informe de patrones y SOLID | [Patrones](docs/patrones/informe.md) · [SOLID](docs/patrones/solid.md) |
| 7 | Política de versionamiento | [ADR-009](docs/adr/ADR-009-versionamiento.md) · [CHANGELOG](CHANGELOG.md) |
| 8 | Propuesta visual del dashboard | [Dashboard](docs/dashboard/dashboard.md) · [Planta interna](docs/dashboard/planta-interna.png) · [Planta externa](docs/dashboard/planta-externa.png) · [Prototipo navegable](https://mattias220318-tech.github.io/smart-inventory-diseno-sistemas/prototipo/) |
| — | Trazabilidad y revisión | [Matriz de trazabilidad](docs/trazabilidad/matriz.md) · [Revisión integral](docs/trazabilidad/revision-integral.md) |
| — | Informe final y presentación | [Informe (PDF)](docs/informe/Informe_Smart_Inventory.pdf) · [Informe (Word)](docs/informe/Informe_Smart_Inventory.docx) · [Fuente del informe](docs/informe/informe.md) · [Presentación (PowerPoint)](docs/informe/Presentacion_Smart_Inventory.pptx) · [Presentación (PDF)](docs/informe/Presentacion_Smart_Inventory.pdf) · [Guion de presentación](docs/informe/guion-presentacion.md) · [Analítica](docs/arquitectura/analitica.md) |

## Ramas y versiones

| Rama | Contenido |
|---|---|
| `main` | Versión vigente del paquete de diseño |
| `sprint-1` | Incremento del Sprint 1 (= etiqueta `diseno-v0.1`) |
| `sprint-2` | Incremento del Sprint 2 (= `diseno-v0.2`) |
| `sprint-3` | Incremento del Sprint 3 (= `diseno-v0.3`) |
| `sprint-4` | Incremento del Sprint 4 (= `diseno-v1.0`) |
| `ha-NN/descripcion` | Rama de trabajo de una historia; se une a `main` con merge y luego se elimina |

Cada rama de sprint conserva el paquete tal como quedó al cerrar ese sprint, para comparar versiones de cualquier diagrama o ADR. El flujo de ramas del software (CI/CD, releases de código) corresponde a Desarrollo de Software Moderno (ADR-009).

## Diagramas

Todos los diagramas están como código PlantUML (`.puml`) con su exportación `.svg` del mismo nombre en [docs/diagramas](docs/diagramas/).

| Nivel / tipo | Diagramas |
|---|---|
| C4 nivel 1 — Contexto | [c4-contexto](docs/diagramas/c4-contexto.svg) |
| C4 nivel 2 — Contenedores | [c4-contenedores](docs/diagramas/c4-contenedores.svg) |
| C4 nivel 3 — Componentes | [Inventario](docs/diagramas/c4-componentes-inventario.svg) · [Fulfillment](docs/diagramas/c4-componentes-fulfillment.svg) |
| Mapa de contextos | [mapa-contextos](docs/diagramas/mapa-contextos.svg) |
| UML actividad | [Flujo A](docs/diagramas/flujo-a-actividad.svg) · [Flujo B](docs/diagramas/flujo-b-actividad.svg) · [Flujo C](docs/diagramas/flujo-c-actividad.svg) |
| UML secuencia | [Flujo A](docs/diagramas/flujo-a-secuencia.svg) · [Flujo B](docs/diagramas/flujo-b-secuencia.svg) · [Flujo C](docs/diagramas/flujo-c-secuencia.svg) · [Telemetría](docs/diagramas/telemetria-secuencia.svg) |
| UML estados | [Pedido](docs/diagramas/estados-pedido.svg) · [Reserva](docs/diagramas/estados-reserva.svg) · [Orden de compra](docs/diagramas/estados-orden-compra.svg) |
| UML clases (SOLID) | [solid-clases](docs/diagramas/solid-clases.svg) |
| Datos e interacciones | [entidades-por-capacidad](docs/diagramas/entidades-por-capacidad.svg) · [interacciones-componentes](docs/diagramas/interacciones-componentes.svg) |

Para regenerar las imágenes: `java -jar plantuml.jar -tsvg docs/diagramas/*.puml`.

## Convenciones

- **Identificadores:** historias de usuario HU-01 a HU-15, habilitadoras HA-01 a HA-21, decisiones ADR-001 a ADR-009, requisitos QS-xxx-nn, interacciones I-01 a I-28.
- **Nombres de archivos:** en minúsculas con guiones: `c4-contenedores.puml`, `flujo-a-secuencia.puml`, `ADR-003-outbox.md`.
- **Encabezado de cada artefacto:** historia, rol responsable, quién lo elaboró, revisión, versión y fecha; al final, tabla de historial.
- **Commits:** citan el ID de la historia, por ejemplo `HA-07: agrega C4 contenedores`.
- **Versiones del paquete:** una etiqueta por sprint (`diseno-v0.1`, `v0.2`, `v0.3`, `v1.0`). Ver [ADR-009](docs/adr/ADR-009-versionamiento.md).

## Glosario

Fuente única de nombres para todos los diagramas y documentos.

| Término | Significado |
|---|---|
| AMR | Robot móvil autónomo que mueve pallets dentro de la bodega. |
| Aplicación web del dashboard | Interfaz web donde los usuarios ven indicadores y ejecutan acciones. |
| Broker de eventos | Componente que distribuye los hechos de negocio a sus consumidores (Apache Kafka). |
| Capa de aplicación (BFF) | Backend for Frontend: coordina consultas del dashboard y envía cada acción a la capacidad dueña. |
| Catálogo | Capacidad dueña de SKU, categorías, bodegas, zonas y ubicaciones. |
| Cita de patio | Reserva de un muelle para un camión en una franja horaria. |
| Consistencia eventual | El dato se actualiza en otros componentes con algunos segundos de retraso. |
| FEFO | First Expired, First Out: se usa primero el lote que vence primero. |
| Flota | Capacidad dueña de AMR, camiones, muelles, rutas y telemetría. |
| Fulfillment | Capacidad dueña de pedidos y tareas de preparación. |
| Gateway de telemetría | Componente que recibe y normaliza los reportes de AMR y camiones. |
| Hecho de negocio | Algo que ya ocurrió y se publica (ej. "Recepción registrada"). |
| Inventario | Capacidad dueña de saldos, lotes, movimientos y reservas. |
| Lakehouse | Repositorio analítico que guarda el histórico (datos relacionales y no relacionales). |
| Lote | Conjunto de unidades de un SKU con la misma fecha de vencimiento y recepción. |
| Muelle | Puerta de carga o descarga de camiones. |
| Outbox | Tabla donde se guarda el hecho en la misma transacción que el cambio, para publicarlo después. |
| Proyección de lectura | Copia de datos armada para el dashboard; nunca es fuente de verdad. |
| Reposición y compras | Capacidad dueña de mínimos, alertas, sugerencias, proveedores y órdenes de compra. |
| Reserva | Cantidad de un lote apartada para un pedido. |
| Saldo | Cantidad de un lote en una ubicación (disponible + reservado). |
| SKU | Código único de un producto. |
| Sugerencia | Propuesta de compra calculada por Reposición. |
