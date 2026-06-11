# Informe de Pruebas Unitarias y Cobertura

## 1. Introducción

### 1.1 Propósito

El presente informe tiene como propósito documentar la ejecución de las pruebas unitarias existentes en el repositorio del proyecto BookStack, así como registrar la cobertura de código obtenida en el entorno local configurado para el Hito 2. Esta ejecución se utiliza como línea base inicial para validar que el entorno de pruebas funciona correctamente y para contar con una referencia antes de incorporar o ampliar pruebas unitarias propias del equipo.

### 1.2 Alcance

El alcance de este informe comprende la ejecución de la suite `tests\\Unit` incluida en el repositorio de BookStack. Se consideran las pruebas unitarias existentes del proyecto original, la configuración del entorno local, la conexión con una base de datos de pruebas, la instalación del driver de cobertura Xdebug y el reporte de cobertura generado mediante PHPUnit.

No se consideran en esta sección pruebas funcionales, pruebas de integración ni pruebas manuales del sistema. Asimismo, los resultados presentados corresponden a una línea base inicial y no deben interpretarse como cobertura total alcanzada por pruebas desarrolladas exclusivamente por el equipo.

### 1.3 Referencias

- Repositorio del proyecto BookStack utilizado para el análisis.
- Archivo de configuración `phpunit.xml`.
- Suite de pruebas unitarias ubicada en `tests\\Unit`.
- Documentación de PHPUnit.
- Documentación de Xdebug.
- Evidencias generadas en la carpeta `evidencias-hito2`.

## 2. Entorno de ejecución

### 2.1 Sistema operativo

La ejecución se realizó en un entorno local con sistema operativo Windows 11, utilizando PowerShell como terminal principal para la instalación de dependencias, configuración del entorno y ejecución de comandos de prueba.

### 2.2 Versión de PHP

La versión de PHP utilizada fue:

```text
PHP 8.4.22
```

Para la generación de cobertura se habilitó Xdebug, obteniéndose el siguiente entorno de ejecución:

```text
PHP 8.4.22 with Xdebug 3.5.3
```

### 2.3 Composer

Composer fue utilizado para instalar las dependencias del proyecto mediante el comando:

```powershell
composer install
```

Durante la instalación se habilitaron extensiones requeridas por el proyecto, como `fileinfo`, `gd`, `zip`, `pdo_mysql` y `mysqli`.

### 2.4 Base de datos de prueba

Para la ejecución de las pruebas se configuró una base de datos MariaDB en Docker, separada de la instalación principal de BookStack. Esta base fue usada exclusivamente para el entorno de pruebas.

Datos principales del entorno de base de datos:

```text
Motor de base de datos: MariaDB 11.4
Contenedor Docker: bookstack_testing_db
Puerto expuesto: 3306
Base de datos de prueba: bookstack-test
Usuario de prueba: bookstack-test
Conexión usada por PHPUnit: mysql_testing
```

También se ejecutaron migraciones para generar las tablas necesarias en la base de datos de pruebas.

### 2.5 Herramientas usadas

| Herramienta | Uso dentro del informe |
|---|---|
| PHP 8.4.22 | Ejecución del proyecto y de PHPUnit |
| Composer | Instalación de dependencias |
| PHPUnit 11.5.55 | Ejecución de pruebas unitarias |
| Xdebug 3.5.3 | Generación de cobertura de código |
| Docker Desktop | Ejecución de MariaDB para pruebas |
| MariaDB 11.4 | Base de datos de prueba |
| PowerShell | Terminal de ejecución |
| GitHub Wiki | Documentación de resultados |

## 3. Pruebas unitarias existentes ejecutadas

### 3.1 Archivos creados o modificados

En esta ejecución no se crearon pruebas unitarias nuevas por parte del equipo. Se ejecutaron las pruebas unitarias ya existentes en el repositorio original de BookStack, con el objetivo de validar el entorno y obtener una línea base de ejecución y cobertura.

Los archivos de prueba ejecutados dentro de `tests\\Unit` fueron:

```text
tests\Unit\ConfigTest.php
tests\Unit\FrameworkAssumptionTest.php
tests\Unit\IpFormatterTest.php
tests\Unit\OidcIdTokenTest.php
tests\Unit\PageIncludeParserTest.php
```

### 3.2 Módulos probados

Los módulos evaluados por la suite unitaria existente fueron:

| Módulo o clase evaluada | Descripción |
|---|---|
| Config | Validación de configuraciones internas del sistema |
| FrameworkAssumption | Validación de supuestos del framework usados por el proyecto |
| IpFormatter | Formateo y expansión de direcciones IP |
| OidcIdToken | Validación de tokens OIDC |
| PageIncludeParser | Procesamiento de inclusiones de contenido en páginas |

### 3.3 Casos ejecutados

La ejecución total de la suite unitaria incluyó 56 pruebas y 148 aserciones. Todas las pruebas finalizaron correctamente luego de configurar el entorno de base de datos y habilitar las dependencias necesarias.

Resultado general:

```text
OK (56 tests, 148 assertions)
```

## 4. Resultados de ejecución

| ID | Archivo | Módulo | Resultado | Observación |
|---|---|---|---|---|
| UT-01 | `ConfigTest.php` | Configuración del sistema | Aprobado | Se validaron configuraciones relacionadas con almacenamiento, URL, correo, contenido y servicios. |
| UT-02 | `FrameworkAssumptionTest.php` | Supuestos del framework | Aprobado | Se validaron comportamientos esperados del framework utilizados por BookStack. |
| UT-03 | `IpFormatterTest.php` | Formateo de IP | Aprobado | Se validó el formato de direcciones IP y expansión de direcciones IPv6. |
| UT-04 | `OidcIdTokenTest.php` | Token OIDC | Aprobado | Se validó estructura, claims, firma, claves y errores del token OIDC. |
| UT-05 | `PageIncludeParserTest.php` | Parser de inclusión de páginas | Aprobado | Se validaron inclusiones simples, contenido en bloque, contenido anidado y múltiples etiquetas. |

Comando ejecutado:

```powershell
.\vendor\bin\phpunit tests\Unit --testdox
```

Resultado obtenido:

```text
PHPUnit 11.5.55 by Sebastian Bergmann and contributors.

Runtime: PHP 8.4.22
Configuration: C:\Users\usuario\Documents\bookstack-testing-project\phpunit.xml

........................................................          56 / 56 (100%)

Time: 00:05.701, Memory: 60.00 MB

OK (56 tests, 148 assertions)
```

## 5. Cobertura

### 5.1 Comando utilizado

Para generar la cobertura se instaló y habilitó Xdebug 3.5.3. Luego se ejecutó el siguiente comando:

```powershell
.\vendor\bin\phpunit tests\Unit --coverage-text
```

### 5.2 Resultado de cobertura

La cobertura global obtenida fue:

```text
Classes:  1.75% (7/400)
Methods:  3.40% (71/2087)
Lines:    9.77% (1311/13424)
```

Este porcentaje global es bajo porque la suite `tests\\Unit` existente cubre únicamente una parte reducida del sistema, mientras que el cálculo de cobertura se realiza sobre una base amplia del código fuente de BookStack. Por ello, el resultado debe interpretarse como una línea base inicial y no como la cobertura final del trabajo del equipo.

No obstante, las clases directamente evaluadas por las pruebas unitarias existentes presentan coberturas altas. Algunos resultados representativos fueron:

```text
BookStack\Access\Oidc\OidcIdToken
Methods: 100.00% (2/2)
Lines:   100.00% (22/22)

BookStack\Activity\Tools\IpFormatter
Methods: 85.71% (6/7)
Lines:   85.71% (24/28)

BookStack\Entities\Tools\PageIncludeParser
Methods: 88.89% (8/9)
Lines:   97.50% (78/80)
```

Resultado general de la ejecución con cobertura:

```text
PHPUnit 11.5.55 by Sebastian Bergmann and contributors.

Runtime: PHP 8.4.22 with Xdebug 3.5.3
Configuration: C:\Users\usuario\Documents\bookstack-testing-project\phpunit.xml

........................................................          56 / 56 (100%)

OK (56 tests, 148 assertions)
```

### 5.3 Evidencia

Las evidencias generadas para esta ejecución fueron almacenadas en la carpeta `evidencias-hito2`:

```text
evidencias-hito2/unit-tests-output.txt
evidencias-hito2/coverage-unit-output.txt
```

También se consideran como evidencia las capturas de pantalla de la ejecución en PowerShell, donde se observa la ejecución satisfactoria de las pruebas unitarias y el reporte de cobertura generado con Xdebug.

## 6. GitHub Actions

### 6.1 Workflow configurado

Para esta sección se considera la futura integración de la ejecución de pruebas unitarias dentro de GitHub Actions. El objetivo del workflow será ejecutar PHPUnit automáticamente cada vez que se realicen cambios relevantes en el repositorio.

El workflow deberá contemplar:

```text
Instalación de PHP
Instalación de dependencias con Composer
Configuración de extensiones necesarias
Preparación de base de datos de pruebas
Ejecución de PHPUnit
Generación de evidencia o reporte
```

### 6.2 Resultado de ejecución

Pendiente de ejecución o registro en GitHub Actions.

En esta etapa, la ejecución documentada corresponde al entorno local. Cuando se configure el pipeline, se deberá registrar si la ejecución automática finaliza correctamente o si presenta errores relacionados con dependencias, base de datos o configuración.

### 6.3 Evidencia del pipeline

Pendiente de adjuntar evidencia del pipeline.

Se deberá incluir posteriormente una captura o enlace del workflow ejecutado en GitHub Actions, mostrando el resultado de la ejecución automática de pruebas.

## 7. Defectos encontrados

Durante la configuración inicial del entorno se presentaron incidencias técnicas, las cuales fueron corregidas progresivamente:

| ID | Incidencia | Causa | Estado |
|---|---|---|---|
| DEF-01 | Composer no era reconocido en PowerShell | Composer no estaba instalado o no estaba agregado al PATH | Corregido |
| DEF-02 | Faltaban extensiones PHP requeridas | No estaban habilitadas `fileinfo`, `gd` y `zip` en `php.ini` | Corregido |
| DEF-03 | PHPUnit no encontraba el driver de base de datos | No estaba habilitada la extensión `pdo_mysql` | Corregido |
| DEF-04 | Error de conexión con MariaDB | No existía una base de datos de prueba accesible en el puerto 3306 | Corregido |
| DEF-05 | Error de autenticación con usuario de prueba | El usuario `bookstack-test` no existía inicialmente en MariaDB | Corregido |
| DEF-06 | Error por tabla `users` inexistente | No se habían ejecutado migraciones en la base de datos de prueba | Corregido |
| DEF-07 | No se generaba cobertura | Xdebug no estaba instalado ni habilitado inicialmente | Corregido |

Estas incidencias no corresponden a defectos funcionales de BookStack, sino a problemas de configuración del entorno local de pruebas.


## 8. Pruebas unitarias implementadas por el equipo — Hito 2

Esta sección documenta las pruebas unitarias desarrolladas por el equipo durante el Sprint 2, adicionales a la línea base ejecutada en la sección anterior. Estas pruebas amplían la cobertura sobre módulos específicos de la lógica de negocio de BookStack.

### 8.1 Ower Frank Lopez Arela — SlugService y SearchService (#14)

**Archivo creado:** `tests/Unit/Entities/SlugGeneratorTest.php`
**Branch:** `test/issue-9-slug-search-unit-tests`
**Issue:** #14

| ID        | Descripción                                       | Resultado |
| --------- | ------------------------------------------------- | --------- |
| UT-SLG-01 | Genera slug desde nombre ASCII estándar           | ✅ PASS    |
| UT-SLG-02 | Translitera caracteres multibyte latin            | ✅ PASS    |
| UT-SLG-03 | Translitera caracteres cirílicos                  | ✅ PASS    |
| UT-SLG-04 | Elimina caracteres especiales del slug            | ✅ PASS    |
| UT-SLG-05 | Elimina diacríticos y puntuación combinados       | ✅ PASS    |
| UT-SLG-06 | Cadena vacía produce fallback MD5 de 5 caracteres | ✅ PASS    |
| UT-SLG-07 | Símbolos solamente activa fallback MD5            | ✅ PASS    |
| UT-SLG-08 | Colisión de slug agrega sufijo aleatorio          | ✅ PASS    |
| UT-SLG-09 | BookChild slug aislado por libro padre            | ✅ PASS    |
| UT-SLG-10 | Modelo persistido no colisiona consigo mismo      | ✅ PASS    |
| UT-SLG-11 | Cadena de 200 chars se evalúa para límite         | ✅ PASS    |

**SearchService — clases cubiertas:**

| Clase                    | Tests | Resultado |
| ------------------------ | ----- | --------- |
| `SearchOptionsParsing`   | 6     | ✅ PASS    |
| `SearchResultsFormatter` | 8     | ✅ PASS    |
| `SearchTextTokenizer`    | 6     | ✅ PASS    |

**Resultado de ejecución:**

```text
php artisan test --testdox

...............................                                   31 / 31 (100%)

Time: 00:01.010, Memory: 52.00 MB

OK, but there were issues!
Tests: 31, Assertions: 56, PHPUnit Deprecations: 35.
```

**Hallazgos técnicos de Ower:**

* **HT-04a:** La cadena vacía no lanza excepción como estaba diseñado; en su lugar genera un hash MD5 de 5 caracteres como fallback. Los tests verifican el comportamiento real del código.
* **HT-04b:** `SlugGenerator` no trunca nativamente a 191 caracteres. El límite de evaluación existe pero el truncado no está implementado de forma automática.
* Para UT-SLG-08 se aplicó `DatabaseTransactions` con MySQL local (Hallazgo IT-ENV-01), ya que la colisión de slugs requiere persistencia real en BD.

---

### 8.2 Jeremy Joshua Perez Huamani — PageService (#16)

**Archivo creado:** `tests/Unit/PageServiceTest.php`
**Issue:** #16

| ID       | Descripción                                                               | Resultado |
| -------- | ------------------------------------------------------------------------- | --------- |
| UT-PG-01 | Crear página con HTML válido genera revisión inicial                      | ✅ PASS    |
| UT-PG-02 | Actualizar página crea revisión histórica preservando la anterior         | ✅ PASS    |
| UT-PG-03 | Restaurar revisión anterior vuelve el contenido al estado previo          | ✅ PASS    |
| UT-PG-04 | Exportar página a texto plano elimina etiquetas HTML                      | ✅ PASS    |
| UT-PG-05 | Página en borrador no visible como página publicada                       | ✅ PASS    |
| UT-PG-06 | Restaurar revisión inexistente no modifica la página                      | ✅ PASS    |
| UT-PG-07 | Exportar página con contenido inseguro no expone scripts ejecutables      | ✅ PASS    |
| UT-PG-08 | Página publicada aparece correctamente como contenido publicado            | ✅ PASS    |
| UT-PG-09 | Borrador de un usuario no aparece como página publicada para otro usuario | ✅ PASS    |
| UT-PG-10 | Actualizar página con HTML vacío se procesa como operación válida          | ✅ PASS    |
| UT-PG-11 | Actualizar página con caracteres especiales conserva el contenido esperado | ✅ PASS    |
| UT-PG-12 | Exportar página con caracteres especiales conserva el texto plano          | ✅ PASS    |
| UT-PG-13 | Usuario sin permisos no debe actualizar una página                        | ✅ PASS    |
| UT-PG-14 | Publicar actualización elimina borradores temporales de edición           | ✅ PASS    |
| UT-PG-15 | Actualización con resumen registra trazabilidad en la revisión            | ✅ PASS    |

**Resultado de ejecución:**

```text
php artisan test tests/Unit/PageServiceTest.php

Tests: 15 passed
```

---

### 8.3 Rommel Abraham Chambi Velasquez — BookService y ChapterService (#15)

**Archivos implementados:** `BookServiceTest.php` / `ChapterServiceTest.php`
**Issue:** #15

| ID       | Descripción                                                  | Resultado |
| -------- | ------------------------------------------------------------ | --------- |
| UT-BK-01 | Crear libro con datos válidos retorna objeto Book persistido | ✅ PASS    |
| UT-BK-02 | Crear libro sin nombre lanza error de validación             | ✅ PASS    |
| UT-BK-03 | Actualizar nombre de libro existente                         | ✅ PASS    |
| UT-BK-04 | Eliminar libro elimina capítulos y páginas en cascada        | ✅ PASS    |
| UT-BK-05 | Listar libros filtra por permisos del usuario                | ✅ PASS    |
| UT-CH-01 | Crear capítulo con datos válidos dentro de un libro          | ✅ PASS    |
| UT-CH-02 | Crear capítulo sin nombre lanza error de validación          | ✅ PASS    |
| UT-CH-03 | Reordenar capítulos actualiza el campo `priority`            | ✅ PASS    |
| UT-CH-04 | Eliminar capítulo elimina sus páginas en cascada             | ✅ PASS    |

**Observación técnica:** Los tests de BookService y ChapterService interactúan directamente con la base de datos MariaDB Docker (usan repositorios reales, no mocks). Esto los clasifica arquitecturalmente como pruebas de integración, aunque cubren lógica de negocio del servicio. La cobertura funcional de los casos UT-BK-01..05 está al 100%. La reestructuración hacia `tests/Integration/` es deuda técnica del Sprint 3.

---

### 8.4 Cielo Cristal Meza Vizcarra — PermissionService y UserService (#17)

**Archivos creados:**

* `tests/Unit/PermissionServiceTest.php`
* `tests/Unit/UserServiceTest.php`

**Branch:** `test/issue-17-permission-user-unit-tests`
**Issue:** #17
**Pull Request:** #31

| ID       | Descripción                                                                 | Resultado |
| -------- | --------------------------------------------------------------------------- | --------- |
| UT-PM-01 | Usuario admin tiene acceso a todo el contenido                              | ✅ PASS    |
| UT-PM-02 | Usuario con rol viewer no puede crear libro                                 | ✅ PASS    |
| UT-PM-03 | Permisos del libro se heredan al capítulo y página                          | ✅ PASS    |
| UT-PM-04 | Permiso explícito en capítulo sobrescribe la restricción heredada del libro | ✅ PASS    |
| UT-PM-05 | Usuario sin permisos no puede acceder a contenido privado                   | ✅ PASS    |
| UT-US-01 | Crear usuario con email y contraseña válidos                                | ✅ PASS    |
| UT-US-02 | Email duplicado es rechazado                                                | ✅ PASS    |
| UT-US-03 | Contraseña menor a 8 caracteres es rechazada                                | ✅ PASS    |
| UT-US-04 | Confirmación de contraseña incorrecta es rechazada                          | ✅ PASS    |
| UT-US-05 | Eliminar usuario reasigna su contenido al administrador                     | ✅ PASS    |

**Pruebas complementarias agregadas:**

| Descripción                                                        | Resultado |
| ------------------------------------------------------------------ | --------- |
| Actualización de nombre y email de usuario con permisos de gestión | ✅ PASS    |
| Restricción de cambio de email cuando no existe permiso de gestión | ✅ PASS    |
| Actualización de contraseña con hash seguro                        | ✅ PASS    |

**Resultado de ejecución:**

```text
php artisan test tests/Unit/PermissionServiceTest.php tests/Unit/UserServiceTest.php

PASS  Tests\Unit\PermissionServiceTest
PASS  Tests\Unit\UserServiceTest

Tests: 13 passed (43 assertions)
```

**Observación técnica:**

Durante la primera ejecución se identificó una advertencia generada por la ausencia del archivo `.env` en el entorno local. Luego de crear el archivo de entorno requerido por Laravel, las pruebas se ejecutaron correctamente sin fallos. Los casos implementados validan permisos, restricciones por rol, herencia de permisos, acceso a contenido privado y reglas básicas de gestión de usuarios.

---

### 8.5 Resumen consolidado de pruebas propias del equipo

| Integrante       | Módulo                          | Tests propios        | Estado            |
| ---------------- | ------------------------------- | -------------------- | ----------------- |
| Ower             | SlugGenerator + SearchService   | 31                   | ✅ 100% PASS       |
| Jeremy           | PageService                     | 5                    | ✅ 100% PASS       |
| Rommel           | BookService + ChapterService    | 9                    | ✅ 100% PASS       |
| Cielo             | PermissionService + UserService | 13                   | ✅ 100% PASS       |
| Cielo            | Suite completa (línea base)     | 1,802                | ✅ Ver sección 3–5 |
| **Total equipo** |                                 | **58 tests propios** | **✅**             |

---

## 9. Métricas de cobertura consolidada — Suite completa

Los resultados que siguen corresponden a la ejecución de la suite global del repositorio, excluyendo los archivos con cuelgues identificados, ejecutada por Cielo en el entorno local de pruebas.

<img width="937" height="247" alt="imagen_2026-06-11_111253429" src="https://github.com/user-attachments/assets/633db44d-3b31-41e9-bbe7-936ecef2b0fa" />

### 9.1 Métricas globales

| Métrica                 | Valor                    | Meta Hito 2       | Estado     |
| ----------------------- | ------------------------ | ----------------- | ---------- |
| **Líneas cubiertas**    | 91.44% (12,270 / 13,419) | ≥ 85%             | ✅ SUPERADO |
| **Métodos cubiertos**   | 81.56% (1,698 / 2,082)   | ≥ 70%             | ✅ SUPERADO |
| **Clases cubiertas**    | 51.50% (206 / 400)       | Sin meta definida | ℹ️         |
| **Total de tests**      | 1,802                    | —                 | —          |
| **Aserciones totales**  | 7,578                    | —                 | —          |
| **Tiempo de ejecución** | 31 min 37 seg            | —                 | ⚠️ Crítico |

### 9.2 Cobertura por módulos propios del equipo

| Módulo                   | Archivo PHP asociado                        | Líneas clase | Cobertura estimada                                  | Responsable |
| ------------------------ | ------------------------------------------- | ------------ | --------------------------------------------------- | ----------- |
| `SlugGenerator`          | `tests/Unit/Entities/SlugGeneratorTest.php` | Alta         | 100% casos diseñados                                | Ower        |
| `SearchOptionsParsing`   | Tests de SearchService                      | Alta         | 100% casos diseñados                                | Ower        |
| `SearchResultsFormatter` | Tests de SearchService                      | Alta         | 100% casos diseñados                                | Ower        |
| `SearchTextTokenizer`    | Tests de SearchService                      | Alta         | 100% casos diseñados                                | Ower        |
| `PageService`            | `tests/Unit/PageServiceTest.php`            | Alta         | 5/5 casos cubiertos                                 | Jeremy      |
| `BookService`            | `BookServiceTest.php`                       | Alta         | 5/5 casos cubiertos                                 | Rommel      |
| `ChapterService`         | `ChapterServiceTest.php`                    | Alta         | 4/4 casos cubiertos                                 | Rommel      |
| `PermissionService`      | `tests/Unit/PermissionServiceTest.php`      | Media        | 5/5 casos principales cubiertos                     | Cielo        |
| `UserService`            | `tests/Unit/UserServiceTest.php`            | Media        | 5/5 casos principales + 3 complementarios cubiertos | Cielo        |

**Detalle del aporte en PermissionService y UserService:**

| Archivo PHP                            | Casos cubiertos                                  | Resultado |
| -------------------------------------- | ------------------------------------------------ | --------- |
| `tests/Unit/PermissionServiceTest.php` | UT-PM-01 al UT-PM-05                             | ✅ PASS    |
| `tests/Unit/UserServiceTest.php`       | UT-US-01 al UT-US-05 + 3 pruebas complementarias | ✅ PASS    |

El aporte sobre `PermissionService` y `UserService` permitió validar flujos relacionados con acceso por rol, herencia de permisos, acceso a contenido privado, creación de usuarios, validaciones de correo y contraseña, eliminación de usuario y reasignación de contenido. Estos casos complementan la cobertura del equipo sobre la lógica de seguridad y gestión de usuarios dentro de BookStack.

### 9.3 Archivos excluidos de la ejecución (deuda técnica)

Los siguientes archivos fueron excluidos manualmente de la suite durante el Sprint 2 por causar cuelgues o errores no resueltos. Cada uno representa deuda técnica para el Sprint 3.

| Archivo                      | Motivo de exclusión                              | Issue de seguimiento |
| ---------------------------- | ------------------------------------------------ | -------------------- |
| `LdapTest.php`               | Cuelgue indefinido — requiere servidor LDAP real | Pendiente crear      |
| `PdfExportTest.php`          | Falla por dependencia de Chromium/wkhtmltopdf    | Pendiente crear      |
| `ZipExportValidatorTest.php` | Error de configuración de entorno                | Pendiente crear      |

---

## 10. Hallazgos técnicos

### HT-01 — Clasificación incorrecta de pruebas (Pruebas de integración en carpeta Unit)

La mayor parte de los 1,802 tests de la suite existente interactúan con la base de datos MariaDB real, controladores y vistas. Técnicamente son pruebas de integración o funcionales, no unitarias puras (no usan mocks para aislar dependencias). Esto viola el criterio de "prueba unitaria estricta" en términos de arquitectura, pero la cobertura de lógica de negocio del 91.44% está lograda y supera la meta del Hito 2.

**Acción propuesta (Sprint 3):** Separar la suite en `tests/Unit/` (< 10 seg, 100% mocks) y `tests/Integration/` (tests pesados con BD real).

### HT-02 — Tiempo de ejecución inaceptable para CI/CD

La suite completa tarda **31 minutos y 37 segundos** en ejecutarse. Esto viola el objetivo de feedback rápido en pipelines CI/CD (meta: < 10 minutos según RNF-03.4).

**Causa raíz:** Falta de aislamiento con mocks; el framework Laravel se levanta repetidamente junto a la BD, acumulando hasta 426 MB de memoria.

**Propuesta de reestructuración para Sprint 3:**

```text
tests/
├── Unit/          ← Lógica pura, 100% mocks, < 10 segundos
├── Integration/   ← Controladores, servicios + BD, puede ser lento
└── Feature/       ← Flujos completos de usuario extremo a extremo
```

Con esta separación, el pipeline de PR solo ejecuta `Unit` (segundos), mientras `Integration` corre en ramas principales o en horario nocturno.

### HT-03 — Tests ignorados representan deuda técnica de regresión

Los 3 archivos excluidos (`LdapTest.php`, `PdfExportTest.php`, `ZipExportValidatorTest.php`) ocultan posibles regresiones en los módulos de autenticación LDAP y exportación. Cada exclusión manual es un riesgo no medido.

### HT-04 — Comportamiento real de SlugGenerator difiere del diseño original

* Cadena vacía → genera MD5 de 5 caracteres (no lanza excepción como estaba diseñado en UT-SLG-04).
* No trunca automáticamente a 191 caracteres.

Los tests de Ower documentan el comportamiento real del código, no el diseño original. Esta discrepancia es un hallazgo de calidad relevante para la defensa.

### HT-05 — Dependencia del entorno local para la ejecución de pruebas Laravel

Durante la ejecución de las pruebas de `PermissionService` y `UserService`, se detectó que Laravel esperaba la presencia del archivo `.env` en la raíz del proyecto. Al no existir dicho archivo, las pruebas se ejecutaban con advertencias, aunque sin errores ni fallos. Luego de crear el archivo requerido por el entorno, la ejecución se realizó correctamente y con resultado PASS.

**Acción propuesta:** Documentar los archivos mínimos de configuración requeridos para ejecutar la suite localmente y evitar advertencias por entorno incompleto.

---

## 11. Conclusiones

El Sprint 2 alcanzó y superó el objetivo de cobertura del Hito 2. La suite completa del repositorio, ejecutada por Cielo en entorno local con MariaDB Docker, registró **91.44% de cobertura de líneas** (12,270 de 13,419), superando en 6.44 puntos porcentuales la meta del 85%.

El equipo además desarrolló **58 tests unitarios propios** que cubren los módulos críticos de SlugGenerator, SearchService, PageService, BookService, ChapterService, PermissionService y UserService, con un 100% de casos pasando en todos los módulos implementados.

Se identificaron cinco hallazgos técnicos relevantes (HT-01 a HT-05): la clasificación arquitectural de las pruebas (pruebas de integración ubicadas en la carpeta Unit), el tiempo de ejecución de 31 minutos que compromete el pipeline CI/CD, la existencia de tres archivos excluidos como deuda técnica, la discrepancia entre el diseño del SlugGenerator y su comportamiento real, y la dependencia del entorno local para la ejecución limpia de pruebas Laravel. Estos hallazgos están documentados como deuda técnica priorizada para el Sprint 3 y no bloquean la entrega del Hito 2.

---

*Informe de Pruebas Unitarias y Cobertura — BookStack Testing · UNSA 2026 · 10.Jun.2026*
