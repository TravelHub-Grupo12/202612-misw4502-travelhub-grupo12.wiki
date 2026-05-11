# Especificación de Flujo de Trabajo de Git y Versionado de TravelHub


# Versionamiento en nuestras aplicaciones

Esta semana se incluyeron las versiones de las aplicaciones en los front. En el cierre del Sprint 3 generaremos el release para colocar la versión según la estrategia de versionamiento. Actualmente se está tomando la versión de la rama desplegada.

<img alt="image" src="https://github.com/user-attachments/assets/5a22cc00-d30b-416b-a79b-c4212a1713e8" />

<img alt="image" src="https://github.com/user-attachments/assets/504da6c8-47c3-4741-b674-83590611242f" />










# Detalle del flujo
## Resumen
Este documento describe el flujo de trabajo de ramas de Git, el esquema de versionado y las convenciones de commit para el proyecto TravelHub. Seguimos el estándar GitFlow con una estructura y nomenclatura de ramas personalizada. El versionado utiliza Versionado Semántico (SemVer) con sufijos específicos por área como `-mobile` o `-web`. Todos los commits deben adherirse a la convención de Commits Convencionales.

## Estrategia de Ramas GitFlow

### Ramas Principales
- **`main`**: El tronco listo para producción. Siempre apunta a la última versión lanzada. Se prohíben los pushes directos; las actualizaciones se realizan mediante la fusión (merge) de ramas de release o hotfix.
- **`develop`**: Rama de integración (también llamada "integration" en el diagrama). Representa el estado más reciente del desarrollo. Todas las funcionalidades se fusionan aquí tras las pruebas específicas de cada plataforma.
- **`release/<version>`** (ej., `release/1.2.0` o `release/2026-Q3-core`): Creada desde `develop` para preparar lanzamientos. Se fusiona en `main` y `develop`.
- **`hotfix/<version>`** (ej., `hotfix/bug1`): Correcciones urgentes desde `main`. Se fusiona de vuelta a `main` y `develop`.

### Ramas de Soporte
- **`feature/<name>`** (ej., `feature/feat1`, `feature/feat2`, `feature/user-nav`): Nuevas funcionalidades. Se ramifica desde `develop` (o las principales de plataforma), PR hacia `develop`.
- **`mobile-main`**: Rama de integración específica para móviles. Las funcionalidades/correcciones de móvil se fusionan aquí primero, y luego hacia `develop`.
- **`web-main`**: Rama de integración específica para web. Las funcionalidades/correcciones de web se fusionan aquí primero, y luego hacia `develop`.
- **`release/<version>-<area>`** (ej., `release/2026-Q3-app`, `release/2026-Q3-mobile`): Lanzamientos específicos por área.

**Estructura de Ramas**:
```
main
├── develop
│   ├── feature/feat1
│   ├── feature/feat2
│   ├── mobile-main
│   └── web-main
├── release/2026-Q3-core
├── hotfix/bug1
└── release/2026-Q3-app
```

### Pasos del Flujo de Trabajo
1. Crear una rama de funcionalidad (feature) desde `develop`, `mobile-main` o `web-main`.
2. Desarrollar y realizar commits utilizando Commits Convencionales.
3. Abrir un Pull Request (PR) hacia la rama objetivo; requiere revisiones y pruebas.
4. Fusionar mediante un "merge commit" (sin fast-forward).
5. Para lanzamientos: Crear rama `release/*` desde `develop`, finalizar, etiquetar (tag) y fusionar a `main`/`develop`.

## Versionado (SemVer con Sufijo de Área)
- **Formato**: `MAYOR.MENOR.PARCHE[-<área>]` (ej., `1.2.0`, `1.2.0-mobile`, `1.2.0-web`).
- **Reglas de Incremento**:
  | Cambio | Incremento | Ejemplo |
  |--------|------------|---------|
  | Ruptura (Breaking) | MAYOR | `1.2.0` → `2.0.0` |
  | Funcionalidad | MENOR | `1.2.0` → `1.3.0` |
  | Corrección (Fix) | PARCHE | `1.2.0` → `1.2.1` |
- **Etiquetado (Tagging)**: `git tag -a v1.2.0-mobile -m "Release v1.2.0-mobile"`.

## Commits Convencionales
Formato: `<tipo>[ámbito]: <descripción>` (ej., `feat(user-nav): add responsive menu`).

- **Tipos**:
  - `feat`: Nueva funcionalidad.
  - `fix`: Corrección de errores.
  - `docs`: Documentación.
  - `style`: Formato/Estilo.
  - `refactor`: Refactorización.
  - `test`: Pruebas.
  - `chore`: Tareas de mantenimiento.
- Usar `!` para cambios de ruptura: `feat!: drop Node 14 support`.
- Los títulos de los PR deben coincidir con este formato.

## Buenas Prácticas
- Se requieren PRs para todas las fusiones a ramas compartidas.
- Ramas de vida corta (<2 semanas).
- Nombres de ramas: `feature/JIRA-123-descripcion-corta`.
- CI/CD: Validar (lint) commits, probar en PRs, construir en etiquetas (tags).

