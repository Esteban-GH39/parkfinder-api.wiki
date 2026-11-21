### HU-31 — Perfil del cliente
*(Nueva — RF-24)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-31 |
| **Usuario** | Cliente / Administrador |
| **Nombre historia** | Perfil del cliente |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Esteban |
| **Estado** | Hecha |
 
**Descripción:**
Como usuario quiero ver y editar mi perfil y cambiar mi contraseña para mantener mis datos al día.
 
**Validación:**
- El usuario ve nombre, correo y rol (y teléfono y cédula si es dueño).
- Puede cambiar su nombre y, siendo dueño, su teléfono; el correo y el rol no se pueden cambiar.
- El cambio de contraseña pide la actual y exige la misma política de 8+ caracteres con letra y número.
**Implementación actual:** Hecha (`GET/PUT /clientes/{id}` y `PUT /clientes/{id}/contrasena`; pantalla `PerfilScreen`).