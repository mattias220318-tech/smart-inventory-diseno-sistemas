# ADR-005 — Dashboard sobre proyección de lectura (CQRS) con consistencia eventual

| Campo | Valor |
|---|---|
| Estado | Aceptado |
| Fecha | 2026-11-27 |
| Rol responsable | Sebastián Granja (Líder de arquitectura) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Historias relacionadas | HU-12, HU-13 |
| Diagramas afectados | c4-contenedores, flujo-a-secuencia, flujo-b-secuencia |

## Contexto

El dashboard combina datos de Inventario, Reposición, Fulfillment y Flota y lo usan hasta 150 personas a la vez. El enunciado exige que no sea fuente de verdad y que informe cuando una vista puede tener consistencia eventual.

## Opciones consideradas

| Opción | A favor | En contra |
|---|---|---|
| A. La capa de aplicación consulta cada servicio en cada carga | Datos siempre actuales | Lento; carga las bases operativas; el dashboard cae si cae cualquier servicio |
| B. El dashboard lee directamente las bases de cada servicio | Rápido de construir | Viola ADR-002; tentación de escribir desde el dashboard |
| C. Proyección de lectura alimentada por hechos (CQRS) | Lectura rápida y escalable; el dashboard no toca las bases operativas | Consistencia eventual; datos duplicados |

## Decisión

Opción C. La proyección se actualiza con los hechos del broker. Cada dato muestra "actualizado hace N s"; si N supera 15 s, aparece un aviso visible. Las acciones (aprobar, reservar) las ejecuta siempre la capacidad dueña, que vuelve a validar con su dato autorizado.

## Consecuencias

- **Positivas:** el dashboard escala con réplicas sin afectar a Inventario (QS-ESC-03); si cae un servicio, el dashboard sigue mostrando la última información con su antigüedad.
- **Negativas:** el 95 % de los cambios se ve en < 5 s, no al instante (QS-REN-03); hay que poder reconstruir la proyección desde el broker si se corrompe.
