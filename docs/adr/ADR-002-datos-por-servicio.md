# ADR-002 — Cada servicio es dueño de sus datos

| Campo | Valor |
|---|---|
| Estado | Aceptado |
| Fecha | 2026-11-27 |
| Rol responsable | Sebastián Granja (Líder de arquitectura) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Historias relacionadas | HA-09, HU-15 |
| Diagramas afectados | c4-contenedores, entidades-por-capacidad |

## Contexto

La regla del enunciado es que los datos no se modifiquen directamente desde otro servicio. Si Fulfillment pudiera escribir saldos o Reposición cambiar reservas, nadie sería responsable de que el stock sea correcto.

## Opciones consideradas

| Opción | A favor | En contra |
|---|---|---|
| A. Una base compartida con todas las tablas | Consultas cruzadas fáciles | Cualquier módulo puede escribir datos ajenos; cambios de esquema afectan a todos |
| B. Un servidor por servicio | Aislamiento total | Costo de infraestructura alto para el MVP |
| C. Base lógica por servicio: esquema y usuario propios, aunque compartan servidor | Aislamiento por permisos con bajo costo | Los reportes cruzados se hacen por hechos o por la proyección, no por joins |

## Decisión

Opción C. Cada capacidad tiene su esquema y un usuario que solo puede acceder a ese esquema. Las relaciones entre capacidades se hacen por identificador (p. ej. el pedido guarda el ID de la reserva), nunca por clave foránea compartida. Cada dato tiene un único escritor ([propiedad-datos.md](../arquitectura/propiedad-datos.md)).

## Consecuencias

- **Positivas:** responsabilidad clara por cada dato; un cambio de esquema interno no afecta a otras capacidades (QS-MAN-03); separar un servicio no requiere migrar tablas compartidas.
- **Negativas:** datos repetidos (copias en proyección y Lakehouse); consistencia eventual entre capacidades; consultas que cruzan capacidades necesitan la proyección.
