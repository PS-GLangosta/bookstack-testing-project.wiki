<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Plan de Pruebas Unitarias – BookStack</h1>
<p><strong>Proyecto:</strong> Evaluación y pruebas de software sobre BookStack<br>
<strong>Asignatura:</strong> Pruebas de Software<br>
<strong>Integrantes:</strong>
<ul>
  <li>Chambi Velasquez Rommel Abraham</li>
  <li>Flores Choquehuanca Joe Daniel</li>
  <li>Lopez Arela Ower Frank</li>
  <li>Meza Vizcarra Cielo Cristal</li>
  <li>Perez Huamani Jeremy Joshua</li>
  <li>Zegarra Puma Mauricio Eduardo</li>
</ul>
<strong>Docente:</strong> Ing. Robert Edison Arisaca Mamani<br>
<strong>Universidad:</strong> UNSA – Facultad de Producción y Servicios<br>
<strong>Sprint:</strong> 1 | <strong>Hito:</strong> 1<br>
<strong>Fecha:</strong> Mayo 2026</p>
<hr>
<h2>Índice</h2>
<ol>
<li><a href="https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#1-introducci%C3%B3n">Introducción</a></li>
<li><a href="https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#2-alcance">Alcance</a></li>
<li><a href="https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#3-componentes-bajo-prueba">Componentes bajo prueba</a></li>
<li><a href="https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#4-estrategia-de-pruebas-unitarias">Estrategia de pruebas unitarias</a></li>
<li><a href="https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#5-casos-de-prueba-planificados">Casos de prueba planificados</a></li>
<li><a href="https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#6-herramientas">Herramientas</a></li>
<li><a href="https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#7-entorno-de-pruebas">Entorno de pruebas</a></li>
<li><a href="https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#8-criterios-de-aceptaci%C3%B3n">Criterios de aceptación</a></li>
<li><a href="https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#9-m%C3%A9tricas">Métricas</a></li>
<li><a href="https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#10-riesgos">Riesgos</a></li>
<li><a href="https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#11-cronograma">Cronograma</a></li>
<li><a href="https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#12-responsables">Responsables</a></li>
</ol>
<hr>
<h2>1. Introducción</h2>
<h3>1.1 Propósito</h3>
<p>Este documento define el plan de pruebas unitarias para el sistema <strong>BookStack</strong>, una plataforma de documentación y base de conocimiento autoalojada, desarrollada con PHP y el framework Laravel. El plan forma parte del proceso de evaluación técnica requerido para el Hito 1 del proyecto final de la asignatura Pruebas de Software.</p>
<p>Las pruebas unitarias tienen como objetivo verificar el correcto funcionamiento de los componentes individuales del sistema de manera aislada, sin dependencias externas, asegurando que cada unidad de código se comporte de acuerdo con su especificación.</p>
<h3>1.2 Alcance del documento</h3>
<p>Este plan cubre:</p>
<ul>
<li>Identificación de componentes críticos a probar.</li>
<li>Diseño de casos de prueba unitaria.</li>
<li>Definición de herramientas, entorno y criterios de aceptación.</li>
<li>Métricas de cobertura mínima esperada.</li>
</ul>
<p>Queda fuera de este plan: pruebas de integración, de sistema, de aceptación, pruebas de rendimiento y pruebas de seguridad avanzada (cubiertos en hitos posteriores).</p>
<h3>1.3 Glosario</h3>

Término | Definición
-- | --
SUT | System Under Test – sistema bajo prueba
PHPUnit | Framework de pruebas unitarias para PHP
Cobertura de código | Porcentaje de líneas/ramas ejecutadas durante las pruebas
Mock | Objeto simulado que reemplaza dependencias reales en pruebas unitarias
Laravel | Framework PHP sobre el que está construido BookStack
Facade | Patrón de diseño de Laravel para acceso estático a servicios del contenedor
RF | Requisito Funcional


<hr>
<p><em>Documento elaborado en el marco de la asignatura Pruebas de Software – UNSA 2026.</em><br>
<em>Versión 1.0 – Sprint 1 – Hito 1</em></p></body></html><!--EndFragment-->
</body>
</html># Plan de Pruebas Unitarias – BookStack

**Proyecto:** Evaluación y pruebas de software sobre BookStack  
**Asignatura:** Pruebas de Software  
**Integrantes:** Joe Flores · Mauricio Zegarra · Cielo Meza · Rommel Chambi · Jeremy Perez · Ower Lopez  
**Docente:** Ing. Robert Edison Arisaca Mamani  
**Universidad:** UNSA – Facultad de Producción y Servicios  
**Sprint:** 1 | **Hito:** 1  
**Fecha:** Mayo 2026  

---

## Índice

1. [[Introducción](https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#1-introducci%C3%B3n)](#1-introducción)  
2. [[Alcance](https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#2-alcance)](#2-alcance)  
3. [[Componentes bajo prueba](https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#3-componentes-bajo-prueba)](#3-componentes-bajo-prueba)  
4. [[Estrategia de pruebas unitarias](https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#4-estrategia-de-pruebas-unitarias)](#4-estrategia-de-pruebas-unitarias)  
5. [[Casos de prueba planificados](https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#5-casos-de-prueba-planificados)](#5-casos-de-prueba-planificados)  
6. [[Herramientas](https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#6-herramientas)](#6-herramientas)  
7. [[Entorno de pruebas](https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#7-entorno-de-pruebas)](#7-entorno-de-pruebas)  
8. [[Criterios de aceptación](https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#8-criterios-de-aceptaci%C3%B3n)](#8-criterios-de-aceptación)  
9. [[Métricas](https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#9-m%C3%A9tricas)](#9-métricas)  
10. [[Riesgos](https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#10-riesgos)](#10-riesgos)  
11. [[Cronograma](https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#11-cronograma)](#11-cronograma)  
12. [[Responsables](https://claude.ai/chat/53e4f357-6c06-4a32-abd2-79b02f0c62f4#12-responsables)](#12-responsables)  

---

## 1. Introducción

### 1.1 Propósito

Este documento define el plan de pruebas unitarias para el sistema **BookStack**, una plataforma de documentación y base de conocimiento autoalojada, desarrollada con PHP y el framework Laravel. El plan forma parte del proceso de evaluación técnica requerido para el Hito 1 del proyecto final de la asignatura Pruebas de Software.

Las pruebas unitarias tienen como objetivo verificar el correcto funcionamiento de los componentes individuales del sistema de manera aislada, sin dependencias externas, asegurando que cada unidad de código se comporte de acuerdo con su especificación.

### 1.2 Alcance del documento

Este plan cubre:
- Identificación de componentes críticos a probar.
- Diseño de casos de prueba unitaria.
- Definición de herramientas, entorno y criterios de aceptación.
- Métricas de cobertura mínima esperada.

Queda fuera de este plan: pruebas de integración, de sistema, de aceptación, pruebas de rendimiento y pruebas de seguridad avanzada (cubiertos en hitos posteriores).

### 1.3 Glosario

| Término | Definición |
|---------|-----------|
| **SUT** | System Under Test – sistema bajo prueba |
| **PHPUnit** | Framework de pruebas unitarias para PHP |
| **Cobertura de código** | Porcentaje de líneas/ramas ejecutadas durante las pruebas |
| **Mock** | Objeto simulado que reemplaza dependencias reales en pruebas unitarias |
| **Laravel** | Framework PHP sobre el que está construido BookStack |
| **Facade** | Patrón de diseño de Laravel para acceso estático a servicios del contenedor |
| **RF** | Requisito Funcional |

### 1.4 Referencias

- Repositorio oficial BookStack: https://github.com/BookStackApp/BookStack
- Documentación de desarrollo: https://www.bookstackapp.com/docs/development/
- PHPUnit: https://phpunit.de/
- Laravel Testing: https://laravel.com/docs/testing
- IEEE 29119 – Estándar para pruebas de software
- ISO/IEC 25010 – Modelo de calidad de software

---

## 2. Alcance

### 2.1 Componentes incluidos

Las pruebas unitarias se concentrarán en la **lógica de negocio** y las **clases de servicio** del backend de BookStack, específicamente:

| Módulo | Descripción |
|--------|-------------|
| `BookService` | Gestión de libros: creación, edición, eliminación, búsqueda |
| `ChapterService` | Gestión de capítulos dentro de libros |
| `PageService` | Gestión de páginas: creación, revisiones, exportación |
| `UserService` | Gestión de usuarios, contraseñas y perfiles |
| `PermissionService` | Control de acceso basado en roles (RBAC) |
| `SearchService` | Indexación y búsqueda de contenido |
| `ActivityService` | Registro de actividad y auditoría |
| `SlugService` | Generación y validación de slugs únicos |

### 2.2 Componentes excluidos

- Vistas Blade (interfaz de usuario): se cubren en pruebas de sistema.
- Migraciones y seeders de base de datos: fuera del alcance unitario.
- Integraciones externas (LDAP, SAML, correo): requieren pruebas de integración.
- API REST pública: cubierta en Hito 2.

---

## 3. Componentes bajo prueba

### 3.1 Estructura del código fuente relevante

```
app/
├── Services/
│   ├── BookService.php
│   ├── ChapterService.php
│   ├── PageService.php
│   ├── UserService.php
│   ├── PermissionService.php
│   ├── SearchService.php
│   ├── ActivityService.php
│   └── SlugService.php
├── Models/
│   ├── Book.php
│   ├── Chapter.php
│   ├── Page.php
│   └── User.php
tests/
├── Unit/
│   └── (pruebas unitarias a implementar)
├── Feature/
│   └── (pruebas de integración – Hito 2)
```

### 3.2 Criterios de priorización

Los componentes fueron priorizados usando la siguiente escala:

| Prioridad | Criterio |
|-----------|----------|
| **ALTA** | Componente central del flujo de negocio, impacto en datos del usuario |
| **MEDIA** | Componente auxiliar con uso frecuente |
| **BAJA** | Componente de soporte, raramente modificado |

---

## 4. Estrategia de pruebas unitarias

### 4.1 Enfoque

Se aplicará un enfoque de **caja blanca** (white-box testing), revisando el código fuente para garantizar cobertura de:
- Ramas condicionales (branch coverage).
- Caminos de ejecución principales y alternativos.
- Manejo de valores límite y casos de error.

### 4.2 Técnicas de diseño de casos de prueba

| Técnica | Aplicación |
|---------|-----------|
| **Particiones de equivalencia** | Agrupar entradas válidas e inválidas por clase |
| **Análisis de valores límite** | Probar en los bordes: cadenas vacías, longitudes máximas, null |
| **Tabla de decisión** | Para lógica de permisos con múltiples condiciones |
| **Prueba de estado** | Para flujos con cambio de estado (ej. revisiones de página) |

### 4.3 Patrón de prueba

Se usará el patrón **AAA (Arrange – Act – Assert)**:

```php
/** @test */
public function it_creates_a_book_with_valid_name(): void
{
    // Arrange
    $user = User::factory()->create();
    $service = new BookService();

    // Act
    $book = $service->create(['name' => 'Mi Libro', 'description' => 'Desc'], $user);

    // Assert
    $this->assertEquals('Mi Libro', $book->name);
    $this->assertNotNull($book->slug);
}
```

### 4.4 Uso de mocks

Se usarán mocks de Laravel (`Mockery`) para aislar dependencias como:
- Repositorios de base de datos.
- Servicios de archivo/almacenamiento.
- Servicios de correo y notificaciones.

---

## 5. Casos de prueba planificados

### 5.1 SlugService

| ID | Descripción | Entrada | Salida esperada | Prioridad |
|----|-------------|---------|-----------------|-----------|
| UT-SLG-01 | Generar slug a partir de nombre simple | `"Mi Libro"` | `"mi-libro"` | ALTA |
| UT-SLG-02 | Generar slug con caracteres especiales | `"¡Hola Mundo!"` | `"hola-mundo"` | ALTA |
| UT-SLG-03 | Slug duplicado genera sufijo único | `"mi-libro"` (ya existe) | `"mi-libro-2"` | ALTA |
| UT-SLG-04 | Slug con cadena vacía lanza excepción | `""` | `InvalidArgumentException` | MEDIA |
| UT-SLG-05 | Slug con longitud máxima (191 chars) | Cadena de 200 chars | Truncada a 191 | MEDIA |

### 5.2 BookService

| ID | Descripción | Entrada | Salida esperada | Prioridad |
|----|-------------|---------|-----------------|-----------|
| UT-BK-01 | Crear libro con datos válidos | `name`, `description`, `user` | Objeto `Book` persistido | ALTA |
| UT-BK-02 | Crear libro sin nombre lanza error | `name = null` | `ValidationException` | ALTA |
| UT-BK-03 | Actualizar nombre de libro existente | nuevo `name` | `Book` con nombre actualizado | ALTA |
| UT-BK-04 | Eliminar libro elimina capítulos y páginas | Book con contenido | Cascada eliminada | ALTA |
| UT-BK-05 | Obtener libros visibles según usuario | `user` con permisos restringidos | Solo libros accesibles | MEDIA |

### 5.3 PageService

| ID | Descripción | Entrada | Salida esperada | Prioridad |
|----|-------------|---------|-----------------|-----------|
| UT-PG-01 | Crear página con contenido HTML válido | `name`, `html`, `chapter_id` | Página creada con revisión inicial | ALTA |
| UT-PG-02 | Actualizar página crea revisión histórica | Nuevo contenido | Revisión anterior preservada | ALTA |
| UT-PG-03 | Restaurar revisión anterior | `revision_id` | Página vuelve al estado previo | ALTA |
| UT-PG-04 | Exportar página a texto plano | Página con HTML | Texto plano sin etiquetas | MEDIA |
| UT-PG-05 | Página en borrador no visible al público | `draft = true` | No retornada en listados públicos | ALTA |

### 5.4 PermissionService

| ID | Descripción | Entrada | Salida esperada | Prioridad |
|----|-------------|---------|-----------------|-----------|
| UT-PM-01 | Admin tiene acceso a todo el contenido | `user = admin` | `true` en todos los permisos | ALTA |
| UT-PM-02 | Usuario sin rol no puede crear libro | `user = viewer` | `PermissionException` | ALTA |
| UT-PM-03 | Permisos heredados del libro al capítulo | Libro restringido | Capítulo hereda restricción | ALTA |
| UT-PM-04 | Permiso explícito sobrescribe herencia | Override en capítulo | Permiso del capítulo prevalece | MEDIA |
| UT-PM-05 | Verificar permiso para usuario no autenticado | `user = null` | Solo contenido público accesible | ALTA |

### 5.5 UserService

| ID | Descripción | Entrada | Salida esperada | Prioridad |
|----|-------------|---------|-----------------|-----------|
| UT-US-01 | Crear usuario con email válido | `email`, `name`, `password` | Usuario creado | ALTA |
| UT-US-02 | Email duplicado lanza error | `email` ya registrado | `ValidationException` | ALTA |
| UT-US-03 | Contraseña muy corta (< 8 chars) lanza error | `password = "abc"` | `ValidationException` | ALTA |
| UT-US-04 | Cambio de contraseña con confirmación incorrecta | passwords distintos | `ValidationException` | MEDIA |
| UT-US-05 | Eliminar usuario reasigna su contenido | `user_id` con libros | Libros transferidos al admin | MEDIA |

---

## 6. Herramientas

| Herramienta | Rol | Versión |
|-------------|-----|---------|
| **PHPUnit** | Framework de ejecución de pruebas unitarias PHP | ^11.0 |
| **Mockery** | Mocking de dependencias en pruebas Laravel | incluido en Laravel |
| **Laravel TestCase** | Clase base para pruebas con soporte al contenedor IoC | Laravel 11.x |
| **Pest PHP** | Alternativa sintáctica sobre PHPUnit (opcional) | ^2.0 |
| **Xdebug / PCOV** | Generación de reporte de cobertura de código | latest |
| **GitHub Actions** | Ejecución automática de pruebas en CI (Hito 2) | – |

### 6.1 Comandos principales

```bash
# Ejecutar todas las pruebas unitarias
php artisan test --filter=Unit

# Ejecutar con reporte de cobertura HTML
php artisan test --coverage-html reports/coverage

# Ejecutar prueba específica
php artisan test tests/Unit/SlugServiceTest.php

# Ver cobertura en terminal
php artisan test --coverage
```

---

## 7. Entorno de pruebas

### 7.1 Configuración requerida

| Componente | Especificación |
|------------|---------------|
| PHP | 8.2 o superior |
| Composer | 2.x |
| Base de datos | SQLite (en memoria, para pruebas unitarias) |
| Sistema Operativo | Windows 10/11, Ubuntu 22.04, macOS 13+ |
| RAM mínima | 4 GB |

### 7.2 Configuración `.env.testing`

```env
APP_ENV=testing
DB_CONNECTION=sqlite
DB_DATABASE=:memory:
CACHE_DRIVER=array
SESSION_DRIVER=array
MAIL_MAILER=array
```

---

## 8. Criterios de aceptación

### 8.1 Criterios de aprobación

| Criterio | Umbral |
|----------|--------|
| Cobertura de líneas (line coverage) | ≥ 80% en clases bajo prueba |
| Cobertura de ramas (branch coverage) | ≥ 70% en clases bajo prueba |
| Casos de prueba ejecutados sin error | 100% de los casos planificados |
| Defectos críticos (bloqueantes) abiertos | 0 |
| Defectos de alta prioridad abiertos | ≤ 2 |

### 8.2 Criterios de suspensión

- Más de 3 fallos en pruebas de alta prioridad simultáneos.
- Entorno de pruebas inestable (errores de configuración PHP/Composer).
- Cambios estructurales en el repositorio BookStack que invaliden los casos diseñados.

### 8.3 Criterios de reanudación

- Resolución de fallos críticos identificados.
- Restauración del entorno de pruebas.
- Aprobación del líder del equipo (Test Leader).

---

## 9. Métricas

Las siguientes métricas serán recolectadas durante la ejecución:

| Métrica | Descripción |
|---------|-------------|
| Total de casos planificados | Número de casos de prueba diseñados |
| Total de casos ejecutados | Casos efectivamente ejecutados |
| Casos pasados / fallidos | Resultado de ejecución |
| Cobertura de código (%) | Reportado por Xdebug/PCOV |
| Defectos encontrados | Por severidad: crítica, alta, media, baja |
| Tasa de defectos por módulo | Defectos / casos ejecutados por servicio |

---

## 10. Riesgos

| # | Riesgo | Probabilidad | Impacto | Severidad | Mitigación |
|---|--------|-------------|---------|-----------|-----------|
| R1 | Cambios en el código fuente de BookStack invalidan pruebas | Media | Alto | Alta | Fijar versión del repositorio (tag/commit) |
| R2 | Cobertura insuficiente por dependencias difíciles de mockear | Media | Medio | Media | Uso de mocks y fakes de Laravel |
| R3 | Tiempo insuficiente para implementar todos los casos | Alta | Medio | Alta | Priorizar pruebas marcadas como ALTA |
| R4 | Entorno PHP incompatible entre miembros del equipo | Media | Medio | Media | Usar Docker para uniformizar entorno |
| R5 | Falta de experiencia del equipo con PHPUnit/Laravel | Alta | Medio | Alta | Sesión de capacitación de 2 horas antes del sprint |

---

## 11. Cronograma

| Actividad | Responsable | Fecha inicio | Fecha fin |
|-----------|-------------|-------------|-----------|
| Análisis del código fuente de BookStack | Equipo completo | 27 May 2026 | 28 May 2026 |
| Diseño de casos de prueba (este documento) | Test Leader + Analysts | 27 May 2026 | 28 May 2026 |
| Configuración del entorno de pruebas | Test Architect | 28 May 2026 | 29 May 2026 |
| **Sustentación Hito 1** | Equipo completo | **28-29 May 2026** | **29 May 2026** |
| Implementación de pruebas unitarias | Equipo completo | Sprint 2 | Sprint 2 |
| Ejecución y reporte de pruebas | Test Analysts | Sprint 2 | Sprint 2 |

---

## 12. Responsables

| Nombre | Rol | Responsabilidades |
|--------|-----|-------------------|
| Joe Daniel Flores Choquehuenca | **Test Leader** | Coordinación general, seguimiento de métricas, aprobación de entregables |
| Mauricio Eduardo Zegarra Puma | **Test Architect** | Diseño de la arquitectura de pruebas, configuración de entorno y CI |
| Cielo Cristal Meza Vizcarra | **Test Analyst** | Casos de prueba: PermissionService, UserService |
| Rommel Abraham Chambi Velasquez | **Test Analyst** | Casos de prueba: BookService, ChapterService |
| Jeremy Joshua Perez Huamani | **Test Analyst** | Casos de prueba: PageService, ActivityService |
| Ower Frank Lopez Arela | **Test Designer** | Casos de prueba: SearchService, SlugService y métricas |

---

*Documento elaborado en el marco de la asignatura Pruebas de Software – UNSA 2026.*  
*Versión 1.0 – Sprint 1 – Hito 1*