# Prototipo navegable de Smart Inventory

Abrir en el navegador: https://mattias220318-tech.github.io/smart-inventory-diseno-sistemas/prototipo/

Es una sola página web (sin instalación) que pone a funcionar el diseño con datos de ejemplo en memoria. No es el sistema en producción ni se conecta a servicios reales.

## Qué representa

| Módulo del código | Capacidad del diseño (C4 nivel 2) | Datos que posee |
|---|---|---|
| `Catalogo` | Catálogo y ubicaciones | SKU, ubicaciones |
| `Inventario` | Inventario (con Outbox) | Lotes, saldos, movimientos, reservas |
| `Reposicion` | Reposición y compras (con Outbox) | Mínimos, alertas, sugerencias, órdenes de compra |
| `Fulfillment` | Pedidos y fulfillment (con Outbox y Circuit Breaker hacia Flota) | Pedidos |
| `Flota` | Flota y operación (con Outbox) | AMR, muelles, despachos |
| `Broker` | Broker de eventos | Hechos publicados |
| `Proyeccion` | Proyección de lectura (CQRS) | Copia para el dashboard |

Ningún módulo modifica los datos de otro: se comunican por comandos y consultas síncronos o por hechos en el broker, como en la [matriz de interacciones](../docs/interacciones/matriz.md).

## Cómo usarlo

- Pestaña **Recorrido guiado** → "Reproducir recorrido automático": recorre recepción → stock → alerta → reposición, más la reserva FEFO y el despacho.
- Cambia el **rol** arriba para ver los permisos (HU-15); los intentos quedan en **Auditoría**.
- En **Arquitectura en vivo** puedes apagar el broker (el Outbox acumula y el dashboard avisa a los 15 s), activar hechos duplicados (los consumidores los ignoran) y apagar Flota (el Circuit Breaker se abre tras 5 fallos y reintenta solo).
- Con `?demo=1` en la dirección, el recorrido se reproduce al abrir la página.

![Captura del dashboard](captura-dashboard.png)
