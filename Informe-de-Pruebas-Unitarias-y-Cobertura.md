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

## 8. Conclusiones

La ejecución de pruebas unitarias existentes del repositorio BookStack permitió validar correctamente el entorno local de pruebas configurado para el Hito 2. Luego de instalar y configurar PHP, Composer, extensiones requeridas, MariaDB en Docker y Xdebug, la suite `tests\\Unit` se ejecutó satisfactoriamente.

El resultado final fue de 56 pruebas ejecutadas y 148 aserciones, sin errores ni fallos. Además, se obtuvo un reporte de cobertura con Xdebug 3.5.3, alcanzando una cobertura global de 9.77% en líneas de código.

La cobertura global obtenida debe interpretarse como una línea base inicial, debido a que las pruebas ejecutadas corresponden a la suite unitaria existente del repositorio original y no cubren la totalidad del sistema BookStack. Sin embargo, las clases directamente evaluadas presentan porcentajes de cobertura altos, como `OidcIdToken`, `IpFormatter` y `PageIncludeParser`.

Finalmente, este informe servirá como punto de partida para que el equipo pueda incorporar pruebas unitarias propias sobre componentes seleccionados, comparar resultados y mejorar progresivamente la cobertura del proyecto.
