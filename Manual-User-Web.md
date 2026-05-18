# Manual de Usuario: Portal User Web (TravelHub)

Bienvenido al **Manual de Usuario de la Plataforma TravelHub**. Este documento ha sido diseñado siguiendo el flujo natural que experimenta un usuario final dentro de la aplicación, desde su primer contacto en la página de inicio, pasando por los flujos de autenticación, la personalización de la interfaz, el motor de búsqueda, la selección y detalle de alojamientos, hasta completar el proceso de checkout y pago seguro.

---

## Índice del Flujo de Usuario
1. [Navegación Principal y Acceso Inicial](#1-navegación-principal-y-acceso-inicial)
2. [Flujo de Registro de Cuentas](#2-flujo-de-registro-de-cuentas)
3. [Verificación de Seguridad (OTP)](#3-verificación-de-seguridad-otp)
4. [Inicio de Sesión (Login)](#4-inicio-de-sesión-login)
5. [Pantalla de Bienvenida y Buscador Central](#5-pantalla-de-bienvenida-y-buscador-central)
6. [Selector de Idioma de la Interfaz](#6-selector-de-idioma-de-la-interfaz)
7. [Interfaz Adaptada a Idioma Inglés](#7-interfaz-adaptada-a-idioma-inglés)
8. [Selector de Divisa o Moneda](#8-selector-de-divisa-o-moneda)
9. [Autocompletado de Destinos](#9-autocompletado-de-destinos)
10. [Criterios de Búsqueda Consolidados](#10-criterios-de-búsqueda-consolidados)
11. [Catálogo de Resultados de Búsqueda](#11-catálogo-de-resultados-de-búsqueda)
12. [Vista Detallada del Alojamiento](#12-vista-detallada-del-alojamiento)
13. [Formulario de Checkout: Datos del Huésped](#13-formulario-de-checkout-datos-del-huésped)
14. [Validación y Activación del Checkout](#14-validación-y-activación-del-checkout)
15. [Pantalla de Pasarela de Pago Embebida](#15-pantalla-de-pasarela-de-pago-embebida)
16. [Interfaz Externa de Pagos (Wompi)](#16-interfaz-externa-de-pagos-wompi)
17. [Formulario de Pago Electrónico (PSE)](#17-formulario-de-pago-electrónico-pse)
18. [Confirmación de Transacción Aprobada](#18-confirmación-de-transacción-aprobada)
19. [Confirmación de Reserva en TravelHub](#19-confirmación-de-reserva-en-travelhub)
20. [Menú de Perfil de Usuario Autenticado](#20-menú-de-perfil-de-usuario-autenticado)
21. [Panel de Gestión "Mis Reservaciones"](#21-panel-de-gestión-mis-reservaciones)

---

### 1. Navegación Principal y Acceso Inicial
La barra de navegación superior actúa como el centro de control global de la experiencia de usuario antes de iniciar sesión. Permite visualizar la identidad de la marca **TravelHub**, y dispone de menús desplegables dedicados a la internacionalización del portal, tales como el selector de idiomas y el selector de monedas locales (por defecto en Pesos Colombianos, COP). Asimismo, presenta un botón colapsable de accesibilidad con las opciones de "Registrarse" o "Iniciar sesión".

<img  alt="image" src="https://github.com/user-attachments/assets/c35af85c-468b-4375-89af-d78fd09144bf" />

---

### 2. Flujo de Registro de Cuentas
Al seleccionar la opción de registro, se despliega el formulario **"Crear Cuenta"**. Este componente requiere que el usuario ingrese sus datos de identidad y contacto básicos: nombres, apellidos, correo electrónico institucional o personal, un número de teléfono celular válido y el establecimiento de una contraseña segura. Adicionalmente, cuenta con un mecanismo de inicio de sesión rápido federado mediante el proveedor de identidad de **Google** para agilizar el alta de nuevos clientes.

> **Ubicación de la Captura:** `image_621c29.png`

---

### 3. Verificación de Seguridad (OTP)
Con el fin de mitigar registros fraudulentos y validar la autenticidad del canal de comunicación del usuario, el sistema implementa un segundo factor de autenticación de paso único. Se presenta la pantalla de **"Verificación de Correo"**, la cual solicita el ingreso de un código numérico (OTP) de 6 dígitos que ha sido despachado de forma automatizada al buzón de correo previamente registrado.

> **Ubicación de la Captura:** `image_621c62.png`

---

### 4. Inicio de Sesión (Login)
La interfaz de **"Iniciar Sesión"** ofrece un acceso unificado para los usuarios recurrentes. Solicita las credenciales de correo electrónico y contraseña. Cuenta con accesos directos para la recuperación de contraseñas olvidadas ("¿Olvidaste tu contraseña?") y mantiene la consistencia funcional al ofrecer el inicio de sesión alternativo integrado con las cuentas de Google.

> **Ubicación de la Captura:** `image_621f2f.png`

---

### 5. Pantalla de Bienvenida y Buscador Central
Una vez completada la autenticación de manera exitosa, el usuario es redirigido a la Landing Page principal, donde se genera una notificación emergente ("Toast") que confirma el inicio de sesión. En esta vista se despliega el buscador principal bajo la premisa *"¿A dónde quieres ir hoy?"*, el cual segmenta los campos de captura en cuatro dimensiones esenciales: Ubicación geográfica, fecha de check-in, fecha de check-out y número total de huéspedes.

> **Ubicación de la Captura:** `image_621f68.jpg`

---

### 6. Selector de Idioma de la Interfaz
Ubicado de forma estratégica en el navbar superior, el selector idiomático permite alternar dinámicamente el idioma de renderizado de los componentes de la aplicación. Al accionarlo, se despliega un menú flotante con las opciones locales soportadas por el sistema: **Español** e **English**, permitiendo una experiencia adaptativa e inclusiva.

> **Ubicación de la Captura:** `image_621fa6.png`

---

### 7. Interfaz Adaptada a Idioma Inglés
Muestra el comportamiento reactivo de la plataforma tras haber conmutado el idioma a inglés. El portal traduce de forma íntegra los textos del buscador principal (*"Where do you want to go today?"*), así como las etiquetas guías de los inputs (*Location, Check-in, Check-out, Guests*), garantizando la correcta localización del producto para audiencias globales.

> **Ubicación de la Captura:** `image_621fe7.jpg`

---

### 8. Selector de Divisa o Moneda
Para flexibilizar las transacciones financieras transfronterizas, la barra de herramientas integra un selector monetario multilocal. Este menú desplegable facilita la conversión en tiempo real de los precios del catálogo a monedas específicas de la región latinoamericana y global, listando opciones como: **COP** (Peso Colombiano), **PEN** (Sol Peruano), **USD** (Dólar Estadounidense), **MXN** (Peso Mexicano) y **CLP** (Peso Chileno).

> **Ubicación de la Captura:** `image_622021.png`

---

### 9. Autocompletado de Destinos
El campo de "Ubicación" del motor de búsqueda cuenta con un servicio de autocompletado predictivo conectado a la base de datos de destinos de TravelHub. Cuando el usuario ingresa las primeras letras de una palabra (por ejemplo, "Cali"), el sistema filtra e invoca sugerencias normalizadas en formato de dirección o región geográfica (ej. *"Cali, Valle del Cauca, Colombia"*), reduciendo errores tipográficos en la búsqueda.

> **Ubicación de la Captura:** `image_6222d2.jpg`

---

### 10. Criterios de Búsqueda Consolidados
Esta pantalla ejemplifica el estado óptimo del formulario de búsqueda antes del procesamiento de la consulta. Se observa el destino fijado correctamente mediante el autocompletado, las fechas del rango de hospedaje seleccionadas en el calendario flotante (ej. del 18/05/2026 al 19/05/2026) y el volumen de huéspedes configurado. El botón de búsqueda (icono de lupa) cambia a un estado activo y disponible.

> **Ubicación de la Captura:** `image_622327.jpg`

---

### 11. Catálogo de Resultados de Búsqueda
La vista de resultados de búsqueda renderiza los alojamientos que coinciden estrictamente con los filtros aplicados, bajo el encabezado **"Estancias en [Destino]"**. Los alojamientos se organizan en una cuadrícula con tarjetas informativas de alto impacto visual. Cada ítem describe de manera transparente la fotografía de la propiedad, tipo de alojamiento, calificación promedio por estrellas, amenidades clave en formato de etiquetas (ej. *Cocina, Spa, Piscina, Gym*), precio unitario por noche y el número agregado de reseñas recibidas.

> **Ubicación de la Captura:** `image_622366.jpg`

---

### 12. Vista Detallada del Alojamiento
Al seleccionar un hospedaje del catálogo, se abre su ficha detallada. Esta página presenta una galería multimedia expandida de la propiedad, un desglose completo de la descripción y servicios incluidos, y un módulo interactivo flotante en el lateral derecho para cotizaciones rápidas. Dicho módulo calcula de forma dinámica el desglose de costes: tarifa base por noches, cargo de IVA por normatividad, tarifa de servicio de la plataforma y el valor total neto, acompañado del botón de llamada a la acción "Reservar".

> **Ubicación de la Captura:** `image_6223aa.jpg`

---

### 13. Formulario de Checkout: Datos del Huésped
El inicio del proceso transaccional (Checkout) introduce una barra de estado lineal que divide el camino en tres etapas claras: **Huéspedes**, **Pago** y **Confirmación**. Para mitigar problemas de concurrencia sobre las habitaciones disponibles, el sistema activa un temporizador de bloqueo temporal (*"Tu hold expira en 14:51"*). En esta primera sección se solicita el diligenciamiento de los datos del "Huésped principal".

> **Ubicación de la Captura:** `image_62268e.jpg`

---

### 14. Validación y Activación del Checkout
Una vez que el usuario ha completado de forma satisfactoria los campos obligatorios del formulario de huéspedes (Nombres, Apellidos, Correo de contacto y Celular), la lógica del front-end valida los datos, cambiando el estado del botón principal **"Continuar con el pago"** de deshabilitado a un estado activo con cambio de color, permitiendo avanzar en el flujo mientras el temporizador sigue en marcha.

> **Ubicación de la Captura:** `image_62270d.png`

---

### 15. Pantalla de Pasarela de Pago Embebida
La segunda fase del Checkout, denominada **"Finaliza tu reserva"**, consolida el valor final de la transacción en la divisa seleccionada e introduce los términos de seguridad de la transacción. Funciona como el puente de conexión directo hacia los servicios financieros, desplegando un botón de acción masivo para realizar la pasarela segura e integrada con el operador **Wompi**.

> **Ubicación de la Captura:** `image_622748.png`

---

### 16. Interfaz Externa de Pagos (Wompi)
Al redireccionar a la pasarela de pagos de Wompi (identificada bajo el comercio del proyecto, ej. *Travelhub12*), se le presenta al usuario un ecosistema diversificado de medios de pago locales e internacionales. La pasarela opera bajo estándares PCI-DSS y muestra opciones para Tarjetas de Crédito, cuentas de ahorro o corriente por medio de transferencia electrónica **PSE**, billeteras digitales de alta penetración como **Nequi** o **DaviPlata**, pagos en efectivo en corresponsales autorizados y esquemas de financiamiento instantáneo.

> **Ubicación de la Captura:** `image_622784.png`

---

### 17. Formulario de Pago Electrónico (PSE)
En caso de que el usuario opte por la alternativa de transferencia bancaria **PSE**, el sistema de la pasarela despliega un formulario específico y normalizado. El pagador debe ingresar sus datos de identificación civil (Nombres y Apellidos), correo electrónico enlazado a su cuenta bancaria y celular para que el sistema efectúe el enrutamiento seguro hacia la entidad financiera correspondiente.

> **Ubicación de la Captura:** `image_622a8d.png`

---

### 18. Confirmación de Transacción Aprobada
Tras autorizar el cobro en el banco emisor, la pasarela de pagos emite un comprobante digital en tiempo real indicando **"¡Pago aprobado!"**. Esta pantalla contiene información crítica de auditoría: valor debitado, fecha y hora exacta, número de transacción de la red, referencia interna de cobro y ID de boleto (Ticket ID). Ofrece también dos flujos de salida: "Volver al comercio" para finalizar la experiencia de usuario o "Descargar comprobante" en formato físico.

> **Ubicación de la Captura:** `image_622b09.png`

---

### 19. Confirmación de Reserva en TravelHub
Al retornar automáticamente al portal de TravelHub tras el pago exitoso, la barra de progreso se desplaza hasta el nodo final de **"Confirmación"**. La plataforma despliega el mensaje de éxito **"¡Reserva Confirmada!"**, indicando que los vouchers de hospedaje han sido transmitidos al correo electrónico del cliente. Adicionalmente, genera de forma síncrona el "Número de confirmación" alfanumérico único de la reserva para cualquier contacto de soporte posterior.

> **Ubicación de la Captura:** `image_622b49.png`

---

### 20. Menú de Perfil de Usuario Autenticado
Cuando un usuario cuenta con una sesión activa dentro de la plataforma, el botón genérico de acceso del navbar se personaliza con su nombre y avatar. Al hacer clic sobre él, se expone un submenú contextual privado que da acceso directo al panel integral de **"Mis Reservas"**, u ofrece la opción de salida segura mediante el botón de **"Cerrar sesión"**.

> **Ubicación de la Captura:** `image_622e12.png`

---

### 21. Panel de Gestión "Mis Reservaciones"
El módulo **"Mis Reservaciones"** representa el panel administrativo del cliente dentro de TravelHub. En la parte superior, agrupa métricas consolidadas mediante contadores analíticos que dividen el volumen total de interacciones del usuario en: *Reservas Totales, Confirmadas, Pendientes de pago y Canceladas*. Debajo de estas métricas, se despliega el histórico cronológico de viajes en tarjetas interactivas que, dependiendo de su estado de negocio actual, habilitan dinámicamente flujos operativos como "Ver detalles", "Completar Pago" o disparar la solicitud de "Cancelar Reserva".

> **Ubicación de la Captura:** `image_623632.jpg`
