# Plan de Pruebas de Integración

**Proyecto:** BookStack Testing · UNSA 2026
**Hito:** 2 – Sprint 2 (solo plan; ejecución en Hito 3)
**Equipo:** Langosta — Flores · Zegarra · Meza · Chambi · Perez · Lopez
**Docente:** Ing. Robert Edison Arisaca Mamani
**Fecha:** 10.Jun.2026

---

## 1. Introducción

### 1.1 Propósito

Este documento define el plan de pruebas de integración para el sistema BookStack. Su objetivo es especificar los puntos de integración a verificar, la estrategia de prueba, los casos planificados y los criterios de aceptación, de modo que el equipo pueda ejecutar las pruebas de integración de forma ordenada durante el Sprint 3 (Hito 3).

Las pruebas de integración verifican que los módulos individuales del sistema — previamente validados de forma aislada en las pruebas unitarias — funcionen correctamente al operar en conjunto: servicios con repositorios, controladores con servicios, API con autenticación y base de datos.

### 1.2 Alcance

**Dentro del alcance para Hito 3 (ejecución):**
- Integración entre controladores MVC y la capa de servicios de BookStack.
- Integración de servicios con la base de datos MariaDB (flujos reales, no mocks).
- Integración de la API REST con el sistema de autenticación por token.
- Integración del sistema de permisos con la base de datos.
- Integración de los flujos de búsqueda con el contenido indexado.

**Fuera del alcance:**
- Pruebas de sistema extremo a extremo (Hito 3, sprint posterior).
- Integración con servicios externos reales (LDAP, SAML, correo SMTP).
- Pruebas de rendimiento o carga.
- Pruebas de interfaz de usuario (Selenium o similar).

### 1.3 Referencias

- Wiki: Plan de Pruebas Unitarias – Hito 2
- Wiki: Requisitos‐del‐Sistema (RF-001 a RF-010)
- Wiki: Informe de Pruebas Unitarias y Cobertura
- Issue #21: Diseñar Plan de Pruebas de Integración en Wiki
- Issue #22: Implementar pruebas de integración – BookController (flujo MVC)
- Issue #23: Implementar pruebas de integración – API REST
- Issue #24: Implementar pruebas de integración – PermissionService con BD
- PHPUnit 11 – Feature Tests con Laravel
- Laravel Testing Docs: actingAs, RefreshDatabase

### 1.4 Glosario

| Término | Definición |
|---------|-----------|
| **SUT** | System Under Test — BookStack |
| **Prueba de integración** | Prueba que verifica la interacción entre dos o más módulos o capas del sistema |
| **RefreshDatabase** | Trait de Laravel que recrea la BD en cada test usando transacciones o migraciones |
| **actingAs** | Helper de Laravel para simular un usuario autenticado en las pruebas |
| **Feature Test** | Prueba de nivel intermedio en Laravel que cubre capas completas del stack |
| **IT-XX** | Identificador de un caso de prueba de integración |
| **MariaDB Docker** | Entorno de base de datos de prueba aislado en contenedor |

---

## 2. Contexto de integración

### 2.1 Componentes que interactúan

BookStack sigue la arquitectura MVC de Laravel con capas bien definidas. Los puntos de integración más críticos son los siguientes:

```mermaid
flowchart TD
    Req[HTTP Request] --> Ctrl[Controller]
    Ctrl <--> Val[FormRequest / Validation]
    Ctrl --> Svc[Service Layer]
    Svc <--> Perm[PermissionService]
    Svc --> Repo[Repository / Eloquent]
    Repo <--> DB[(MariaDB)]
    Repo --> Res[Response / JSON / View]
```

Las integraciones se verifican recorriendo este stack desde la petición HTTP hasta la respuesta, sin aislar las capas con mocks (a diferencia de las pruebas unitarias).

### 2.2 Elementos de prueba

| Elemento | Tipo | Relevancia |
|----------|------|-----------|
| `BookController` | Controlador MVC | Integración con BookService y BD |
| `ApiController` (libros, capítulos, páginas) | Controlador API REST | Integración con autenticación por token |
| `PermissionService` | Servicio | Integración con modelo de roles y BD |
| `SearchService` | Servicio | Integración con índice de contenido en BD |
| Base de datos `bookstack-test` | MariaDB 11.4 | Capa de persistencia compartida |
| Sistema de autenticación | Laravel Auth | Base para pruebas de acceso |

### 2.3 Alcance de la integración

Se priorizan las siguientes integraciones según impacto en la lógica de negocio:

| Prioridad | Integración | Justificación |
|-----------|------------|---------------|
| Alta | Autenticación → Sesión → BD | Sin esto, ninguna prueba funciona |
| Alta | Usuario + Rol + Permiso → BD | Control de acceso central del sistema |
| Alta | Libro + Capítulo + Página → BD | Jerarquía de contenido principal |
| Alta | Página + Revisión → BD | Integridad de historial de cambios |
| Alta | PermissionService → BD | Restricciones aplicadas en base de datos real |
| Media | Búsqueda → Contenido indexado | Funcionalidad de recuperación de información |
| Media | API REST → Autenticación por token | Acceso externo al sistema |
| Media | Exportación → Contenido → Archivo | Generación de formatos de salida |

### 2.4 Suposiciones y restricciones

- La base de datos de prueba `bookstack-test` en MariaDB Docker debe estar disponible antes de ejecutar las pruebas.
- Se usa el trait `RefreshDatabase` para garantizar aislamiento entre tests (cada test parte de un estado limpio).
- Las pruebas de integración con la API REST utilizan tokens reales generados para usuarios de prueba.
- No se conecta a servicios externos reales (LDAP, SMTP). Si un test requiere un servicio externo, se documenta como bloqueado.
- El tiempo de ejecución esperado de la suite de integración es mayor que la suite unitaria (estimado: 5–15 minutos).

---

## 3. Estrategia de integración

### 3.1 Enfoque incremental

Se adopta una estrategia **Big Bang controlada por capa**, comenzando por la capa de autenticación (necesaria para todos los demás tests) y avanzando hacia las integraciones de mayor complejidad:

```
Nivel 1: Autenticación + BD           → PI-001
Nivel 2: Usuario + Rol + Permiso      → PI-002, PI-005
Nivel 3: Entidades (Libro/Cap/Page)   → PI-003, PI-004
Nivel 4: Búsqueda + Adjuntos + API    → PI-005, PI-006, PI-007
Nivel 5: Exportación                  → PI-008
```

### 3.2 Integraciones priorizadas

Los casos de mayor criticidad son PI-001, PI-002 y PI-003. Sin la autenticación y la jerarquía de contenido funcionando, el resto del sistema es inoperable.

### 3.3 Datos de prueba

Todos los datos de prueba se generan mediante Laravel Factories dentro de cada test. No se usan datos fijos ni seeders compartidos entre tests.

```php
// Ejemplo de setup típico
$user = User::factory()->create();
$book = Book::factory()->create(['created_by' => $user->id]);
$this->actingAs($user);
```

Para roles y permisos, se crean roles con `Role::factory()` y se asignan directamente antes de ejecutar la acción bajo prueba.

### 3.4 Ambiente requerido

| Componente | Especificación |
|-----------|---------------|
| PHP | 8.4.x |
| PHPUnit | 11.5.x |
| Laravel | 11.x |
| Base de datos | MariaDB 11.4 en Docker (`bookstack-test`) |
| Xdebug | 3.5.x (solo si se requiere cobertura) |
| Sistema operativo | Windows 11 con PowerShell / Ubuntu 22.04 |

**Comando de ejecución de la suite de integración:**

```bash
php artisan test --testsuite=Integration
```

**Comando para ejecutar un caso específico:**

```bash
php artisan test --filter=BookControllerIntegrationTest
```

---

## 4. Casos de integración planificados

### 4.1 Descripción detallada de casos

| ID | Integración | Descripción | Responsable | Prioridad |
|----|-------------|-------------|-------------|-----------|
| PI-001 | Login + base de datos | Validar que el flujo completo de autenticación crea y persiste sesión en BD | Mauricio | Alta |
| PI-002 | Usuario + rol + permiso | Validar que el acceso a recursos depende del rol asignado en BD | Cielo | Alta |
| PI-003 | Libro + capítulo + página | Validar la creación y relación jerárquica de entidades en BD | Rommel | Alta |
| PI-004 | Página + revisión | Validar que las actualizaciones generan revisiones históricas persistidas | Jeremy | Alta |
| PI-005 | Búsqueda + contenido creado | Validar que el contenido recién creado es recuperable por búsqueda | Ower | Alta |
| PI-006 | Imagen/adjunto + almacenamiento | Validar que los archivos subidos se persisten y son accesibles | Ower | Media |
| PI-007 | API + autenticación | Validar que los endpoints protegidos requieren token válido | Jeremy | Media |
| PI-008 | Exportación + contenido | Validar que la exportación genera el archivo correcto con el contenido real | Rommel | Media |

### 4.2 Casos detallados — Sprint 3

#### IT-001 — Autenticación completa con persistencia de sesión

| Campo | Detalle |
|-------|---------|
| **Integración** | `LoginController` → `AuthService` → `users` (MariaDB) |
| **RF vinculado** | RF-001 |
| **Precondición** | BD limpia con `RefreshDatabase`. Usuario creado con factory. |
| **Acción** | POST `/login` con credenciales válidas del usuario de factory. |
| **Resultado esperado** | HTTP 302 redirect al Dashboard. Sesión activa verificable con `assertAuthenticated()`. |
| **Archivo de prueba** | `tests/Integration/AuthIntegrationTest.php` |

#### IT-002 — Editor sin permiso recibe 403 al intentar eliminar libro ajeno

| Campo | Detalle |
|-------|---------|
| **Integración** | `BookController` → `PermissionService` → `permissions` (MariaDB) |
| **RF vinculado** | RF-007 |
| **Precondición** | Usuario A (Admin) crea un libro. Usuario B (Editor) autenticado via `actingAs`. |
| **Acción** | DELETE `/books/{slug}` como Usuario B. |
| **Resultado esperado** | HTTP 403. El libro sigue existiendo en BD tras la petición. |
| **Archivo de prueba** | `tests/Integration/PermissionIntegrationTest.php` |

#### IT-003 — Crear libro → capítulo → página y verificar jerarquía en BD

| Campo | Detalle |
|-------|---------|
| **Integración** | `BookController` → `ChapterController` → `PageController` → BD |
| **RF vinculado** | RF-003, RF-004, RF-005 |
| **Precondición** | Usuario Admin autenticado. BD limpia. |
| **Acción** | Crear libro via POST `/books`, capítulo via POST `/books/{slug}/chapters`, página via POST en el capítulo. |
| **Resultado esperado** | Los tres registros existen en BD con las relaciones correctas (`book_id`, `chapter_id`). |
| **Archivo de prueba** | `tests/Integration/BookControllerIntegrationTest.php` |

#### IT-004 — Actualizar página genera revisión histórica persistida

| Campo | Detalle |
|-------|---------|
| **Integración** | `PageController` → `PageService` → `page_revisions` (MariaDB) |
| **RF vinculado** | RF-005 |
| **Precondición** | Página existente con contenido inicial. Usuario Editor autenticado. |
| **Acción** | PUT `/books/{slug}/pages/{page}` con nuevo contenido HTML. |
| **Resultado esperado** | La tabla `page_revisions` tiene un registro nuevo con el contenido anterior. La página muestra el contenido actualizado. |
| **Archivo de prueba** | `tests/Integration/BookControllerIntegrationTest.php` |

#### IT-005 — Búsqueda retorna página recién creada

| Campo | Detalle |
|-------|---------|
| **Integración** | `SearchController` → `SearchService` → índice en MariaDB |
| **RF vinculado** | RF-006 |
| **Precondición** | Página con término único `xqz-integracion-test` creada y publicada. |
| **Acción** | GET `/search?term=xqz-integracion-test` |
| **Resultado esperado** | La respuesta incluye la página creada en los resultados. |
| **Archivo de prueba** | `tests/Integration/SearchIntegrationTest.php` |

#### IT-006 — API REST retorna 401 sin token y 200 con token válido

| Campo | Detalle |
|-------|---------|
| **Integración** | `Api/BookController` → middleware `auth:api` → `api_tokens` (MariaDB) |
| **RF vinculado** | RF-008 (API) |
| **Precondición** | Usuario con token de API generado en BD. |
| **Acción 1** | GET `/api/books` sin header Authorization. |
| **Acción 2** | GET `/api/books` con header `Authorization: Token {token_id}:{token_secret}` |
| **Resultado esperado** | Acción 1 → HTTP 401. Acción 2 → HTTP 200 con lista de libros en JSON. |
| **Archivo de prueba** | `tests/Integration/ApiIntegrationTest.php` |

---

## 5. Criterios de entrada

Las pruebas de integración del Sprint 3 podrán iniciarse cuando se cumplan todas estas condiciones:

- [ ] Suite de pruebas unitarias del Sprint 2 ejecutada y documentada (≥ 85% cobertura).
- [ ] Base de datos `bookstack-test` en MariaDB Docker disponible y con migraciones aplicadas.
- [ ] Entorno BookStack arrancable localmente o en servidor compartido del equipo.
- [ ] Archivos de prueba base creados (`AuthIntegrationTest.php`, `BookControllerIntegrationTest.php`, `PermissionIntegrationTest.php`, `ApiIntegrationTest.php`).
- [ ] Issues #22, #23 y #24 abiertos y asignados en GitHub.

---

## 6. Criterios de salida

Las pruebas de integración del Sprint 3 se considerarán completadas cuando:

- [ ] Los 8 puntos de integración (PI-001 a PI-008) tienen al menos 1 caso implementado y ejecutado.
- [ ] Al menos el 90% de los casos planificados pasaron (PASS) o están documentados como BLOQUEADO con justificación.
- [ ] Los resultados están registrados en la Wiki "Informe de Pruebas de Integración".
- [ ] El pipeline de GitHub Actions ejecuta la suite de integración al menos una vez con resultado documentado.
- [ ] Los defectos encontrados están registrados como issues en GitHub con clasificación de severidad.

---

## 7. Riesgos

| ID | Riesgo | Probabilidad | Impacto | Mitigación |
|----|--------|-------------|---------|-----------|
| R-01 | MariaDB Docker no disponible en todos los equipos del equipo | Media | Alto | Designar una máquina de referencia (Mauricio) con la BD expuesta vía ngrok o red local |
| R-02 | Tiempo de ejecución excesivo bloquea el pipeline CI/CD | Alta | Medio | Separar suite Integration del workflow de PR; ejecutar solo en ramas main |
| R-03 | Dependencias de datos entre tests causan fallos intermitentes | Media | Alto | Usar `RefreshDatabase` en todos los tests; nunca compartir estado entre tests |
| R-04 | Archivos excluidos (LdapTest, PdfExportTest) bloquean tests relacionados | Alta | Bajo | Mantenerlos en el array de exclusión; crear issues separados de deuda técnica |
| R-05 | Issue #24 (PermissionIntegrationTest) no tiene base de implementación de Cielo | Alta | Medio | Usar el caso IT-002 de este plan como base; crear el archivo con los 6 casos detallados |

---

## 8. Cronograma

| Actividad | Responsable | Sprint | Semana estimada |
|-----------|------------|--------|----------------|
| Crear archivos base de Integration tests | Mauricio | Sprint 3 | Semana 1 |
| Implementar IT-001, IT-002 (Auth + Permisos) | Cielo | Sprint 3 | Semana 1 |
| Implementar IT-003, IT-004 (BookController MVC) | Rommel | Sprint 3 | Semana 1-2 |
| Implementar IT-005, IT-006 (API REST) | Jeremy | Sprint 3 | Semana 2 |
| Implementar IT-005 (Búsqueda) | Ower | Sprint 3 | Semana 2 |
| Configurar GitHub Actions para suite Integration | Mauricio | Sprint 3 | Semana 2 |
| Documentar resultados en Wiki | Joe | Sprint 3 | Semana 3 |

---

## 9. Responsables

| Rol | Integrante | Responsabilidad |
|-----|-----------|----------------|
| Test Leader | Joe Daniel Flores Choquehuenca | Coordinación, documentación Wiki, gestión de issues |
| Test Architect | Mauricio Eduardo Zegarra Puma | Entorno Docker, configuración Actions, IT-001 |
| Test Analyst | Cielo Cristal Meza Vizcarra | IT-002 — PermissionService + BD (#24) |
| Test Analyst | Rommel Abraham Chambi Velasquez | IT-003, IT-004 — BookController MVC (#22) |
| Test Analyst | Jeremy Joshua Perez Huamani | IT-004, IT-006 — API REST (#23) |
| Test Designer | Ower Frank Lopez Arela | IT-005 — Búsqueda + Adjuntos |

---

*Plan de Pruebas de Integración — BookStack Testing · UNSA 2026 · 10.Jun.2026*
