# Reporte de Cobertura de Código - Search

## Resumen Ejecutivo

Este reporte detalla la cobertura de pruebas unitarias e integración para el microservicio de búsqueda (`search`).

## Métricas de Cobertura

- **Líneas Totales:** 2058
- **Líneas Faltantes:** 335
- **Cobertura Total:** 84%

## Detalle por Módulo (Principales)

| Módulo                                        | Cobertura |
| :-------------------------------------------- | :-------: |
| `app/application/use_cases.py`                |   100%    |
| `app/config.py`                               |   100%    |
| `app/infrastructure/db_schema.py`             |    55%    |
| `app/infrastructure/event_handlers.py`        |    88%    |
| `app/infrastructure/opensearch_repository.py` |   100%    |
| `app/infrastructure/rabbitmq_consumer.py`     |    29%    |

## Resultados de las Pruebas

- **Pruebas Exitosas:** 149
- **Pruebas Fallidas:** 0
- **Advertencias:** 1
- **Estado:** ✅ Aprobado
