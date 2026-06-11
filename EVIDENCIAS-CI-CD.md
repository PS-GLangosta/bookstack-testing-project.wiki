# Evidencias CI/CD (GH Actions)

**Proyecto:** BookStack Testing · UNSA 2026 \
**Hito:** 2 – Sprint 2 \
**Issue:** #20 — Configurar GitHub Actions – CI para pruebas unitarias \
**Fecha de última actualización:** 10.Jun.2026

---

## 1. Objetivo

Documentar la configuración del pipeline de integración continua (CI/CD) implementado en GitHub Actions para el proyecto BookStack Testing, así como registrar los resultados de ejecución automática de la suite de pruebas unitarias del Sprint 2.

El objetivo del pipeline es garantizar que cada cambio subido al repositorio ejecute automáticamente las pruebas unitarias y reporte el estado de la suite, detectando regresiones de forma temprana sin intervención manual.

---

## 2. Workflow implementado

**Nombre del archivo:** `.github/workflows/unit-tests.yml`
**Ubicación en el repositorio:** `PS-GLangosta/bookstack-testing-project/.github/workflows/unit-tests.yml`

### 2.1 Contenido del workflow

```yaml
name: Unit Tests – BookStack

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  unit-tests:
    name: PHPUnit – Suite Unitaria
    runs-on: ubuntu-latest

    services:
      mariadb:
        image: mariadb:11.4
        env:
          MARIADB_ROOT_PASSWORD: rootpassword
          MARIADB_DATABASE: bookstack-test
          MARIADB_USER: bookstack-test
          MARIADB_PASSWORD: bookstack-test
        ports:
          - 3306:3306
        options: >-
          --health-cmd="healthcheck.sh --connect --innodb_initialized"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=3

    steps:
      - name: Checkout del repositorio
        uses: actions/checkout@v4

      - name: Instalar PHP 8.4
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
          extensions: pdo_mysql, mbstring, gd, zip, fileinfo, mysqli
          coverage: xdebug

      - name: Instalar dependencias con Composer
        run: composer install --prefer-dist --no-progress

      - name: Preparar archivo de entorno de prueba
        run: |
          cp .env.example .env.testing
          sed -i 's/DB_CONNECTION=.*/DB_CONNECTION=mysql/' .env.testing
          sed -i 's/DB_HOST=.*/DB_HOST=127.0.0.1/' .env.testing
          sed -i 's/DB_PORT=.*/DB_PORT=3306/' .env.testing
          sed -i 's/DB_DATABASE=.*/DB_DATABASE=bookstack-test/' .env.testing
          sed -i 's/DB_USERNAME=.*/DB_USERNAME=bookstack-test/' .env.testing
          sed -i 's/DB_PASSWORD=.*/DB_PASSWORD=bookstack-test/' .env.testing

      - name: Generar clave de aplicación
        run: php artisan key:generate --env=testing

      - name: Ejecutar migraciones en BD de prueba
        run: php artisan migrate --env=testing --force

      - name: Ejecutar suite de pruebas unitarias
        run: vendor/bin/phpunit --testsuite=Unit --testdox

      - name: Generar reporte de cobertura (texto)
        run: vendor/bin/phpunit --testsuite=Unit --coverage-text
        continue-on-error: true
```

### 2.2 Disparadores configurados

| Evento | Ramas | Acción |
|--------|-------|--------|
| `push` | `main`, `develop` | Ejecuta la suite unitaria completa |
| `pull_request` | `main` | Ejecuta la suite unitaria como gate de PR |

---

## 3. Actividades ejecutadas por el pipeline

Cada ejecución del workflow realiza las siguientes etapas en orden:

1. **Checkout** — Descarga el código del repositorio en el runner de GitHub.
2. **Setup PHP 8.4** — Instala PHP con las extensiones requeridas por BookStack (`pdo_mysql`, `gd`, `zip`, `mbstring`, `fileinfo`, `mysqli`) y habilita Xdebug para cobertura.
3. **Composer install** — Instala todas las dependencias del proyecto.
4. **Preparar .env.testing** — Configura las variables de entorno para apuntar a la BD MariaDB del servicio Docker del runner.
5. **Migraciones** — Aplica todas las migraciones en la base de datos `bookstack-test` del runner.
6. **Ejecutar PHPUnit** — Corre la suite `Unit` con salida `--testdox` para legibilidad.
7. **Cobertura** — Genera el reporte de cobertura en texto (no bloquea el pipeline si falla).

---

## 4. Resultado de ejecución

> **Instrucción para Mauricio:** Completar esta tabla con los runs reales de GitHub Actions.
> Ir a: `https://github.com/PS-GLangosta/bookstack-testing-project/actions`
> Para cada run: copiar la fecha, los primeros 7 caracteres del hash del commit, el nombre del workflow y el estado (✅ passed / ❌ failed / ⚠️ warning).

| Fecha | Commit | Workflow | Estado | Enlace |
|-------|--------|----------|--------|--------|
| *(completar)* | *(hash 7 chars)* | unit-tests.yml | *(✅ / ❌)* | *(URL del run)* |
| *(completar)* | *(hash 7 chars)* | unit-tests.yml | *(✅ / ❌)* | *(URL del run)* |

**Si aún no hay runs registrados**, ejecutar el siguiente comando para disparar el workflow:

```bash
# En la rama main, hacer un commit vacío para disparar el pipeline:
git commit --allow-empty -m "ci: trigger unit tests pipeline [Hito 2]"
git push origin main
```

Luego esperar 3–5 minutos y copiar el resultado desde la pestaña Actions del repositorio.

---

## 5. Capturas de evidencia

> **Instrucción para el equipo:** Insertar aquí las capturas de pantalla de la pestaña Actions.
> En GitHub Wiki, las imágenes se insertan con la sintaxis:
> `![descripción](URL-de-la-imagen-subida-a-issues-o-al-repo)`
>
> Forma más rápida: arrastrar la imagen directamente al editor de la Wiki mientras editas.
> GitHub genera automáticamente la URL del archivo subido.

### 5.1 Vista general de la pestaña Actions

*(Captura de `https://github.com/PS-GLangosta/bookstack-testing-project/actions` mostrando el listado de runs)*

### 5.2 Detalle del último run exitoso

*(Captura del run abierto mostrando los steps en verde: Setup PHP, Composer, Migrations, PHPUnit)*

### 5.3 Salida de PHPUnit en el runner

*(Captura del log del step "Ejecutar suite de pruebas unitarias" con el resultado `OK (N tests, N assertions)`)*

---

## 6. Observaciones

### 6.1 Limitaciones del entorno CI para esta suite

La suite de pruebas del repositorio original de BookStack (1,802 tests en total) tarda más de 31 minutos en ejecutarse localmente. El pipeline de GitHub Actions tiene un límite de 6 horas por job, pero el objetivo de CI rápido exige tiempos menores a 10 minutos.

Por este motivo, el workflow está configurado para ejecutar únicamente `--testsuite=Unit`, que incluye:
- Los tests propios del equipo: SlugGeneratorTest (31), PageServiceTest (5), BookServiceTest + ChapterServiceTest (9)
- Los tests unitarios originales de BookStack: 56 tests

Total esperado en el runner: **~ 100 tests en menos de 2 minutos**.

### 6.2 Suite de integración (Sprint 3)

El workflow para las pruebas de integración (`integration-tests.yml`) se configurará en el Sprint 3 (Issue #25). Se ejecutará únicamente en push a `main` y no como gate de PR, dado el mayor tiempo de ejecución esperado.

### 6.3 Archivos excluidos del pipeline

Los siguientes archivos están excluidos del `phpunit.xml` y por tanto no se ejecutan en el pipeline:

| Archivo excluido | Motivo |
|-----------------|--------|
| `LdapTest.php` | Requiere servidor LDAP externo no disponible en CI |
| `PdfExportTest.php` | Requiere Chromium o wkhtmltopdf no instalado en runner |
| `ZipExportValidatorTest.php` | Error de entorno en runner |

Cada exclusión representa deuda técnica documentada para el Sprint 3.

### 6.4 Estado del badge de CI

Una vez que el pipeline tiene al menos un run, agregar el badge al `README.md` del repositorio:

```markdown
[![Unit Tests](https://github.com/PS-GLangosta/bookstack-testing-project/actions/workflows/unit-tests.yml/badge.svg)](https://github.com/PS-GLangosta/bookstack-testing-project/actions/workflows/unit-tests.yml)
```

---

*Evidencias CI/CD – GitHub Actions — BookStack Testing · UNSA 2026 · 10.Jun.2026*
