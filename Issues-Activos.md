# Issues Activos - Servicio Core

## #23: Refactor: Actualización de la Documentación y Release v1.1.1
**Creado:** 2025-07-04T08:50:21+00:00

**Labels:** documentation, dependencies, refactor, release

## Descripción

Este PR introduce dos cambios principales:

1.  **Release de la Versión 1.1.1:**
    - Se actualiza la versión en `pom.xml` a `1.1.1`.
    - Se añade la entrada correspondiente en `CHANGELOG.md` para reflejar la actualización de dependencias de Spring Boot/Cloud (commit `9b39dc1`).

2.  **Refactorización del Workflow de Documentación:**
    - Se ha eliminado el workflow basado en Python (`scripts/` y `.github/workflows/pages.yml`).
    - Se ha implementado un nuevo workflow (`.github/workflows/generate-docs.yml`) que genera una página de documentación estática y auto-contenida.
    - La nueva documentación incluye diagramas de arquitectura, secuencia y estado generados con Mermaid.


---

