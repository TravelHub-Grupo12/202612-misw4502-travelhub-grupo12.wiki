## Documentación técnica

La documentación técnica de TravelHub se organiza en dos niveles complementarios:

1. **Documentación central**, ubicada en [`docs/`](D:\Code\MISW\202612-misw4502-travelhub-grupo12\docs), donde se consolida la visión transversal del sistema.
2. **Documentación local por componente**, ubicada junto al código de cada servicio, frontend o módulo de infraestructura mediante archivos `README.md`.

Este modelo permite mantener en un solo lugar la información global del proyecto, sin perder la documentación operativa específica de cada componente.

## Organización general

La documentación central se estructura así:

- [`docs/arquitectura/`](D:\Code\MISW\202612-misw4502-travelhub-grupo12\docs\arquitectura): visión general, componentes, flujos y diagramas.
- [`docs/microservicios/`](D:\Code\MISW\202612-misw4502-travelhub-grupo12\docs\microservicios): catálogo de servicios, contratos de eventos y convenciones.
- [`docs/api/`](D:\Code\MISW\202612-misw4502-travelhub-grupo12\docs\api): endpoints, autenticación y convenciones de API.
- [`docs/operacion/`](D:\Code\MISW\202612-misw4502-travelhub-grupo12\docs\operacion): entornos, configuración y despliegues.
- [`docs/decisiones/`](D:\Code\MISW\202612-misw4502-travelhub-grupo12\docs\decisiones): decisiones arquitectónicas registradas como ADR.

La documentación específica de cada componente se mantiene junto a su implementación. Por ejemplo:

- servicios backend en `Backend/*/README.md`;
- frontends en `Frontend/*/README.md`;
- infraestructura en `Infraestructura/README.md`.

## Enlaces útiles

- Punto de entrada del repositorio: [`README.md`](D:\Code\MISW\202612-misw4502-travelhub-grupo12\README.md)
- Índice general de documentación: [`docs/README.md`](D:\Code\MISW\202612-misw4502-travelhub-grupo12\docs\README.md)
- Arquitectura general: [`docs/arquitectura/vision-general.md`](D:\Code\MISW\202612-misw4502-travelhub-grupo12\docs\arquitectura\vision-general.md)
- Catálogo de componentes: [`docs/microservicios/catalogo-servicios.md`](D:\Code\MISW\202612-misw4502-travelhub-grupo12\docs\microservicios\catalogo-servicios.md)
- Endpoints globales: [`docs/api/endpoints.md`](D:\Code\MISW\202612-misw4502-travelhub-grupo12\docs\api\endpoints.md)
- Operación y despliegue: [`docs/operacion/README.md`](D:\Code\MISW\202612-misw4502-travelhub-grupo12\docs\operacion\README.md)
- Decisiones arquitectónicas: [`docs/decisiones/README.md`](D:\Code\MISW\202612-misw4502-travelhub-grupo12\docs\decisiones\README.md)

Si quieres, también puedo devolvértelo ya redactado en formato más propio de wiki, por ejemplo con estilo de GitHub Wiki o Confluence.