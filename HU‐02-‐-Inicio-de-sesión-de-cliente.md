### HU-02 — Inicio de sesión de cliente
*(RF-01)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-02 |
| **Usuario** | Cliente |
| **Nombre historia** | Inicio de sesión de cliente |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 2 |
| **Iteración asignada** | 1 |
| **Programador responsable** | Esteban |
| **Estado** | ✅ Hecha |
 
**Descripción:**
Como cliente quiero iniciar sesión con mi correo y contraseña para tener una sesión activa que me permita buscar, reservar y pagar en el sistema.
 
**Validación:**
- El sistema valida las credenciales ingresadas contra las registradas.
- Si las credenciales son correctas, se crea una sesión activa para el usuario.
- Si son incorrectas, se muestra un mensaje de error sin indicar cuál dato falló.
- Las funcionalidades de búsqueda, reserva y pago solo están disponibles con sesión activa.
**Implementación actual:** `POST /auth/login`. Ante credenciales inválidas responde siempre el mismo mensaje, sin indicar cuál dato falló. La sesión vive en la app (sin token; ver HU-28).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Se separa del registro (HU-01) para poder desarrollarse/probarse de forma independiente; es pequeña y con criterios de aceptación binarios fácilmente testeables.