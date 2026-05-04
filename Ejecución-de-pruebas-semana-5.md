## Tabla de contenido

- [Pruebas E2E — Frontend](#pruebas-e2e--frontend)
  - [user-web (Angular)](#user-web--angular)
  - [partner-web (Angular)](#partner-web--angular)
- [Pruebas Unitarias — Frontend](#pruebas-unitarias--frontend)
  - [user-web — Karma / Jasmine](#user-web--karma--jasmine)
  - [partner-web — Karma / Jasmine](#partner-web--karma--jasmine-166-pruebas-100-aprobadas)
  - [mobile-app — Flutter Test](#mobile-app--flutter-test)
- [Pruebas Unitarias — Backend](#pruebas-unitarias--backend)
  - [authservice](#authservice)
  - [booking](#booking)
  - [catalog](#catalog)
  - [payment](#payment)
  - [search](#search)
  - [pms-integration](#pms-integration)
  - [notification](#notification)
  - [partner-management](#partner-management)
- [Análisis de cobertura](#análisis-de-cobertura)

---

## Pruebas E2E — Frontend

Las pruebas End-to-End se ejecutan con **Cypress 13.x** usando el patrón de intercepción de red (`cy.intercept`) para ser independientes del entorno (no requieren el backend real para ejecutarse). Se genera un reporte HTML con `cypress-mochawesome-reporter`.

### user-web — Angular

**Ruta:** `Frontend/user-web/cypress/e2e/`

**Herramientas:** Cypress 13.x · TypeScript · cypress-mochawesome-reporter

**Reporte:** `Frontend/user-web/cypress/reports/html/index.html`

#### Suites de prueba

##### 1. `auth-flow.cy.ts` — Flujo de Autenticación (HU-Auth-01)

Valida el flujo completo de autenticación del viajero: login, registro y confirmación de cuenta.

| ID    | Escenario                                        | Resultado |
|-------|--------------------------------------------------|-----------|
| A     | Renderiza los elementos principales del login    | ✅ PASS   |
| B     | Muestra error con campos vacíos                  | ✅ PASS   |
| C     | Muestra error con correo inválido                | ✅ PASS   |
| D     | Login exitoso redirige al home                   | ✅ PASS   |
| E     | Login fallido muestra notificación de error       | ✅ PASS   |



---

##### 2. `search-flow.cy.ts` — Búsqueda de Hospedaje (HU-Web-01)

Valida el flujo completo de búsqueda de alojamiento desde la página principal.

| ID    | Escenario                                              | Resultado |
|-------|--------------------------------------------------------|-----------|
| A     | Flujo exitoso: autocompletado + fechas + huéspedes + resultados | ✅ PASS |
| B     | Búsqueda sin resultados muestra empty state            | ✅ PASS   |
| C     | Validaciones del formulario al enviar vacío            | ✅ PASS   |



---

##### 3. `room-detail-flow.cy.ts` — Detalle de Habitación (HU-Web-RoomDetail)

Valida la página de detalle de una categoría/habitación.

| ID    | Escenario                                              | Resultado |
|-------|--------------------------------------------------------|-----------|
| A     | Renderizado y visualización completa (Happy Path)      | ✅ PASS   |
| B     | Interacción con acordeón de descripción                | ✅ PASS   |
| C     | Estado de carga (skeleton) durante fetch               | ✅ PASS   |

---

##### 4. `property-detail-booking-errors.cy.ts` — Errores de Reserva en Detalle de Propiedad

Valida los escenarios de error al intentar crear una reserva desde la página de detalle.

| ID    | Escenario                                              | Resultado |
|-------|--------------------------------------------------------|-----------|
| A     | Muestra mensaje claro cuando la categoría no existe (404) | ✅ PASS |
| B     | Informa falta de disponibilidad (409)                  | ✅ PASS   |
| C     | Error genérico de servidor (500)                       | ✅ PASS   |


---

##### 5. `booking-cart-flow.cy.ts` — Flujo de Carrito de Reserva

Valida el carrito de reserva con formulario de huéspedes, cálculo de precio y confirmación.

| ID    | Escenario                                              | Resultado |
|-------|--------------------------------------------------------|-----------|
| A     | Carga correcta de datos de reserva y catálogo          | ✅ PASS   |
| B     | Validación del formulario de huéspedes                 | ✅ PASS   |
| C     | Confirmación de reserva y redirección al pago          | ✅ PASS   |


---

##### 6. `my-reservations-flow.cy.ts` — Mis Reservas

Valida la página de gestión de reservas del usuario con filtros y acciones.

| ID    | Escenario                                              | Resultado |
|-------|--------------------------------------------------------|-----------|
| A     | Renderizado inicial y carga de datos (Happy Path)      | ✅ PASS   |
| B     | Filtros por estado (Confirmadas / Pendientes / Canceladas) | ✅ PASS |
| C     | Cancelación de reserva desde la lista                  | ✅ PASS   |


---

##### 7. `reservation-status-flow.cy.ts` — Estado de Reserva (HU-Web-ReservationStatus)

Valida la pantalla de resumen/estado de una reserva específica.

| ID    | Escenario                                              | Resultado |
|-------|--------------------------------------------------------|-----------|
| A     | Resumen de reserva confirmada                          | ✅ PASS   |
| B     | Resumen de reserva pendiente                           | ✅ PASS   |
| C     | Manejo de reserva no encontrada                        | ✅ PASS   |

---

### partner-web — Angular

**Ruta:** `Frontend/partner-web/cypress/e2e/`

**Herramientas:** Cypress 13.x · TypeScript · cypress-mochawesome-reporter

#### Suites de prueba

##### 1. `login-flow.cy.ts` — Login de Partner (HU-Partner-Login)

Valida el flujo de inicio de sesión del socio.

| ID    | Escenario                                              | Resultado |
|-------|--------------------------------------------------------|-----------|
| A     | Login exitoso redirige al Home y almacena tokens       | ✅ PASS   |
| B     | Login con credenciales incorrectas muestra error       | ✅ PASS   |
| C     | Login con campos vacíos muestra validaciones           | ✅ PASS   |
| D     | Redirección automática si ya hay sesión activa         | ✅ PASS   |



---

##### 2. `home-flow.cy.ts` — Home y Navegación del Partner (HU-Partner-Home)

Valida el dashboard principal del socio incluyendo carga de perfil y estados.

| ID    | Escenario                                              | Resultado |
|-------|--------------------------------------------------------|-----------|
| A     | Muestra perfil del usuario con hotel asignado          | ✅ PASS   |
| B     | Muestra mensaje cuando el usuario no tiene hotel       | ✅ PASS   |
| C     | Muestra error si falla la carga del perfil (500)       | ✅ PASS   |
| D     | Muestra estado de carga mientras se obtiene el perfil  | ✅ PASS   |

---

## Pruebas Unitarias — Frontend

### user-web — Karma / Jasmine (103 pruebas, 100% aprobadas)

**Ruta:** `Frontend/user-web/src/`

**Herramientas:** Karma 6.4 · Jasmine 5.1 · Chrome Headless 147 · karma-coverage

**Resultado:** `TOTAL: 103 SUCCESS` — ejecutado el 03/05/2026, Chrome Headless 147.0.0.0 (Mac OS)

#### Resultados de cobertura (ejecución real del 03/05/2026)

| Métrica       | Cobertura   | Cubierto / Total |
|---------------|-------------|------------------|
| **Statements** | **49.88%** | 435 / 872        |
| **Branches**   | **29.21%** | 116 / 397        |
| **Functions**  | **47.68%** | 103 / 216        |
| **Lines**      | **48.88%** | 395 / 808        |

#### Suites de prueba

| Archivo spec                          | Suite / Componente              | Descripción                                              |
|---------------------------------------|---------------------------------|----------------------------------------------------------|
| `app.spec.ts`                         | `App`                           | Renderizado raíz de la aplicación                        |
| `core/services/auth.spec.ts`          | `AuthService`                   | Login, registro, confirmación, sesión y tokens           |
| `core/services/booking.spec.ts`       | `BookingService`                | Creación y gestión de reservas via API                   |
| `core/services/search.spec.ts`        | `SearchService`                 | Autocompletado de destinos y búsqueda de hospedajes      |
| `core/services/my-reservations.spec.ts` | `MyReservationsService`       | Carga y filtrado de reservas del usuario                 |
| `core/services/reservation-status.resolver.spec.ts` | `resolveReservationStatus` / `getStatusLabel` | Resolución de estado de reserva y etiquetas |
| `core/store/booking-store.spec.ts`    | `BookingStore`                  | Estado reactivo del carrito de reserva                   |
| `shared/components/header/header.spec.ts` | `HeaderComponent`           | Renderizado y comportamiento del encabezado              |
| `shared/components/footer/footer.spec.ts` | `FooterComponent`           | Renderizado del pie de página                            |
| `shared/components/search-bar/search-bar.spec.ts` | `SearchBarComponent` | Formulario de búsqueda con validaciones                 |
| `pages/my-reservations-page/my-reservations-page.spec.ts` | `MyReservationsPage` | Integración de página con filtros y estado          |

---

### partner-web — Karma / Jasmine (173 pruebas, 100% aprobadas)

**Ruta:** `Frontend/partner-web/src/`

**Herramientas:** Karma 6.4 · Jasmine 5.2 · Chrome 147 · karma-coverage

**Resultado:** `TOTAL: 173 SUCCESS` — ejecutado el 03/05/2026, Chrome 147.0.0.0 (Mac OS)

#### Resultados de cobertura (ejecución real del 03/05/2026)

| Métrica       | Cobertura   | Cubierto / Total |
|---------------|-------------|------------------|
| **Statements** | **96.08%** | 368 / 383        |
| **Branches**   | **91.73%** | 111 / 121        |
| **Functions**  | **95.41%** | 104 / 109        |
| **Lines**      | **96.61%** | 342 / 354        |

#### Suites de prueba

| Archivo spec                          | Suite                           | Pruebas | Resultado |
|---------------------------------------|---------------------------------|---------|-----------|
| `app.component.spec.ts`               | `AppComponent`                  | ~5      | ✅ PASS   |
| `core/guards/auth.guard.spec.ts`      | `authGuard`                     | ~8      | ✅ PASS   |
| `core/services/auth.service.spec.ts`  | `AuthService`                   | ~20     | ✅ PASS   |
| `core/interceptors/auth.interceptor.spec.ts` | `authInterceptor`        | ~15     | ✅ PASS   |
| `features/auth/login/login.component.spec.ts` | `LoginComponent`        | ~25     | ✅ PASS   |
| `features/home/home.component.spec.ts` | `HomeComponent`                | ~30     | ✅ PASS   |
| `features/home/components/ajustes-temporada/ajustes-temporada.component.spec.ts` | `AjustesTemporadaComponent` | ~25 | ✅ PASS |
| `features/home/components/precios-por-habitacion/precios-por-habitacion.component.spec.ts` | `PreciosPorHabitacionComponent` | ~20 | ✅ PASS |
| `shared/components/navbar/navbar.component.spec.ts` | `NavbarComponent`  | ~18     | ✅ PASS   |
| **Total**                             |                                 | **173** | **✅ 173/173** |


---

### mobile-app — Flutter Test

**Ruta:** `Frontend/mobile-app/test/`

**Herramientas:** `flutter_test` (Dart SDK ^3.11.1)

#### Suites de prueba

| Archivo de prueba                           | Descripción                                              |
|---------------------------------------------|----------------------------------------------------------|
| `models_test.dart`                          | Serialización/deserialización de modelos (`Hotel`, `LocationSuggestion`) |
| `widget_test.dart`                          | Prueba de widget raíz de la aplicación                   |
| **Servicios**                               |                                                          |
| `services/cache_service_test.dart`          | Almacenamiento y recuperación de resultados en caché     |
| `services/connectivity_service_test.dart`   | Detección de conectividad online/offline                 |
| `services/search_service_test.dart`         | Peticiones HTTP de búsqueda de hospedajes                |
| **ViewModels**                              |                                                          |
| `view_models/login_view_model_test.dart`    | Lógica de autenticación del viajero                      |
| `view_models/register_view_model_test.dart` | Lógica de registro de nuevo usuario                      |
| `view_models/search_view_model_test.dart`   | Estado de búsqueda: offline, caché, paginación           |
| **Vistas**                                  |                                                          |
| `views/busqueda_view_test.dart`             | Widget de búsqueda (formulario)                          |
| `views/login_view_test.dart`                | Widget de login                                          |
| `views/register_view_test.dart` / `register_form_test.dart` | Formulario de registro            |
| `views/resultados_view_test.dart`           | Listado de resultados de búsqueda                        |
| `views/main_navigation_view_test.dart`      | Navegación principal entre secciones                     |
| **Widgets**                                 |                                                          |
| `widgets/`                                  | Pruebas de componentes reutilizables                     |



---

## Pruebas Unitarias — Backend

Todos los microservicios del backend usan **pytest** con mocking via `monkeypatch` y `unittest.mock`. Las pruebas son independientes de base de datos real y de servicios externos.

### authservice

**Ruta:** `Backend/authservice/tests/`

**Cobertura de archivos XML:** `Backend/authservice/test-results/coverage.xml`

| Archivo de prueba               | Casos cubiertos                                                    | Tests |
|---------------------------------|--------------------------------------------------------------------|-------|
| `test_auth_service.py`          | Autenticación exitosa/fallida, refresh de tokens, registro, confirmación de cuenta, validación de configuración Cognito | ~25 |
| `test_user_service.py`          | Búsqueda de usuario por email/username, creación/actualización de usuario, activación de cuenta | ~12 |
| `test_security.py`              | Obtención y caché de JWK keys, validación de token Cognito, casos de token expirado/inválido | ~5 |
| `test_routes_and_main.py`       | Endpoints: `/` health, `/auth/login`, `/auth/login` (form), `/auth/me`, `/auth/refresh`, `/auth/register`, `/auth/confirm` | ~10 |
| `test_infrastructure.py`        | Ciclo de vida de DB, `init_db`, seed de SQLite, modelo `repr`     | ~6   |
| `test_session_service.py`       | Importación del módulo de sesión                                   | 1    |
| `test_dependencies_auth.py`     | Dependencias de autenticación FastAPI                             | ~3   |
| **Total (medido)**              |                                                                    | **73** |

---

### booking

**Ruta:** `Backend/booking/tests/`

| Archivo de prueba               | Casos cubiertos                                                    | Tests |
|---------------------------------|--------------------------------------------------------------------|-------|
| `test_reserva_dominio.py`       | Creación de reserva en HOLD, formalización, confirmación, cancelación, expiración, estados inválidos | ~10 |
| `test_reserva_comandos.py`      | Comandos de reserva: CrearReservaHold, Formalizar, Confirmar, Cancelar | ~2 |
| `test_reserva_eventos.py`       | Eventos de dominio: herencia, payload, fechas                      | ~4   |
| `test_reserva_handlers.py`      | Handlers de comandos y eventos de la saga                          | ~8   |
| `test_booking_api.py`           | Endpoints REST de reserva                                          | ~6   |
| `test_saga_dominio.py`          | (Preparado para pruebas de saga — en desarrollo)                   | —    |
| `test_dispatcher_routing.py`    | (Preparado para pruebas de dispatcher — en desarrollo)             | —    |
| **Total (medido)**              |                                                                    | **58** |

---

### catalog

**Ruta:** `Backend/catalog/tests/`

| Archivo de prueba               | Casos cubiertos                                                    | Tests |
|---------------------------------|--------------------------------------------------------------------|-------|
| `test_entities.py`              | Entidades de dominio: Propiedad, Categoría, Ubicación, Dinero, Regla de cancelación | ~10 |
| `test_commands.py`              | Comandos: CreateProperty, RegisterCategory, UpdateInventory        | ~12  |
| `test_view_detail.py`           | Detalle de categoría, galería (máx. 10), portada, rating, reseñas, amenidades | ~12 |
| `test_calculate_room_price.py`  | Cálculo de precio de habitación por fechas y temporada             | ~8   |
| `test_api_router.py`            | Endpoints REST del catálogo                                        | ~5   |
| `test_rabbitmq_config.py`       | Conexión RabbitMQ: éxito en primer intento, reintentos hasta fallo | ~2   |
| `test_runtime.py`               | Startup / shutdown del microservicio                               | ~3   |
| **Total (medido)**              |                                                                    | **129** |

---

### payment

**Ruta:** `Backend/payment/tests/`

| Archivo de prueba               | Casos cubiertos                                                    | Tests |
|---------------------------------|--------------------------------------------------------------------|-------|
| `test_app.py`                   | Endpoints: aceptación de tokens Wompi, healthcheck, crear pago, tokenizar tarjeta, pago con tarjeta, obtener pago, webhook de aprobación | ~20 |
| `test_handlers.py`              | Handlers: procesar pago (modo auto-approve y Wompi), reversar pago | ~4 |
| `test_process_payment.py`       | Caso de uso de procesamiento de pago                               | ~4   |
| `test_refund_payment.py`        | Caso de uso de reverso de pago                                     | ~3   |
| `test_domain_events.py`         | Eventos de dominio del módulo de pagos                             | ~3   |
| `test_database_config.py`       | Configuración de base de datos                                     | ~2   |
| `test_runtime_and_rabbitmq.py`  | Runtime del microservicio y conexión RabbitMQ                      | ~3   |
| **Total (medido)**              |                                                                    | **41** |

---

### search

**Ruta:** `Backend/search/tests/`

| Archivo de prueba               | Casos cubiertos                                                    | Tests |
|---------------------------------|--------------------------------------------------------------------|-------|
| `test_use_cases.py`             | Caso de uso de búsqueda: resultados, vacíos, estrategia de ordenamiento, mapping de coordenadas, validación de fechas | ~10 |
| `test_strategies.py`            | Estrategias de ordenamiento: precio ascendente, ranking, abstracta | ~7   |
| `test_destinations.py`          | Autocompletado: resultados, vacíos, query corta, repositorio no disponible | ~5 |
| `test_entities.py`              | Entidades de dominio del módulo de búsqueda                        | ~5   |
| `test_api.py`                   | Endpoints REST de búsqueda                                         | ~4   |
| `test_postgres_repository.py`   | Repositorio PostgreSQL de búsqueda                                 | ~4   |
| `test_postgres_destination_repository.py` | Repositorio de destinos en PostgreSQL                    | ~3   |
| **Total (medido)**              |                                                                    | **65** |

---

### pms-integration

**Ruta:** `Backend/pms-integration/tests/`

| Archivo de prueba               | Casos cubiertos                                                    | Tests |
|---------------------------------|--------------------------------------------------------------------|-------|
| `test_pms.py`                   | Confirmar reserva (existente, bloqueada, exitosa, error inesperado), cancelar reserva, endpoints del router | ~10 |
| `test_pms_concurrency.py`       | Prevención de overbooking concurrente, rebloqueo tras cancelación  | 3    |
| `test_runtime_and_rabbitmq.py`  | Startup del consumer thread, publicación en event bus, conexión RabbitMQ | 5 |
| **Total (medido)**              |                                                                    | **18** |

---

### notification

**Ruta:** `Backend/notification/tests/`

| Archivo de prueba     | Descripción                        | Tests |
|-----------------------|------------------------------------|-------|
| `test_notification.py`| Smoke test del módulo de notificación | 1  |


---

### partner-management

**Ruta:** `Backend/partner-management/tests/`

| Archivo de prueba   | Descripción                                | Tests |
|---------------------|--------------------------------------------|-------|
| `test_smoke.py`     | Smoke test del servicio de gestión de socios | 1   |


---

## Análisis de cobertura

> Todos los valores son **medidos realmente** con `pytest --cov` (Python 3.12) y `karma-coverage` (Angular). Fecha de ejecución: **03/05/2026**.

### Frontend

#### partner-web (Angular · karma-coverage · Chrome 147)

```
=============================== Coverage summary ===============================
Statements   : 96.08% ( 368/383 )
Branches     : 91.73% ( 111/121 )
Functions    : 95.41% ( 104/109 )
Lines        : 96.61% ( 342/354 )
================================================================================
```

#### user-web (Angular · karma-coverage · Chrome Headless 147)

```
=============================== Coverage summary ===============================
Statements   : 49.88% ( 435/872 )
Branches     : 29.21% ( 116/397 )
Functions    : 47.68% ( 103/216 )
Lines        : 48.88% ( 395/808 )
================================================================================
```

### Backend

| Servicio | Statements | Cubiertos | Omitidos | Cobertura |
|----------|-----------|-----------|----------|-----------|
| authservice | 1183 | 1162 | 21 | **98%** |
| catalog | 2511 | 2041 | 470 | **81%** |
| pms-integration | 633 | 553 | 80 | **87%** |
| payment | 1191 | 1000 | 191 | **84%** |
| search | 1078 | 719 | 359 | **67%** |
| booking | 2581 | 1526 | 1055 | **59%** |
| partner-management | 9 | 2 | 7 | **22%** |
| notification | 123 | 2 | 121 | **2%** |

---
