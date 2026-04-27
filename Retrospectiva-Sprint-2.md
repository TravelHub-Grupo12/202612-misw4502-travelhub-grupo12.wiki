
<img src="https://github.com/user-attachments/assets/9ee7865d-752d-4950-9fdb-ef74937e6657" />
# Conclusiones de Retrospectiva: Sprint 2 - Modelo Estrella de Mar

## 1. Resumen de la Dinámica
El equipo ha logrado consolidar una **metodología de revisión por pares (PRs) y manejo de ramas independientes** que está funcionando bien. Sin embargo, persisten cuellos de botella críticos relacionados con la **puntualidad en reuniones**, la **sincronización tardía de ramas** y la tendencia a **postergar entregas y despliegues** hasta el último momento del Sprint.

---

## 2. Análisis por Cuadrantes

### 🚀 START (Empezar a hacer)
* **Estabilización Temprana:** Priorizar los ajustes del backend al inicio del Sprint para trabajar sobre un ambiente ya desplegado.
* **Protocolo de PR:** Validar rigurosamente los criterios de aceptación antes de solicitar revisiones.
* **Gestión de Ramas:** Acordar un plan de integración claro y mantener la rama `develop` sincronizada con los cambios de la web `main`.
* **Priorización:** Coordinar mejor las dependencias entre Historias de Usuario (HU) para evitar bloqueos internos.

### 📈 MORE (Hacer más)
* **Calidad en Revisiones:** Incrementar el detalle en las revisiones de pares para asegurar integraciones limpias.
* **Ritmo de Desarrollo:** Fomentar un mayor avance en los primeros días del Sprint para evitar la acumulación de carga al final.
* **Visibilidad:** Presentar avances de forma progresiva y constante.
* **Rigor en Planeación:** Revisar exhaustivamente el documento de planeación y las asignaciones del Sprint.

### ✅ CONTINUE (Mantener)
* **Estructura de Git:** El flujo de ramas independientes por tarea y la sección de aplicativos está dando buenos resultados.
* **Rituales de Equipo:** Las reuniones semanales de planeamiento y seguimiento son fundamentales.
* **Cultura Colaborativa:** La buena disposición del equipo y la mejora en la comunicación son pilares que deben preservarse.
* **Técnicas de Calidad:** Seguir implementando la metodología de PR con revisor y Pair Review.

### 📉 LESS (Hacer menos)
* **Informalidad en Reuniones:** Reducir drásticamente la inasistencia y la impuntualidad a las sesiones programadas.
* **Reuniones Extensas:** Optimizar el tiempo de las definiciones de requisitos para evitar que se alarguen innecesariamente.
* **Falta de Trazabilidad:** Disminuir la práctica de realizar commits sin comentarios descriptivos.

### 🛑 STOP (Dejar de hacer)
* **Procrastinación Técnica:** Detener el aplazamiento de despliegues a producción y entregas pesadas para el último minuto.
* **Descoordinación en Git:** Dejar de subir PRs sin actualizar las ramas locales o incumplir los acuerdos del flujo de Git que causan conflictos.
* **Latencia en Revisiones:** Eliminar la demora en la revisión de PRs que frena el flujo de trabajo de otros compañeros.

---

## 3. Plan de Acción Recomendado

| Área | Acción Concreta |
| :--- | :--- |
| **Integración Continua** | Definir un "Hito de Backend" en los primeros 3 días del Sprint para asegurar un ambiente estable. |
| **Disciplina de Equipo** | Establecer un margen de 5 minutos de espera para reuniones; después de eso, se considera inasistencia. |
| **Calidad de Git** | Implementar un checklist obligatorio antes de abrir un PR: 1. Sync con develop, 2. Comentarios en commits, 3. Verificación de Criterios de Aceptación. |
| **Gestión de Entregas** | Establecer un "Soft Deadline" de despliegue a producción 48 horas antes del cierre del Sprint para evitar riesgos de última hora. |