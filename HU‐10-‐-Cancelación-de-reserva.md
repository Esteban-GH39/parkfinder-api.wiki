### HU-10 — Cancelación de reserva
*(RF-08)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-10 |
| **Usuario** | Cliente |
| **Nombre historia** | Cancelación de reserva |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 5 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero cancelar una reserva confirmada antes del tiempo límite establecido para liberar el cupo cuando ya no lo necesite.
 
**Validación:**
- Si la solicitud de cancelación se hace antes del límite de tiempo, la reserva se cancela y el cupo se libera.
- Si se supera el límite de tiempo, el sistema impide la cancelación y lo informa al cliente.
**Implementación actual:** `POST /reservas/{id}/cancelar`, permitido hasta N minutos antes de la llegada (`parkfinder.reserva.cancelacion-minutos-antes`, 60). Devuelve el costo a la billetera (HU-30).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
El "tiempo límite" es un parámetro negociable/configurable, no un valor fijo en el código; testeable con casos antes/después del límite.