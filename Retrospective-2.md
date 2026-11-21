# Retrospectiva 2
 
## Retrospectiva Scrum: Sprint 2
 
**Fecha:** 13 de Octubre, 2026
**Facilitador:** Javier Niño
**Equipo:** ParkFinder
 
---
 
## Resumen del Sprint
 
**Objetivo del Sprint (Sprint Goal):** Permitir que el cliente encuentre un parqueadero, consulte su detalle y vea su disponibilidad en tiempo real, con base en la ocupación que registra el administrador.
 
**Historias de usuario trabajadas:**
- **HU-03** — Búsqueda de parqueaderos cercanos (Parcial)
- **HU-04** — Visualización de disponibilidad en tiempo real
- **HU-05** — Consulta del detalle del parqueadero
- **HU-21** — Gestión manual de ocupación y disponibilidad
- **HU-32** — Ruta y ubicación hacia el parqueadero (nueva)
**Métricas Clave:**
- Puntos de historia comprometidos: 29 (Esteban: 10, Javier: 8, Dylan: 11)
- Puntos de historia terminados: 24 (HU-03 quedó parcial)
- Velocidad del equipo: 24 puntos
---
 
## Dinámica de la Retrospectiva: El Barco Velero (Sailboat)
 
### 1. ¿Qué nos impulsó a avanzar? (Viento en las velas)
 
- **Arquitectura por capas ya definida:** con `developBase` estable, cada quien trabajó su módulo sin reestructurar código a mitad de sprint.
- **Dependencia bien identificada entre HU-21 y HU-04:** la disponibilidad se alimenta de la ocupación manual, y se coordinó el orden de entrega entre Javier y Dylan.
- **Carga repartida entre los tres:** 10 / 8 / 11 puntos, sin una sola persona sobrecargada.
### 2. ¿Qué nos frenó o detuvo? (Anclas)
 
- **Arrastre de HU-03 desde el Sprint 1:** la búsqueda hubo que reimplementarla en la arquitectura nueva, y eso consumió tiempo del sprint.
- **Historias de 8 puntos:** HU-04 y HU-21 son grandes y dejaron poco margen para imprevistos.
- **Dependencia del GPS del dispositivo:** el orden por distancia y la ruta (HU-32) requieren permisos y pruebas en dispositivo real, no solo en emulador.
- **Alcance creciente:** HU-32 se agregó durante el desarrollo sin retirar nada del sprint.
### 3. ¿Qué peligros o riesgos detectamos? (Tiburones)
 
- **Disponibilidad "en tiempo real" basada en ocupación manual:** si el administrador no actualiza, el dato que ve el cliente es incorrecto.
- **HU-03 incompleta:** los clientes no pueden buscar por dirección y la búsqueda cercana depende del GPS.
- **Sprint 3 depende de lo construido aquí:** la reserva se apoya en la disponibilidad.
---
 
## Ideas de Mejora (Brainstorming)
 
- **[Idea 1]** → Dividir las historias de 8 puntos en partes más pequeñas con entregables intermedios.
- **[Idea 2]** → Definir un "cierre" claro de HU-03 (qué entra y qué no) para no volver a arrastrarla.
- **[Idea 3]** → Probar en dispositivo físico desde la mitad del sprint las historias que usan GPS.
- **[Idea 4]** → Cuando entre una historia nueva a mitad de sprint, acordar cuál se mueve al siguiente.
---
 
## Plan de Acción (Action Items)
 
| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
|---|---|---|---|
| 1 | Cerrar HU-03: búsqueda por dirección y orden por distancia con GPS | Esteban | Funciona en dispositivo físico y con tests |
| 2 | Dividir HU-06 (8 pts) en subtareas con entregables parciales | Javier | Subtareas listadas en el wiki antes de iniciar el Sprint 3 |
| 3 | Mostrar la "última actualización" de la ocupación en la app | Dylan | Dato visible al cliente en la pantalla de disponibilidad |
| 4 | Acordar regla para historias nuevas a mitad de sprint | Todo el equipo | Regla documentada en el wiki |
 
---
 
## Notas y Conclusiones del Equipo
 
**Cierre:** La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables.
 
---
 
## Preguntas obligatorias
 
**¿Qué hicimos bien?**
Respetamos la arquitectura acordada, coordinamos la dependencia entre ocupación y disponibilidad, y repartimos la carga de forma equilibrada.
 
**¿Qué no hicimos tan bien?**
Arrastramos HU-03 del sprint anterior y no la cerramos completa, y metimos una historia nueva (HU-32) sin ajustar el alcance.
 
**¿Qué debemos mantener?**
La coordinación explícita entre historias dependientes y la separación de historias por integrante.
 
**¿Qué debemos evitar?**
Aceptar historias grandes sin dividirlas y dejar para el final las pruebas en dispositivo real.
 