### HU-01 — Registro de cuenta de cliente

*(RF-01)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-01 |
| **Usuario** | Cliente |
| **Nombre historia** | Registro de cuenta de cliente |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 1 |
| **Programador responsable** | Esteban |
| **Estado** | ✅ Hecha |
 
**Descripción:**
Como cliente quiero crear una cuenta con nombre, correo electrónico y contraseña para poder acceder posteriormente a las funcionalidades de búsqueda, reserva y pago del sistema.
 
**Validación:**
- El sistema exige nombre, correo electrónico y contraseña para completar el registro.
- El correo electrónico debe ser único en el sistema; si ya existe, se rechaza el registro con un mensaje claro.
- La contraseña debe tener mínimo 8 caracteres, incluyendo al menos una letra y un número.
- Al finalizar el registro exitoso, la cuenta queda creada y disponible para iniciar sesión.
**Implementación actual:** Registro con nombre, correo único y contraseña de 8+ caracteres con letra y número (`POST /clientes`). Pantalla de registro en la app.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
No depende de otra historia, se puede negociar la política de contraseña, entrega valor al habilitar el acceso, es estimable, acotada a un solo flujo y fácilmente testeable (casos válidos/duplicado/contraseña débil).