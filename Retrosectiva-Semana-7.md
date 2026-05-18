
## 1. Retrospectiva
<img  alt="image" src="https://github.com/user-attachments/assets/170e7526-0eb5-466a-91f1-dbf981f600dd" />

## 2. Diagnóstico de Antipatrones Operativos y Técnicos

A través del cruce de variables de los cuadrantes **LESS** y **STOP**, se diagnostican los tres dolores estructurales del equipo:

### Diagnóstico A: El Síndrome del Fin de Sprint (Efecto "Hockey Stick")
* **Síntomas:** Entregas en el último momento, despliegues de último minuto y validaciones críticas al final del sprint.
* **Causa Raíz:** Falta de un flujo continuo de valor. El equipo tiende a trabajar en silos durante la primera mitad del sprint y consolida todo al final. Esto satura el pipeline de pruebas (QA) y el proceso de despliegue, destruyendo la predictibilidad.
* **Impacto:** Alta probabilidad de "arrastrar" deudas técnicas o historias no terminadas al siguiente sprint, disminuyendo el *Velocity* real y afectando la confianza del negocio.

### Diagnóstico B: Fricción en el Pipeline de Git y Deuda de Code Review
* **Síntomas:** PRs esperando revisión más de un día, cambios simultáneos sobre los mismos componentes y falta de revisión de conflictos al mezclar ramas.
* **Causa Raíz:** Ausencia de políticas claras de integración continua (CI) y acuerdos sobre el ciclo de vida de un Pull Request. Al no priorizar la revisión del trabajo de los compañeros (bloqueo técnico), el inventario de código sin integrar (*Work in Progress* - WIP técnico) crece desmedidamente.
* **Impacto:** Ramas desactualizadas que provocan "infiernos de mezcla" (*merge hells*), incrementando las horas invertidas en resolver conflictos de código en lugar de programar nuevas funcionalidades.

### Diagnóstico C: Desconexión Funcional y Falta de Refinamiento Anticipado
* **Síntomas:** Falta de comunicación sobre HUs, necesidad de más sesiones con negocio y solicitud de mayor lectura del documento de planeación.
* **Causa Raíz:** El equipo técnico está recibiendo Historias de Usuario con baja madurez conceptual o no les está dedicando el tiempo necesario para comprender los criterios de aceptación antes de empezar a picar código.
* **Impacto:** Reprocesos, malentendidos funcionales y parches de lógica a mitad del sprint, lo que agrava los retrasos del Diagnóstico A.

---

## 3. Matriz de Priorización de Acciones (Impacto vs. Esfuerzo)

Para facilitar la toma de decisiones, las iniciativas propuestas en los cuadrantes de mejora (**START**, **MORE**) se mapean en una matriz estratégica:

```
      ALTO | 🌟 Quick Wins (Acción Inmediata)        | 🚀 Proyectos Estratégicos
           |   - Establecer SLA de 24h para PRs.     |   - Diseñar modularidad de código/ramas
           |   - Espacios de transferencia cortos.   |     para evitar colisiones de componentes.
           |   - Checkpoints funcionales con negocio.|   - Automatización de pipelines y despliegues.
 I M P A C T O |                                     |
           |-----------------------------------------|-----------------------------------------
           | 🪵 Tareas de Relleno                    | ⚠️ Desgaste / Alto Esfuerzo
           |   - Actualizar estados de texto en PRs. |   - Re-documentar sistemas legados sin
           |                                         |     herramientas de auto-generación.
      BAJO |                                         |
           +-----------------------------------------------------------------------------------
                                       BAJO <--- ESFUERZO ---> ALTO
```

---

## 4. Propuesta de Acuerdos de Trabajo del Equipo (Team Working Agreements)

Para el próximo sprint, se definen estos acuerdos de trabajo:

1. **La Regla del PR de 24 Horas:** Ningún Pull Request podrá permanecer en estado "Waiting Room" por más de 24 horas hábiles. Revisar código es tan prioritario como escribirlo. Las mañanas comenzarán revisando los PRs abiertos del equipo antes de iniciar desarrollos nuevos.
2. **Definición de Listo (DoR) Funcional con Negocio:** No se iniciará ninguna Historia de Usuario si no se ha realizado una sesión corta de alineación o si existen dudas sobre los criterios de aceptación. Se instituyen micro-sincronizaciones con el Product Owner / Negocio a mitad de semana.
3. **Validación de Ramas en Local:** Antes de solicitar la mezcla (*Merge*) de un PR, el desarrollador es responsable de actualizar su rama local con respecto a la rama principal (*main/develop*) y resolver de manera limpia cualquier conflicto existente.
4. **Despliegues Progresivos:** Quedan prohibidos los despliegues masivos el último viernes o el último día del sprint. Las funcionalidades terminadas deben moverse de entorno de forma continua una vez aprobadas por QA.
5. **Cultura de Mentoring (Pills de Conocimiento):** Se reservarán 15 a 20 minutos semanales dentro de una de las Dailies (o un viernes al cierre) para que un miembro del equipo comparta una solución técnica o arquitectura relevante empleada en su HU actual.

