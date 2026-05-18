# Reporte de Cobertura de Código - AuthService

## Resumen Ejecutivo

Este reporte detalla la cobertura de pruebas unitarias e integración para el microservicio de autenticación (`authservice`).

## Métricas de Cobertura

- **Líneas Totales:** 1253
- **Líneas Faltantes:** 27
- **Cobertura Total:** 98%

## Detalle por Módulo

| Módulo                       | Cobertura | Líneas Faltantes        |
| :--------------------------- | :-------: | :---------------------- |
| `api/dependencies/auth.py`   |   100%    | -                       |
| `api/routes/auth.py`         |    89%    | 64, 86, 169-175         |
| `config/config.py`           |    95%    | 54, 65                  |
| `infrastructure/database.py` |    92%    | 116, 122-124            |
| `modules/auth_service.py`    |   100%    | -                       |
| `modules/user_service.py`    |    97%    | 126, 181, 186           |
| `schemas/auth.py`            |    91%    | 71, 89, 91, 93, 95, 110 |

## Resultados de las Pruebas

- **Pruebas Exitosas:** 75
- **Pruebas Fallidas:** 0
- **Advertencias:** 4
- **Estado:** ✅ Aprobado
