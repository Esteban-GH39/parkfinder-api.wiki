### HU-17 — Inicio de sesión de administrador
*(RF-13)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-17 |
| **Usuario** | Administrador |
| **Nombre historia** | Inicio de sesión de administrador |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 2 |
| **Iteración asignada** | 1 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como administrador quiero iniciar sesión de forma independiente al rol Cliente para acceder a un panel administrativo diferenciado.
 
**Validación:**
- El inicio de sesión de administrador es independiente del de cliente.
- Al autenticarse, el administrador accede a un panel administrativo diferenciado del panel de cliente.
**Implementación actual:** Un único `POST /auth/login` devuelve el rol y, si es ADMIN, su `adminId`; la app lleva a cada rol a su panel (cliente o dueño).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Separada de HU-16 por el mismo motivo que HU-01/HU-02: registro e inicio de sesión son entregables independientes y testeables por separado.