# Reporte de Cobertura de Código - Booking

## Resumen Ejecutivo

Este reporte detalla la cobertura de pruebas unitarias e integración para el microservicio de reservas (`booking`).

## Métricas de Cobertura

- **Líneas Totales:** 4876
- **Líneas Faltantes:** 713
- **Cobertura Total:** 85%

## Detalle por Módulo (Principales)

| Módulo                                              | Cobertura |
| :-------------------------------------------------- | :-------: |
| `api/__init__.py`                                   |    82%    |
| `modulos/reserva/aplicacion/handlers.py`            |    96%    |
| `modulos/reserva/dominio/entidades.py`              |    98%    |
| `modulos/reserva/infraestructura/api.py`            |    85%    |
| `modulos/reserva/infraestructura/catalog_client.py` |    96%    |
| `modulos/saga_reservas/aplicacion/orquestador.py`   |    46%    |
| `seedwork/infraestructura/dispatchers.py`           |    89%    |

## Resultados de las Pruebas

- **Pruebas Exitosas:** 249
- **Pruebas Fallidas:** 0
- **Estado:** ✅ Aprobado
