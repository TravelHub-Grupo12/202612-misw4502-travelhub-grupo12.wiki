# Reporte de Cobertura de Código - Catalog

## Resumen Ejecutivo

Este reporte detalla la cobertura de pruebas unitarias e integración para el microservicio de catálogo (`catalog`).

## Métricas de Cobertura

- **Líneas Totales:** 2754
- **Líneas Faltantes:** 557
- **Cobertura Total:** 80%

## Detalle por Módulo (Principales)

| Módulo                                                        | Cobertura |
| :------------------------------------------------------------ | :-------: |
| `api/router.py`                                               |    81%    |
| `modules/catalog/application/queries/calculate_room_price.py` |   100%    |
| `modules/catalog/domain/entities.py`                          |   100%    |
| `modules/catalog/infrastructure/repository.py`                |    14%    |
| `modules/catalog/infrastructure/services/handlers.py`         |    54%    |

## Resultados de las Pruebas

- **Pruebas Exitosas:** 138
- **Pruebas Fallidas:** 0
- **Advertencias:** 2
- **Estado:** ✅ Aprobado
