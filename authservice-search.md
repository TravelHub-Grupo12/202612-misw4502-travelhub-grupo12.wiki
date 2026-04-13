# Reporte de Cobertura de Código - Search

## Resumen
Este reporte detalla la cobertura de pruebas para el microservicio de búsqueda (`search`).

### Resultados de Cobertura
```
Name                                                                   Stmts   Miss  Cover   Missing
----------------------------------------------------------------------------------------------------
Backend/search/app/__init__.py                                             0      0   100%
Backend/search/app/application/__init__.py                                 0      0   100%
Backend/search/app/application/dtos.py                                    55      0   100%
Backend/search/app/application/ports.py                                   12      0   100%
Backend/search/app/application/use_cases.py                               16      0   100%
Backend/search/app/config.py                                              27      4    85%   35, 45-54
Backend/search/app/dependencies.py                                        22      5    77%   24-30, 47
Backend/search/app/domain/__init__.py                                      0      0   100%
Backend/search/app/domain/entities.py                                     41      0   100%
Backend/search/app/domain/strategies.py                                   13      0   100%
Backend/search/app/infrastructure/__init__.py                              0      0   100%
Backend/search/app/infrastructure/db_schema.py                            33     33     0%   3-73
Backend/search/app/infrastructure/opensearch_repository.py                35     35     0%   3-128
Backend/search/app/infrastructure/postgres_destination_repository.py      13      0   100%
Backend/search/app/infrastructure/postgres_repository.py                  53     23    57%   25, 38-80
Backend/search/app/main.py                                                30     18    40%   33-76
Backend/search/app/routers/__init__.py                                     0      0   100%
Backend/search/app/routers/search.py                                      17      0   100%
----------------------------------------------------------------------------------------------------
TOTAL                                                                    367    118    68%
```

## Instrucciones para generar este reporte

Para generar el reporte de cobertura localmente, siga estos pasos:

1.  **Navegue al directorio del proyecto**:
    ```bash
    cd Backend/search
    ```

2.  **Instale las dependencias necesarias**:
    ```bash
    pip install -r requirements.txt
    pip install pytest-cov
    ```

3.  **Ejecute las pruebas con cobertura**:
    ```bash
    export PYTHONPATH=$PYTHONPATH:$(pwd)
    pytest --cov=app tests/ --cov-report=term-missing
    ```
