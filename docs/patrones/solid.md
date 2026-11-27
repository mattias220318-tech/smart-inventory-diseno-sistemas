# Evidencia SOLID

| Campo | Valor |
|---|---|
| Historia | HA-15 |
| Rol responsable | Mattias Carvajal |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |
| Diagrama | `docs/diagramas/solid-clases.puml` |

Cada principio se muestra en una clase o interfaz concreta del diagrama, con pseudocódigo corto (ilustrativo, no es implementación), lo que se violaría sin él y el cambio futuro que facilita.

![Diagrama de clases SOLID](../diagramas/solid-clases.svg)

## Resumen

| Principio | Dónde se ve | Cambio futuro que facilita |
|---|---|---|
| S — Responsabilidad única | CalculadoraReposicion (Reposición) separada de ServicioMovimientos (Inventario) | Cambiar la fórmula de reposición sin tocar el registro de stock |
| O — Abierto/cerrado | PoliticaSeleccionLote y PoliticaReposicion | Agregar FIFO o una política estacional sin modificar el flujo |
| L — Sustitución de Liskov | AdaptadorTransportista y sus implementaciones | Cambiar o sumar transportistas sin romper Flota |
| I — Segregación de interfaces | ConsultaExistencias, ReservaStock, AjusteStock, RegistroMovimientos | Dar a cada consumidor solo lo que usa; proteger el ajuste |
| D — Inversión de dependencias | ServicioReservas depende de RepositorioLotes y PublicadorEventos | Cambiar base de datos o broker, o separar en microservicios, sin tocar el dominio |

---

## S — Responsabilidad única

**Dónde.** `CalculadoraReposicion` (Reposición) solo calcula sugerencias. `ServicioMovimientos` (Inventario) solo registra movimientos y saldos. Se comunican por el hecho "Saldo cambiado".

```text
ServicioMovimientos.registrarRecepcion(recepcion):
    validar(recepcion)
    repositorio.guardarMovimientoYSaldo(recepcion)
    publicador.registrar("Saldo cambiado", recepcion.sku)
    // no calcula reposición

ConsumidorCambioSaldo.alRecibir(hecho):
    sugerencia = calculadora.calcular(hecho.sku)
    si sugerencia necesaria: servicioSugerencias.crear(sugerencia)
```

**Sin el principio.** Registrar una recepción también calcularía la reposición: un cambio en la fórmula de compras podría romper la recepción, y dos equipos tocarían la misma clase.
**Cambio futuro.** Reposición puede cambiar su fórmula (agregar stock de seguridad o lead time variable) sin revisar ni volver a validar el Flujo A.

## O — Abierto/cerrado

**Dónde.** `AsignadorLotes` usa la interfaz `PoliticaSeleccionLote`; `CalculadoraReposicion` usa `PoliticaReposicion`.

```text
interfaz PoliticaSeleccionLote:
    seleccionar(lotes, cantidad, fechaEntrega) -> asignaciones

PoliticaFEFO.seleccionar(lotes, cantidad, fechaEntrega):
    elegibles = lotes sin vencer y que vencen después de fechaEntrega
    ordenar elegibles por vencimiento ascendente, luego por fecha de recepción
    tomar de cada lote hasta completar cantidad

AsignadorLotes.asignar(solicitud):
    politica = politicaPara(solicitud.categoria)   // FEFO por defecto
    return politica.seleccionar(lotesDe(solicitud.sku), solicitud.cantidad, solicitud.fechaEntrega)
```

**Sin el principio.** Un `si categoria == ... entonces ... sino ...` dentro de `ServicioReservas`: cada política nueva modifica y arriesga el flujo de reserva.
**Cambio futuro.** Agregar `PoliticaFIFO` para productos sin vencimiento o `PoliticaEstacional` en Reposición es **crear una clase nueva**; el flujo queda cerrado a cambios (QS-MAN-01).

## L — Sustitución de Liskov

**Dónde.** `ServicioDespacho` (Flota) usa `AdaptadorTransportista`; `AdaptadorTransportistaA`, `AdaptadorTransportistaB` y `AdaptadorPlataformaAMR` lo implementan.

```text
interfaz AdaptadorTransportista:
    solicitarRecogida(despacho) -> confirmacion   // contrato: misma solicitud = mismo resultado
    consultarEstado(idDespacho) -> estado          // estados normalizados: Asignado, EnRuta, Entregado

ServicioDespacho.despachar(despacho):
    adaptador = adaptadorPara(despacho.tipo)
    confirmacion = adaptador.solicitarRecogida(despacho)
    publicar("Despacho asignado", confirmacion)
```

**Contrato que todo adaptador cumple:** acepta la misma solicitud repetida sin crear dos recogidas (idempotente), devuelve los estados normalizados de Flota (no los propios del transportista) y señala errores de la misma forma.
**Sin el principio.** Un adaptador que devuelve otros estados o lanza errores distintos obliga a `ServicioDespacho` a preguntar "¿qué transportista es?", y el cambio de proveedor rompe Flota.
**Cambio futuro.** Contratar un transportista nuevo es escribir un adaptador; Flota y Fulfillment no cambian (QS-MAN-02).

## I — Segregación de interfaces

**Dónde.** Inventario expone cuatro puertos de entrada en lugar de una interfaz "ServicioInventario" con todo.

```text
interfaz ConsultaExistencias:   saldoPorUbicacion(sku, ubicacion), historialLote(lote)
interfaz ReservaStock:          reservar(solicitud), consumir(idReserva), liberar(idReserva, motivo)
interfaz AjusteStock:           ajustar(lote, cantidad, motivo)
interfaz RegistroMovimientos:   registrarRecepcion(recepcion), registrarTransferencia(transferencia)

// Fulfillment solo conoce ReservaStock.
// El dashboard (vía BFF) conoce ConsultaExistencias, RegistroMovimientos y AjusteStock según el rol.
```

**Sin el principio.** Fulfillment dependería también de `ajustar()`, que no usa; cualquier cambio en ajustes lo obligaría a revisarse, y sería más fácil exponer por error una operación sensible.
**Cambio futuro.** Se puede endurecer la seguridad de `AjusteStock` (doble aprobación, HU-15) o separar consulta y reserva en servicios distintos sin afectar a quienes solo consultan.

## D — Inversión de dependencias

**Dónde.** `ServicioReservas` depende de los puertos `RepositorioLotes` y `PublicadorEventos`; `AdaptadorRepositorio` y `AdaptadorOutbox` los implementan.

```text
ServicioReservas(repositorio: RepositorioLotes, publicador: PublicadorEventos, asignador: AsignadorLotes)

ServicioReservas.reservar(solicitud):
    en una transacción:
        lotes = repositorio.lotesDisponibles(solicitud.sku)
        asignaciones = asignador.asignar(solicitud, lotes)
        repositorio.guardarReserva(asignaciones)
        publicador.registrar("Stock reservado", asignaciones)
    return confirmacion(asignaciones)
```

**Sin el principio.** `ServicioReservas` crearía directamente un cliente de base de datos concreto y un cliente del broker; cambiar de motor o probar sin broker obligaría a modificar el dominio.
**Cambio futuro.** Cambiar la base o el broker, o separar Inventario en un microservicio (ADR-001), solo cambia adaptadores.

## Lista de verificación

- [x] Diagrama de clases con interfaces de Inventario y Reposición (más Flota para L).
- [x] Los 5 principios con ubicación, pseudocódigo, violación y cambio futuro.
- [x] Pseudocódigo corto e ilustrativo (sin implementación ni pruebas).
- [x] Nombres verificados contra el glosario del README.
- [x] Las clases coinciden con el C4 nivel 3 de Inventario.

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 0.1 | 2026-11-24 | Primera versión | HA-15 |
| 1.0 | 2026-11-27 | Encabezado común, nombres alineados con el glosario y el C4 nivel 2 | HA-20 |
