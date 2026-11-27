# ADR-007 — Strategy para políticas de reposición y de selección de lotes

| Campo | Valor |
|---|---|
| Estado | Aceptado |
| Fecha | 2026-11-27 |
| Rol responsable | Sebastián Granja (Líder de arquitectura) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Historias relacionadas | HU-06, HU-08 |
| Diagramas afectados | c4-componentes-inventario, solid-clases |

## Contexto

La regla de selección de lotes (FEFO hoy, FIFO para productos sin vencimiento) y la de reposición (punto de reorden hoy, demanda estacional mañana) cambian por decisión de negocio. Si están escritas dentro del flujo, cada cambio arriesga la reserva o la sugerencia.

## Opciones consideradas

| Opción | A favor | En contra |
|---|---|---|
| A. Condicionales dentro del flujo (`si categoría = …`) | Rápido al inicio | Cada política nueva modifica el flujo principal |
| B. Reglas configurables en tablas | Cambios sin programar | Difícil de validar; reglas complejas no caben en una tabla |
| C. Strategy: una interfaz por tipo de política y una clase por política | Políticas nuevas sin tocar el flujo | Más clases; hay que documentar qué política aplica a cada categoría |

## Decisión

Opción C. `PoliticaSeleccionLote` (Inventario) y `PoliticaReposicion` (Reposición). La política se elige por la categoría del producto. FEFO y punto de reorden son las políticas por defecto.

## Consecuencias

- **Positivas:** agregar una política = 1 clase nueva, 0 cambios en el flujo (QS-MAN-01); evidencia del principio abierto/cerrado.
- **Negativas:** más piezas que entender; hay que decidir y registrar la política de cada categoría.
