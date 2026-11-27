# ADR-001 — Monolito modular con límites por capacidad

| Campo | Valor |
|---|---|
| Estado | Aceptado |
| Fecha | 2026-11-27 |
| Rol responsable | Sebastián Granja (Líder de arquitectura) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Historias relacionadas | HA-04, HA-07 |
| Diagramas afectados | c4-contenedores, mapa-contextos |

## Contexto

Smart Inventory debe poder evolucionar hacia microservicios, pero el MVP lo construirá un equipo pequeño. Separar todo desde el inicio agrega red, despliegues y fallos parciales que el equipo no necesita todavía. No separar nada genera un sistema acoplado imposible de dividir después.

## Opciones consideradas

| Opción | A favor | En contra |
|---|---|---|
| A. Microservicios desde el inicio (7 servicios) | Escalado y despliegue independientes | Costo operativo alto; fallos de red entre capacidades que hoy se llaman mucho (Inventario–Fulfillment) |
| B. Monolito tradicional en capas | Simple de construir | Las capacidades comparten tablas; separar después obliga a reescribir |
| C. Monolito modular con límites por capacidad, separando solo lo que ya lo necesita | Simple de operar; límites listos para separar | Exige disciplina: los módulos no pueden saltarse los puertos |

## Decisión

Opción C. Catálogo, Inventario, Reposición, Fulfillment y la capa de aplicación conviven en un despliegue, cada uno como módulo con puertos y esquema propios. Flota con el Gateway de telemetría, la proyección de lectura y el Lakehouse se despliegan aparte desde el inicio, porque ya tienen señales para separarse (ver [limites.md](../arquitectura/limites.md) §3).

## Consecuencias

- **Positivas:** un solo despliegue para el núcleo del MVP; las interacciones entre módulos son locales y rápidas; cada módulo puede extraerse cambiando solo sus adaptadores (P1, puertos y adaptadores).
- **Negativas:** un error grave en un módulo puede afectar al despliegue completo; el núcleo escala como un todo hasta que se separe Inventario; hay que vigilar que nadie acceda a tablas de otro módulo.
