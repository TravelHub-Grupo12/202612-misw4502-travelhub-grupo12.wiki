# Reporte de Cobertura de Código - Booking

## Resumen
Este reporte detalla la cobertura de pruebas para el microservicio de reservas (`booking`).

### Resultados de Cobertura
```
Name                                                           Stmts   Miss  Cover   Missing
--------------------------------------------------------------------------------------------
modulos/__init__.py                                                0      0   100%
modulos/reserva/__init__.py                                        0      0   100%
modulos/reserva/aplicacion/__init__.py                             0      0   100%
modulos/reserva/aplicacion/comandos.py                            29      0   100%
modulos/reserva/aplicacion/handlers.py                           117     14    88%   32, 34, 117-118, 121-132
modulos/reserva/dominio/__init__.py                                0      0   100%
modulos/reserva/dominio/entidades.py                             150      2    99%   118, 127
modulos/reserva/dominio/eventos.py                                36      0   100%
modulos/reserva/dominio/objetos_valor.py                          14      0   100%
modulos/reserva/infraestructura/__init__.py                        0      0   100%
modulos/reserva/infraestructura/api.py                            73      4    95%   106-107, 125-126
modulos/reserva/infraestructura/catalog_client.py                 75     57    24%   16, 20-42, 45, 48, 51-59, 62-103, 112-116
modulos/reserva/infraestructura/dto.py                            16      0   100%
modulos/reserva/infraestructura/mapeadores.py                     45     24    47%   19, 22-25, 28-49, 52-70, 74, 81, 84
modulos/reserva/infraestructura/mapeadores_dto.py                 13      1    92%   17
modulos/reserva/infraestructura/repositorios.py                   43     16    63%   23-35, 38, 50-51
modulos/reserva/infraestructura/schema/v1/eventos.py              44     29    34%   7-11, 14, 24-32, 35, 48-49, 52, 59-67, 70
modulos/saga_reservas/__init__.py                                  0      0   100%
modulos/saga_reservas/aplicacion/__init__.py                       0      0   100%
modulos/saga_reservas/aplicacion/handlers.py                      33     33     0%   1-68
modulos/saga_reservas/aplicacion/orquestador.py                  224    224     0%   1-372
modulos/saga_reservas/dominio/__init__.py                          0      0   100%
modulos/saga_reservas/dominio/comandos.py                         30     30     0%   1-41
modulos/saga_reservas/dominio/entidades.py                        39     39     0%   1-70
modulos/saga_reservas/dominio/eventos.py                          58     58     0%   1-75
modulos/saga_reservas/dominio/objetos_valor.py                    13     13     0%   1-15
modulos/saga_reservas/infraestructura/__init__.py                  0      0   100%
modulos/saga_reservas/infraestructura/consumidor_evt_saga.py     106    106     0%   1-173
modulos/saga_reservas/infraestructura/dto.py                      37      0   100%
modulos/saga_reservas/infraestructura/mapeadores.py               24     24     0%   1-64
modulos/saga_reservas/infraestructura/repositorios.py             41     41     0%   1-64
seedwork/__init__.py                                               0      0   100%
seedwork/aplicacion/__init__.py                                    0      0   100%
seedwork/aplicacion/comandos.py                                   10      2    80%   11, 15
seedwork/aplicacion/dispatchers.py                                11      3    73%   14, 21, 28
seedwork/aplicacion/uow.py                                         5      0   100%
seedwork/dominio/__init__.py                                       0      0   100%
seedwork/dominio/entidades.py                                     14      1    93%   19
seedwork/dominio/eventos.py                                        7      0   100%
seedwork/dominio/objetos_valor.py                                  4      0   100%
seedwork/dominio/repositorios.py                                   5      0   100%
seedwork/infraestructura/__init__.py                               0      0   100%
seedwork/infraestructura/dispatchers.py                           88     60    32%   33-41, 46-50, 81-98, 105-119, 129-148, 153-159, 164-176
seedwork/infraestructura/schema/__init__.py                        0      0   100%
seedwork/infraestructura/schema/v1/__init__.py                     0      0   100%
seedwork/infraestructura/schema/v1/eventos.py                      4      1    75%   5
--------------------------------------------------------------------------------------------
TOTAL                                                           1408    782    44%
```

## Instrucciones para generar este reporte

Para generar el reporte de cobertura localmente, siga estos pasos:

1.  **Navegue al directorio del proyecto**:
    ```bash
    cd Backend/booking
    ```

2.  **Instale las dependencias necesarias**:
    ```bash
    pip install -r requirements.txt
    pip install pytest-cov
    ```

3.  **Ejecute las pruebas con cobertura**:
    Nota: Asegúrese de incluir el directorio padre en `PYTHONPATH`.
    ```bash
    export PYTHONPATH=$PYTHONPATH:$(pwd)/..
    pytest --cov=modulos --cov=seedwork tests/ --cov-report=term-missing
    ```
