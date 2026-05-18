## Documentación técnica

La documentación técnica de TravelHub se organiza en dos niveles complementarios:

1. **Documentación central**, ubicada en [`docs/`](https://github.com/TravelHub-Grupo12/202612-misw4502-travelhub-grupo12/tree/main/docs), donde se consolida la visión transversal del sistema.
2. **Documentación local por componente**, ubicada junto al código de cada servicio, frontend o módulo de infraestructura mediante archivos `README.md`.

Este modelo permite mantener en un solo lugar la información global del proyecto, sin perder la documentación operativa específica de cada componente.

## Organización general

La documentación central se estructura así:

- [`docs/arquitectura/`](https://github.com/TravelHub-Grupo12\202612-misw4502-travelhub-grupo12\docs\arquitectura): visión general, componentes, flujos y diagramas.
- [`docs/microservicios/`](https://github.com/TravelHub-Grupo12\202612-misw4502-travelhub-grupo12\docs\microservicios): catálogo de servicios, contratos de eventos y convenciones.
- [`docs/api/`](https://github.com/TravelHub-Grupo12\202612-misw4502-travelhub-grupo12\docs\api): endpoints, autenticación y convenciones de API.
- [`docs/operacion/`](https://github.com/TravelHub-Grupo12\202612-misw4502-travelhub-grupo12\docs\operacion): entornos, configuración y despliegues.
- [`docs/decisiones/`](https://github.com/TravelHub-Grupo12\202612-misw4502-travelhub-grupo12\docs\decisiones): decisiones arquitectónicas registradas como ADR.

La documentación específica de cada componente se mantiene junto a su implementación. Por ejemplo:

- servicios backend en `Backend/*/README.md`;
- frontends en `Frontend/*/README.md`;
- infraestructura en `Infraestructura/README.md`.

## Enlaces útiles

- Punto de entrada del repositorio: [`README.md`](https://github.com/TravelHub-Grupo12\202612-misw4502-travelhub-grupo12\README.md)
- Índice general de documentación: [`docs/README.md`](https://github.com/TravelHub-Grupo12\202612-misw4502-travelhub-grupo12\docs\README.md)
- Arquitectura general: [`docs/arquitectura/vision-general.md`](https://github.com/TravelHub-Grupo12\202612-misw4502-travelhub-grupo12\docs\arquitectura\vision-general.md)
- Catálogo de componentes: [`docs/microservicios/catalogo-servicios.md`](https://github.com/TravelHub-Grupo12\202612-misw4502-travelhub-grupo12\docs\microservicios\catalogo-servicios.md)
- Endpoints globales: [`docs/api/endpoints.md`](https://github.com/TravelHub-Grupo12\202612-misw4502-travelhub-grupo12\docs\api\endpoints.md)
- Operación y despliegue: [`docs/operacion/README.md`](https://github.com/TravelHub-Grupo12\202612-misw4502-travelhub-grupo12\docs\operacion\README.md)
- Decisiones arquitectónicas: [`docs/decisiones/README.md`](https://github.com/TravelHub-Grupo12\202612-misw4502-travelhub-grupo12\docs\decisiones\README.md)

Si quieres, también puedo devolvértelo ya redactado en formato más propio de wiki, por ejemplo con estilo de GitHub Wiki o Confluence.