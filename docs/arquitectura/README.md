# Documento de arquitectura

| Campo | Valor |
|---|---|
| Historias | HA-07, HA-08, HA-11, HA-16, HA-20 |
| Rol responsable | Sebastián Granja (Líder de arquitectura) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

Smart Inventory es un **monolito modular con límites por capacidad**, preparado para separarse en microservicios (ADR-001). Cada capacidad es dueña de sus datos (ADR-002). Las consultas y comandos inmediatos son síncronos; los hechos de negocio viajan por un broker con patrón Outbox (ADR-003). El dashboard lee una proyección (CQRS, ADR-005) y nunca es fuente de verdad.

## 1. C4 nivel 1 — Contexto

![C4 contexto](../diagramas/c4-contexto.svg)

## 2. C4 nivel 2 — Contenedores

![C4 contenedores](../diagramas/c4-contenedores.svg)

### Tecnologías candidatas y su justificación

| Contenedor | Tecnología candidata | Por qué | Alternativa descartada |
|---|---|---|---|
| Bases de Catálogo, Inventario, Reposición y Fulfillment | PostgreSQL, un esquema y usuario por capacidad | Transacciones ACID para movimiento + saldo + Outbox; sin costo de licencia; puede compartir servidor manteniendo el aislamiento por esquema | SQL Server: licencia; MongoDB: transacciones multi-documento más débiles para el saldo |
| Base Flota | Base de series de tiempo (p. ej. TimescaleDB) | Telemetría de 20 a 60 mensajes/s, consultas por rango de tiempo | Base relacional simple: crece rápido y consulta lento por tiempo |
| Broker de eventos | Apache Kafka | Retención de hechos (el Lakehouse y la proyección pueden reconstruirse), alto volumen para telemetría, varios consumidores por hecho | RabbitMQ: más simple, pero sin retención larga ni re-lectura de hechos |
| Proyección de lectura | Base documental (p. ej. MongoDB) | Vistas ya armadas para cada pantalla; escala con réplicas de lectura | Consultar las bases operativas: compite con las reservas |
| Lakehouse | Almacenamiento de objetos + tablas abiertas (Delta Lake o Apache Iceberg) | Admite datos relacionales y no relacionales (fotos de recepción, comentarios de clientes); separa analítica de operación | Data warehouse: solo datos relacionales |

La elección de la tecnología no cambia los límites: cada base se ve como propiedad lógica de su capacidad.

## 3. C4 nivel 3 — Componentes

![C4 componentes de Inventario](../diagramas/c4-componentes-inventario.svg)

![C4 componentes de Fulfillment](../diagramas/c4-componentes-fulfillment.svg)

- [Inventario](../diagramas/c4-componentes-inventario.svg): puertos de entrada separados (consulta, reserva, movimientos, ajuste), dominio con Strategy (FEFO) y State (reserva), puertos de salida con adaptadores (repositorio, Outbox, Catálogo).
- [Fulfillment](../diagramas/c4-componentes-fulfillment.svg): ciclo de vida del pedido (State), puerto de reserva hacia Inventario, adaptador hacia Flota protegido por Circuit Breaker, consumidor idempotente de "Despacho completado".

## 4. Decisiones que pide el enunciado

| Decisión | Respuesta | Dónde se detalla |
|---|---|---|
| Qué servicios se despliegan por separado y cuáles se agrupan en el MVP | Monolito modular con Catálogo, Inventario, Reposición, Fulfillment y capa de aplicación; separados: Flota + Gateway de telemetría, proyección de lectura y Lakehouse | [limites.md](limites.md) §3, [ADR-001](../adr/ADR-001-monolito-modular.md) |
| Fuente autorizada de cada dato | SKU y ubicación → Catálogo · saldo, lote, movimiento, reserva → Inventario · mínimo, sugerencia, proveedor, orden de compra → Reposición · pedido, tarea → Fulfillment · AMR, ruta, telemetría, camión, muelle → Flota | [propiedad-datos.md](propiedad-datos.md) |
| Qué interacciones son inmediatas y cuáles asíncronas | Inmediatas: registrar recepción, validar SKU, reservar, consumir reserva, aprobar, solicitar despacho. Asíncronas: cambios de saldo, alertas, sugerencias, progreso de despacho, proyección, Lakehouse | [matriz de interacciones](../interacciones/matriz.md), [ADR-004](../adr/ADR-004-reserva-sincrona-fefo.md) |
| Qué datos necesita el dashboard, cada cuánto se actualiza y cómo avisa consistencia eventual | Stock disponible vs reservado, SKU bajo mínimo, lotes por vencer, pedidos por estado, órdenes pendientes, muelles, AMR. 95 % en < 5 s; aviso visible si el dato tiene más de 15 s | [dashboard.md](../dashboard/dashboard.md), [ADR-005](../adr/ADR-005-cqrs-dashboard.md) |
| Seguridad y disponibilidad entre componentes; dependencias y fallos | Identidad centralizada, comunicación autenticada entre componentes, permisos por rol. Si cae el broker, el Outbox acumula; si cae Flota, Circuit Breaker; si cae la telemetría, última posición conocida | [seguridad.md](../calidad/seguridad.md), [requisitos.md](../calidad/requisitos.md), [ADR-006](../adr/ADR-006-circuit-breaker.md), [ADR-008](../adr/ADR-008-degradacion.md) |

## 5. Registro de decisiones (ADR)

| ADR | Decisión | Estado |
|---|---|---|
| [ADR-001](../adr/ADR-001-monolito-modular.md) | Monolito modular con límites por capacidad | Aceptado |
| [ADR-002](../adr/ADR-002-datos-por-servicio.md) | Cada servicio es dueño de sus datos | Aceptado |
| [ADR-003](../adr/ADR-003-outbox.md) | Outbox transaccional y consumidores idempotentes | Aceptado |
| [ADR-004](../adr/ADR-004-reserva-sincrona-fefo.md) | Reserva síncrona; FEFO en Inventario | Aceptado |
| [ADR-005](../adr/ADR-005-cqrs-dashboard.md) | Dashboard sobre proyección de lectura (CQRS) | Aceptado |
| [ADR-006](../adr/ADR-006-circuit-breaker.md) | Circuit Breaker y reintento idempotente hacia Flota y transportistas | Aceptado |
| [ADR-007](../adr/ADR-007-strategy-politicas.md) | Strategy para políticas de reposición y selección de lotes | Aceptado |
| [ADR-008](../adr/ADR-008-degradacion.md) | Comportamiento degradado si cae el broker o la telemetría | Aceptado |
| [ADR-009](../adr/ADR-009-versionamiento.md) | Política de versionamiento de artefactos | Aceptado |

## 6. Otros artefactos de arquitectura

[Límites y mapa de contextos](limites.md) · [Propiedad de datos](propiedad-datos.md) · [Flujos A, B y C](flujos.md) · [Estados](estados.md) · [Analítica](analitica.md) · [Matriz de interacciones](../interacciones/matriz.md)
