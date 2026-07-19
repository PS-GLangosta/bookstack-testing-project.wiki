# Plan de Pruebas de Sistema
## BookStack Testing Project · UNSA 2026
 
> **Sprint:** 3 – 4 &nbsp;|&nbsp; **Issue:** [#35](../issues/35) &nbsp;|&nbsp; **Resultados:** [[Informe-de-Pruebas-de-Sistema]]
 
---
 
## 1. Objetivo
 
Verificar el comportamiento de BookStack como sistema completo bajo condiciones de uso real, evaluando dos atributos de calidad según la metodología de *Higher-Order Testing* de Glenford J. Myers (1979): **Seguridad** y **Usabilidad**.
 
Las pruebas de sistema validan flujos extremo a extremo (E2E) que atraviesan múltiples capas del sistema: rutas HTTP, controladores, modelos, base de datos y motor de búsqueda.
 
---
 
## 2. Alcance
 
| Elemento | Detalle |
|----------|---------|
| Sistema bajo prueba | BookStack v26.05-dev (Laravel 12 · PHP 8.2 · MariaDB 11.4) |
| Atributos Myers evaluados | **Seguridad** · **Usabilidad** |
| Flujos cubiertos | ST-01 a ST-06 (6 flujos E2E) |
| Casos de prueba | 60 (31 base + 29 complementarios) |
| Entorno | PHPUnit 11 · DatabaseTransactions · helpers internos por test |
| Ubicación de archivos | `tests/System/` |
 
### Fuera del alcance
- Pruebas de desempeño / estrés / volumen (trabajo futuro)
- Pruebas de compatibilidad con navegadores distintos
- Pruebas de instalación en sistemas operativos distintos a Linux
---
 
## 3. Atributos de calidad evaluados (Myers, 1979)
 
| Atributo | Definición aplicada | Flujos |
|----------|--------------------|----|
| **Seguridad** | El sistema controla el acceso a recursos según el rol del usuario, protege los endpoints de la API y gestiona el ciclo de vida de usuarios sin fugas de privilegios | ST-02 · ST-04 · ST-06 |
| **Usabilidad** | Los flujos críticos de usuario son ejecutables de forma completa, predecible y sin errores desde la perspectiva del usuario final | ST-01 · ST-03 · ST-05 |
 
---
 
## 4. Flujos de prueba definidos
 
| ID | Flujo | Atributo | Archivo | Casos |
|----|-------|----------|---------|-------|
| ST-01 | Creación de contenido jerárquico | Usabilidad | `ContentCreationFlowTest.php` | 5 |
| ST-02 | Gestión de permisos y control de acceso | Seguridad | `PermissionFlowTest.php` | 5 |
| ST-03 | Búsqueda y exportación de contenido | Usabilidad | `SearchAndExportFlowTest.php` | 20 |
| ST-04 | Gestión del ciclo de vida de usuarios | Seguridad | `UserManagementFlowTest.php` | 5 |
| ST-05 | Revisiones y trazabilidad de páginas | Usabilidad | `PageRevisionFlowTest.php` | 20 |
| ST-06 | API REST con autenticación por token | Seguridad | `ApiFlowTest.php` | 5 |
 
---
 
## 5. Técnicas aplicadas
 
| Técnica | Flujos donde se aplica |
|---------|----------------------|
| Pruebas E2E de flujo completo | Todos los flujos |
| Branch testing | ST-03, ST-05 (casos complementarios) |
| Clases de equivalencia | ST-03 (formatos de exportación), ST-06 (métodos HTTP) |
| Valores límite | ST-05 (revisiones múltiples, orden de creación) |
| Pruebas negativas | ST-01 (soft-delete), ST-02 (acceso denegado), ST-04 (email duplicado) |
| Validación de persistencia en BD | ST-04 (E2E encadenado), ST-06 (assertSoftDeleted en cascada) |
 
---
 
## 6. Convención de independencia de pruebas
 
Todos los archivos de sistema siguen el principio de independencia establecido en el Sprint 3:
 
- **No** se usan helpers globales de seed (`$this->users->admin()`, `$this->entities->book()`)
- Cada test crea sus propios datos mediante helpers internos (`createBookFor()`, `userWithRole()`, etc.)
- Se usa `DatabaseTransactions` para revertir cambios al finalizar cada test
- Excepción: ST-04 y ST-06 usan `RefreshDatabase` por ser flujos E2E encadenados donde la persistencia entre pasos es necesaria
---
 
## 7. Criterios de entrada y salida
 
### Criterios de entrada
- Suite de integración completa y en verde
- Entorno de prueba con PHP 8.2, MariaDB y extensiones requeridas disponibles
- `php artisan migrate --database=mysql_testing` ejecutado
### Criterios de salida
- Tasa de éxito ≥ 95% en los 60 casos
- Todos los defectos bloqueantes documentados y clasificados
- Informe de resultados disponible en la Wiki
---
 
## 8. Resultado
 
Ver [[Informe-de-Pruebas-de-Sistema]] para el detalle completo.
 
| Resumen | Valor |
|---------|-------|
| Casos ejecutados | 60 |
| PASS | 59 |
| FAIL | 1 (ST-D-01 — intencional, evidencia de defecto) |
| Tasa de éxito | **98.3%** |
| Tiempo total de suite | ~46s |
| Defectos confirmados | 1 (ST-D-01) |
 
---
 
*Issue [#35](../issues/35) — Plan de Pruebas de Sistema · BookStack Testing · UNSA 2026*
*Autores: `cmezav` · `JDaelfc`*
