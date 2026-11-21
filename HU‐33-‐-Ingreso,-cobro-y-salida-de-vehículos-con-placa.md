### HU-33 — Ingreso, cobro y salida de vehículos con placa
*(Nueva — RF-26)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-33 |
| **Usuario** | Administrador |
| **Nombre historia** | Ingreso, cobro y salida de vehículos con placa |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 8 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Javier |
| **Estado** | Hecha |
 
**Descripción:**
Como administrador quiero registrar el ingreso y la salida de cada vehículo con su placa y cobrar la estadía para controlar la ocupación real y los ingresos.
 
**Validación:**
- El dueño registra el ingreso de un vehículo con su placa, por reserva (con código) o directo.
- El sistema calcula el cobro de la estadía según las tarifas del parqueadero y registra la salida.
- El dueño ve los vehículos activos del parqueadero (`GET /estadias/parqueadero/{id}/activas`).
- Una vez registrada la salida, el cliente puede calificar el parqueadero (HU-13).
**Implementación actual:** Hecha (`/estadias/ingreso`, `/ingreso-reserva`, `/cobro` y `/salida`). Incluye parte de lo que cubre HU-21.