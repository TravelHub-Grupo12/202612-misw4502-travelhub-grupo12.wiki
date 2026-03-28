

# Diccionario de Datos Consolidado: Modelo de Dominio TravelHub MVP
<img alt="EspecificaciónTecnicaVistaInformación3 0" src="https://github.com/user-attachments/assets/2a34c0da-2456-47eb-9e97-e8ba05b95216" />


Este documento consolida todas las entidades, raíces de agregados y objetos de valor que componen el modelo de dominio del sistema, detallando sus campos, descripciones y ejemplos prácticos.

---

## 1. Agregado Socio (Partner)

Gestiona la identidad corporativa de las agencias u hoteles y su configuración técnica.

### Entidad: `Partner` (Raíz)

| Campo              | Descripción                                                              | Ejemplo                                                    |
|:------------------ |:------------------------------------------------------------------------ |:---------------------------------------------------------- |
| **ID_Partner**     | Identificador único universal del socio.                                 | `550e8400-e29b-41d4-a716-446655440000`                     |
| **Nombre_Legal**   | Razón social o nombre registrado de la empresa.                          | `Hoteles Globales S.A.S.`                                  |
| **NIT_TaxID**      | Número de identificación tributaria o fiscal.                            | `900.123.456-7`                                            |
| **Datos_Contacto** | Objeto de Valor (`VO_Contacto`) con la información para ubicar al socio. | `{Email: "gerencia@hotel.com", Telefono: "+573001234567"}` |

### Entidad: `Configuracion_PMS`

| Campo                     | Descripción                                            | Ejemplo                           |
|:------------------------- |:------------------------------------------------------ |:--------------------------------- |
| **ID_Config**             | Identificador único de la configuración.               | `a1b2c3d4-e5f6-...`               |
| **Tipo_PMS**              | Sistema de gestión hotelera utilizado (Enum).          | `CLOUDBEDS` (Otros: OPERA, MEWS)  |
| **Endpoint_API**          | URL de conexión para la sincronización con el PMS.     | `https://api.cloudbeds.com/v1.1/` |
| **Ultima_Sincronizacion** | Fecha y hora exacta del último cruce exitoso de datos. | `2026-03-27T08:30:00Z`            |

---

## 2. Agregado Inventario

Gestiona el contenido estático de las propiedades y el contenido dinámico (cupos y disponibilidad) optimizado para OTA.

### Entidad: `Propiedad` (Raíz)

| Campo                   | Descripción                                                            | Ejemplo                                                                           |
|:----------------------- |:---------------------------------------------------------------------- |:--------------------------------------------------------------------------------- |
| **ID_Propiedad**        | Identificador único del hotel o alojamiento.                           | `f47ac10b-58cc-4372-a567-0e02b2c3d479`                                            |
| **Nombre**              | Nombre comercial de la propiedad.                                      | `Hotel Boutique Las Palmas`                                                       |
| **Estrellas**           | Categoría del hotel en número de estrellas.                            | `4`                                                                               |
| **Ubicacion**           | Objeto de Valor (`VO_Direccion`) con la jerarquía geográfica completa. | `{Ciudad: "Cartagena", Pais: "Colombia", Coordenadas: {Lat: 10.42, Lng: -75.54}}` |
| **Porcentaje_Impuesto** | Carga impositiva aplicable a la propiedad (ej. IVA).                   | `19.00`                                                                           |

### Entidad: `Categoria_Habitacion`

| Campo                    | Descripción                                               | Ejemplo                                              |
|:------------------------ |:--------------------------------------------------------- |:---------------------------------------------------- |
| **ID_Categoria**         | Identificador único del tipo de habitación.               | `c987d654-...`                                       |
| **Codigo_Mapeo_PMS**     | ID externo utilizado por el PMS para sincronizar.         | `ROOM-DLX-01`                                        |
| **Nombre_Comercial**     | Nombre legible para el cliente.                           | `Habitación Deluxe con Vista al Mar`                 |
| **Descripcion**          | Texto descriptivo de las características.                 | `Amplia habitación de 40m2 con balcón privado...`    |
| **Precio_Base**          | Objeto de Valor (`VO_Dinero`) con la tarifa estándar.     | `{Monto: 350000.00, Moneda: "COP"}`                  |
| **Capacidad_Pax**        | Número máximo de personas permitidas.                     | `4`                                                  |
| **Politica_Cancelacion** | Objeto de Valor (`VO_Regla`) con las reglas de reembolso. | `{Dias_Anticipacion: 5, Porcentaje_Penalidad: 50.0}` |

### Entidad: `Media`

| Campo        | Descripción                                       | Ejemplo                                        |
|:------------ |:------------------------------------------------- |:---------------------------------------------- |
| **ID_Media** | Identificador único del recurso multimedia.       | `m3d1a-9876-abcd`                              |
| **URL_Full** | Ruta absoluta donde está alojada la imagen/video. | `https://cdn.travelhub.com/h/hotel/deluxe.jpg` |
| **Tipo**     | Formato o categoría del recurso (Enum).           | `IMAGEN_GALERIA` (Otros: `FOTO_PORTADA`)       |
| **Orden**    | Número que determina la posición en la vista.     | `1`                                            |

### Entidad: `Amenidad`

| Campo           | Descripción                                 | Ejemplo              |
|:--------------- |:------------------------------------------- |:-------------------- |
| **ID_Amenidad** | Identificador único del servicio.           | `am3n-1122-3344`     |
| **Nombre**      | Nombre descriptivo del servicio.            | `Aire Acondicionado` |
| **Icono**       | Referencia al icono vectorizado para la UI. | `fa-snowflake`       |

### Entidad: `Inventario`

| Campo                 | Descripción                                   | Ejemplo              |
|:--------------------- |:--------------------------------------------- |:-------------------- |
| **ID_Inventario**     | ID único del registro de stock.               | `inv-2026-05-10-dlx` |
| **Fecha**             | Día exacto al que corresponde este cupo.      | `2026-05-10`         |
| **Cupos_Totales**     | Capacidad máxima real para este tipo.         | `10`                 |
| **Cupos_Disponibles** | Habitaciones libres que aún se pueden vender. | `3`                  |

---

## 3. Agregado Reserva

Motor transaccional que maneja el estado de la reserva y su pago asociado.

### Entidad: `Reserva` (Raíz)

| Campo                        | Descripción                                               | Ejemplo                               |
|:---------------------------- |:--------------------------------------------------------- |:------------------------------------- |
| **ID_Reserva**               | Identificador único de la reserva interna.                | `r2d2c3po-1234-...`                   |
| **ID_Categoria**             | Referencia a la habitación reservada.                     | `c987d654-...`                        |
| **Codigo_Confirmacion_OTA**  | Localizador amigable para el viajero.                     | `TH-98X2P`                            |
| **Codigo_Localizador_PMS**   | Localizador devuelto por el sistema del hotel.            | `PMS-45992`                           |
| **Estado**                   | Estado del ciclo de vida (Enum).                          | `CONFIRMADA`                          |
| **Fecha_CheckIn / CheckOut** | Fechas de la estadía.                                     | `2026-05-10` / `2026-05-15`           |
| **Ocupacion**                | Objeto de Valor (`VO_Pax`) con distribución de huéspedes. | `{Adultos: 2, Niños: 1, Infantes: 0}` |

### Entidad: `Pago`

| Campo                   | Descripción                            | Ejemplo                              |
|:----------------------- |:-------------------------------------- |:------------------------------------ |
| **ID_Pago**             | Identificador del intento de cobro.    | `pago-778899`                        |
| **Referencia_Pasarela** | ID de la transacción externa.          | `txn_3Mabcd1234`                     |
| **Monto**               | Objeto de Valor (`VO_Dinero`) cobrado. | `{Monto: 1750000.00, Moneda: "COP"}` |
| **Estado**              | Estado del flujo financiero (Enum).    | `APROBADO`                           |

---

## 4. Agregado Orquestación / SAGA

Coordina los flujos distribuidos para evitar inconsistencias en el ecosistema.

### Entidad: `Saga_Instance` (Raíz Técnica)

| Campo             | Descripción                                 | Ejemplo                     |
|:----------------- |:------------------------------------------- |:--------------------------- |
| **ID_Instancia**  | ID único de esta ejecución del flujo.       | `saga-inst-001`             |
| **ID_Reserva**    | Reserva vinculada a esta orquestación.      | `r2d2c3po-1234-...`         |
| **ID_Flujo**      | Nombre del proceso orquestado.              | `CREACION_RESERVA_ESTANDAR` |
| **Estado_Global** | Estado de la máquina de estados de la saga. | `COMPLETADO`                |
| **Paso_Actual**   | Índice del paso actual.                     | `3`                         |

### Entidad: `Saga_Definition` (Raíz Configuración)

| Campo        | Descripción                                   | Ejemplo                     |
|:------------ |:--------------------------------------------- |:--------------------------- |
| **ID_Flujo** | Nombre identificador del tipo de saga.        | `CREACION_RESERVA_ESTANDAR` |
| **Version**  | Número de versión del flujo.                  | `2`                         |
| **Activo**   | Bandera que indica si este flujo está en uso. | `true`                      |

### Entidad: `Saga_Step`

| Campo            | Descripción                                    | Ejemplo                   |
|:---------------- |:---------------------------------------------- |:------------------------- |
| **Index**        | Orden de ejecución del paso.                   | `1`                       |
| **Comando**      | Acción que debe ejecutar el microservicio.     | `Cmd_BloquearInventario`  |
| **Evento**       | Mensaje esperado tras el éxito.                | `Evt_InventarioBloqueado` |
| **Compensacion** | Acción para revertir cambios en caso de fallo. | `Cmd_LiberarInventario`   |

### Entidad: `Saga_Execution_Log`

| Campo                | Descripción                              | Ejemplo                                   |
|:-------------------- |:---------------------------------------- |:----------------------------------------- |
| **ID_Log**           | Identificador de esta línea de registro. | `log-998877`                              |
| **Tipo_Mensaje**     | Clasificación del log (Enum).            | `EVENTO_RECIBIDO`                         |
| **Accion**           | Nombre de la acción registrada.          | `Evt_PagoAprobado`                        |
| **Payload_Snapshot** | Copia exacta (JSONB) de los datos.       | `{"monto": 350000, "pasarela": "Stripe"}` |
| **Fecha_Registro**   | Timestamp con precisión de milisegundos. | `2026-03-27T21:28:15.345Z`                |

---

## 5. Agregado Notificación

Maneja la comunicación asíncrona (alertas, vouchers).

### Entidad: `Notificacion` (Raíz)

| Campo               | Descripción                                      | Ejemplo                             |
|:------------------- |:------------------------------------------------ |:----------------------------------- |
| **ID_Notificacion** | Identificador único del mensaje.                 | `notif-aa11-bb22`                   |
| **ID_Reserva**      | ID de la reserva a la que pertenece.             | `r2d2c3po-1234-...`                 |
| **Canal**           | Medio por el cual se comunicará (Enum).          | `EMAIL` (Otros: `SMS`, `WHATSAPP`)  |
| **Estado**          | Estado de la entrega (Enum).                     | `ENTREGADO`                         |
| **Voucher_Link**    | URL segura para descargar el comprobante en PDF. | `https://travelhub.com/v/xt89j-pdf` |

---

## 6. Agregados de Soporte

Sistemas transversales para seguridad, auditoría y calidad.

### Entidad: `Usuario` (Raíz)

| Campo                   | Descripción                                 | Ejemplo                                     |
|:----------------------- |:------------------------------------------- |:------------------------------------------- |
| **ID_Usuario**          | Identificador único de la persona.          | `usr-8899-0011`                             |
| **Email**               | Correo electrónico usado para el login.     | `j.doe@agencia.com`                         |
| **Perfil**              | Objeto de Valor (`VO_Persona`).             | `{Nombres: "John", Apellidos: "Doe"...}`    |
| **Rol**                 | Objeto de Valor (`VO_Acceso`).              | `{Nivel: "HOTELERO", Permisos: ["EDITAR"]}` |
| **ID_Partner_Asociado** | Referencia al Partner (nulo si es viajero). | `550e8400-e29b-...`                         |

### Entidad: `LogAuditoria` (Raíz)

| Campo         | Descripción                              | Ejemplo                                           |
|:------------- |:---------------------------------------- |:------------------------------------------------- |
| **ID_Log**    | Identificador del registro de auditoría. | `audit-12345`                                     |
| **Accion**    | Qué hizo el usuario (Enum).              | `MODIFICAR_TARIFA`                                |
| **Timestamp** | Cuándo ocurrió la acción.                | `2026-03-27T08:15:00Z`                            |
| **Detalle**   | Objeto de Valor (`VO_Contexto`).         | `{Direccion_IP: "190.158...", User_Agent: "..."}` |

### Entidad: `Reseña` (Raíz)

| Campo            | Descripción                            | Ejemplo                              |
|:---------------- |:-------------------------------------- |:------------------------------------ |
| **ID_Reseña**    | Identificador único del comentario.    | `rev-5544-3322`                      |
| **ID_Propiedad** | A qué hotel pertenece esta evaluación. | `f47ac10b-58cc-...`                  |
| **Calificacion** | Objeto de Valor (`VO_Score`).          | `{Valor: 4.5}`                       |
| **Comentario**   | Objeto de Valor (`VO_Texto`).          | `{Contenido: "Excelente servicio."}` |

---

## 7. Modelo de Lectura (CQRS Search Index)

Proyección aplanada optimizada para búsquedas de alta velocidad (Redis / ElasticSearch).

### Entidad: `Search_Index` (ReadModel)

| Campo                           | Descripción                                      | Ejemplo                              |
|:------------------------------- |:------------------------------------------------ |:------------------------------------ |
| **ID_Propiedad / Categoria**    | Llaves primarias referenciales.                  | `f47ac...` / `c987...`               |
| **Propiedad_Nombre**            | Nombre desnormalizado para texto libre.          | `Hotel Boutique Las Palmas`          |
| **Imagen_Principal_URL**        | Foto de portada pre-cargada.                     | `https://cdn.../portada.jpg`         |
| **Ciudad / Pais / Coordenadas** | Jerarquía geográfica para filtros de mapa.       | `Cartagena` / `Colombia`             |
| **Rating_Promedio**             | Promedio de las reseñas pre-calculado.           | `4.8`                                |
| **Precio_Base / Moneda**        | Tarifa estándar aplanada para filtros de precio. | `350000.00` / `COP`                  |
| **Cupos_Disponibles_Fechas**    | Mapa de fechas y disponibilidad exacta.          | `{"2026-03-11": 5, "2026-03-12": 2}` |

---

## 8. Objetos de Valor (Value Objects)

Clases inmutables que encapsulan atributos con reglas de validación intrínsecas, sin identidad propia.

### Negocio y Finanzas

| Objeto de Valor | Campo                  | Descripción y Validación                      | Ejemplo     |
|:--------------- |:---------------------- |:--------------------------------------------- |:----------- |
| **VO_Dinero**   | `Monto`                | Valor numérico decimal. *Regla: No negativo.* | `350000.00` |
|                 | `Moneda`               | Código de la divisa (String/Enum).            | `"COP"`     |
| **VO_Regla**    | `Dias_Anticipacion`    | Entero indicando hasta cuándo aplica.         | `5`         |
|                 | `Porcentaje_Penalidad` | Decimal a descontar. *Regla: Entre 0 y 100.*  | `50.0`      |
| **VO_Pax**      | `Adultos`              | Cantidad de adultos. *Regla: Debe ser >= 1.*  | `2`         |
|                 | `Niños`                | Cantidad de niños.                            | `1`         |
|                 | `Infantes`             | Cantidad de bebés.                            | `0`         |

### Identidad y Contacto

| Objeto de Valor | Campo                  | Descripción y Validación                 | Ejemplo                      |
|:--------------- |:---------------------- |:---------------------------------------- |:---------------------------- |
| **VO_Persona**  | `Nombres`              | Nombres de pila del individuo.           | `"María Camila"`             |
|                 | `Apellidos`            | Apellidos del individuo.                 | `"Gómez Restrepo"`           |
|                 | `Tipo_Documento`       | Clasificación del ID.                    | `"CC"`                       |
|                 | `Numero_Documento`     | Identificación alfanumérica.             | `"1061234567"`               |
| **VO_Contacto** | `Email_Corporativo`    | Correo validado con Regex.               | `"reservas@hotelpalmas.com"` |
|                 | `Telefono`             | Número con indicativo internacional.     | `"+573109876543"`            |
|                 | `Direccion_Legal`      | Dirección registrada para facturación.   | `"Cra 7 # 12-34"`            |
| **VO_Acceso**   | `Nivel`                | Rol general en el sistema (Enum).        | `"HOTELERO"`                 |
|                 | `Permisos_Especificos` | Lista de acciones granulares permitidas. | `["VER_RESERVAS"]`           |

### Ubicación y Trazabilidad

| Objeto de Valor  | Campo              | Descripción y Validación             | Ejemplo                        |
|:---------------- |:------------------ |:------------------------------------ |:------------------------------ |
| **VO_Direccion** | `Direccion_Fisica` | Nomenclatura exacta de la propiedad. | `"Calle de la Moneda # 3-22"`  |
|                  | `Ciudad`           | Municipio. *Regla: Obligatorio.*     | `"Popayán"`                    |
|                  | `Estado_Provincia` | Departamento o provincia.            | `"Cauca"`                      |
|                  | `Pais`             | Nación. *Regla: Obligatorio.*        | `"Colombia"`                   |
|                  | `Coordenadas`      | Objeto anidado de tipo `VO_Geo`.     | `{Lat: 2.4419, Lng: -76.6063}` |
| **VO_Geo**       | `Latitud`          | Decimal. *Regla: Rango -90 a 90.*    | `2.4419`                       |
|                  | `Longitud`         | Decimal. *Regla: Rango -180 a 180.*  | `-76.6063`                     |
| **VO_Contexto**  | `Direccion_IP`     | Origen de red de la petición.        | `"181.53.xxx.xxx"`             |
|                  | `User_Agent`       | Información del navegador/app.       | `"Mozilla/5.0..."`             |
|                  | `Payload`          | Instantánea (JSONB) de datos.        | `{"accion": "login"}`          |

### Soporte y Calidad

| Objeto de Valor | Campo       | Descripción y Validación                          | Ejemplo                       |
|:--------------- |:----------- |:------------------------------------------------- |:----------------------------- |
| **VO_Score**    | `Valor`     | Calificación numérica. *Regla: Entre 1.0 y 5.0.*  | `4.8`                         |
| **VO_Texto**    | `Contenido` | Texto libre ingresado. *Regla: Sanitización XSS.* | `"La estadía fue excelente."` |

# Mapeo de Microservicios y Dominios: TravelHub

Esta tabla resume la distribución de responsabilidades, agregados y entidades de dominio a través de la arquitectura de microservicios de TravelHub.

| Microservicio                | Agregados                                                      | Entidades de Dominio (Raíces y Locales)                                            |
|:---------------------------- |:-------------------------------------------------------------- |:---------------------------------------------------------------------------------- |
| **PartnerManagementService** | Agregado_Socio<br><br>Agregado_Inventario (Contenido Estático) | Partner, Configuracion_PMS |
| **SyncCatalogService**              | Agregado_Inventario (Contenido Dinámico)                       | <br><br>Propiedad, Categoria_Habitacion, Media, Amenidad,Inventario (Dueño de los cupos y la sincronización ARI)                            |
| **BookingService**           | Agregado_Reserva (Core)<br><br>Agregado_Orquestacion (SAGA)    | Reserva<br><br>Saga_Definition, Saga_Step, Saga_Instance, Saga_Execution_Log       |
| **SearchService**            | Modelo_Lectura (CQRS)                                          | Search_Index (Proyección de solo lectura optimizada)                               |
| **PaymentsService**          | Agregado_Reserva (Finanzas)                                    | Pago (Integración con pasarela y estado financiero)                                |
| **NotificationService**      | Agregado_Notificacion                                          | Notificacion (Canal, estado de envío y Voucher)                                    |
| **IdentityAccessService**    | Agregados_Soporte (Seguridad)                                  | Usuario (Perfiles, roles y vinculación con ID_Partner)                             |
| **AuditTraceService**        | Agregados_Soporte (Trazabilidad y Calidad)                     | LogAuditoria, Reseña (Comentarios verificados vinculados a la propiedad)           |

---

*Documentación generada para el proyecto TravelHub - MVP.*