# Retrospectiva 1
 
## Retrospectiva Scrum: Sprint 1
 
**Fecha:** 30 de Septiembre, 2026
**Facilitador:** Esteban Girón Herrera
**Equipo:** ParkFinder
 
---
 
## Resumen del Sprint
 
**Objetivo del Sprint (Sprint Goal):** Dejar operativo el registro e inicio de sesión de ambos roles (cliente y administrador), junto con el registro de parqueaderos y la búsqueda básica, sentando la base técnica (estructura de proyecto, conexión a base de datos, flujo de ramas) sobre la cual se construye el resto del sistema.
 
**Historias de usuario trabajadas:**
- **HU-01** — Registro de cuenta de cliente
- **HU-03** — Búsqueda de parqueaderos (Parcialmente)
- **HU-18** — Registro del parqueadero (con representante)
- **HU-19** — Listado de parqueaderos propios
**Métricas Clave:**
- Puntos de historia comprometidos: 16 (HU-01: 3, HU-03: 5, HU-18: 5, HU-19: 3)
- Puntos de historia terminados: 11 (HU-01 y HU-18 completas; HU-03 y HU-19 parcialmente avanzadas, pendientes de integración final en rama principal)
- Velocidad del equipo: 11 puntos
---
 
## Dinámica de la Retrospectiva: El Barco Velero (Sailboat)
 
### 1. ¿Qué nos impulsó a avanzar? (Viento en las velas)
 
- **Separación clara de historias por integrante:** cada quien pudo avanzar su HU de forma independiente (backend + frontend) sin bloquear a los demás al inicio del sprint.
- **Uso de ramas `feature/HU-XX` por historia:** facilitó identificar exactamente qué código correspondía a qué HU al momento de revisar o depurar.
- **Diagnóstico sistemático de errores:** cuando aparecieron fallos difíciles (conexión Flutter-backend, `ClassFormatError` en Quarkus), ir aislando variable por variable (probar con PowerShell antes que con la app, revisar logs del lado servidor y cliente por separado) permitió encontrar la causa raíz en vez de adivinar.
- **Comunicación activa para dudas técnicas puntuales:** cuando surgían bloqueos (configuración del emulador, variables de entorno), se resolvían rápido documentando el paso a paso.
### 2. ¿Qué nos frenó o detuvo? (Anclas)
 
- **Falta de alineación temprana en la estructura del proyecto:** cada integrante empezó a construir su módulo (backend) con una organización de paquetes distinta (`com.parkfinder` vs `org.parkfinder`, estructura plana vs arquitectura por capas), lo que obligó a rehacer y migrar código ya probado cuando se definió la estructura base (`developBase`) a mitad de camino.
- **Cambio de infraestructura a mitad de sprint:** se pasó de una base de datos local en Docker (Dev Services) a una base de datos compartida en Neon, y de un puerto/prefijo de API a otro (`8080/api/v1` → `8860/kick`), lo que implicó reconfigurar y volver a probar código que ya funcionaba.
- **Entorno de desarrollo inconsistente entre integrantes:** problemas específicos de herramientas (extensión de Java no cargaba en VS Code, versión de Java muy reciente sin soporte completo del editor, emulador Android sin configurar) consumieron tiempo de desarrollo real.
- **Conexión emulador-backend poco documentada al inicio:** el uso de `10.0.2.2` generó fallos silenciosos (timeouts, respuestas vacías) difíciles de diagnosticar, hasta encontrar que `adb reverse` + `localhost` era la solución estable.
- **Módulos compartidos sin coordinación previa:** más de un integrante intentó crear la tabla/modelo de `Parqueadero` por separado, generando duplicidad y confusión sobre cuál era la fuente de verdad.
- **Archivos de configuración sensible (credenciales de BD) compartidos sin proceso claro:** las credenciales de Neon se compartieron por archivo de texto en vez de un mecanismo más seguro desde el inicio.
### 3. ¿Qué peligros o riesgos detectamos? (Tiburones)
 
- **Bus factor alto en la configuración de infraestructura:** solo una persona del equipo conoce a fondo la configuración de `application.yml`, la estructura de `developBase` y las credenciales de Neon. Si esa persona no está disponible, el resto del equipo no puede avanzar.
- **Riesgo de pérdida de datos por `drop-and-create`:** la estrategia de Hibernate (`schema-management.strategy: drop-and-create`) borra y recrea todas las tablas cada vez que alguien arranca Quarkus localmente contra la base de datos compartida. Si dos personas corren el backend en paralelo sin coordinarse, se pueden borrar datos de prueba del otro sin darse cuenta.
- **Falta de convención documentada para módulos compartidos (ej. `parqueaderos`):** sin un acuerdo explícito de quién "es dueño" de qué archivo, el riesgo de sobrescribir trabajo ajeno en el próximo sprint es alto.
- **Credenciales de base de datos circulando sin control de versiones ni rotación:** riesgo de seguridad si el archivo con credenciales llega a subirse por accidente a un repo público.
---
 
## Ideas de Mejora (Brainstorming)
 
- **[Idea 1]** → Definir y documentar la estructura de paquetes, arquitectura (por capas) y convenciones de nombres **antes** de que cualquier integrante empiece a codear una historia nueva, no a mitad de sprint.
- **[Idea 2]** → Crear una guía corta de "setup del entorno" (versión de Java, extensiones de VS Code, cómo levantar el emulador, variables de entorno) para que un nuevo ajuste de infraestructura no cueste horas por persona.
- **[Idea 3]** → Usar `.env.example` (sin datos reales) en el repo para que cada integrante sepa qué variables necesita, y compartir las credenciales reales por un canal privado fuera del control de versiones.
- **[Idea 4]** → Cambiar `drop-and-create` por `update` en la base de datos compartida una vez pasada la fase inicial de pruebas, para evitar pérdida de datos entre integrantes.
- **[Idea 5]** → Establecer que cualquier cambio a un archivo de un módulo que no es "propio" (ej. agregar un endpoint a `ParqueaderoRecursos` siendo de otro equipo) se avise en el grupo antes de hacer push, para evitar conflictos de merge.
- **[Idea 6]** → Dedicar los primeros 30-60 minutos del sprint a validar que todos los repos (`developBase` de front y back) estén alineados entre sí antes de que cada quien cree su rama `feature/`.
---
 
## Plan de Acción (Action Items)
 
| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
|---|---|---|---|
| 1 | Documentar en el wiki la estructura de paquetes y arquitectura por capas acordada (dominio/aplicación/infraestructura) | Javier / Giovanny | Documento visible en el wiki antes de iniciar Sprint 2 |
| 2 | Crear archivo `.env.example` en ambos repos (front y back) sin datos reales | Esteban | Archivo presente y referenciado en el README |
| 3 | Cambiar `hibernate-orm.schema-management.strategy` de `drop-and-create` a `update` en `application.yml` | Javier / Giovanny | Confirmado que los datos persisten entre reinicios de Quarkus |
| 4 | Redactar guía corta de setup de entorno (Java, VS Code, emulador Android, adb reverse) | Esteban | Guía publicada en el wiki, probada por al menos un compañero |
| 5 | Acordar protocolo de aviso antes de modificar archivos de un módulo ajeno | Todo el equipo | Regla documentada y aplicada en el siguiente Pull Request compartido |
 
---
 
## Notas y Conclusiones del Equipo
 
**Cierre:** La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables.
 
---
 
## Preguntas obligatorias
 
**¿Qué hicimos bien?**
Avanzamos historias de usuario completas de punta a punta (backend + frontend + base de datos), diagnosticamos problemas técnicos complejos de forma metódica en vez de a prueba y error, y mantuvimos comunicación activa para resolver bloqueos puntuales.
 
**¿Qué no hicimos tan bien?**
No alineamos la estructura técnica del proyecto (paquetes, arquitectura, infraestructura de base de datos) antes de empezar a codear, lo que obligó a migrar trabajo ya hecho a mitad de sprint. Tampoco coordinamos con suficiente anticipación quién es responsable de cada módulo compartido.
 
**¿Qué debemos mantener?**
El hábito de probar cada capa por separado (backend con PowerShell antes que con la app, para aislar errores rápido), y el uso disciplinado de ramas `feature/HU-XX` por historia.
 
**¿Qué debemos evitar?**
Empezar a desarrollar sin una estructura base acordada por todo el equipo, cambiar infraestructura crítica (base de datos, puertos) sin avisar con anticipación, y tocar módulos de otros integrantes sin coordinación previa.
 