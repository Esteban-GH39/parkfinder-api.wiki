### HU-22 — Visualización de reservas en tiempo real (administrador)
*(RF-16)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-22 |
| **Usuario** | Administrador |
| **Nombre historia** | Visualización de reservas en tiempo real |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Alto |
| **Puntos estimados** | 8 |
| **Iteración asignada** | 5 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como administrador quiero ver las nuevas reservas confirmadas de mi parqueadero a medida que se generan, sin tener que actualizar manualmente la pantalla, para anticipar la llegada de clientes.
 
**Validación:**
- Las reservas confirmadas aparecen en el panel del administrador sin recargar manualmente la página.
- La actualización ocurre a medida que se generan nuevas reservas confirmadas.
**Implementación actual:** El panel del dueño consulta las reservas cada 5 s sin recargar manualmente. Se resolvió con consulta periódica, no con websockets.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende del flujo de confirmación de reserva del cliente (HU-08); riesgo alto por requerir un mecanismo de actualización en tiempo real (websockets/polling).