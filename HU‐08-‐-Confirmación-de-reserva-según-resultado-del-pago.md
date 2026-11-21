### HU-08 — Confirmación de reserva según resultado del pago
*(RF-07)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-08 |
| **Usuario** | Cliente |
| **Nombre historia** | Confirmación de reserva según resultado del pago |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 4 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero que mi reserva se confirme solo si el pago fue aprobado, y que el cupo se libere automáticamente si el pago fue rechazado, para no perder mi cupo por un cobro fallido.
 
**Validación:**
- Si la pasarela retorna pago aprobado, la reserva pasa a estado confirmada.
- Si la pasarela retorna pago rechazado, la reserva no se confirma.
- Ante pago rechazado, el cupo retenido vuelve a estar disponible para otros usuarios.
**Implementación actual:** La reserva se confirma solo con pago aprobado. Al agotarse los intentos de pago la reserva pasa a CANCELADA y el cupo se libera.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende directamente del resultado de HU-07; se separó del comprobante (HU-09) porque son dos entregables distintos (estado de la reserva vs. documento generado).