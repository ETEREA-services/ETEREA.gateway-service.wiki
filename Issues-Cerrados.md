# Issues Cerrados - Servicio Core

## #22: build(deps): update Spring Boot/Cloud and gateway config
**Creado:** 2025-06-30T23:38:36+00:00
**Cerrado:** 2025-06-30T23:43:22+00:00

**Milestone:** Update

**Labels:** documentation, configuration, dependencies

## Descripción
Este Pull Request actualiza las dependencias de Spring Boot y Spring Cloud, y ajusta la configuración del gateway para la versión 1.1.0. Resuelve la issue #21.

## Cambios Realizados
- Actualización de las versiones de Spring Boot (a 3.5.3) y Spring Cloud (a 2025.0.0) en `README.md`.
- Adición de la entrada "v1.1.0 Release" en la sección de "Recent Changes" del `README.md`.
- Refactorización de la configuración del gateway en `src/main/resources/bootstrap.yml`, moviendo `discovery.locator` y `routes` bajo `server.webflux` para alinearse con las nuevas versiones.

## Impacto Potencial
- Los cambios en la configuración del gateway podrían requerir una revisión cuidadosa para asegurar que el enrutamiento y el descubrimiento de servicios sigan funcionando como se espera.

## Verificación
1.  Asegúrate de estar en la rama `21-release-v110-readme-and-gateway-configuration-updates`.
2.  Construye el proyecto: `mvn clean install`
3.  Ejecuta el servicio: `mvn spring-boot:run`
4.  Verifica que el gateway se inicie correctamente y que las rutas configuradas sean accesibles.
5.  Revisa el `README.md` para confirmar las versiones actualizadas.

## Notas Adicionales
Este PR es parte del proceso de lanzamiento de la versión 1.1.0.


---

## #21: Release v1.1.0: README and Gateway Configuration Updates
**Creado:** 2025-06-30T23:32:29+00:00
**Cerrado:** 2025-06-30T23:43:23+00:00

**Milestone:** Update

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

## #20: feat(release): release v1.1.0
**Creado:** 2025-06-30T19:37:57+00:00
**Cerrado:** 2025-06-30T19:39:53+00:00

**Milestone:** Update

**Labels:** documentation, dependencies, feature

## Descripción
Este Pull Request marca el lanzamiento de la versión `1.1.0` del servicio `eterea.gateway-service`. Incluye nuevas funcionalidades y actualizaciones de dependencias importantes.

## Cambios Realizados
- Implementación de un sistema avanzado de monitoreo y métricas.
- Actualización de dependencias y mejoras en la infraestructura.
- Actualización de la versión `spring-boot-starter-parent` de `3.4.5` a `3.5.3`.
- Actualización de la versión `spring-cloud.version` de `2024.0.1` a `2025.0.0`.
- Actualización de `CHANGELOG.md` y `README.md` para reflejar estos cambios.

## Impacto Potencial
Las actualizaciones de dependencias podrían introducir cambios de comportamiento o requerir ajustes menores en el futuro. Se recomienda una revisión exhaustiva.

## Verificación
Para verificar los cambios localmente:
1.  Asegúrate de estar en la rama `19-update-to-v110-monitoring-and-infrastructure-improvements`.
2.  Construye el proyecto: `mvn clean install`
3.  Ejecuta el servicio: `mvn spring-boot:run`
4.  Verifica que el servicio se inicie correctamente y que los endpoints de Actuator (`/actuator/health`, `/actuator/info`, `/actuator/metrics`) estén accesibles.

## Notas Adicionales
Este PR resuelve la issue #19.

---

## #19: Update to v1.1.0: Monitoring and Infrastructure Improvements
**Creado:** 2025-06-30T19:12:10+00:00
**Cerrado:** 2025-06-30T19:39:54+00:00

**Milestone:** Update

**Labels:** documentation, dependencies, feature

This issue tracks the release of version `1.1.0` of the `eterea.gateway-service`.

**Key Changes:**

*   **New Features:**
    *   Implemented advanced monitoring and metrics system.
    *   Updated dependencies and improved infrastructure.

**Dependency Updates (from `pom.xml`):**
*   `spring-boot-starter-parent`: `3.4.5` -> `3.5.3`
*   `spring-cloud.version`: `2024.0.0` -> `2025.0.0`

**Relevant Commits:**
*   `feat(monitoring): implementar sistema de métricas avanzadas`
*   `feat: actualiza dependencias y mejora infraestructura`

---

## #18: feat(monitoring): implementar sistema de métricas avanzadas
**Creado:** 2025-05-20T09:02:57+00:00
**Cerrado:** 2025-05-20T09:04:03+00:00

**Milestone:** Update

**Labels:** enhancement

- Agregar métricas detalladas de latencia por ruta

- Implementar métricas de tasa de error por servicio

- Configurar alertas para umbrales críticos

- Integrar con sistema de logging centralizado

- Actualizar documentación de métricas

Closes #17

---

## #17: Implementar monitoreo y métricas avanzadas para el Gateway Service
**Creado:** 2025-05-20T07:59:01+00:00
**Cerrado:** 2025-05-20T09:04:04+00:00

**Milestone:** Update

**Labels:** enhancement

Title: Implementar monitoreo y métricas avanzadas para el Gateway Service

## Descripción
El Gateway Service necesita un sistema de monitoreo más robusto y métricas detalladas para mejorar la observabilidad del sistema y facilitar la detección temprana de problemas.

## Objetivos
- [ ] Implementar métricas detalladas de latencia por ruta
- [ ] Agregar métricas de tasa de error por servicio
- [ ] Configurar alertas para umbrales críticos
- [ ] Integrar con sistema de logging centralizado
- [ ] Mejorar la documentación de métricas disponibles

## Contexto
Actualmente el servicio tiene endpoints básicos de Actuator, pero necesitamos métricas más granulares para:
- Monitorear el rendimiento de cada ruta
- Detectar patrones de error
- Optimizar la configuración del balanceo de carga
- Mejorar la capacidad de diagnóstico

## Criterios de Aceptación
1. Todas las rutas deben exponer métricas de:
   - Tiempo de respuesta (p50, p90, p99)
   - Tasa de error
   - Tasa de requests por segundo
2. Las métricas deben ser accesibles vía Actuator y exportables a Prometheus
3. Documentación actualizada con:
   - Lista de métricas disponibles
   - Guía de interpretación
   - Ejemplos de dashboards
4. Tests de integración para verificar la recolección de métricas

## Estimación
- Complejidad: Media
- Tiempo estimado: 2-3 semanas

## Labels
- enhancement
- monitoring
- documentation
- infrastructure

## Milestone
v1.1.0

## Dependencias
- Spring Boot Actuator (ya implementado)
- Prometheus (a configurar)
- Grafana (opcional, para visualización)

---

## #16: feat: actualiza dependencias y mejora infraestructura
**Creado:** 2025-03-24T15:23:29+00:00
**Cerrado:** 2025-03-24T15:24:06+00:00

**Milestone:** Update

**Labels:** enhancement

- Actualiza Spring Boot a 3.4.4 y Spring Cloud a 2024.0.1
- Agrega Caffeine para optimizar LoadBalancer
- Mejora Dockerfiles con soporte para diagnóstico
- Agrega ruta para isolate-service
- Actualiza documentación siguiendo estándares

Closes #15

---

## #15: Actualización de Documentación y Mejoras de Infraestructura
**Creado:** 2025-03-24T15:19:40+00:00
**Cerrado:** 2025-03-24T15:24:08+00:00

**Milestone:** Update

**Labels:** enhancement

# Actualización de Documentación y Mejoras de Infraestructura

## Cambios Realizados

### Actualizaciones de Versiones
- Spring Boot actualizado de 3.4.0 a 3.4.4
- Spring Cloud actualizado de 2024.0.0 a 2024.0.1

### Mejoras en Dockerfiles
- Agregado soporte para diagnóstico con curl en ambos Dockerfiles
- Mejorada la legibilidad con comentarios descriptivos
- Optimizado el proceso de build en Dockerfile.local:
  - Agregado `clean` al comando mvn package
  - Removido flag `-DskipTests` para asegurar calidad

### Nuevas Dependencias
- Agregado Caffeine como implementación de caché para el LoadBalancer

### Configuración de Gateway
- Agregada nueva ruta para isolate-service:
  ```yaml
  - id: isolate-service
    uri: lb://isolate-service
    predicates:
      - Path=/api/isolate/**
  ```

### Documentación
- Actualizado README.md con documentación completa siguiendo estándares internacionales
- Agregadas secciones:
  - Descripción del proyecto
  - Características principales
  - Prerrequisitos
  - Servicios soportados
  - Guías de instalación y configuración
  - Información de health checks
  - Guía de contribución
  - Licencia y contacto

## Motivación
- Mejorar la mantenibilidad del código con documentación estandarizada
- Facilitar el diagnóstico en producción con herramientas adicionales
- Optimizar el rendimiento del LoadBalancer
- Mantener las dependencias actualizadas
- Integrar nuevo servicio (isolate-service)

## Notas de Testing
- Verificar funcionamiento del nuevo servicio isolate
- Confirmar que el caché de Caffeine funciona correctamente
- Validar que las actualizaciones de versiones no introducen breaking changes

---

## #14: feat(config): add actuator endpoints and centralize service name
**Creado:** 2024-12-16T10:52:41+00:00
**Cerrado:** 2024-12-16T10:53:10+00:00

- Add app.name property to centralize service identification
- Enable all actuator endpoints for improved monitoring
- Configure detailed health check information
- Refactor spring.application.name to use centralized property

---

## #13: Mejoras en la configuración del Gateway Service
**Creado:** 2024-12-16T10:49:32+00:00
**Cerrado:** 2024-12-16T10:53:11+00:00

**Labels:** configuration, actuator, monitoring

# Mejoras en la configuración del Gateway Service

## Cambios Realizados

### 1. Centralización del nombre del servicio
- Se agregó la propiedad `app.name: gateway-service`
- Se modificó `spring.application.name` para usar la referencia `${app.name}`

### 2. Habilitación de Endpoints de Actuator
Se agregó configuración de Spring Boot Actuator:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"
  endpoint:
    health:
      show-details: always
```

## Beneficios
- Mayor mantenibilidad al centralizar el nombre del servicio en una sola propiedad
- Mejor monitoreo y observabilidad del servicio al exponer todos los endpoints de Actuator
- Información detallada del estado de salud del servicio

## Tipo de Cambio
- [x] Configuración
- [x] Funcionalidad
- [x] Corrección de Bug
- [x] Documentación

## Impacto
Bajo - Los cambios son a nivel de configuración y no afectan la funcionalidad core del servicio.

## Testing
- Verificar que el servicio sigue registrándose correctamente en Eureka
- Validar acceso a los endpoints de Actuator
- Comprobar que el health check muestra información detallada

/label ~configuration ~actuator ~monitoring

---

## #12: Upgrading versions
**Creado:** 2024-12-05T21:18:30+00:00
**Cerrado:** 2024-12-05T21:18:37+00:00

Sin descripción

---

## #11: Upgrading versions
**Creado:** 2024-11-15T08:47:06+00:00
**Cerrado:** 2024-11-15T08:47:13+00:00

Sin descripción

---

## #10: Programa Dia Route Added
**Creado:** 2024-10-13T20:22:09+00:00
**Cerrado:** 2024-10-13T20:22:16+00:00

Sin descripción

---

## #9: Stock route added
**Creado:** 2024-09-29T09:06:37+00:00
**Cerrado:** 2024-09-29T09:06:56+00:00

Sin descripción

---

## #8: Upgrading versiones
**Creado:** 2024-09-22T10:43:56+00:00
**Cerrado:** 2024-09-22T10:44:03+00:00

Sin descripción

---

## #7: Port changed
**Creado:** 2024-09-11T22:34:56+00:00
**Cerrado:** 2024-09-11T22:35:05+00:00

Sin descripción

---

## #6: Thining Dockerfile
**Creado:** 2024-09-08T17:13:34+00:00
**Cerrado:** 2024-09-08T17:13:42+00:00

Sin descripción

---

## #5: Upgrade versions
**Creado:** 2024-09-01T00:00:48+00:00
**Cerrado:** 2024-09-01T00:00:56+00:00

Sin descripción

---

## #4: Github Actions improved
**Creado:** 2024-08-13T08:00:03+00:00
**Cerrado:** 2024-08-13T08:00:08+00:00

Sin descripción

---

## #3: Update README.md
**Creado:** 2024-08-13T07:58:54+00:00
**Cerrado:** 2024-08-13T07:59:02+00:00

Sin descripción

---

## #2: First commit
**Creado:** 2024-07-09T10:49:06+00:00
**Cerrado:** 2024-07-09T10:49:13+00:00

Sin descripción

---

## #1: Create maven.yml
**Creado:** 2024-07-06T19:25:02+00:00
**Cerrado:** 2024-07-06T19:25:09+00:00

Sin descripción

---

