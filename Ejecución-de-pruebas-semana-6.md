# Estado de pruebas


---

## 1. Resumen Ejecutivo

[cite_start]El pipeline global se encuentra actualmente en estado **FALLIDO (Exit code 1)**[cite: 45]. [cite_start]Aunque la ejecución de los casos de prueba fue exitosa en su totalidad tanto en el Frontend como en el Backend, el fallo se produce por una infracción en los umbrales de cobertura del módulo Web[cite: 45]. [cite_start]Los microservicios del backend (desarrollados en Python con FastAPI y Pytest) demuestran una excelente salud, todos superando el 80% de cobertura requerida, aunque presentan advertencias de deprecación que constituyen deuda técnica a corto plazo[cite: 51, 61, 129].

---

## 2. Análisis del Frontend (Web)

[cite_start]El módulo Web ejecutó sus pruebas en un entorno Chrome Headless (Linux)[cite: 1].
* [cite_start]**Pruebas Ejecutadas:** 292 (Todas exitosas)[cite: 44].
* [cite_start]**Estado del Job:** **FALLIDO** (Exit code 1)[cite: 45].

**Métricas de Cobertura:**
* [cite_start]**Líneas (Lines):** 90.62% (1315/1451)[cite: 45].
* [cite_start]**Sentencias (Statements):** 90.43% (1400/1548)[cite: 45].
* [cite_start]**Funciones (Functions):** 88.71% (338/381)[cite: 45].
* [cite_start]**Ramas (Branches):** **79.88% (564/706)**[cite: 45]. [cite_start]*<-- Causa raíz del fallo (Umbral requerido: 80%)*[cite: 45].

**Observaciones:**
[cite_start]A pesar de que las llamadas HTTP a `BookingService` y `CatalogService` están siendo probadas (incluso simulando errores 500 y flujos de `fallback`)[cite: 23, 25, 27], existen bifurcaciones lógicas (`if/else`, condicionales) que no están siendo recorridas. Faltaría cubrir un 0.12% de las ramas para desbloquear el pipeline.

---

## 3. Análisis del Backend (Microservicios)

Todos los microservicios backend pasaron exitosamente sus pruebas y cumplieron la métrica de cobertura. A continuación, un desglose por dominio:

### 3.1. Microservicios Principales

| Servicio | Pruebas | Cobertura Total | Archivos Críticos (Baja Cobertura) |
| :--- | :--- | :--- | :--- |
| **Auth** | [cite_start]75 [cite: 61] | [cite_start]97.91% [cite: 61] | [cite_start]N/A (Excelente cobertura general)[cite: 55, 56, 57]. |
| **Booking** | [cite_start]191 [cite: 99] | [cite_start]83.64% [cite: 99] | [cite_start]`saga_reservas/infraestructura/consumidor_evt_saga.py` (0%) [cite: 81], `simulador_microservicios.py` (0%)[cite: 89]. |
| **Catalog** | [cite_start]138 [cite: 129] | [cite_start]80.49% [cite: 129] | [cite_start]`data/seed.py` (0%) [cite: 113][cite_start], `infrastructure/repository.py` (14%)[cite: 120]. |
| **Search** | [cite_start]149 [cite: 234] | [cite_start]83.72% [cite: 234] | [cite_start]`scripts/seed_data.py` (0%) [cite: 225], `infrastructure/rabbitmq_consumer.py` (29%)[cite: 223]. |

### 3.2. Microservicios de Soporte e Integración

| Servicio | Pruebas | Cobertura Total | Observaciones de Cobertura |
| :--- | :--- | :--- | :--- |
| **Mock PMS** | [cite_start]8 [cite: 132] | [cite_start]100.00% [cite: 132] | [cite_start]Cobertura perfecta[cite: 131]. |
| **Notification** | [cite_start]35 [cite: 145] | [cite_start]98.88% [cite: 145] | [cite_start]El archivo `main.py` tiene 0% (5 líneas no cubiertas)[cite: 140], pero no afecta el global. |
| **Partner Mgmt** | [cite_start]35 [cite: 160] | [cite_start]98.42% [cite: 160] | [cite_start]Excelente cobertura general[cite: 159]. |
| **Payment** | [cite_start]46 [cite: 188] | [cite_start]85.03% [cite: 188] | [cite_start]`infrastructure/repository.py` (32%)[cite: 179]. |
| **PMS Integrat.**| [cite_start]33 [cite: 210] | [cite_start]83.89% [cite: 210] | [cite_start]`infrastructure/services/consumer.py` (23%)[cite: 206]. |

---

## 4. Deuda Técnica y Alertas de Deprecación (Warnings)

Durante la ejecución de las pruebas, pytest recolectó varias advertencias críticas relacionadas con bibliotecas que pronto dejarán de soportar métodos actuales. Es vital incluir esto en el backlog del equipo:

1. **FastAPI Lifespan Events (Crítico para todos los servicios):**
   * [cite_start]**Servicios afectados:** Auth [cite: 51][cite_start], Catalog [cite: 103][cite_start], Notification [cite: 133][cite_start], Partner Management [cite: 146][cite_start], Payment [cite: 164][cite_start], PMS Integration[cite: 190].
   * [cite_start]**Detalle:** El decorador `@app.on_event("startup")` y `("shutdown")` está marcado como obsoleto en favor del uso de manejadores asíncronos `lifespan`[cite: 196]. 

2. **Migración a Pydantic V3:**
   * [cite_start]**Servicio afectado:** Auth Service[cite: 50].
   * **Detalle:** Se está utilizando la configuración basada en clases (`class Config`) que está deprecada en Pydantic V2. [cite_start]Debe reemplazarse por `ConfigDict` para asegurar compatibilidad futura[cite: 50].

3. **Gestión de Fechas (Datetime):**
   * [cite_start]**Servicio afectado:** Payment (`modules/payments/domain/entities.py`)[cite: 168].
   * **Detalle:** Se advierte sobre el uso de `datetime.datetime.utcnow()` que será removido en versiones futuras de Python. [cite_start]Se requiere el uso de objetos conscientes de la zona horaria: `datetime.datetime.now(datetime.UTC)`[cite: 168].

---

## 5. Recomendaciones Arquitectónicas

1. **Desbloqueo Inmediato:** Revisar el reporte HTML generado por Karma/Istanbul en el proyecto Web para identificar exactamente qué rama de qué componente no se está evaluando. Faltan apenas unas líneas para llegar al 80%.
2. **Refactorización de Eventos:** Crear una tarea en el próximo Sprint para estandarizar la inicialización de FastAPI utilizando el protocolo `lifespan` en lugar de `on_event`.
3. [cite_start]**Revisión de Cobertura en Base de Datos/Mensajería:** Varios repositorios de infraestructura y consumidores de RabbitMQ (ej. `Catalog repository` al 14% [cite: 120] [cite_start]y `Search rabbitmq_consumer` al 29% [cite: 223]) tienen una cobertura muy baja. Aunque el promedio global es bueno, la capa de infraestructura podría estar ocultando fallos de integración.