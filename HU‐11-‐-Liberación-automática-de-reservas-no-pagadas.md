### HU-11 — Liberación automática de reservas no pagadas
*(RF-09)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-11 |
| **Usuario** | Cliente |
| **Nombre historia** | Liberación automática de reservas no pagadas |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 5 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como sistema quiero cancelar automáticamente las reservas que quedan pendientes de pago por más del tiempo máximo permitido para liberar el cupo retenido y que otros clientes puedan reservarlo.
 
**Validación:**
- Si una reserva supera el tiempo máximo de pago pendiente, se cancela automáticamente.
- El cupo retenido por esa reserva vuelve a estar disponible.
**Implementación actual:** Job programado (`LiberacionReservasJob`, cada 30 s) que libera las retenciones vencidas y devuelve el cupo.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Requiere un proceso/job programado; el tiempo máximo es un parámetro negociable y el resultado es verificable automatizando la espera en pruebas.