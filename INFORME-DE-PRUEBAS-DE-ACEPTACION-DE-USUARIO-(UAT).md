# Informe de Pruebas de Aceptación de Usuario (UAT)
## BookStack Testing Project · UNSA 2026
 
> **Sprint:** 3–4 &nbsp;|&nbsp; **Issue:** [#48](../issues/48) · [#45](../issues/45) &nbsp;|&nbsp; **Fecha de cierre:** 2026-07-08 &nbsp;|&nbsp; **Estado:** ✅ UAT Aprobado
 
---
 
## 1. Resumen ejecutivo

Este informe consolida los resultados de las Pruebas de Aceptación de Usuario (UAT) ejecutadas sobre BookStack v26.05-dev. La suite automatizada `Issue45UatTest.php` (PR [#68](../pull/68)) combina **6 escenarios UAT** que validan los flujos de negocio críticos con perspectiva de rol de usuario, y **10 casos funcionales complementarios** (CF-11 a CF-20) que verifican validaciones de entrada y restricciones de acceso.
 
### Métricas de ejecución
 
| Métrica | Valor |
|---------|-------|
| Tests UAT (flujos de rol) | 6 |
| Tests CF complementarios | 10 |
| **Total de tests** | **16** |
| Aserciones | **124** |
| Tests PASS | 16 |
| Tests FAIL | 0 |
| Tasa de aceptación | **100%** |
| Tiempo total de ejecución | 32.53s |
| Archivo | `tests/UAT/Issue45UatTest.php` |
| PR de implementación | [#68](../pull/68) |
| Autores | cmezav · jperezh04 |
 
### Evidencia de ejecución
 
```
php artisan test tests/UAT/Issue45UatTest.php
 
   PASS  Tests\UAT\Issue45UatTest
  ✓ uat 01 admin crea jerarquia completa y gestiona contenido            3.97s
  ✓ uat 02 editor accede a libro permitido crea y edita paginas          3.73s
  ✓ uat 03 viewer lee contenido publico exporta y no puede editar        4.14s
  ✓ uat 04 admin crea usuario asigna rol y valida permisos correctos     3.06s
  ✓ uat 05 busqueda retorna resultado relevante y tiempo aceptable       1.73s
  ✓ uat 06 instalacion limpia tiene archivos base documentados           0.21s
  ✓ cf 11 crear libro sin nombre no registra libro vacio                 0.49s
  ✓ cf 12 crear capitulo sin nombre no registra capitulo vacio           0.43s
  ✓ cf 13 crear pagina sin nombre no publica pagina vacia                1.86s
  ✓ cf 14 viewer no puede eliminar pagina publica                        2.08s
  ✓ cf 15 admin actualiza nombre y descripcion de libro                  1.87s
  ✓ cf 16 admin actualiza nombre y descripcion de capitulo               1.78s
  ✓ cf 17 busqueda con termino inexistente retorna sin error             0.71s
  ✓ cf 18 admin crea varias paginas en un mismo capitulo                 3.16s
  ✓ cf 19 admin exporta pagina en texto plano                            2.24s
  ✓ cf 20 viewer no puede acceder a edicion de libro                     0.62s
 
  Tests: 16 passed (124 assertions)
  Duration: 32.53s
```
 
> 📷 _[Captura de pantalla del terminal — insertar imagen aquí]_
 
---
 
## 2. Criterios de aceptación del sistema
 
| Criterio | Umbral | Resultado |
|----------|--------|-----------|
| Flujos de rol de usuario (Admin, Editor, Viewer) | 100% PASS | ✅ 6/6 |
| Validaciones de entrada (campos vacíos, restricciones) | 100% PASS | ✅ 10/10 |
| Sin defectos bloqueantes en flujos críticos | 0 defectos bloqueantes | ✅ Cumplido |
| Tiempo de ejecución total | < 120s | ✅ 32.53s |
 
---
 
## 3. Escenarios UAT — Flujos de rol
<img width="838" height="451" alt="image" src="https://github.com/user-attachments/assets/68ee6b6c-dfec-4ef2-a1af-f1bc5786188c" />
 

### UAT-01 — Admin crea jerarquía completa y gestiona contenido
**Tiempo:** 3.97s
 
Verifica que un administrador puede crear la estructura completa libro → capítulo → página, editar contenido y realizar operaciones de gestión sobre las entidades creadas. Cubre el flujo de negocio más crítico del sistema.
 
**Veredicto:** ✅ PASS
 
---
 
### UAT-02 — Editor accede a libro permitido, crea y edita páginas
**Tiempo:** 3.73s
 
Verifica que un usuario con rol Editor puede acceder a libros sobre los cuales tiene permiso, crear nuevas páginas y editarlas, pero no puede realizar operaciones de administración del sistema.
 
**Veredicto:** ✅ PASS
 
---
 
### UAT-03 — Viewer lee contenido público, exporta y no puede editar
**Tiempo:** 4.14s
 
Verifica que un usuario con rol Viewer puede leer contenido publicado y exportarlo, pero el sistema le impide modificar cualquier elemento. Valida el principio de mínimo privilegio.
 
**Veredicto:** ✅ PASS
 
---
 
### UAT-04 — Admin crea usuario, asigna rol y valida permisos correctos
**Tiempo:** 3.06s
 
Verifica el ciclo de vida de gestión de usuarios: creación, asignación de rol y validación de que los permisos correspondientes al rol se aplican correctamente desde el primer acceso.
 
**Veredicto:** ✅ PASS
 
---
 
### UAT-05 — Búsqueda retorna resultado relevante en tiempo aceptable
**Tiempo:** 1.73s
 
Verifica que el motor de búsqueda indexa el contenido creado y lo recupera con el término correcto dentro de un tiempo de respuesta aceptable para el usuario.
 
**Veredicto:** ✅ PASS
 
---
 
### UAT-06 — Instalación limpia tiene archivos base documentados
**Tiempo:** 0.21s
 
Verifica que el entorno de la aplicación contiene los archivos base esperados para una instalación funcional. Valida la integridad del despliegue.
 
**Veredicto:** ✅ PASS
 
---
 
## 4. Casos funcionales complementarios (CF-11 a CF-20)
 
Estos casos amplían la cobertura UAT verificando validaciones de entrada, restricciones de acceso por rol y operaciones de actualización.
 
| Caso | Descripción | Tiempo | Resultado |
|------|-------------|--------|-----------|
| CF-11 | Crear libro sin nombre no registra libro vacío | 0.49s | ✅ PASS |
| CF-12 | Crear capítulo sin nombre no registra capítulo vacío | 0.43s | ✅ PASS |
| CF-13 | Crear página sin nombre no publica página vacía | 1.86s | ✅ PASS |
| CF-14 | Viewer no puede eliminar página pública | 2.08s | ✅ PASS |
| CF-15 | Admin actualiza nombre y descripción de libro | 1.87s | ✅ PASS |
| CF-16 | Admin actualiza nombre y descripción de capítulo | 1.78s | ✅ PASS |
| CF-17 | Búsqueda con término inexistente retorna sin error | 0.71s | ✅ PASS |
| CF-18 | Admin crea varias páginas en un mismo capítulo | 3.16s | ✅ PASS |
| CF-19 | Admin exporta página en texto plano | 2.24s | ✅ PASS |
| CF-20 | Viewer no puede acceder a edición de libro | 0.62s | ✅ PASS |
 
---
 
## 5. Observaciones
 
| Observación | Impacto | Decisión |
|------------|---------|---------|
| ST-D-01: Soft-delete no limpia el índice de búsqueda | Medio — páginas eliminadas visibles en búsqueda hasta regeneración del índice | Documentado como deuda técnica en el [Informe de Pruebas de Sistema](Informe-de-Pruebas-de-Sistema). No bloquea la aceptación. |
| HT-06: Contenido privado retorna 404 (no 403) | Ninguno — comportamiento intencional de `findVisibleByIdOrFail()` | Registrado como hallazgo. El sistema no revela la existencia de contenido restringido. |
 
---
 
## 6. Veredicto de aceptación
 
| Categoría | Estado |
|-----------|--------|
| Flujos de rol (Admin, Editor, Viewer) | ✅ Aceptado |
| Validaciones de entrada | ✅ Aceptado |
| Control de acceso y permisos | ✅ Aceptado |
| Búsqueda y exportación | ✅ Aceptado |
| Integridad del entorno | ✅ Aceptado |
| **VEREDICTO GENERAL** | ✅ **SISTEMA ACEPTADO** |
 
BookStack v26.05-dev cumple todos los criterios de aceptación establecidos. La única observación abierta (ST-D-01) es un comportamiento de la arquitectura nativa del sistema y no representa un bloqueo para la aceptación.
 
---
 
*Issue [#48](../issues/48) — Informe de Pruebas de Aceptación · BookStack Testing · UNSA 2026*
*Implementación: PR [#68](../pull/68) · Autores: cmezav · jperezh04*