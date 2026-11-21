### HU-28 — Control de acceso y permisos por rol
*(RF-22)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-28 |
| **Usuario** | Sistema |
| **Nombre historia** | Control de acceso y permisos por rol |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 1 |
| **Programador responsable** | Esteban |
| **Estado** | Parcial |
 
**Descripción:**
Como sistema quiero restringir el acceso a las funcionalidades según el rol autenticado para que cada usuario solo pueda usar lo que le corresponde.
 
**Validación:**
- Un usuario con rol Cliente solo puede acceder a las funcionalidades del módulo Cliente.
- Un usuario con rol Administrador solo puede acceder a las funcionalidades de gestión de sus propios parqueaderos.
- Cualquier intento de acceso fuera del rol autorizado es rechazado.
**Implementación actual:** El rol se asigna y valida en el servidor (la cuenta solo puede ser ADMIN si se registra como tal) y la app muestra un panel distinto por rol. **Falta** proteger los endpoints: no hay token (JWT) ni verificación del rol en cada petición.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Historia transversal pero implementable de forma independiente (middleware/guard de autorización); crítica para la seguridad del resto de historias, por eso se ubica en la primera iteración.