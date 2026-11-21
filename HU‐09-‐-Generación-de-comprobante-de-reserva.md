### HU-09 — Generación de comprobante de reserva
*(RF-07)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-09 |
| **Usuario** | Cliente |
| **Nombre historia** | Generación de comprobante de reserva |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 4 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero recibir un comprobante cuando mi pago sea aprobado para tener constancia de mi reserva.
 
**Validación:**
- El comprobante se genera únicamente cuando el pago fue aprobado.
- El comprobante incluye como mínimo: reserva, parqueadero, fecha y hora, valor pagado, medio de pago y estado de la transacción.
**Implementación actual:** `GET /comprobante/{id}` con reserva, parqueadero, fecha y hora, valor, medio de pago y estado.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Historia pequeña y testeable por checklist de campos obligatorios del comprobante.