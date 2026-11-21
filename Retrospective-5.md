# Retrospectiva 5
 
## Retrospectiva Scrum: Sprint 5
 
**Fecha:** 22 de noviembre, 2026
**Facilitador:** Dylan Martinez
**Equipo:** ParkFinder
 
---
 
## Resumen del Sprint
 
**Objetivo del Sprint (Sprint Goal):** Cerrar la seguridad por roles, agregar la billetera de saldo y completar las notificaciones y la comisión de la plataforma.
 
**Historias de usuario trabajadas:**
- **HU-14** — Notificaciones de estado de la reserva (Pendiente)
- **HU-15** — Alertas de disponibilidad por zona o parqueadero (Pendiente)
- **HU-26** — Notificación de nuevas reservas al administrador (Parcial)
- **HU-27** — Cálculo de comisión de la plataforma (Pendiente)
- **HU-28** — Control de acceso y permisos por rol
- **HU-29** — Billetera de saldo (nueva)
- **HU-30** — Reembolso al saldo al cancelar una reserva (nueva)
**Métricas Clave:**
- Puntos de historia comprometidos: 31 (Esteban: 10, Javier: 11, Dylan: 10)
- Puntos de historia terminados: 13 (HU-28, HU-29 y HU-30)
- Velocidad del equipo: 13 puntos
---
 
## Dinámica de la Retrospectiva: El Barco Velero (Sailboat)
 
### 1. ¿Qué nos impulsó a avanzar? (Viento en las velas)
 
- **Seguridad resuelta de punta a punta:** el token (JWT) y la verificación de rol en cada endpoint cierran el riesgo de acceso que arrastrábamos desde el Sprint 1.
- **Valor agregado con historias nuevas:** la billetera (HU-29) y el reembolso (HU-30) mejoran la experiencia de pago y cancelación, y se integraron entre Esteban y Javier.
- **Experiencia acumulada del equipo:** la arquitectura por capas ya estaba madura y los cambios de seguridad se aplicaron sin reestructurar módulos.
### 2. ¿Qué nos frenó o detuvo? (Anclas)
 
- **Sprint cargado con el trabajo restante:** el Sprint 5 reunió todo lo pendiente (notificaciones, alertas, comisión) más dos historias nuevas.
- **Historias nuevas no planificadas:** HU-29 y HU-30 sumaron 8 puntos que desplazaron lo originalmente previsto.
- **Decisión de negocio sin definir:** el porcentaje de comisión (HU-27) no estaba acordado, lo que bloqueó su cálculo.
- **Notificaciones sin mecanismo decidido:** HU-14, HU-15 y HU-26 requieren un canal de notificación activa que no se había definido, y dos de ellas dependen de que el equipo lo elija primero.
### 3. ¿Qué peligros o riesgos detectamos? (Tiburones)
 
- **Funcionalidad pendiente al cierre del proyecto:** HU-14, HU-15 y HU-27 no están hechas y HU-26 está parcial.
- **Dinero en la billetera:** un error en recarga, pago con saldo o reembolso afecta saldos reales de los clientes.
- **Comisión sin definir:** sin porcentaje acordado, no se puede calcular el ingreso de la plataforma.
---
 
## Ideas de Mejora (Brainstorming)
 
- **[Idea 1]** → Definir las decisiones de negocio (como el porcentaje de comisión) antes de iniciar el sprint.
- **[Idea 2]** → Elegir un único mecanismo de notificación (por ejemplo, notificaciones push o correo) y reutilizarlo en HU-14, HU-15 y HU-26.
- **[Idea 3]** → Que Esteban, quien ya cerró sus historias, apoye con las notificaciones y la comisión para repartir lo pendiente.
- **[Idea 4]** → Pruebas de consistencia de saldo (recarga, pago y reembolso) con casos de cancelación repetida.
---
 
## Plan de Acción (Action Items)
 
| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
|---|---|---|---|
| 1 | Definir el porcentaje de comisión y calcularlo por reserva pagada (HU-27) | Dylan | Porcentaje acordado y cálculo visible por reserva |
| 2 | Elegir el mecanismo de notificación e implementar HU-14 y HU-26 | Javier | Notificaciones de confirmación, cancelación y vencimiento funcionando, y aviso activo al administrador |
| 3 | Implementar alertas de disponibilidad por zona o parqueadero (HU-15) sobre el canal elegido | Dylan / Esteban | Alerta recibida al liberarse un cupo |
| 4 | Pruebas de consistencia de saldo en la billetera | Esteban | Tests automatizados de recarga, pago y reembolso |
 
---
 
## Notas y Conclusiones del Equipo
 
**Cierre:** La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables.
 
---
 
## Preguntas obligatorias
 
**¿Qué hicimos bien?**
Cerramos el control de acceso por rol con JWT y agregamos la billetera de saldo y el reembolso, que mejoran el sistema más allá del plan original.
 
**¿Qué no hicimos tan bien?**
Quedaron pendientes las notificaciones, las alertas y la comisión, y dejamos decisiones de negocio sin definir antes de empezar el sprint.
 
**¿Qué debemos mantener?**
La arquitectura por capas, el trabajo por ramas `feature/HU-XX` y la revisión de cada historia con pruebas.
 
**¿Qué debemos evitar?**
Acumular todo lo pendiente en el último sprint y empezar historias que dependen de decisiones aún sin tomar.
 