# Reporte de Cobertura de Código - Catalog

## Resumen
Este reporte detalla la cobertura de pruebas para el microservicio de catálogo (`catalog`).

### Resultados de Cobertura
```
Name                                                                       Stmts   Miss  Cover   Missing
--------------------------------------------------------------------------------------------------------
api/__init__.py                                                                0      0   100%
api/router.py                                                                103    103     0%   1-215
modules/__init__.py                                                            0      0   100%
modules/catalog/application/commands/create_property.py                       19      0   100%
modules/catalog/application/commands/obtain_categories_by_property_id.py      22      0   100%
modules/catalog/application/commands/obtain_category_by_id.py                 14      0   100%
modules/catalog/application/commands/obtain_property_by_category_id.py         8      0   100%
modules/catalog/application/commands/register_category_housing.py             26      0   100%
modules/catalog/application/commands/update_inventory.py                      21      0   100%
modules/catalog/domain/entities.py                                           184     35    81%   52-53, 57-58, 80-81, 100, 113, 117, 129, 131, 133, 153, 155, 157, 159, 165-169, 193-194, 197, 199, 201, 207, 217-220, 223-226
modules/catalog/domain/events.py                                              56      1    98%   19
--------------------------------------------------------------------------------------------------------
TOTAL                                                                        453    139    69%
```

## Instrucciones para generar este reporte

Para generar el reporte de cobertura localmente, siga estos pasos:

1.  **Navegue al directorio del proyecto**:
    ```bash
    cd Backend/catalog
    ```

2.  **Instale las dependencias necesarias**:
    ```bash
    pip install -r requirements.txt
    pip install pytest-cov
    ```

3.  **Ejecute las pruebas con cobertura**:
    ```bash
    export PYTHONPATH=.
    pytest --cov=modules --cov=api tests/ --cov-report=term-missing
    ```
