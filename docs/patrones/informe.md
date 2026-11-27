# Informe de patrones

| Campo | Valor |
|---|---|
| Historia | HA-14 |
| Rol responsable | Mattias Carvajal |
| Elaborado por | Mattias Carvajal |
| Revisión | Revisión integral HA-20 |
| Versión | 1.1 |
| Fecha | 2026-11-27 |

Se justifican **8 patrones** (el mínimo es 4). Cada uno resuelve un problema concreto de Smart Inventory y declara sus costos y límites.

## Resumen

| # | Patrón | Problema que resuelve | Dónde vive | ADR |
|---|---|---|---|---|
| P1 | Puertos y adaptadores | El dominio quedaría atado a la base de datos y a integraciones externas | Todas las capacidades; detallado en Inventario (C4 nivel 3) | ADR-001 |
| P2 | Outbox + consumidores idempotentes | El cambio de saldo y su notificación podrían quedar separados | Inventario → broker → Reposición, proyección, Lakehouse | ADR-003 |
| P3 | CQRS / proyección de lectura | El dashboard cargaría las bases operativas | Proyección de lectura del dashboard | ADR-005 |
| P4 | State | Transiciones inválidas de pedido, reserva y orden de compra | Fulfillment, Inventario, Reposición | HA-10 |
| P5 | Strategy | Las reglas FEFO y de reposición cambian según el negocio | Inventario (AsignadorLotes), Reposición (CalculadoraReposicion) | ADR-007 |
| P6 | Circuit Breaker + reintento idempotente | Flota o transportistas inestables bloquean pedidos | Fulfillment → Flota; Flota → transportistas | ADR-006 |
| P7 | Observer (publicador / suscriptor) | Inventario tendría que conocer y llamar a cada capacidad interesada en sus cambios | Broker de eventos: publicadores y suscriptores | ADR-003, ADR-005 |
| P8 | Command | Permisos, auditoría e idempotencia repetidos en cada acción del usuario | Capa de aplicación (despachador de comandos) | ADR-002, ADR-005 |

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

## P7. Observer (publicador / suscriptor)

- **Problema.** Cuando Inventario cambia un saldo, varias capacidades deben reaccionar: Reposición revisa el mínimo, la proyección actualiza el dashboard y el Lakehouse guarda el histórico. Si Inventario llamara a cada una, tendría que conocerlas a todas, y cada consumidor nuevo obligaría a modificar Inventario.
- **Ubicación.** Broker de eventos (C4 nivel 2). Publicadores: Inventario, Reposición, Fulfillment y Flota. Suscriptores: Reposición ("Saldo cambiado", "Recepción registrada"), Fulfillment ("Despacho completado"), proyección de lectura y Lakehouse (todos los hechos). Flujos A, B y C. En el [prototipo](../../prototipo/index.html), `Broker.subscribe`.
- **Cómo funciona aquí.** El publicador emite el hecho sin saber quién lo escucha. Cada suscriptor se registra para los tipos de hecho que le interesan y reacciona por su cuenta. En un sistema distribuido, Observer toma la forma de publicación/suscripción a través del broker; la entrega segura la da el Outbox (P2).
- **Beneficios.** Agregar un consumidor (por ejemplo, Analítica) no cambia a Inventario; el publicador no espera a los suscriptores.
- **Costos.** El recorrido de un hecho es más difícil de seguir; los suscriptores ven los datos con unos segundos de retraso (consistencia eventual).
- **Límites.** No sirve cuando el que llama necesita respuesta inmediata (la reserva es síncrona, ADR-004). Un suscriptor nunca escribe los datos del publicador: solo actualiza los suyos.
- **Alternativa descartada.** Que Inventario llame directamente a Reposición, a la proyección y al Lakehouse: acopla a Inventario con todos y su disponibilidad con la de ellos.
- **ADR.** ADR-003, ADR-005.

```plantuml
@startuml
interface Suscriptor {
  +alRecibir(hecho)
}
class Broker {
  +suscribir(tipo, suscriptor)
  +publicar(hecho)
}
class Inventario
class Reposicion
class ProyeccionLectura
class Lakehouse
Inventario --> Broker : publica "Saldo cambiado"
Broker o-- Suscriptor
Reposicion ..|> Suscriptor
ProyeccionLectura ..|> Suscriptor
Lakehouse ..|> Suscriptor
@enduml
```

## P8. Command

- **Problema.** Las acciones del usuario (registrar recepción, ajustar stock, aprobar una compra, reservar, confirmar picking, solicitar despacho) necesitan las mismas reglas: verificar identidad y rol, dejar auditoría de quién hizo qué, llevar un identificador único para reintentar sin duplicar y llegar a la capacidad dueña. Si cada pantalla lo resuelve a su manera, las reglas se repiten y la auditoría se olvida.
- **Ubicación.** Capa de aplicación (BFF). Cada acción es un objeto comando (`RegistrarRecepcion`, `AjustarStock`, `AprobarSugerencia`, `ReservarPedido`, `ConfirmarPicking`, `SolicitarDespacho`) con actor, datos e identificador. Un despachador de comandos verifica el permiso (HU-15), registra la auditoría y entrega el comando al manejador de la capacidad dueña. Flujos A, B y C. En el [prototipo](../../prototipo/index.html), `BusComandos`.
- **Cómo funciona aquí.** El dashboard no llama a los servicios: crea un comando y lo envía al despachador. El manejador de la capacidad dueña aplica las reglas de negocio. El resultado y el comando quedan en el historial.
- **Beneficios.** Permisos y auditoría en un solo lugar (QS-SEG-01 a 03); el identificador del comando permite reintentar sin duplicar; agregar una acción es agregar un comando y su manejador, sin tocar los demás (O de SOLID).
- **Costos.** Una clase por comando y un paso de indirección más.
- **Límites.** Las consultas no son comandos: van a la proyección (CQRS, P3). El comando no contiene reglas de negocio; esas viven en la capacidad dueña. Las operaciones con efecto físico no se "deshacen": se compensan con otro comando (por ejemplo, un ajuste).
- **Alternativa descartada.** Que cada botón del dashboard llame directamente al servicio: permisos y auditoría repartidos y fáciles de olvidar.
- **ADR.** ADR-002, ADR-005.

```plantuml
@startuml
interface Comando {
  +id
  +actor
  +datos
}
class BusComandos {
  +ejecutar(comando)
}
interface Manejador {
  +manejar(comando)
}
class RegistrarRecepcion
class AprobarSugerencia
class ManejadorInventario
class ManejadorReposicion
RegistrarRecepcion ..|> Comando
AprobarSugerencia ..|> Comando
BusComandos --> Manejador : verifica rol, audita y entrega
ManejadorInventario ..|> Manejador
ManejadorReposicion ..|> Manejador
@enduml
```

## Lista de verificación

- [x] 8 patrones (mínimo 4).
- [x] Cada uno con problema, ubicación (componente y flujo), funcionamiento, beneficios, costos, límites, alternativa descartada y ADR.
- [x] Cada uno con un diagrama pequeño.
- [x] Cada patrón ubicado en un componente del C4 (ver [revisión integral](../trazabilidad/revision-integral.md)).
- [x] Los estados de P4 coinciden con [estados.md](../arquitectura/estados.md).

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 0.1 | 2026-11-24 | Primera versión | HA-14 |
| 1.0 | 2026-11-27 | Encabezado común, nombres alineados con el glosario y el C4 nivel 2 | HA-20 |
| 1.1 | 2026-11-27 | Se agregan P7 Observer y P8 Command, ambos implementados en el prototipo | HA-14 |
