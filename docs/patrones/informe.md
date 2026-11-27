# Informe de patrones

| Campo | Valor |
|---|---|
| Historia | HA-14 |
| Rol responsable | Mattias Carvajal |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

Se justifican **6 patrones** (el mínimo es 4). Cada uno resuelve un problema concreto de Smart Inventory y declara sus costos y límites.

## Resumen

| # | Patrón | Problema que resuelve | Dónde vive | ADR |
|---|---|---|---|---|
| P1 | Puertos y adaptadores | El dominio quedaría atado a la base de datos y a integraciones externas | Todas las capacidades; detallado en Inventario (C4 nivel 3) | ADR-001 |
| P2 | Outbox + consumidores idempotentes | El cambio de saldo y su notificación podrían quedar separados | Inventario → broker → Reposición, proyección, Lakehouse | ADR-003 |
| P3 | CQRS / proyección de lectura | El dashboard cargaría las bases operativas | Proyección de lectura del dashboard | ADR-005 |
| P4 | State | Transiciones inválidas de pedido, reserva y orden de compra | Fulfillment, Inventario, Reposición | HA-10 |
| P5 | Strategy | Las reglas FEFO y de reposición cambian según el negocio | Inventario (AsignadorLotes), Reposición (CalculadoraReposicion) | ADR-007 |
| P6 | Circuit Breaker + reintento idempotente | Flota o transportistas inestables bloquean pedidos | Fulfillment → Flota; Flota → transportistas | ADR-006 |

---

## P1. Puertos y adaptadores (arquitectura hexagonal)

- **Problema.** Inventario necesita guardar saldos, publicar hechos y validar SKU contra Catálogo. Si el dominio llama directamente a la base o a Catálogo, cada cambio de infraestructura toca las reglas de negocio, y separar el monolito en microservicios (ADR-001) obligaría a reescribirlas.
- **Ubicación.** Todas las capacidades. Detallado en `c4-componentes-inventario.puml`: puertos de entrada (ConsultaExistencias, ReservaStock, RegistroMovimientos, AjusteStock), puertos de salida (RepositorioLotes, PublicadorEventos, ConsultaCatalogo) y sus adaptadores. Flujos A y C.
- **Cómo funciona aquí.** El dominio define interfaces (puertos). Los adaptadores las implementan: uno guarda en la base de Inventario, otro escribe en el Outbox, otro consulta a Catálogo. Al pasar a microservicios solo cambia el adaptador de Catálogo (de llamada interna a llamada remota).
- **Beneficios.** Dominio independiente de la tecnología; límites de integración explícitos; facilita la separación futura en servicios.
- **Costos.** Más interfaces y clases; una capa de indirección que el equipo debe entender.
- **Límites (cuándo no usarlo).** En módulos casi sin lógica, como el mantenimiento simple del catálogo, basta una estructura más directa.
- **Alternativa descartada.** Capas clásicas (presentación → negocio → datos): el negocio termina dependiendo de la capa de datos.
- **ADR.** ADR-001.

```plantuml
@startuml
interface RepositorioLotes
interface PublicadorEventos
class ServicioReservas
class AdaptadorRepositorio
class AdaptadorOutbox
ServicioReservas --> RepositorioLotes
ServicioReservas --> PublicadorEventos
AdaptadorRepositorio ..|> RepositorioLotes
AdaptadorOutbox ..|> PublicadorEventos
@enduml
```

## P2. Outbox con consumidores idempotentes

- **Problema.** En el Flujo A, Inventario guarda el movimiento y debe avisar a Reposición, a la proyección y al Lakehouse. Si guarda y después publica, una caída entre ambos pasos deja un saldo cambiado que nadie conoce (o un aviso de algo que no se guardó).
- **Ubicación.** Inventario (AdaptadorOutbox + Relay), broker de eventos; consumidores: Reposición, proyección de lectura, Lakehouse. Flujos A, B y C.
- **Cómo funciona aquí.** El movimiento, el saldo y el evento se guardan en la **misma transacción local**, el evento en una tabla Outbox de la base de Inventario. Un relay lee el Outbox y publica al broker. Como puede publicar dos veces, cada hecho lleva un identificador único y los consumidores ignoran los repetidos.
- **Beneficios.** Ningún hecho se pierde, aunque caiga el broker (QS-DIS-01); Inventario sigue operando sin broker.
- **Costos.** Un componente más (relay); los consumidores deben recordar qué hechos ya procesaron; los eventos llegan con algunos segundos de retraso.
- **Límites.** No sirve cuando el que llama necesita respuesta inmediata: la reserva es síncrona (ADR-004). Tampoco ordena hechos entre capacidades distintas.
- **Alternativa descartada.** Transacción distribuida entre base y broker: compleja, lenta y acopla la disponibilidad de Inventario al broker.
- **ADR.** ADR-003, ADR-008.

```plantuml
@startuml
participant Inventario
database "Base Inventario\n(saldo + Outbox)" as db
participant Relay
queue Broker
participant Reposicion
group Transacción local
  Inventario -> db : movimiento + saldo + evento
end
Relay -> db : leer pendientes
Relay ->> Broker : publicar hecho
Broker ->> Reposicion : hecho (se ignora si ya se procesó)
@enduml
```

## P3. CQRS / proyección de lectura

- **Problema.** El dashboard combina datos de Inventario, Reposición, Fulfillment y Flota, y lo consultan hasta 150 personas a la vez. Si consulta directo las bases operativas, compite con las reservas y se vuelve tentador usarlo como fuente de verdad.
- **Ubicación.** Proyección de lectura entre el broker y la capa de aplicación (BFF). HU-12, HU-13; Flujos A, B y C.
- **Cómo funciona aquí.** Las escrituras van a la capacidad dueña. Los hechos que publican alimentan una vista optimizada para el dashboard. Cada dato de la vista lleva su hora de actualización ("actualizado hace N s").
- **Beneficios.** Lectura rápida y escalable (QS-ESC-03) sin cargar Inventario; el dashboard nunca es fuente.
- **Costos.** Consistencia eventual (QS-REN-03: 95 % en < 5 s); datos duplicados; hay que poder reconstruir la vista si se corrompe.
- **Límites.** No se usa para decidir: aprobar o reservar usa siempre la fuente autorizada (QS-CON-03).
- **Alternativa descartada.** Que el BFF consulte cada servicio en cada carga: más lento y acopla la disponibilidad del dashboard a todos los servicios.
- **ADR.** ADR-005.

```plantuml
@startuml
queue Broker
component "Proyección de lectura" as proy
component "Capa de aplicación (BFF)" as bff
component Inventario
Inventario ..> Broker : hechos
Broker ..> proy : actualiza
bff --> proy : consulta (lectura)
bff --> Inventario : acciones (escritura)
@enduml
```

## P4. State

- **Problema.** Pedido, Reserva y Orden de compra tienen ciclos de vida con reglas: no se despacha un pedido sin preparar, no se consume una reserva liberada, no se emite una orden rechazada. Con `if` repartidos por todo el código, esas reglas se rompen al agregar estados.
- **Ubicación.** Pedido (Fulfillment), Reserva (Inventario), Orden de compra (Reposición). Diagramas de estado de Ramsés (HA-10); Flujos B y C.
- **Cómo funciona aquí.** Cada estado es un objeto que sabe qué transiciones permite. La entidad delega en su estado actual; una transición inválida se rechaza en un solo lugar. Solo la capacidad dueña cambia el estado.
- **Beneficios.** Reglas de transición explícitas y en un sitio; agregar "Reserva parcial" no toca los demás estados.
- **Costos.** Una clase por estado; puede ser excesivo para entidades con 2 o 3 estados.
- **Límites.** No sirve para coordinar estados entre capacidades: Flota no cambia el estado del pedido, publica un hecho y Fulfillment decide.
- **Alternativa descartada.** Un campo "estado" con validaciones condicionales dispersas.
- **ADR.** Vinculado a HA-10 (sin ADR propio).

```plantuml
@startuml
class Reserva {
  estado: EstadoReserva
  confirmar()
  consumir()
  liberar()
}
interface EstadoReserva
Reserva --> EstadoReserva
EstadoReserva <|.. Solicitada
EstadoReserva <|.. Confirmada
EstadoReserva <|.. Consumida
EstadoReserva <|.. Liberada
EstadoReserva <|.. Rechazada
@enduml
```

## P5. Strategy

- **Problema.** La regla de selección de lotes (FEFO hoy; quizá FIFO para productos sin vencimiento) y la regla de reposición (punto de reorden hoy; demanda estacional mañana) cambian por decisión de negocio. Si están dentro del flujo principal, cada cambio lo pone en riesgo.
- **Ubicación.** Inventario: AsignadorLotes con PoliticaSeleccionLote (Flujo C). Reposición: CalculadoraReposicion con PoliticaReposicion (Flujo B).
- **Cómo funciona aquí.** El flujo recibe la política como una interfaz. La política se elige por categoría de producto (dato de Catálogo).
- **Beneficios.** Agregar una política no toca el flujo (QS-MAN-01); cada política se revisa por separado.
- **Costos.** Hay que decidir y documentar qué política aplica a cada categoría.
- **Límites.** Si la regla nunca va a variar, una interfaz extra es complejidad innecesaria.
- **Alternativa descartada.** Un `switch` por tipo de política dentro del flujo.
- **ADR.** ADR-007.

```plantuml
@startuml
interface PoliticaSeleccionLote {
  seleccionar(lotes, cantidad, fechaEntrega)
}
class AsignadorLotes
AsignadorLotes --> PoliticaSeleccionLote
PoliticaSeleccionLote <|.. PoliticaFEFO
PoliticaSeleccionLote <|.. PoliticaFIFO
@enduml
```

## P6. Circuit Breaker con reintento idempotente

- **Problema.** En el Flujo C, Fulfillment pide despacho a Flota, y Flota depende de transportistas externos. Si uno se cuelga, cada solicitud espera, se acumulan pedidos y la lentitud se contagia.
- **Ubicación.** Adaptador de Fulfillment hacia Flota; adaptadores de Flota hacia transportistas y plataforma AMR.
- **Cómo funciona aquí.** Tras 5 fallos seguidos o ≥ 50 % de fallos en 30 s, el circuito se abre y se deja de llamar por un tiempo. Mientras tanto el pedido queda en "Despacho solicitado". Luego se prueba una llamada; si funciona, el circuito se cierra. Los reintentos llevan el mismo identificador de solicitud para no crear dos despachos.
- **Beneficios.** La bodega sigue reservando y preparando aunque Flota falle (QS-DIS-03).
- **Costos.** Hay que definir umbrales y tiempos; los pedidos se demoran mientras el circuito está abierto.
- **Límites.** No reintentar operaciones que no sean idempotentes; no usarlo en llamadas internas a Inventario dentro de una misma transacción.
- **Alternativa descartada.** Reintentos ilimitados sin circuito: multiplican la carga sobre una dependencia que ya está fallando.
- **ADR.** ADR-006.

```plantuml
@startuml
[*] --> Cerrado
Cerrado --> Abierto : 5 fallos seguidos\no >= 50 % en 30 s
Abierto --> SemiAbierto : pasa el tiempo de espera
SemiAbierto --> Cerrado : llamada de prueba exitosa
SemiAbierto --> Abierto : llamada de prueba falla
@enduml
```

## Lista de verificación

- [x] 6 patrones (mínimo 4).
- [x] Cada uno con problema, ubicación (componente y flujo), funcionamiento, beneficios, costos, límites, alternativa descartada y ADR.
- [x] Cada uno con un diagrama pequeño.
- [x] Cada patrón ubicado en un componente del C4 (ver [revisión integral](../trazabilidad/revision-integral.md)).
- [x] Los estados de P4 coinciden con [estados.md](../arquitectura/estados.md).

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 0.1 | 2026-11-24 | Primera versión | HA-14 |
| 1.0 | 2026-11-27 | Encabezado común, nombres alineados con el glosario y el C4 nivel 2 | HA-20 |
