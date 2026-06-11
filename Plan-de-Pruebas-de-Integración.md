# Plan de Pruebas de Integración – BookStack

**Curso:** Pruebas de Software — UNSA 2026
**Equipo:** Team Langosta
**Fecha:** Junio 2026
**Sistema bajo prueba:** BookStack v24.x (PHP/Laravel)

---

## 1. Introducción

### 1.1 Propósito

Definir la estrategia, el alcance, los casos y los criterios de las pruebas de integración del sistema BookStack, verificando que los componentes del stack MVC (Router, Middleware, Controllers, Repos, Modelos Eloquent y base de datos MariaDB) colaboran correctamente entre sí, más allá del comportamiento individual de cada clase ya verificado en las pruebas unitarias.

### 1.2 Alcance

Este plan cubre la integración entre los módulos funcionales de BookStack: autenticación, roles y permisos, jerarquía de contenido (libro → capítulo → página), revisiones, búsqueda, adjuntos, API REST y exportaciones.

| Incluido | Excluido |
|---|---|
| Flujos HTTP completos (request → BD) | Pruebas E2E con navegador |
| Control de acceso por rol y por sesión | Pruebas de rendimiento/carga |
| Persistencia y cascadas en BD | Subida real a almacenamiento externo (S3) |
| Registro de actividad (auditoría) | Envío real de correos |

### 1.3 Referencias

| Referencia | Detalle |
|---|---|
| Plan de Pruebas Unitarias del equipo | `PLAN_DE_PRUEBAS.md` (este repositorio) |
| Análisis de dependencias | `DEPENDENCIAS_A_MOCKEAR.md` (este repositorio) |
| Documentación oficial BookStack | https://www.bookstackapp.com/docs/ |
| Documentación de testing de Laravel | https://laravel.com/docs/testing |
| Código fuente bajo prueba | `app/Entities/`, `app/Sorting/`, `app/Exports/`, `app/References/` |
| Suite de pruebas existente | `tests/` (281 tests unitarios/integración ya implementados por el equipo) |

### 1.4 Glosario

| Término | Definición |
|---|---|
| **MVC** | Patrón Modelo-Vista-Controlador usado por Laravel |
| **Repo** | Clase repositorio que encapsula la lógica de negocio y acceso a datos (ej. `BookRepo`) |
| **Eloquent** | ORM de Laravel — mapea modelos PHP a tablas de BD |
| **Slug** | Identificador legible en URL generado desde el nombre (ej. `mi-libro`) |
| **Soft delete** | Eliminación lógica: se marca `deleted_at` sin borrar el registro (papelera) |
| **Seed / Seeder** | Datos iniciales de prueba (`DummyContentSeeder`) |
| **DatabaseTransactions** | Trait que envuelve cada test en una transacción con rollback automático |
| **Middleware** | Capa que intercepta requests (autenticación, permisos) antes del controller |
| **Guard** | Mecanismo de autenticación de Laravel (`web` para sesión, `api` para tokens) |
| **ActivityLogger** | Servicio de BookStack que registra auditoría de acciones en la tabla `activities` |

---

## 2. Contexto de integración

### 2.1 Componentes que interactúan

```
HTTP Request → Router → Middleware (auth/permisos) → Controller → Repo → Modelo Eloquent → MariaDB
                                                                ↘ ActivityLogger → activities (BD)
                                                                ↘ PermissionApplicator (visibilidad)
```

| Componente | Rol en la integración |
|---|---|
| Router (`routes/web.php`, `routes/api.php`) | Mapea URL + método HTTP al controller |
| Middleware `auth` / guard `api` | Bloquea acceso no autenticado |
| Controllers (`BookController`, `ChapterController`, …) | Orquestan el flujo, validan input |
| Repos (`BookRepo`, `ChapterRepo`, `BookshelfRepo`) | Lógica de negocio: crear, editar, eliminar, mover |
| Modelos Eloquent (`Book`, `Chapter`, `Page`, `Bookshelf`) | Persistencia y relaciones |
| `PermissionApplicator` | Filtra contenido visible según rol del usuario |
| `ActivityLogger` | Registra auditoría de cada operación |
| MariaDB (`bookstack-test`) | Almacenamiento real de prueba |

### 2.2 Elementos de prueba

| Elemento | Descripción |
|---|---|
| Flujo de creación de libros | POST web → persistencia + slug + actividad |
| Flujo de edición de libros | PUT web → actualización + actividad |
| Flujo de eliminación de libros | DELETE web → soft delete en cascada (libro + capítulos + páginas) |
| Listado con permisos | GET web → filtrado por visibilidad según rol |
| Control de acceso | Middleware de autenticación y permisos por rol |
| Jerarquía de contenido | Relaciones libro → capítulo → página en BD |

### 2.3 Alcance de la integración

Las pruebas de integración de este plan se ejecutan **a nivel de stack completo sin mocks**: cada caso emite un request HTTP real (simulado por el kernel de Laravel) y las aserciones verifican directamente el estado de la base de datos MariaDB de prueba. No se prueban componentes aislados (eso corresponde a las pruebas unitarias) ni la interfaz visual en navegador (eso correspondería a pruebas E2E).

### 2.4 Suposiciones y restricciones

| Tipo | Detalle |
|---|---|
| Suposición | La BD `bookstack-test` existe y fue sembrada con `DummyContentSeeder` |
| Suposición | Los usuarios seed (admin, editor, viewer) existen con sus roles por defecto |
| Suposición | Las pruebas unitarias del equipo (281 tests) pasan antes de iniciar integración |
| Restricción | BookStack rutea por **slug**, no por id — las URLs se generan con `$entity->getUrl()` |
| Restricción | BookStack usa **soft delete** (papelera) — la "eliminación" se verifica sobre `deleted_at` |
| Restricción | No usar `RefreshDatabase`: re-migra la BD y destruye los datos del seeder. Se usa `DatabaseTransactions` (incluido en `Tests\TestCase`) |
| Restricción | `User::factory()->admin()` no existe en BookStack — se usan los providers del proyecto (`$this->users->admin()`, `$this->asAdmin()`) |

---

## 3. Estrategia de integración

### 3.1 Enfoque incremental

Se adopta un enfoque **incremental ascendente (bottom-up)**: primero se verificaron las unidades (Repos, Queries, Modelos — ya cubiertas por las 281 pruebas unitarias del equipo), y sobre esa base se integran los flujos completos por módulo, empezando por los de mayor prioridad.

| Fase | Qué se integra | Estado |
|---|---|---|
| Fase 1 | Unidades individuales (Repos, Queries, Modelos, Controllers) | ✓ Completada (pruebas unitarias) |
| Fase 2 | Flujos MVC por módulo (este plan) | En planificación |
| Fase 3 | Integraciones cruzadas entre módulos (búsqueda + contenido, export + permisos) | Posterior |

### 3.2 Integraciones priorizadas

Se priorizan las integraciones según criticidad para el negocio (gestión de contenido es la función central de BookStack) y riesgo (control de acceso). Ver tabla de casos en la sección 4: los casos de prioridad **Alta** (PI-001 a PI-005) se planifican primero; los **Media** (PI-006 a PI-008) después.

### 3.3 Datos de prueba

| Dato | Origen | Detalle |
|---|---|---|
| Usuario admin | `DummyContentSeeder` → `$this->users->admin()` | Rol con todos los permisos |
| Usuario editor | `$this->users->editor()` | Crea/edita contenido |
| Usuario viewer | `$this->users->viewer()` | Solo lectura |
| Libro con capítulos y páginas | `$this->entities->bookHasChaptersAndPages()` | Para casos de jerarquía y cascada |
| Libro nuevo limpio | `$this->entities->newBook([...])` | Para casos que requieren estado controlado |
| Nombres de prueba | Literales con sufijo del ID del caso (ej. `'Libro Integración IT-BK-01'`) | Evita colisiones con datos seed |

### 3.4 Ambiente requerido

| Componente | Detalle |
|---|---|
| Sistema operativo | Windows 11 Pro |
| PHP | 8.5.7 (Thread Safe, x64, VS17), `memory_limit = 512M` |
| Framework de pruebas | PHPUnit 11.5.55 |
| Base de datos | MariaDB 11.4 — base `bookstack-test`, conexión `mysql_testing` |
| Cobertura | Xdebug 3.5.3 (`xdebug.mode=coverage`) |
| Seed inicial | `php artisan db:seed --class="Database\Seeders\DummyContentSeeder" --database=mysql_testing --force` |
| Aislamiento | `DatabaseTransactions` (rollback automático por test) |

---

## 4. Casos de integración planificados

### 4.1 Casos del equipo (visión general)

| ID | Integración | Descripción | Prioridad | Responsable |
|---|---|---|---|---|
| PI-001 | Login + base de datos | Validar autenticación y persistencia de sesión | Alta | Cielo Cristal Meza (#24) |
| PI-002 | Usuario + rol + permiso | Validar acceso según rol asignado | Alta | Cielo Cristal Meza (#24) |
| PI-003 | Libro + capítulo + página | Validar jerarquía de contenido | Alta | Rommel Chambi (#22) |
| PI-004 | Página + revisión | Validar historial de cambios | Alta | Por asignar |
| PI-005 | Búsqueda + contenido creado | Validar indexación y recuperación | Alta | Por asignar |
| PI-006 | Imagen/adjunto + almacenamiento | Validar subida y visualización | Media | Por asignar |
| PI-007 | API + autenticación | Validar acceso a endpoints protegidos | Media | Jeremy Perez (#23) |
| PI-008 | Exportación + contenido | Validar exportación de páginas/libros | Media | Por asignar |

### 4.2 Casos detallados asignados — Módulo Book (flujo MVC completo)

> **Asignación:** implementar pruebas de integración para el flujo completo de creación, edición y eliminación de libros a través del stack MVC.
> **Archivo a crear:** `tests/Integration/BookControllerTest.php`
> **Relación con la tabla general:** estos casos materializan **PI-003** (jerarquía libro/capítulo/página, vía la cascada de eliminación) y aportan a **PI-002** (acceso según rol, casos IT-BK-04/05) y **PI-001** (middleware de autenticación, caso IT-BK-05).

#### IT-BK-01 — Creación de libro (POST)

| Campo | Detalle |
|---|---|
| **Trazabilidad** | PI-003 |
| **Objetivo** | Verificar que un POST válido crea el libro en BD, genera slug y redirige a la vista del libro |
| **Precondición** | Usuario autenticado con permiso `book-create-all` (admin o editor) |
| **Request** | `POST /books/` con `['name' => 'Libro Integración IT-BK-01', 'description' => 'Descripción de prueba']` |
| **Capas involucradas** | Router → `BookController@store` → `BookRepo@create` → `Book` → BD + `ActivityLogger` |
| **Resultado esperado** | 1. HTTP 302 redirect a `/books/{slug-generado}` 2. Registro del libro en BD con el nombre dado 3. Slug generado automáticamente (kebab-case del nombre) 4. Actividad `BOOK_CREATE` registrada |
| **Aserciones** | `assertRedirect()`, `assertDatabaseHasEntityData('book', ['name' => ...])`, `assertNotEmpty($book->slug)`, `assertActivityExists(ActivityType::BOOK_CREATE, $book)` |

#### IT-BK-02 — Edición de libro (PUT)

| Campo | Detalle |
|---|---|
| **Trazabilidad** | PI-003 |
| **Objetivo** | Verificar que un PUT actualiza el nombre en BD y registra la actividad |
| **Precondición** | Libro existente (del seed); usuario admin autenticado |
| **Request** | `PUT /books/{slug}` con `['name' => 'Nombre Editado IT-BK-02', 'description' => '...']` |
| **Capas involucradas** | Router → `BookController@update` → `BookRepo@update` → `Book` → BD + `ActivityLogger` |
| **Resultado esperado** | 1. HTTP 302 redirect 2. `name` actualizado en BD 3. Actividad `BOOK_UPDATE` registrada |
| **Aserciones** | `assertRedirect()`, `assertDatabaseHasEntityData('book', ['id' => $book->id, 'name' => 'Nombre Editado IT-BK-02'])`, `assertActivityExists(ActivityType::BOOK_UPDATE, $book)` |

#### IT-BK-03 — Eliminación en cascada (DELETE)

| Campo | Detalle |
|---|---|
| **Trazabilidad** | PI-003 (jerarquía libro → capítulo → página) |
| **Objetivo** | Verificar que al eliminar un libro, sus capítulos y páginas también quedan eliminados (soft delete en cascada vía papelera) |
| **Precondición** | Libro con capítulos y páginas (`$this->entities->bookHasChaptersAndPages()`); usuario admin |
| **Request** | `DELETE /books/{slug}` |
| **Capas involucradas** | Router → `BookController@destroy` → `BookRepo@destroy` → `TrashCan` → soft delete de Book + Chapters + Pages |
| **Resultado esperado** | 1. HTTP 302 redirect a `/books` 2. Libro con `deleted_at` no nulo 3. Sus capítulos con `deleted_at` no nulo 4. Sus páginas con `deleted_at` no nulo 5. Actividad `BOOK_DELETE` registrada |
| **Aserciones** | `assertRedirect('/books')`, verificar `deleted_at` del libro, de cada chapter y cada page; `assertActivityExists(ActivityType::BOOK_DELETE, $book)` |
| **Nota** | BookStack usa **soft delete** (papelera/recycle bin), no borrado físico. La "eliminación en cascada" se verifica sobre `deleted_at` |

#### IT-BK-04 — Listado según permisos (GET)

| Campo | Detalle |
|---|---|
| **Trazabilidad** | PI-002 (usuario + rol + permiso) |
| **Objetivo** | Verificar que `GET /books` muestra solo los libros visibles según los permisos del usuario autenticado |
| **Precondición** | Un libro con permisos restringidos (visible solo para admin) y otro público |
| **Request** | `GET /books` como admin y luego como viewer |
| **Capas involucradas** | Router → `BookController@index` → `BookQueries@visibleForList` → `PermissionApplicator` → BD |
| **Resultado esperado** | 1. Admin ve ambos libros (HTTP 200, ambos nombres visibles) 2. Viewer NO ve el libro restringido (200, nombre restringido ausente) |
| **Aserciones** | `assertOk()`, `assertSee($visibleBook->name)`, `assertDontSee($restrictedBook->name)` |
| **Setup de permisos** | `$this->permissions->disableEntityInheritedPermissions($book)` para restringir visibilidad y regenerar el caché de permisos |

#### IT-BK-05 — Acceso no autenticado (POST sin sesión)

| Campo | Detalle |
|---|---|
| **Trazabilidad** | PI-001 (autenticación) + PI-002 |
| **Objetivo** | Verificar que un usuario sin sesión no puede crear libros y es redirigido a login |
| **Precondición** | Sin autenticación (sin `actingAs`) |
| **Request** | `POST /books/` con datos válidos |
| **Capas involucradas** | Router → Middleware `auth` → redirect (el controller nunca se ejecuta) |
| **Resultado esperado** | 1. HTTP 302 redirect a `/login` 2. NINGÚN libro creado en BD |
| **Aserciones** | `assertRedirect('/login')`, `assertDatabaseMissing(...)` sobre el nombre del libro |

### 4.3 Matriz de trazabilidad de los casos asignados

| Caso | PI relacionado | Flujo MVC | Controller | Repo/Service | Modelo/BD | Middleware/Permisos | Actividad |
|---|---|---|---|---|---|---|---|
| IT-BK-01 | PI-003 | Crear | ✓ `store` | ✓ `create` | ✓ insert + slug | ✓ auth + create | ✓ BOOK_CREATE |
| IT-BK-02 | PI-003 | Editar | ✓ `update` | ✓ `update` | ✓ update | ✓ auth + update | ✓ BOOK_UPDATE |
| IT-BK-03 | PI-003 | Eliminar | ✓ `destroy` | ✓ `destroy` | ✓ soft delete cascada | ✓ auth + delete | ✓ BOOK_DELETE |
| IT-BK-04 | PI-002 | Listar | ✓ `index` | ✓ `visibleForList` | ✓ select filtrado | ✓ visibilidad por rol | — |
| IT-BK-05 | PI-001/002 | Crear (denegado) | — (no llega) | — | ✓ sin cambios | ✓ middleware auth | — |

### 4.4 Esqueleto de implementación (adaptado a BookStack)

```php
<?php

namespace Tests\Integration;

use BookStack\Activity\ActivityType;
use Tests\TestCase;

// DatabaseTransactions ya viene aplicado por Tests\TestCase:
// cada test se revierte automáticamente — la BD queda limpia.
class BookControllerTest extends TestCase
{
    // IT-BK-01
    public function test_post_books_crea_libro_con_slug_y_redirige(): void
    {
        $resp = $this->asAdmin()->post('/books/', [
            'name'        => 'Libro Integración IT-BK-01',
            'description' => 'Descripción de prueba',
        ]);

        $resp->assertRedirect();
        $this->assertDatabaseHasEntityData('book', ['name' => 'Libro Integración IT-BK-01']);

        $book = \BookStack\Entities\Models\Book::query()
            ->where('name', 'Libro Integración IT-BK-01')->firstOrFail();
        $this->assertNotEmpty($book->slug);
        $this->assertActivityExists(ActivityType::BOOK_CREATE, $book);
    }

    // IT-BK-02
    public function test_put_books_actualiza_nombre_y_registra_actividad(): void
    {
        $book = $this->entities->book();

        $resp = $this->asAdmin()->put($book->getUrl(), [
            'name'        => 'Nombre Editado IT-BK-02',
            'description' => $book->description,
        ]);

        $resp->assertRedirect();
        $this->assertDatabaseHasEntityData('book', [
            'id'   => $book->id,
            'name' => 'Nombre Editado IT-BK-02',
        ]);
        $this->assertActivityExists(ActivityType::BOOK_UPDATE, $book->fresh());
    }

    // IT-BK-03
    public function test_delete_books_elimina_libro_capitulos_y_paginas_en_cascada(): void
    {
        $book = $this->entities->bookHasChaptersAndPages();
        $chapterIds = $book->chapters()->pluck('id');
        $pageIds    = $book->pages()->pluck('id');

        $resp = $this->asAdmin()->delete($book->getUrl());
        $resp->assertRedirect('/books');

        $this->assertNotNull($book->fresh()->deleted_at);
        foreach ($chapterIds as $id) {
            $this->assertNotNull(\BookStack\Entities\Models\Chapter::withTrashed()->find($id)->deleted_at);
        }
        foreach ($pageIds as $id) {
            $this->assertNotNull(\BookStack\Entities\Models\Page::withTrashed()->find($id)->deleted_at);
        }
    }

    // IT-BK-04
    public function test_get_books_lista_segun_permisos_del_usuario(): void
    {
        $restrictedBook = $this->entities->newBook(['name' => 'Libro Restringido IT-BK-04']);
        $this->permissions->disableEntityInheritedPermissions($restrictedBook);

        $this->asAdmin()->get('/books')->assertOk();

        $respViewer = $this->asViewer()->get('/books');
        $respViewer->assertOk();
        $respViewer->assertDontSee('Libro Restringido IT-BK-04');
    }

    // IT-BK-05
    public function test_post_books_sin_autenticar_redirige_a_login_y_no_crea(): void
    {
        $resp = $this->post('/books/', ['name' => 'Libro Fantasma IT-BK-05']);

        $resp->assertRedirect('/login');
        $this->assertDatabaseMissing('books', ['name' => 'Libro Fantasma IT-BK-05']);
    }
}
```

### 4.5 Adaptaciones de la consigna al proyecto real

> La consigna original sugiere técnicas de Laravel genérico que no aplican tal cual en BookStack:

| Consigna (Laravel genérico) | Realidad en BookStack | Motivo |
|---|---|---|
| `use RefreshDatabase` | `DatabaseTransactions` (ya en `Tests\TestCase`) | `RefreshDatabase` re-migra la BD y destruye los datos del `DummyContentSeeder`; el rollback transaccional cumple igual "BD limpia tras cada test" y es la convención del proyecto |
| `User::factory()->admin()->create()` | `$this->users->admin()` o `$this->asAdmin()` | BookStack provee providers con usuarios seed por rol |
| `POST /books` | `POST /books/` | Ruta real en `routes/web.php` |
| `PUT /books/{id}` / `DELETE /books/{id}` | `PUT/DELETE /books/{slug}` vía `$book->getUrl()` | BookStack rutea por **slug**, no por id |
| `assertDatabaseHas('books', ...)` | `assertDatabaseHasEntityData('book', ...)` | Helper del proyecto que abstrae el esquema real de tablas |
| `actingAs($user)` | `actingAs($user)` o helpers `asAdmin()/asEditor()/asViewer()` | Helpers del proyecto simplifican roles |

---

## 5. Criterios de entrada

| # | Criterio |
|---|---|
| 1 | Las 281 pruebas unitarias del equipo pasan sin fallos |
| 2 | La BD `bookstack-test` está creada y sembrada con `DummyContentSeeder` |
| 3 | El entorno de la sección 3.4 está configurado (PHP 8.5.7, PHPUnit 11.5, MariaDB, Xdebug) |
| 4 | Las clases bajo prueba (`BookController`, `BookRepo`, modelos) compilan sin errores |
| 5 | Este plan está revisado y aprobado por el equipo |

## 6. Criterios de salida

| # | Criterio | Verificación |
|---|---|---|
| 1 | Los 5 casos IT-BK-01 … IT-BK-05 pasan | `vendor\bin\phpunit tests\Integration\BookControllerTest.php` → `OK (5 tests)` |
| 2 | La BD queda limpia tras cada test | `DatabaseTransactions` revierte cada test; verificable consultando la BD después de la suite |
| 3 | Cada caso cubre el stack completo (no mocks) | Las aserciones leen directamente de la BD tras el request HTTP |
| 4 | Control de acceso verificado | IT-BK-04 (por rol) e IT-BK-05 (sin sesión) pasan |
| 5 | Sin defectos críticos abiertos en el flujo de libros | Registro de defectos del equipo |
| 6 | Cobertura del equipo ≥ 85% en los módulos asignados | Reporte HTML de Xdebug |

## 7. Riesgos

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| La consigna asume rutas por `{id}` pero BookStack rutea por `{slug}` | Alta | Medio | Usar `$book->getUrl()` que genera la URL correcta |
| `RefreshDatabase` borraría los datos del seed | Alta | Alto | Usar `DatabaseTransactions` (ya en `Tests\TestCase`) |
| `User::factory()->admin()` no existe en BookStack | Alta | Bajo | Usar `$this->users->admin()` / `$this->asAdmin()` |
| Colisión de nombres con datos seed | Media | Bajo | Sufijos únicos por caso (`IT-BK-XX`) en los nombres de prueba |
| IT-BK-04: el viewer podría ver el libro si los permisos no se regeneran | Media | Medio | `disableEntityInheritedPermissions()` regenera el caché de permisos |
| Memoria insuficiente en tests con HTMLPurifier | Baja | Medio | `memory_limit = 512M` ya configurado en php.ini |
| Esquema de tablas distinto entre versiones de BookStack | Baja | Medio | Preferir helpers del proyecto (`assertDatabaseHasEntityData`) sobre nombres de tabla literales |

## 8. Cronograma (Sprint 2)

| Actividad | Issue GitHub | Sprint | Responsable |
|---|---|---|---|
| Configurar entorno local de BookStack para ejecución de pruebas | #13 | Sprint 2 — ✓ Completado | Equipo |
| Revisión y aprobación de este plan | — | Sprint 2 | Equipo completo |
| Pruebas de integración — BookController (flujo MVC): PI-003, IT-BK-01…05 | #22 | Sprint 2 | Rommel Chambi |
| Pruebas de integración — API REST de BookStack: PI-007 | #23 | Sprint 2 | Jeremy Perez |
| Pruebas de integración — PermissionService + BD: PI-001, PI-002 | #24 | Sprint 2 | Cielo Cristal Meza |
| Implementación casos PI-004, PI-005, PI-006, PI-008 (revisiones, búsqueda, adjuntos, export) | — | Por asignar | Integrantes por incorporar |
| Ejecución integrada de toda la suite + medición de cobertura | — | Fin de Sprint 2 | Equipo completo |
| Informe final de resultados | — | Posterior | Equipo completo |

## 9. Responsables

| Rol | Responsable | Issue | Alcance |
|---|---|---|---|
| Pruebas de integración — BookController flujo MVC (PI-003, IT-BK-01…05) | **Rommel Chambi** (wroquequi@unsa.edu.pe) | #22 | `tests/Integration/BookControllerTest.php` + este plan |
| Pruebas unitarias módulos Book/Chapter/Bookshelf/Sorting/References/Exports | Rommel Chambi | — | 25 archivos en `tests/` (281 tests — completado) |
| Pruebas de integración — API REST (PI-007) | Jeremy Perez | #23 | Endpoints protegidos de la API |
| Pruebas de integración — PermissionService + BD (PI-001, PI-002) | Cielo Cristal Meza | #24 | Autenticación, roles y permisos contra BD |
| PI-004 (página + revisión), PI-005 (búsqueda), PI-006 (adjuntos), PI-008 (export) | *(integrantes por asignar)* | — | — |
| Consolidación de cobertura y reporte final | Equipo completo | — | Reporte HTML Xdebug |
