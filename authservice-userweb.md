# Reporte de Cobertura de Código - Portal de Usuario (Frontend)

## Resumen
Este reporte detalla la cobertura de pruebas unitarias para el proyecto Angular `user-web`.

### Resultados de Cobertura
```
Statements   : 35.66% ( 204/572 )
Branches     : 23.07% ( 57/247 )
Functions    : 33.58% ( 45/134 )
Lines        : 33.7% ( 179/531 )
```

*Nota: Se detectaron fallos en algunas pruebas unitarias debido a proveedores faltantes en los archivos de especificación (`ActivatedRoute`), lo que afecta el porcentaje total de cobertura.*

## Instrucciones para generar este reporte

Para generar el reporte de cobertura localmente, siga estos pasos:

1.  **Navegue al directorio del proyecto**:
    ```bash
    cd Frontend/user-web
    ```

2.  **Instale las dependencias necesarias**:
    ```bash
    npm install
    ```

3.  **Ejecute las pruebas con cobertura**:
    ```bash
    npm test -- --no-watch --code-coverage --browsers=ChromeHeadlessNoSandbox
    ```

4.  **Vea el reporte detallado**:
    El reporte detallado en formato HTML se generará en:
    `Frontend/user-web/coverage/user-web/index.html`
