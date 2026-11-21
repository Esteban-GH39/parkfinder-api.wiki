<!-- BORRADOR: completar fecha y facilitador, y ajustar lo que el equipo realmente dijo en la retrospectiva. -->
# Retrospectiva 5
 
## Retrospectiva Scrum: Sprint 5
 
**Fecha:** __ de ________, 2026
**Facilitador:** (completar)
**Equipo:** ParkFinder
 
---
 
## Resumen del Sprint
 
**Objetivo del Sprint (Sprint Goal):** Darle al cliente una billetera para recargar y pagar con saldo y recuperar el dinero al cancelar, y cerrar los pendientes de control de acceso, notificaciones y comisión.
 
**Historias de usuario trabajadas:**
- **HU-14** — Notificaciones de estado de la reserva (sin implementar)
- **HU-15** — Alertas de disponibilidad por zona o parqueadero (sin implementar)
- **HU-26** — Notificación de nuevas reservas al administrador (Parcialmente)
- **HU-27** — Cálculo de comisión de la plataforma (sin implementar)
- **HU-28** — Control de acceso y permisos por rol (Parcialmente)
- **HU-29** — Billetera de saldo: recarga, movimientos y pago con saldo
- **HU-30** — Reembolso al saldo al cancelar una reserva
**Métricas Clave:**
- Puntos de historia comprometidos: 31 (HU-14: 5, HU-15: 5, HU-26: 3, HU-27: 5, HU-28: 5, HU-29: 5, HU-30: 3)
- Puntos de historia terminados: 8 (HU-29 y HU-30 completas; HU-26 y HU-28 parciales; HU-14, HU-15 y HU-27 sin implementar)
- Trabajo adicional entregado: HU-31 (perfil) y HU-32 (ruta), 8 puntos que el backlog ubicaba en sprints anteriores
- Velocidad del equipo: 8 puntos sobre lo planificado (16 con el trabajo adicional)
---
 
## Dinámica de la Retrospectiva: El Barco Velero (Sailboat)
 
### 1. ¿Qué nos impulsó a avanzar? (Viento en las velas)
 
- **La billetera quedó completa y consistente:** recarga, saldo, movimientos, pago con saldo y reembolso funcionan juntos, con bloqueo de la fila para que dos pagos simultáneos no lean el mismo saldo.
- **Operaciones de dinero en una sola transacción:** el pago con saldo y el reembolso van dentro de la transacción del pago o la cancelación, así que no puede quedar una reserva cancelada sin su devolución.
- **Reutilización de lo que ya existía:** la pasarela simulada y la validación de los datos de pago sirvieron para las recargas sin duplicar código.
- **Pruebas desde el principio:** la billetera (8), el pago con saldo (2), el reembolso (3), el perfil (4) y las pantallas nuevas quedaron con tests.
- **Se avanzó más de lo planificado en funcionalidad visible:** además de la billetera se entregaron el perfil y la ruta hasta el parqueadero.
### 2. ¿Qué nos frenó o detuvo? (Anclas)
 
- **Un sprint sobrecargado:** se comprometieron 31 puntos y se terminaron 8. El sprint juntó cinco historias que venían pendientes de otros sprints con historias nuevas.
- **Dos decisiones del negocio sin tomar:** HU-27 no pudo empezar porque nadie definió el porcentaje de comisión, y HU-14, HU-15 y HU-26 no avanzaron porque falta decidir el canal de notificación.
- **El servicio de notificaciones no estaba estimado:** las tres historias dependen de un mecanismo que todavía no existe en el proyecto, y esa construcción no estaba en ningún puntaje.
- **HU-28 se dejó para el final:** el análisis la ubicaba en la primera iteración, y llegó al último sprint sin hacerse, con endpoints de dinero ya expuestos.
- **Parqueaderos sin coordenadas:** la acción pendiente del Sprint 3 no se hizo, y la ruta tuvo que ubicar cada parqueadero por su dirección con Nominatim.
- **Historias nuevas dentro del sprint:** HU-29 y HU-30 entraron sin haber estado en el análisis inicial y desplazaron a las pendientes.
### 3. ¿Qué peligros o riesgos detectamos? (Tiburones)
 
- **Billetera sin autenticación:** `/billetera/{clienteId}` y sus recargas confían en el id de la URL. Cualquiera que conozca el id de otro cliente puede consultar su saldo, recargarlo o pagar con él.
- **Dependencia circular entre módulos:** `billetera` usa clases de `pagos` y `pagos` usa `BilleteraServicio`. Con `reservas` el ciclo es `reservas → billetera → pagos → reservas`.
- **Servidores públicos para la ruta:** OSRM y Nominatim son servidores de demostración, con límites de uso, y no deben usarse en producción.
- **No quedan sprints en el plan:** el plan se reagrupó en 5 sprints, así que HU-14, HU-15, HU-26, HU-27 y HU-28 no tienen un lugar en el calendario.
- **Dinero con dos formatos:** la billetera usa pesos enteros y el resto del sistema usa `double`, y la conversión con `Math.round` es un punto donde pueden aparecer diferencias.
---
 
## Ideas de Mejora (Brainstorming)
 
- **[Idea 1]** → Hacer HU-28 (token JWT y verificación del rol en cada endpoint) antes de cualquier otra funcionalidad.
- **[Idea 2]** → Resolver las decisiones del negocio (porcentaje de comisión y canal de notificación) en la planificación, antes de comprometer las historias que dependen de ellas.
- **[Idea 3]** → No cargar un sprint con más puntos que la velocidad real del equipo, y poner primero lo que venía pendiente.
- **[Idea 4]** → Romper la dependencia circular moviendo `MedioPago`, `PasarelaPago` y `ValidadorMedioPago` a un módulo compartido.
- **[Idea 5]** → Estimar como historia propia la construcción del servicio de notificaciones.
- **[Idea 6]** → Agregar latitud y longitud a los parqueaderos y montar un servidor de rutas propio o un proveedor de pago.
---
 
## Plan de Acción (Action Items)
 
| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
|---|---|---|---|
| 1 | Implementar HU-28: token JWT y verificación del rol en cada endpoint, tomando el id del token y no de la URL | Esteban | Una petición sin token o con el rol equivocado recibe 401 o 403 |
| 2 | Definir con el negocio el porcentaje de la comisión | Dylan | Porcentaje escrito en el backlog y en HU-27 |
| 3 | Decidir el canal de notificaciones y estimar el servicio que comparten HU-14, HU-15 y HU-26 | Javier | Decisión documentada y una historia con puntos para construir el servicio |
| 4 | Mover `MedioPago`, `PasarelaPago` y `ValidadorMedioPago` a un módulo compartido | Esteban | `billetera` ya no importa clases de `pagos` y los tests siguen pasando |
| 5 | Agregar latitud y longitud al modelo de parqueaderos | Javier | Campos en el registro, la edición y la consulta; la ruta los usa antes de buscar por dirección |
| 6 | Replanificar HU-14, HU-15, HU-26, HU-27 y HU-28 en un sprint adicional o fuera del alcance | Todo el equipo | Cada historia con un sprint asignado o marcada fuera de alcance en el backlog |
 
---
 
## Notas y Conclusiones del Equipo
 
**Cierre:** La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables.
 
---
 
## Preguntas obligatorias
 
**¿Qué hicimos bien?**
Dejamos la billetera completa y consistente, con las operaciones de dinero dentro de una sola transacción y con pruebas, y entregamos además el perfil y la ruta hasta el parqueadero.
 
**¿Qué no hicimos tan bien?**
Comprometimos mucho más de lo que se podía terminar, dejamos para el último sprint el control de acceso y arrancamos historias que dependían de decisiones del negocio que nadie había tomado.
 
**¿Qué debemos mantener?**
Hacer las operaciones de dinero dentro de una transacción, reutilizar lo que ya existe y escribir los tests junto con la funcionalidad.
 
**¿Qué debemos evitar?**
Dejar la seguridad para el final, planificar sin resolver antes las decisiones del negocio, y comprometer un sprint por encima de la velocidad real del equipo.
 