# Reporte de Cobertura de Código - Portal de Socios (Frontend)

## Resumen
Este reporte detalla la cobertura de pruebas unitarias para el proyecto Angular `partner-web`.

### Resultados de Cobertura
```
Statements   : 85.16% ( 132/155 )
Branches     : 57.14% ( 12/21 )
Functions    : 92.5% ( 37/40 )
Lines        : 85.52% ( 130/152 )
```

*Nota: Todas las pruebas pasaron exitosamente.*

## Instrucciones para generar este reporte

Para generar el reporte de cobertura localmente, siga estos pasos:

1.  **Navegue al directorio del proyecto**:
    ```bash
    cd Frontend/partner-web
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
    `Frontend/partner-web/coverage/partner-web/index.html`
