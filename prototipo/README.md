# Prototipo navegable de Smart Inventory

**Abrir:** https://mattias220318-tech.github.io/smart-inventory-diseno-sistemas/prototipo/

Una sola página web, sin instalación, que pone a funcionar el diseño con datos de ejemplo en memoria. No es el sistema en producción ni se conecta a servicios reales; APIs, contratos de mensajes, pruebas y CI/CD quedan fuera, como pide el enunciado.

![Dashboard del prototipo](captura-dashboard.png)

## Qué representa

| Módulo del código | Capacidad del diseño (C4 nivel 2) | Datos que posee |
|---|---|---|
| `Catalogo` | Catálogo y ubicaciones | SKU, ubicaciones |
| `Inventario` (con Outbox) | Inventario | Lotes, saldos, movimientos, reservas, ajustes |
| `Reposicion` (con Outbox) | Reposición y compras | Mínimos, alertas, sugerencias, órdenes de compra |
| `Fulfillment` (con Outbox y Circuit Breaker) | Pedidos y fulfillment | Pedidos |
| `Flota` (con Outbox) | Flota y operación | AMR, muelles, camiones, despachos |
| `BusComandos` | Capa de aplicación (BFF) | Historial de comandos (auditoría) |
| `Broker` | Broker de eventos | Hechos publicados |
| `Proyeccion` | Proyección de lectura (CQRS) | Copia para el dashboard |
| `Lakehouse` | Analítica | Copia histórica de los hechos |

Ningún módulo modifica los datos de otro: se comunican por comandos, consultas síncronas o hechos en el broker, como en la [matriz de interacciones](../docs/interacciones/matriz.md).

## Patrones que se ven funcionando

| Patrón | Dónde verlo |
|---|---|
| P8 Command | Cada botón crea un `Comando`; el `BusComandos` verifica el rol, lo entrega a la capacidad dueña y lo registra en **Auditoría** |
| P7 Observer | El broker avisa a sus suscriptores; la pestaña **Patrones en vivo** lista quién observa qué hechos |
| P2 Outbox + idempotencia | Apaga el broker: los hechos esperan en el Outbox (círculos ámbar en el mapa). Activa duplicados: los suscriptores los ignoran |
| P3 CQRS | El dashboard solo lee la proyección y avisa si los datos tienen más de 15 s |
| P4 State | Los pedidos solo avanzan por transiciones válidas (Creado → En preparación → Preparado → Despacho solicitado → Despachado) |
| P5 Strategy | FEFO elige los lotes en Inventario; la pestaña **Pedidos** muestra qué lote se tomó y cuál se excluyó |
| P6 Circuit Breaker | Apaga Flota y solicita un despacho: tras 5 fallos el circuito se abre y luego reintenta solo, sin duplicar |

## Cómo usarlo

- **Recorrido guiado** → "Reproducir recorrido automático": recepción → stock → alerta → reposición, más la reserva FEFO y el despacho, cambiando de usuario en cada paso.
- **Usuario (rol)** arriba: cada persona tiene un rol (HU-15). Ejemplos: Diego (planificador) no puede aprobar compras de más de USD 2.000 y Carla sí; Lucía no puede aprobar su propio ajuste de más de 50 u y Pedro sí.
- **Avanzar 1 día**: las reservas con más de 24 h sin consumir se liberan y los lotes que vencen dejan de estar disponibles.
- **Inventario**: recepciones (con casos de SKU inexistente, lote vencido, ubicación llena y recepción repetida), transferencias, ajustes con motivo e historial por lote.
- **Analítica**: indicadores calculados solo con los hechos que guarda el Lakehouse.
- Con `?demo=1` en la dirección el recorrido empieza solo; con `?tab=arq` se abre la pestaña de patrones.

| Selección FEFO | Patrones en vivo |
|---|---|
| ![FEFO](captura-fefo.png) | ![Patrones](captura-patrones.png) |
