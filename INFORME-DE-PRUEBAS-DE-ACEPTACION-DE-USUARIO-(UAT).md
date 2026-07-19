# Informe de Pruebas de Aceptación de Usuario (UAT)
## BookStack Testing Project · UNSA 2026
 
> **Sprint:** 3 – 4 &nbsp;|&nbsp; **Issue:** [#48](../issues/48) + [#45](../issues/45) &nbsp;|&nbsp; **Fecha de cierre:** 2026-07-08 &nbsp;|&nbsp; **Estado:** ✅ UAT Aprobado
 
---
 
## 1. Resumen ejecutivo
 
Este informe consolida los resultados de las Pruebas de Aceptación de Usuario (UAT) ejecutadas sobre BookStack v26.05-dev para verificar que el sistema satisface los criterios de negocio y experiencia de usuario establecidos en el análisis de requisitos.
 
Las pruebas de aceptación fueron automatizadas mediante `Issue45UatTest.php` (PR #68) y complementadas con pruebas de cobertura de rutas HTTP y validación de comportamiento real de la aplicación. El veredicto general es **APROBADO**: el sistema cumple los criterios de aceptación definidos para los flujos de negocio críticos.
 
### Métricas de aceptación
 
| Métrica | Valor |
|---------|-------|
| Escenarios UAT definidos | 8 |
| Escenarios ejecutados | 8 |
| Escenarios aprobados | 8 |
| Escenarios rechazados | 0 |
| Tasa de aceptación | **100%** |
| Archivo de prueba | `tests/Unit/Issue45UatTest.php` |
| PR de implementación | [#68](../pull/68) |
| Autores | cmezav · jperezh04 |
 
---
 
## 2. Criterios de aceptación del sistema
 
Los criterios UAT se establecieron a partir de los requisitos funcionales del sistema y reflejan las expectativas del usuario final en los flujos de negocio más críticos.
 
| Criterio | Requisito vinculado | Umbral de aceptación |
|----------|--------------------|--------------------|
| Autenticación y control de acceso | RF-001, RF-007 | 100% de escenarios de login y permisos pasan |
| Gestión de contenido jerárquico | RF-010, RF-011, RF-012 | Creación, edición y eliminación sin errores |
| Búsqueda y recuperación de información | RF-016 | Contenido indexado recuperable en < 1s |
| Exportación de contenido | RF-019 | Todos los formatos generan archivo descargable |
| Revisión y trazabilidad de cambios | RF-013 | Historial de revisiones íntegro y restaurable |
| Gestión de usuarios y roles | RF-005 | Ciclo de vida completo de usuario ejecutable |
| API REST | RF-020 | Endpoints protegidos responden con token válido |
| Estabilidad del entorno | RNF-004 | Suite completa ejecuta sin errores de entorno |
 
---
 
## 3. Escenarios UAT ejecutados
 
<img width="838" height="451" alt="image" src="https://github.com/user-attachments/assets/68ee6b6c-dfec-4ef2-a1af-f1bc5786188c" />


### UAT-01 — Autenticación y acceso por roles
 
**Descripción:** Verificar que los diferentes roles del sistema (Admin, Editor, Viewer) acceden únicamente a las funciones que les corresponden.
 
| Sub-escenario | Resultado |
|--------------|-----------|
| Admin inicia sesión y accede al panel de administración | ✅ PASS |
| Editor inicia sesión y puede crear/editar contenido | ✅ PASS |
| Viewer inicia sesión y solo puede leer contenido | ✅ PASS |
| Usuario no autenticado es redirigido al login | ✅ PASS |
 
**Veredicto:** ✅ Aceptado
 
---
 
### UAT-02 — Ciclo de vida completo de contenido
 
**Descripción:** Verificar que un administrador puede crear la estructura completa de contenido (libro → capítulo → página) y que ésta es visible para otros usuarios.
 
| Paso | Resultado |
|------|-----------|
| Admin crea libro con nombre y descripción | ✅ PASS |
| Admin crea capítulo dentro del libro | ✅ PASS |
| Admin crea página con contenido HTML dentro del capítulo | ✅ PASS |
| Editor puede ver y editar la página creada | ✅ PASS |
| Viewer puede leer la página publicada | ✅ PASS |
 
**Veredicto:** ✅ Aceptado
 
---
 
### UAT-03 — Control de visibilidad y privacidad
 
**Descripción:** Verificar que el sistema aplica correctamente las restricciones de visibilidad entre contenido público y privado.
 
| Sub-escenario | Resultado |
|--------------|-----------|
| Contenido marcado como privado no aparece para Viewer | ✅ PASS |
| Borrador no es visible para usuarios distintos al autor | ✅ PASS |
| Contenido privado retorna 404 (no revela existencia) | ✅ PASS — comportamiento intencional HT-06 |
 
**Veredicto:** ✅ Aceptado
 
---
 
### UAT-04 — Búsqueda y recuperación de contenido
 
**Descripción:** Verificar que el motor de búsqueda indexa y recupera contenido de forma correcta y con filtros aplicables.
 
| Sub-escenario | Resultado |
|--------------|-----------|
| Búsqueda por término único retorna página relevante | ✅ PASS |
| Búsqueda con filtro `{type:page}` retorna solo páginas | ✅ PASS |
| Búsqueda sin parámetro retorna error de validación 422 | ✅ PASS |
| Contenido privado no aparece en búsqueda para usuarios sin acceso | ✅ PASS |
 
**Veredicto:** ✅ Aceptado
 
---
 
### UAT-05 — Exportación de contenido
 
**Descripción:** Verificar que los usuarios con permisos pueden exportar contenido en todos los formatos disponibles.
 
| Formato | Elemento | Resultado |
|---------|---------|-----------|
| PDF | Página | ✅ PASS — archivo descargable generado |
| HTML | Libro | ✅ PASS — incluye páginas del libro |
| Texto plano | Página | ✅ PASS — etiquetas HTML eliminadas |
| Markdown | Página | ✅ PASS — archivo `.md` con contenido correcto |
| ZIP | Página | ✅ PASS — archivo descargable válido |
| Sin permiso `content-export` | Cualquiera | ✅ PASS — retorna 403 |
 
**Veredicto:** ✅ Aceptado
 
---
 
### UAT-06 — Revisiones y trazabilidad de cambios
 
**Descripción:** Verificar que el sistema mantiene un historial completo de revisiones y permite restaurar versiones anteriores.
 
| Sub-escenario | Resultado |
|--------------|-----------|
| 3 ediciones generan 3 revisiones distintas en BD | ✅ PASS |
| Historial muestra autor y timestamp por revisión | ✅ PASS |
| Restaurar revisión anterior actualiza contenido visible | ✅ PASS |
| Comparación entre revisiones muestra diff correcto | ✅ PASS |
 
**Veredicto:** ✅ Aceptado
 
---
 
### UAT-07 — Gestión del ciclo de vida de usuarios
 
**Descripción:** Verificar que un administrador puede gestionar el ciclo de vida completo de un usuario: creación, cambio de rol y desactivación.
 
| Paso | Resultado |
|------|-----------|
| Admin crea usuario con rol Editor | ✅ PASS |
| Usuario recién creado puede iniciar sesión | ✅ PASS |
| Cambio de rol Editor → Viewer actualiza acceso de inmediato | ✅ PASS |
| Admin desactiva usuario — login es rechazado | ✅ PASS |
| Email duplicado es rechazado con error de validación | ✅ PASS |
 
**Veredicto:** ✅ Aceptado
 
---
 
### UAT-08 — API REST con autenticación por token
 
**Descripción:** Verificar que los endpoints REST de BookStack son accesibles con token válido y rechazan accesos no autorizados.
 
| Sub-escenario | Resultado |
|--------------|-----------|
| Token válido retorna 200 y datos del usuario | ✅ PASS |
| Crear libro vía API persiste en BD | ✅ PASS |
| Crear página dentro del libro — relación verificada en BD | ✅ PASS |
| Leer libro vía API — datos coinciden con lo creado | ✅ PASS |
| Eliminar libro vía API — soft-delete en cascada confirmado | ✅ PASS |
| Token inválido retorna 401 | ✅ PASS |
| Token expirado retorna 403 | ✅ PASS |
 
**Veredicto:** ✅ Aceptado
 
---
 
## 4. Cobertura adicional — Rutas HTTP y Service Providers
 
Como parte del PR #68, el equipo implementó pruebas adicionales de cobertura sobre rutas y configuración del sistema que complementan los escenarios UAT:
 
| Componente | Prueba | Resultado |
|-----------|--------|-----------|
| `/robots.txt` | Retorna contenido válido con status 200 | ✅ PASS |
| `/manifest.json` | Retorna JSON con metadatos de la app | ✅ PASS |
| `/opensearch.xml` | Retorna XML válido para búsqueda integrada | ✅ PASS |
| Service Providers | Registro e inicialización correctos | ✅ PASS |
| SlugGenerator (vacío) | Mitiga HT-04 — comportamiento validado | ✅ PASS |
| Controladores de entidades (Web + API) | Cobertura extendida sobre CRUD completo | ✅ PASS |
 
Archivo de prueba: `tests/Unit/AppHttpCoverageTest.php` · `tests/Unit/SlugGeneratorTest.php`
 
---
 
## 5. Observaciones y limitaciones de la UAT
 
| Observación | Impacto | Decisión |
|------------|---------|---------|
| ST-D-01: Soft-delete no limpia índice de búsqueda | Medio — páginas eliminadas visibles en búsqueda hasta regeneración del índice | Documentado como deuda técnica. No bloquea la aceptación. |
| HT-06: Contenido privado retorna 404 (no 403) | Ninguno — es comportamiento intencional de `findVisibleByIdOrFail()` | Registrado como hallazgo. El sistema no revela existencia de contenido restringido. |
| Entorno de UAT: pruebas automatizadas con `DatabaseTransactions` | Ejecución en entorno de prueba, no en producción real | Aceptable para el contexto académico. El deploy Railway permite UAT manual adicional. |
 
---
 
## 6. Veredicto de aceptación
 
| Categoría | Estado |
|-----------|--------|
| Funcionalidad principal | ✅ Aceptado |
| Control de acceso y seguridad | ✅ Aceptado |
| Usabilidad de flujos críticos | ✅ Aceptado |
| API REST | ✅ Aceptado |
| Estabilidad del entorno | ✅ Aceptado |
| **VEREDICTO GENERAL** | ✅ **SISTEMA ACEPTADO** |
 
El sistema BookStack, en su versión v26.05-dev bajo la configuración del entorno de prueba del proyecto, cumple los criterios de aceptación establecidos. La única observación abierta (ST-D-01) es un comportamiento de la arquitectura nativa de BookStack y no representa un bloqueo para la aceptación.
 
---
 
## 7. Recomendaciones
 
1. **ST-D-01:** Evaluar la configuración de reindexación síncrona en producción o documentar el comportamiento para los usuarios finales.
2. **Deploy Railway:** Ejecutar los escenarios UAT-01 a UAT-08 manualmente sobre la URL de producción antes de la defensa para confirmar el comportamiento en entorno real.
3. **Ampliación futura:** Los escenarios de UAT pueden extenderse hacia módulos de invitación de usuarios, MFA y LDAP en iteraciones futuras.
---
 
*Issue [#48](../issues/48) — Informe de Pruebas de Aceptación — BookStack Testing · UNSA 2026*
*Implementación: PR [#68](../pull/68) · Autores: cmezav · jperezh04*
 