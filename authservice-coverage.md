# Reporte de Cobertura de Código - Authservice

## Resumen
Este reporte detalla la cobertura de pruebas unitarias para el microservicio de autenticación (`authservice`).

### Resultados de Cobertura
```
Name                         Stmts   Miss  Cover   Missing
----------------------------------------------------------
api/dependencies/auth.py        25      0   100%
api/routes/auth.py              37      0   100%
config/config.py                24      0   100%
config/security.py              27      1    96%   73
data/auth.py                    16      0   100%
data/user.py                    11      0   100%
infrastructure/__init__.py       0      0   100%
infrastructure/database.py      14      0   100%
infrastructure/models.py        43      0   100%
modules/auth_service.py         43      0   100%
modules/session_service.py      86      7    92%   74, 78-82, 99
modules/user_service.py         23      0   100%
----------------------------------------------------------
TOTAL                          349      8    98%
```

## Instrucciones para generar este reporte

Para generar el reporte de cobertura localmente, siga estos pasos:

1.  **Navegue al directorio del proyecto**:
    ```bash
    cd Backend/authservice
    ```

2.  **Instale las dependencias necesarias**:
    ```bash
    pip install -r requirements.txt
    pip install pytest-cov
    ```

3.  **Ejecute las pruebas con cobertura**:
    ```bash
    export PYTHONPATH=.
    pytest --cov=api --cov=config --cov=data --cov=infrastructure --cov=modules tests/ --cov-report=term-missing
    ```
