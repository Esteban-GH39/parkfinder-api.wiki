### HU-06 — Reserva de un cupo con retención temporal
*(RF-05)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-06 |
| **Usuario** | Cliente |
| **Nombre historia** | Reserva de un cupo con retención temporal |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Alto |
| **Puntos estimados** | 8 |
| **Iteración asignada** | 4 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero seleccionar un parqueadero, fecha y hora de llegada para reservar un cupo, con la garantía de que el sistema lo retiene temporalmente mientras completo el pago.
 
**Validación:**
- El sistema valida disponibilidad para el horario solicitado antes de continuar al pago.
- Si hay disponibilidad, el cupo queda retenido temporalmente durante el proceso de pago.
- Si no hay disponibilidad, se informa al cliente y no se genera retención.
**Implementación actual:** Reserva de cupos de carro y de moto en una sola reserva, con retención temporal configurable (`parkfinder.reserva.retencion-minutos`, 10 min) y validación de horario.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende de HU-04 (disponibilidad) y del catálogo de parqueaderos (HU-18); riesgo alto por el manejo de concurrencia de la retención temporal, se recomienda spike técnico previo.