# Seguridad — identidad, roles y permisos

| Campo | Valor |
|---|---|
| Historia | HU-15 |
| Rol responsable | Mattias Carvajal |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |
| Relacionado | HA-13 (escenarios QS-SEG), ADR-002 |

La identidad se centraliza en un **proveedor de identidad externo**: Smart Inventory no guarda contraseñas. Cada capacidad decide qué permite según el rol que viene con la identidad del usuario, y las operaciones sensibles exigen motivo y quedan auditadas.

## 1. Roles

| Rol | Quién es | Alcance |
|---|---|---|
| Operador de recepción | Registra lo que llega al muelle de recepción | Inventario (recepciones) |
| Preparador | Hace el picking | Fulfillment (tareas de preparación) |
| Supervisor de bodega | Responde por la exactitud del stock | Inventario (transferencias y ajustes) |
| Planificador de compras | Revisa alertas y sugerencias | Reposición |
| Aprobador de compras | Autoriza las órdenes de compra | Reposición (aprobación) |
| Coordinador de despacho | Gestiona pedidos, muelles y vehículos | Fulfillment y Flota |
| Gerente de operaciones | Supervisa indicadores | Solo lectura en todo el sistema |
| Administrador | Mantiene catálogo, usuarios y roles | Catálogo y asignación de roles |

## 2. Matriz de permisos (rol × operación)

✔ = permitido · ✔* = permitido con condición · — = no permitido

| Operación | Operador recepción | Preparador | Supervisor bodega | Planificador | Aprobador | Coordinador despacho | Gerente | Administrador |
|---|---|---|---|---|---|---|---|---|
| Ver dashboard | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| Consultar existencias | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | — |
| Registrar recepción | ✔ | — | ✔ | — | — | — | — | — |
| Transferir entre ubicaciones | — | — | ✔ | — | — | — | — | — |
| Ajustar stock | — | — | ✔* (con motivo) | — | — | — | — | — |
| Crear / editar sugerencia de reposición | — | — | — | ✔ | — | — | — | — |
| Aprobar orden de compra | — | — | — | ✔* (≤ USD 2.000 y no la suya) | ✔ | — | — | — |
| Reservar stock para un pedido | — | — | — | — | — | ✔ | — | — |
| Confirmar preparación | — | ✔ | ✔ | — | — | — | — | — |
| Asignar muelle / vehículo | — | — | — | — | — | ✔ | — | — |
| Administrar catálogo y ubicaciones | — | — | — | — | — | — | — | ✔ |
| Asignar roles a usuarios | — | — | — | — | — | — | — | ✔ |

[SUPUESTO] El límite de USD 2.000 lo debe validar Briana junto con las reglas del Flujo B.

## 3. Operaciones sensibles

| Operación | Por qué es sensible | Control |
|---|---|---|
| Ajuste de stock | Cambia el saldo sin un movimiento físico que lo respalde; es la vía típica para ocultar pérdidas. | Motivo obligatorio de una lista cerrada (merma, daño, conteo, vencimiento) más un comentario. Se registra quién, cuándo, lote, cantidad anterior y nueva. Un ajuste mayor a 50 unidades o 5 % del lote requiere segundo supervisor. [SUPUESTO] |
| Aprobación de orden de compra | Compromete dinero de la empresa. | Separación de funciones: quien crea o edita la sugerencia no la aprueba por encima de USD 2.000. Queda registrado quién aprobó, cuándo y el monto. |
| Asignación de roles | Quien asigna roles puede darse cualquier permiso. | Solo el administrador; el administrador no ejecuta operaciones de bodega ni compras. Cada cambio de rol queda auditado. |
| Liberar o cancelar reservas | Puede dejar pedidos sin stock. | Solo coordinador de despacho; motivo obligatorio. |

**Registro de auditoría:** lo mantiene cada capacidad dueña de la operación, no se modifica ni se borra, y lo consulta el gerente o un auditor. Se conserva al menos 24 meses. [SUPUESTO]

## 4. Comunicación entre componentes

- **Toda interacción entre componentes es autenticada**: cada capacidad tiene su propia identidad de servicio y solo acepta llamadas de quienes la necesitan según la matriz de interacciones (por ejemplo, Inventario acepta reservas solo de Fulfillment).
- **Mínimo privilegio en datos**: cada capacidad accede solo a su esquema (ADR-002). La proyección de lectura y el Lakehouse reciben hechos; nadie les concede escritura sobre servicios operativos.
- **La acción la autoriza la capacidad dueña**, no el dashboard: aunque la capa de aplicación muestre un botón, Reposición vuelve a verificar el rol antes de aprobar.
- **Integraciones externas** (ERP, transportistas, plataforma AMR) entran por adaptadores con credenciales propias y revocables.

## 5. Secretos

- Ninguna contraseña, clave o token se guarda en el repositorio; el `.gitignore` de José excluye archivos de configuración local.
- Los diagramas y documentos usan nombres genéricos ("credencial del transportista"), nunca valores.
- Se revisa en cada Sprint Review que no haya secretos en el historial.

## Lista de verificación

- [x] Identidad centralizada en proveedor externo.
- [x] 8 roles definidos.
- [x] Matriz rol × operación con las 7 operaciones pedidas (y más).
- [x] Ajuste y aprobación con motivo, auditoría y separación de funciones.
- [x] Comunicación autenticada y secretos fuera del repositorio.
- [ ] Monto de aprobación y umbrales de ajuste marcados [SUPUESTO], pendientes de validar con operaciones.

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 0.1 | 2026-11-24 | Primera versión | HU-15 |
| 1.0 | 2026-11-27 | Encabezado común, nombres alineados con el glosario y el C4 nivel 2 | HA-20 |
