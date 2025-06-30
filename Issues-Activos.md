# Issues Activos - Servicio Core

## #21: Release v1.1.0: README and Gateway Configuration Updates
**Creado:** 2025-06-30T23:32:29+00:00

**Labels:** documentation, configuration, dependencies, feature

This issue tracks the changes introduced with the v1.1.0 release.

**Changes in `README.md`:**
- Updated Spring Boot version from 3.4.5 to 3.5.3.
- Updated Spring Cloud version from 2024.0.1 to 2025.0.0.
- Added "v1.1.0 Release" entry to the "Recent Changes" section.

**Changes in `src/main/resources/bootstrap.yml`:**
- Modified Spring Cloud Gateway configuration, specifically moving `discovery.locator` and `routes` under `server.webflux`. This reflects an update to the gateway's configuration structure.

**Relevant Commit:**
- `9098d89` - feat(release): release v1.1.0


---

