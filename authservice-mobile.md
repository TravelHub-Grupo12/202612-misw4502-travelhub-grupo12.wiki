# Reporte de Cobertura de Código - Aplicación Móvil

## Resumen
Este reporte detalla la cobertura de pruebas para la aplicación móvil Flutter.

### Resultados de Cobertura
- **Cobertura de Lógica Principal**: 86.23%
- **Líneas Encontradas**: 719
- **Líneas Cubiertas**: 620

*Nota: La cobertura excluye archivos no esenciales como `main.dart` y archivos de localización.*

## Instrucciones para generar este reporte

Para generar el reporte de cobertura localmente, siga estos pasos:

1.  **Navegue al directorio del proyecto**:
    ```bash
    cd Frontend/mobile-app
    ```

2.  **Instale las dependencias necesarias**:
    ```bash
    flutter pub get
    ```

3.  **Ejecute las pruebas con cobertura**:
    ```bash
    flutter test --coverage
    ```

4.  **Verifique el porcentaje con el script**:
    ```bash
    bash scripts/check_coverage.sh
    ```
