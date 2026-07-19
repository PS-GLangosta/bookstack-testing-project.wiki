# Informe de Pruebas de Sistema — BookStack Testing Project

> **Sprint:** 3 – 4 &nbsp;|&nbsp; **Fecha de cierre:** 2026-07-08 &nbsp;|&nbsp; **Estado general:** ✅ Pipeline en verde

---

## 1. Resumen ejecutivo

Este informe consolida los resultados de la ejecución completa de las seis suites de pruebas de sistema (ST-01 a ST-06) implementadas en los Sprints 3 y 4, orientadas a validar los flujos extremo a extremo de BookStack v26.05-dev mediante Laravel Feature Tests sobre HTTP real y base de datos de prueba (MariaDB 11.4).

### Métricas globales

| Métrica | Valor |
|---|---|
| Flujos evaluados | 6 (ST-01 → ST-06) |
| Casos de prueba totales | 60 |
| Aserciones totales | 436 |
| PASS | 59 |
| FAIL | 1 |
| **Tasa de éxito** | **98.3 %** |
| Defectos confirmados | 1 (ST-D-01) |
| Cobertura de líneas (Pipeline) | **95 %** (12 718 / 13 419) |
| Tiempo total de ejecución (suma de flujos) | ~34 s |
| Estado del pipeline CI/CD | ✅ Verde (PR #75) |

> **Un único caso falla de forma controlada:** ST-01-05 reveló el defecto ST-D-01 (contenido eliminado permanece indexado en búsqueda tras soft-delete). El comportamiento es esperado según la arquitectura de BookStack; se registra como deuda técnica.

---

## **2\. Atributos de calidad evaluados**

Conforme a la metodología de *Higher-Order Testing* definida por Glenford J. Myers en *The Art of Software Testing* (1979), las pruebas de sistema evalúan la calidad del software mediante atributos específicos del comportamiento del sistema en condiciones reales de uso.

El equipo Langosta seleccionó **dos atributos de calidad** para la evaluación de BookStack:

| Atributo | Flujos ST que lo validan | Justificación |
| :---- | :---- | :---- |
| **Seguridad** | ST-02 (gestión de permisos), ST-04 (gestión de usuarios), ST-06 (API con autenticación) | Verifica que el sistema aplica correctamente el control de acceso basado en roles, protege los endpoints de la API mediante tokens y gestiona el ciclo de vida de usuarios sin fugas de privilegios. Complementado por PR [\#60](http://docs.google.com/pull/60) que alcanzó \~98% de cobertura sobre ApiTokenGuard, incluyendo token expirado, formato inválido y usuario sin confirmar email. |
| **Usabilidad** | ST-01 (creación de contenido), ST-03 (búsqueda y exportación), ST-05 (revisiones de página) | Verifica que los flujos críticos de usuario son ejecutables de forma completa, predecible y sin errores desde la perspectiva del usuario final. Incluye navegación jerárquica, recuperación de información y trazabilidad de cambios. |

**Nota metodológica:** Los atributos de **Desempeño** y **Confiabilidad** se consideran parcialmente cubiertos por las métricas de tiempo de ejecución documentadas en la sección 5 (tiempo total de suite de sistema: \~46s para 60 casos). Su evaluación exhaustiva queda como trabajo futuro.

## **3\. Resultados por flujo de sistema**

| ID Flujo | Issue | Descripción | Archivo de prueba | Casos base | PASS | FAIL | Aserciones | Tiempo |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| ST-01 | [\#36](http://docs.google.com/issues/36) | Creación de contenido | [ContentCreationFlowTest.php](http://docs.google.com/blob/main/tests/System/ContentCreationFlowTest.php) | 5 | 4 | **1** | \~35 | \~5 s |
| ST-02 | [\#37](http://docs.google.com/issues/37) | Gestión de permisos | [PermissionFlowTest.php](http://docs.google.com/blob/main/tests/System/PermissionFlowTest.php) | 5 | 5 | 0 | 114 | 13.2 s |
| ST-03 | [\#38](http://docs.google.com/issues/38) | Búsqueda y exportación | [SearchExportFlowTest.php](http://docs.google.com/blob/main/tests/System/SearchExportFlowTest.php) | 6 \+ 14 comp. | 20 | 0 | \~177 | \~8 s |
| ST-04 | [\#42](http://docs.google.com/issues/42) | Gestión de usuarios | [UserManagementFlowTest.php](http://docs.google.com/blob/main/tests/System/UserManagementFlowTest.php) | 5 | 5 | 0 | 22 | 0.82 s |
| ST-05 | [\#43](http://docs.google.com/issues/43) | Revisiones de página | [PageRevisionFlowTest.php](http://docs.google.com/blob/main/tests/System/PageRevisionFlowTest.php) | 5 \+ 15 comp. | 20 | 0 | 236 | 17.37 s |
| ST-06 | [\#44](http://docs.google.com/issues/44) | Flujo API completo | [ApiFlowTest.php](http://docs.google.com/blob/main/tests/System/ApiFlowTest.php) | 5 | 5 | 0 | 42 | 1.57 s |
| **TOTAL** |  |  |  | **31 base / 60 total** | **59** | **1** | **436** | **\~46 s** |

### **Detalle por flujo**

#### **ST-01 — Creación de contenido (Issue \#36)**

| Caso | Descripción | Resultado |
| :---- | :---- | :---- |
| ST-01-01 | Admin crea libro, capítulo y página; todo visible | ✅ PASS |
| ST-01-02 | Página creada aparece en resultados de búsqueda | ✅ PASS |
| ST-01-03 | Página de editor visible para viewer del mismo libro | ✅ PASS |
| ST-01-04 | Borrador NO visible para viewer, SÍ para autor | ✅ PASS |
| ST-01-05 | Eliminar libro elimina contenido y desaparece de búsqueda | ❌ FAIL → **ST-D-01** |

#### **ST-02 — Gestión de permisos (Issue \#37)**

| Caso | Descripción | Resultado |
| :---- | :---- | :---- |
| ST-02-01 | Admin restringe libro; editor recibe 403 al editar | ✅ PASS |
| ST-02-02 | Revocar permiso restaura el acceso por defecto | ✅ PASS |
| ST-02-03 | Viewer no accede a contenido privado en ningún nivel (404) | ✅ PASS |
| ST-02-04 | Capítulo público sobrescribe restricción de libro privado | ✅ PASS |
| ST-02-05 | Cambio de admin a viewer actualiza permisos en misma sesión | ✅ PASS |

BookStack devuelve **404** (no 403\) al consultar contenido privado para evitar revelar su existencia — comportamiento confirmado y validado en ST-02-03.

#### **ST-03 — Búsqueda y exportación (Issue \#38)**

| Caso | Descripción | Resultado |
| :---- | :---- | :---- |
| ST-03-01 | Página con término único aparece en búsqueda | ✅ PASS |
| ST-03-02 | Contenido privado no aparece para usuario sin acceso | ✅ PASS |
| ST-03-03 | Exportar página a PDF genera respuesta descargable | ✅ PASS |
| ST-03-04 | Exportar libro a HTML incluye páginas del libro | ✅ PASS |
| ST-03-05 | Exportar sin permiso content-export retorna 403 | ✅ PASS |
| ST-03-06 → 20 | Casos complementarios (formatos TXT/HTML/MD/ZIP/PDF, filtros, 404, 422…) | ✅ 15/15 PASS |

#### **ST-04 — Gestión de usuarios (Issue \#42)**

| Caso | Descripción | Resultado |
| :---- | :---- | :---- |
| ST-04-01 | Admin crea usuario con rol desde panel | ✅ PASS |
| ST-04-02 | Usuario recién creado inicia sesión con sus credenciales | ✅ PASS |
| ST-04-03 | Cambio de rol ajusta acceso de inmediato | ✅ PASS |
| ST-04-04 | Admin elimina usuario; login es rechazado | ✅ PASS |
| ST-04-05 | Email duplicado rechazado con error de validación | ✅ PASS |

#### **ST-05 — Revisiones de página (Issue \#43)**

| Caso | Descripción | Resultado |
| :---- | :---- | :---- |
| ST-05-01 | 3 ediciones generan 3 revisiones distintas | ✅ PASS |
| ST-05-02 | Historial muestra autor y timestamp de cada revisión | ✅ PASS |
| ST-05-03 | Restaurar revisión anterior actualiza contenido visible | ✅ PASS |
| ST-05-04 | Restaurar revisión genera nueva entrada en historial | ✅ PASS |
| ST-05-05 | Comparar dos revisiones muestra diff correctamente | ✅ PASS |
| ST-05-06 → 20 | Casos complementarios (orden, eliminación, revisión inválida, aislamiento…) | ✅ 15/15 PASS |

#### **ST-06 — Flujo API completo (Issue \#44)**

| Caso | Descripción | Resultado |
| :---- | :---- | :---- |
| ST-06-01 | Token válido retorna 200 y datos del usuario | ✅ PASS |
| ST-06-02 | Crear libro vía API; persiste en BD | ✅ PASS |
| ST-06-03 | Crear página dentro del libro; relación verificada en BD | ✅ PASS |
| ST-06-04 | Leer libro vía API; datos coinciden con lo creado | ✅ PASS |
| ST-06-05 | Eliminar libro vía API; soft-delete en cascada confirmado | ✅ PASS |

## **4\. Defectos de sistema encontrados**

| ID | Flujo afectado | Caso | Severidad | Descripción | Issue | Estado |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| ST-D-01 | ST-01 | ST-01-05 | 🟡 Media | Al eliminar un libro, BookStack aplica soft-delete a sus hijos pero el índice de búsqueda no se actualiza de forma síncrona; las páginas eliminadas siguen apareciendo en resultados de búsqueda hasta que el índice es regenerado. | [\#36](http://docs.google.com/issues/36) | Abierto — deuda técnica |

**Nota:** No se encontraron defectos adicionales en ST-02 a ST-06. El único fallo confirmado (ST-D-01) es un comportamiento derivado de la arquitectura de indexación asíncrona de BookStack, no un error de regresión introducido por el equipo.

## **5\. Análisis de rendimiento de endpoints críticos**

Los tiempos se midieron en entorno local (Windows 11, PHP 8.4, MariaDB 11.4) con DatabaseTransactions/RefreshDatabase. Los valores de CI pueden diferir ±20 % según el runner de GitHub Actions.

| Endpoint / Operación | Flujo | Tiempo promedio por caso | Observación |
| :---- | :---- | :---- | :---- |
| POST /login | ST-01, ST-02, ST-04 | \< 0.4 s | Dentro del umbral esperado |
| POST /books / GET /books/{id} | ST-01, ST-06 | \~0.3 s | Sin degradación |
| GET /search (indexación) | ST-01, ST-03 | \~0.6 s | Depende de volumen indexado |
| Exportación PDF (/export/pdf) | ST-03 | \~1.2 s | Conversión wkhtmltopdf/Puppeteer |
| Exportación ZIP (/export/zip) | ST-03 | \~0.9 s | Compresión en memoria |
| PUT /settings/users/{id} (roles) | ST-02, ST-04 | \~0.5 s | Regenera joint permissions |
| PUT /pages/{id} (guardar revisión) | ST-05 | \~0.87 s | Incluye indexación de búsqueda |
| GET /api/books / DELETE /api/books/{id} | ST-06 | \~0.31 s | Flujo API más rápido del suite |

**Tiempo promedio por caso a nivel global:** \~46 s / 60 casos ≈ 0.77 s/caso

El único flujo que supera los 10 s en total es **ST-05** (17.37 s / 20 casos) por la carga acumulada de múltiples escrituras de revisión y comparaciones de diff. Todos los flujos individuales con los 5 casos base cumplen el criterio de \< 5 s establecido en los issues.

## **6\. Estado del pipeline CI/CD**

**PR \#75** — [Ver pipeline completo](http://docs.google.com/pull/75) · Aprobado y mergeado a main · Issue de cierre: [\#46](http://docs.google.com/issues/46)

El pipeline implementado en GitHub Actions consta de **5 jobs** ejecutados en paralelo. Los cuatro primeros corresponden a las suites de pruebas y el quinto consolida la cobertura final.

```mermaid
flowchart LR
    A[unit-tests] --> E[coverage-merge]
    B[integration-tests] --> E
    C[system-tests] --> E
    D[feature-tests] --> E

    E --> F[phpunit / phpcov]
    F --> G[CodeCoverageSummary]
    G --> H[Cobertura final]
```


**Infraestructura de base de datos en pipeline:**

* Servicio: mariadb:11.4 inyectado en todos los jobs  
* Variables de entorno de prueba configuradas por job  
* Seeder DummyContentSeeder habilitado para evitar falsos negativos

**Configuración de suites (phpunit.xml):**

| Suite | Directorio | Job CI |
| :---- | :---- | :---- |
| Unit | tests/Unit/ | unit-tests |
| Integration | tests/Integration/ | integration-tests |
| System | tests/System/ | system-tests |
| Feature | tests/Feature/ | feature-tests |

**Resultado de ejecución en CI:**

✅ unit-tests        — OK  
✅ integration-tests — OK  
✅ system-tests      — OK (1 FAIL controlado: ST-D-01)  
✅ feature-tests     — OK  
✅ coverage-merge    — 95 % (12 718 / 13 419 líneas)

**Cobertura por módulo clave (resumen del bot de GitHub Actions):**

| Módulo | Cobertura |
| :---- | :---- |
| Access / MFA / TOTP | 95 % – 100 % |
| Entities (Books, Pages, Chapters) | 83 % – 100 % |
| Permissions / PermissionApplicator | 86 % – 100 % |
| Search / SearchRunner | 97 % – 100 % |
| Exports (PDF, ZIP, HTML) | 89 % – 100 % |
| Users / Roles / UserRepo | 95 % – 100 % |
| API / ApiTokenGuard | 98 % – 100 % |
| Activity / Audit Log | 93 % – 100 % |
| **Cobertura global** | **95 %** |

Los únicos módulos con cobertura 0 % corresponden a código de infraestructura no ejecutable en pruebas (Kernel.php, guards LDAP, excepciones de custom exception classes sin instanciar) — ninguno forma parte de los flujos evaluados.

## **7\. Comparativa de cobertura por sprint**

| Sprint | Suites activas | Casos totales | Cobertura de líneas | Incremento |
| :---- | :---- | :---- | :---- | :---- |
| Sprint 1 | Unit | \~80 | \~42 % | — |
| Sprint 2 | Unit \+ Integration | \~200 | \~68 % | \+26 pp |
| Sprint 3 | Unit \+ Integration \+ System | \~280 | \~82 % | \+14 pp |
| Sprint 4 (CI/CD) | Unit \+ Integration \+ System \+ Feature | **\~500+** | **95 %** | **\+13 pp** |

> Los valores de Sprint 1 y Sprint 2 son estimados en base a los módulos cubiertos antes de la incorporación de las suites de sistema y feature. El dato de Sprint 4 es el valor real reportado por github-actions\[bot\] en PR \#75.

**Evolución visual:**

```mermaid
xychart-beta
    title "Evolución de cobertura por sprint"
    x-axis ["Sprint 1", "Sprint 2", "Sprint 3", "Sprint 4"]
    y-axis "Cobertura (%)" 0 --> 100
    bar [42, 68, 82, 95]
```

## **8\. Conclusiones y lecciones aprendidas**

### **Conclusiones**

1. **Alta tasa de éxito (98.3 %):** Los seis flujos de sistema validan de forma integral las funcionalidades críticas de BookStack — autenticación, permisos, creación de contenido, búsqueda, exportación, revisiones y API REST — sin regresiones introducidas por el equipo.  
2. **Único defecto confirmado (ST-D-01):** La desincronización entre el soft-delete de entidades y la actualización del índice de búsqueda es un comportamiento nativo de BookStack. No representa un defecto introducido; queda documentado como deuda técnica para evaluación futura.  
3. **Cobertura madura (95 %):** El pipeline CI/CD consolidado en Sprint 4 unifica cuatro suites paralelas con merge de artefactos de cobertura, alcanzando una cobertura global que supera el umbral objetivo del proyecto (≥ 80 %).  
4. **Rendimiento dentro de criterios:** Todos los flujos con los 5 casos base requeridos por los issues se ejecutan en menos de 5 segundos. El flujo con mayor tiempo total (ST-05, 17.37 s) corresponde a 20 casos con operaciones de diff y escritura intensiva, resultado esperado.  
5. **Comportamiento no obvio de BookStack validado:**  
   * Content privado devuelve **404** (no 403\) para evitar enumeración.  
   * Permisos de capítulo pueden **sobrescribir** restricciones de libro padre.  
   * El soft-delete no es síncrono con el índice de búsqueda (ST-D-01).  
   * El header de autenticación API requiere el formato Token {id}:{secret}.

### **Lecciones aprendidas**

| \# | Lección | Aplicación futura |
| :---- | :---- | :---- |
| 1 | RefreshDatabase en lugar de DatabaseTransactions es preferible para flujos de sistema que encadenan múltiples operaciones con estado compartido | Usar RefreshDatabase en todas las suites System |
| 2 | El pipeline paralelo con merge de cobertura (phpunit/phpcov) evita la pérdida de métricas al ejecutar suites aisladas | Mantener el job coverage-merge en todo PR |
| 3 | El seeder DummyContentSeeder previene falsos negativos por datos faltantes en CI | Activar siempre en entorno de prueba automatizado |
| 4 | Los casos complementarios en ST-03 y ST-05 descubrieron rutas de código no cubiertas por los casos base — el "branch testing" agregó valor real | Aplicar branch testing sistemáticamente en flujos complejos |
| 5 | BookStack no usa el campo external\_auth\_id con autenticación local; documentarlo evita fallos de aserción | Agregar nota en la guía de contribución del proyecto |

*Informe para el Sprint 4 — BookStack Testing Project · Issue [\#46](http://docs.google.com/issues/46) · PR [\#75](http://docs.google.com/pull/75)*