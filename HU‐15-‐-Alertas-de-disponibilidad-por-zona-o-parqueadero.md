### HU-15 — Alertas de disponibilidad por zona o parqueadero
*(RF-12)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-15 |
| **Usuario** | Cliente |
| **Nombre historia** | Alertas de disponibilidad por zona o parqueadero |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 7 |
| **Programador responsable** | Por asignar |
| **Estado** | Pendiente |
 
**Descripción:**
Como cliente quiero suscribirme a alertas de disponibilidad de un parqueadero o zona cuando no haya cupos, para enterarme apenas se libere uno sin tener que revisar constantemente.
 
**Validación:**
- El cliente puede solicitar una alerta para un parqueadero o zona sin disponibilidad actual.
- El sistema notifica al cliente cuando detecta disponibilidad en el parqueadero o zona solicitado.
**Implementación actual:** No implementada.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende de HU-04/HU-21 para detectar el cambio de disponibilidad que dispara la alerta.