
## 1. Retrospectiva
<img  alt="image" src="https://github.com/user-attachments/assets/170e7526-0eb5-466a-91f1-dbf981f600dd" />

## 2. Diagnóstico de Antipatrones Operativos y Técnicos

A través del cruce de variables de los cuadrantes **LESS** y **STOP**, se diagnostican los tres dolores estructurales del equipo:

### Diagnóstico A: El Síndrome del Fin de Sprint (Efecto "Hockey Stick")
* **Síntomas:** Entregas en el último momento, despliegues de último minuto y validaciones críticas al final del sprint.
* **Causa Raíz:** Falta de un flujo continuo de valor. El equipo tiende a trabajar en silos durante la primera mitad del sprint y consolida todo al final. Esto satura el pipeline de pruebas (QA) y el proceso de despliegue, destruyendo la predictibilidad.

### Diagnóstico B: Fricción en el Pipeline de Git y Deuda de Code Review
* **Síntomas:** PRs esperando revisión más de un día, cambios simultáneos sobre los mismos componentes y falta de revisión de conflictos al mezclar ramas.
* **Causa Raíz:** Ausencia de políticas claras de integración continua (CI) y acuerdos sobre el ciclo de vida de un Pull Request. Al no priorizar la revisión del trabajo de los compañeros (bloqueo técnico), el inventario de código sin integrar (*Work in Progress* - WIP técnico) crece desmedidamente.


### Diagnóstico C: Desconexión Funcional y Falta de Refinamiento Anticipado
* **Síntomas:** Falta de comunicación sobre HUs, necesidad de más sesiones con negocio y solicitud de mayor lectura del documento de planeación.
* **Causa Raíz:** El equipo técnico está recibiendo Historias de Usuario con baja madurez conceptual o no les está dedicando el tiempo necesario para comprender los criterios de aceptación antes de empezar a picar código.


---

## 3. Propuesta de Acuerdos de Trabajo del Equipo (Team Working Agreements)

Para el próximo sprint, se definen estos acuerdos de trabajo:

1. **La Regla del PR de 24 Horas:** Ningún Pull Request podrá permanecer en estado "Waiting Room" por más de 24 horas hábiles. Revisar código es tan prioritario como escribirlo. Las mañanas comenzarán revisando los PRs abiertos del equipo antes de iniciar desarrollos nuevos.
2. **Definición de Listo (DoR) Funcional con Negocio:** No se iniciará ninguna Historia de Usuario si no se ha realizado una sesión corta de alineación o si existen dudas sobre los criterios de aceptación. Se instituyen micro-sincronizaciones con el Product Owner / Negocio a mitad de semana.
3. **Validación de Ramas en Local:** Antes de solicitar la mezcla (*Merge*) de un PR, el desarrollador es responsable de actualizar su rama local con respecto a la rama principal (*main/develop*) y resolver de manera limpia cualquier conflicto existente.
4. **Despliegues Progresivos:**  No dejar para el despliegue el último día del sprint. Las funcionalidades terminadas deben moverse de entorno de forma continua una vez aprobadas por QA.


