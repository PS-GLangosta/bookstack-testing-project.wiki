# Plan de Pruebas Unitarias – Hito 2

**Proyecto:** Evaluación y pruebas de software sobre BookStack  
**Asignatura:** Pruebas de Software  
**Equipo:** Langosta  
**Docente:** Ing. Robert Edison Arisaca Mamani  
**Universidad:** Universidad Nacional de San Agustín de Arequipa – Facultad de Ingeniería de Producción y Servicios  
**Sprint:** 2  
**Hito:** 2  
**Fecha de entrega:** 10 de junio de 2026  

**Integrantes:**

| Nombre | Rol |
|---|---|
| Joe Daniel Flores Choquehuenca | Test Leader |
| Mauricio Eduardo Zegarra Puma | Test Architect |
| Cielo Cristal Meza Vizcarra | Test Analyst |
| Rommel Abraham Chambi Velasquez | Test Analyst |
| Jeremy Joshua Perez Huamani | Test Analyst |
| Ower Frank Lopez Arela | Test Designer |

---

## Control de versiones

| Versión | Autor(es) | Descripción | Fecha |
|---|---|---|---|
| 1.0 | Equipo Langosta | Versión inicial del plan de pruebas unitarias para el Hito 2 | 09/06/2026 |
| 1.1 | Equipo Langosta | Ajuste de componentes reales detectados en BookStack, actualización de cobertura mínima y entorno de pruebas | 10/06/2026 |

---

## 1. Introducción

### 1.1 Propósito

El presente documento tiene como propósito establecer el plan de pruebas unitarias para el sistema BookStack durante el Sprint 2, correspondiente al Hito 2 del trabajo final del curso Pruebas de Software.

BookStack es una plataforma web de documentación y gestión de conocimiento desarrollada principalmente en PHP con el framework Laravel. En esta etapa del proyecto, el equipo Langosta se enfoca en identificar, planificar, ejecutar y documentar pruebas unitarias sobre componentes reales del repositorio clonado de BookStack.

A diferencia del plan preliminar elaborado en el Hito 1, este documento actualiza el enfoque hacia una etapa de implementación y validación real, considerando la estructura efectiva del código fuente, las pruebas existentes en el proyecto y la cobertura mínima solicitada del 85%.

### 1.2 Alcance

El alcance de este plan se limita a pruebas unitarias aplicadas sobre componentes internos del backend y clases auxiliares de BookStack. Las pruebas unitarias buscan verificar unidades pequeñas de código, tales como clases, métodos, servicios, utilidades y validadores, procurando aislar dependencias externas cuando corresponda.

Este plan cubre:

- Identificación de componentes reales candidatos a pruebas unitarias.
- Revisión de pruebas unitarias existentes en el repositorio.
- Priorización de módulos y clases a evaluar.
- Definición de técnicas de diseño unitario.
- Ejecución de pruebas mediante PHPUnit.
- Generación de métricas de cobertura.
- Automatización de pruebas mediante GitHub Actions.
- Registro de resultados, evidencias y defectos.

Quedan fuera de este plan:

- Pruebas funcionales manuales de caja negra.
- Pruebas de integración entre módulos.
- Pruebas de sistema.
- Pruebas de aceptación del usuario.
- Pruebas de rendimiento.
- Pruebas de seguridad avanzada.
- Pruebas sobre infraestructura de producción.
- Pruebas de servicios externos reales como correo, LDAP, SAML u OAuth en ambientes productivos.

Las pruebas funcionales y el plan de pruebas de integración se documentan en páginas independientes de la Wiki.

### 1.3 Referencias

- Repositorio oficial de BookStack.
- Repositorio del proyecto BookStack Testing Project.
- Documentación oficial de BookStack.
- Documentación de Laravel Testing.
- Documentación de PHPUnit.
- Archivo `composer.json` del repositorio clonado.
- Archivo `phpunit.xml` del repositorio clonado.
- Plantilla de Plan de Pruebas proporcionada por el docente.
- IEEE 29119 – Estándar de pruebas de software.
- ISO/IEC 25010 – Modelo de calidad del producto software.

### 1.4 Glosario

| Término | Definición |
|---|---|
| SUT | System Under Test, sistema bajo prueba. En este caso, BookStack. |
| Prueba unitaria | Prueba enfocada en validar una unidad pequeña de código de forma aislada. |
| PHPUnit | Framework de pruebas usado para ejecutar pruebas en proyectos PHP. |
| Laravel Testing | Herramientas de prueba proporcionadas por el framework Laravel. |
| Mock | Objeto simulado que reemplaza una dependencia real durante la prueba. |
| Stub | Objeto que devuelve respuestas controladas para aislar una unidad. |
| Cobertura de código | Porcentaje de código ejecutado durante las pruebas. |
| CI/CD | Integración continua y entrega/despliegue continuo. |
| GitHub Actions | Herramienta de automatización usada para ejecutar pruebas desde GitHub. |
| Defecto | Comportamiento incorrecto detectado durante la ejecución de pruebas. |
| Hito 2 | Segunda entrega del trabajo final, centrada en pruebas unitarias, pruebas funcionales y plan de integración. |

---

## 2. Contexto de las pruebas unitarias

### 2.1 Proyecto bajo prueba: BookStack

BookStack es una aplicación web orientada a la creación, organización y consulta de documentación. Su estructura funcional se basa en elementos como estantes, libros, capítulos y páginas. Además, incluye funciones de autenticación, gestión de usuarios, roles, permisos, búsqueda, revisiones, adjuntos, imágenes, configuración, personalización y exportación de contenido.

Para el Hito 2, el equipo Langosta utilizará el repositorio clonado de BookStack como base de análisis. Las pruebas unitarias se planificarán tomando en cuenta la estructura real del código fuente y las pruebas existentes dentro de la carpeta `tests`.

### 2.2 Componentes candidatos a prueba

A partir del análisis del repositorio clonado de BookStack, se identificó que los componentes unitarios reales no se organizan bajo servicios denominados `BookService`, `ChapterService`, `PageService`, `PermissionService`, `SearchService` o `SlugService`. Por ello, dichos nombres no serán tratados como componentes definitivos del Hito 2.

En su lugar, el proyecto contiene servicios y clases distribuidas en áreas como acceso, autenticación, configuración, subidas, temas, seguridad y utilidades. Por ello, los componentes candidatos a prueba unitaria son los siguientes:

| Área | Componente real detectado | Descripción | Prioridad |
|---|---|---|---|
| Acceso y autenticación | `LoginService` | Lógica relacionada con inicio de sesión estándar | Alta |
| Registro de usuarios | `RegistrationService` | Gestión de registro y validaciones asociadas | Alta |
| Invitaciones | `UserInviteService` | Gestión de invitaciones de usuario | Media |
| Tokens de usuario | `UserTokenService` | Generación y gestión de tokens internos | Alta |
| Confirmación de correo | `EmailConfirmationService` | Lógica de confirmación de cuenta por correo | Media |
| Sincronización de grupos | `GroupSyncService` | Sincronización de grupos asociados a usuarios | Media |
| LDAP | `LdapService` | Lógica relacionada con autenticación o sincronización LDAP | Media |
| SAML2 | `Saml2Service` | Lógica de autenticación mediante SAML2 | Media |
| Autenticación social | `SocialAuthService` | Lógica de autenticación con proveedores sociales | Media |
| MFA | `BackupCodeService`, `TotpService` | Códigos de respaldo y autenticación de dos factores | Alta |
| OIDC | `OidcService` | Lógica de autenticación mediante OpenID Connect | Media |
| HTTP interno | `HttpRequestService` | Manejo de solicitudes HTTP internas o auxiliares | Media |
| Configuración | `SettingService`, `ConfigTest` | Lectura y validación de parámetros del sistema | Media |
| Temas | `ThemeService` | Gestión de personalización visual del sistema | Baja/Media |
| Adjuntos | `AttachmentService` | Gestión de archivos adjuntos | Media |
| Imágenes | `ImageService` | Gestión de imágenes subidas al sistema | Media |
| Seguridad de contenido | `CspService` | Construcción de políticas de seguridad de contenido | Media |
| Utilidades | `IpFormatterTest`, `PageIncludeParserTest` | Formateo de IP y procesamiento de inclusión de páginas | Alta |

La selección final de pruebas se priorizará considerando criticidad, facilidad de aislamiento, existencia de pruebas previas y posibilidad de alcanzar la cobertura mínima solicitada del 85%.

### 2.3 Alcance de las pruebas unitarias

Incluido en el alcance:

- Pruebas sobre métodos internos y clases específicas.
- Ejecución de pruebas unitarias existentes en `tests/Unit`.
- Validación de entradas válidas e inválidas.
- Pruebas de valores límite en campos o funciones.
- Validación de comportamiento esperado ante errores.
- Uso de mocks, stubs o fakes cuando se requiera aislar dependencias.
- Ejecución local de pruebas unitarias.
- Ejecución automática mediante GitHub Actions.
- Generación de reporte de cobertura.
- Registro de defectos encontrados en GitHub Issues.

Excluido del alcance:

- Navegación manual por interfaz.
- Pruebas funcionales de caja negra.
- Pruebas de integración entre controladores, servicios y base de datos real.
- Pruebas sobre servicios externos reales.
- Pruebas de rendimiento.
- Pruebas de seguridad ofensiva.
- Pruebas de despliegue en producción.

### 2.4 Suposiciones y restricciones

Suposiciones:

- El equipo cuenta con el repositorio clonado de BookStack.
- El entorno local tiene las dependencias necesarias para ejecutar pruebas PHP/Laravel.
- Las pruebas podrán ejecutarse localmente o mediante GitHub Actions.
- La cobertura se calculará sobre las pruebas unitarias y componentes seleccionados para el Hito 2.
- Se utilizarán datos de prueba controlados y no datos reales de usuarios.
- Las clases candidatas serán verificadas antes de implementar nuevos casos.

Restricciones:

- El equipo no desarrolla el producto original BookStack, por lo que algunas pruebas deberán adaptarse a la arquitectura existente.
- Algunas clases dependen de servicios internos de Laravel, base de datos o configuración del sistema.
- La generación de cobertura puede requerir Xdebug o PCOV.
- El tiempo del Sprint 2 limita la cantidad de módulos que pueden probarse.
- No se modificarán funcionalidades principales de BookStack salvo que sea necesario para configurar el entorno de pruebas.
- El archivo `phpunit.xml` del proyecto define una conexión de pruebas basada en `mysql_testing`, por lo que no se asumirá SQLite en memoria como base de datos por defecto.

### 2.5 Partes interesadas

| Rol | Responsabilidades |
|---|---|
| Docente del curso | Validar los entregables del Hito 2 y revisar el cumplimiento de los criterios solicitados. |
| Test Leader | Coordinar el trabajo del equipo, validar avances, revisar evidencias y aprobar entregables. |
| Test Architect | Definir la arquitectura de pruebas, herramientas, entorno y GitHub Actions. |
| Test Analyst | Analizar componentes, diseñar casos, ejecutar pruebas y registrar resultados. |
| Test Designer | Estructurar casos de prueba, datos de entrada, criterios esperados y trazabilidad. |
| Equipo QA | Implementar, ejecutar, documentar y evidenciar las pruebas unitarias. |

---

## 3. Comunicación de las pruebas

La comunicación del equipo se realizará mediante canales colaborativos para asegurar que todos los integrantes conozcan el avance de las pruebas, defectos encontrados, tareas pendientes y evidencias necesarias.

| Punto de comunicación | Propósito | Frecuencia | Medio | Responsable | Audiencia |
|---|---|---|---|---|---|
| Reunión de planificación | Definir módulos, responsables y criterios de cobertura | Una vez al inicio del Sprint 2 | Google Meet / presencial | Test Leader | Todo el equipo |
| Revisión de avances | Verificar pruebas implementadas y problemas técnicos | 2 a 3 veces por semana | WhatsApp / Meet | Test Leader | Todo el equipo |
| Reporte de defectos | Comunicar fallos encontrados durante las pruebas | Cuando ocurra | GitHub Issues | Test Analyst | Equipo QA |
| Seguimiento de tareas | Controlar pendientes y estado de actividades | Diario | GitHub Projects | Test Leader | Todo el equipo |
| Revisión de CI/CD | Confirmar ejecución de pruebas en GitHub Actions | Por cada cambio relevante | GitHub Actions | Test Architect | Equipo QA |
| Reunión de cierre | Validar entregables y evidencias finales | Antes de la entrega | Meet / Wiki | Test Leader | Todo el equipo |

Todos los acuerdos relevantes se registrarán en GitHub mediante Issues, Projects, Wiki y commits asociados.

---

## 4. Registro de riesgos

| N° | Riesgo | Probabilidad | Impacto | Severidad | Plan de mitigación |
|---|---:|---:|---:|---:|---|
| R1 | No alcanzar la cobertura mínima del 85% | 4 | 5 | 20 | Priorizar componentes críticos y reutilizar pruebas existentes como base. |
| R2 | Dificultad para ejecutar el entorno de pruebas de BookStack | 4 | 4 | 16 | Documentar configuración local y usar Docker o GitHub Actions cuando sea posible. |
| R3 | Dependencias internas difíciles de aislar | 3 | 4 | 12 | Usar mocks, stubs, fakes y pruebas sobre funciones de menor acoplamiento. |
| R4 | Pruebas diseñadas sobre clases que no existen en el repositorio real | 3 | 5 | 15 | Verificar previamente rutas, clases y archivos del repositorio clonado. |
| R5 | Diferencias entre ejecución local y GitHub Actions | 3 | 4 | 12 | Definir versiones fijas de PHP, Composer y dependencias en el workflow. |
| R6 | Tiempo insuficiente para implementar todos los casos planificados | 4 | 4 | 16 | Priorizar pruebas de alta importancia y documentar pruebas pendientes. |
| R7 | Errores de configuración de cobertura con Xdebug o PCOV | 3 | 3 | 9 | Probar cobertura localmente y documentar alternativa en GitHub Actions. |
| R8 | Falta de experiencia con PHPUnit/Laravel Testing | 4 | 3 | 12 | Revisar pruebas existentes en el proyecto y dividir tareas por dificultad. |
| R9 | Fallos por dependencia de base de datos de prueba | 3 | 4 | 12 | Revisar configuración `mysql_testing` y preparar entorno antes de ejecutar la suite. |

---

## 5. Estrategia de pruebas unitarias

### 5.1 Enfoque

Se aplicará un enfoque de prueba unitaria orientado a caja blanca, debido a que se revisará el código fuente del proyecto para identificar clases, métodos, validaciones y comportamientos internos. El objetivo será comprobar que cada unidad seleccionada funcione correctamente en escenarios normales, alternativos y de error.

La estrategia se basa en:

- Identificar componentes reales del repositorio.
- Revisar pruebas existentes dentro de `tests/Unit`.
- Priorizar módulos críticos.
- Diseñar o ampliar casos unitarios por componente.
- Implementar pruebas con PHPUnit/Laravel.
- Ejecutar pruebas localmente.
- Automatizar la ejecución en GitHub Actions.
- Generar y registrar cobertura.
- Documentar defectos mediante Issues.

### 5.2 Herramientas

| Herramienta | Uso |
|---|---|
| PHPUnit | Ejecución de pruebas unitarias en PHP. |
| Laravel Testing | Soporte para pruebas dentro del framework Laravel. |
| Composer | Instalación de dependencias y ejecución de scripts del proyecto. |
| Xdebug o PCOV | Generación de métricas de cobertura. |
| GitHub Actions | Automatización de pruebas unitarias en CI/CD. |
| GitHub Issues | Registro de defectos y tareas técnicas. |
| GitHub Projects | Seguimiento Kanban/Scrum del Sprint 2. |
| GitHub Wiki | Documentación formal de entregables. |
| Docker / Docker Desktop | Apoyo para entorno local controlado cuando sea necesario. |

### 5.3 Técnicas de diseño unitario

| Técnica | Aplicación |
|---|---|
| Partición de equivalencia | Agrupar entradas válidas e inválidas para métodos o validaciones. |
| Análisis de valores límite | Probar cadenas vacías, longitudes máximas, valores nulos o extremos. |
| Tabla de decisión | Evaluar reglas con múltiples condiciones, especialmente permisos o autenticación. |
| Pruebas de estado | Validar cambios de estado en entidades, tokens, revisiones o configuraciones. |
| Pruebas de excepción | Verificar que el sistema responda correctamente ante entradas inválidas. |
| Pruebas con mocks | Aislar dependencias de base de datos, almacenamiento o servicios externos. |

### 5.4 Criterios de finalización

Las pruebas unitarias se considerarán finalizadas cuando se cumplan los siguientes criterios:

- Se hayan ejecutado las pruebas unitarias existentes priorizadas.
- Se hayan implementado o ampliado las pruebas unitarias seleccionadas.
- Las pruebas unitarias se ejecuten sin errores críticos.
- Se alcance una cobertura mínima del 85% sobre los componentes seleccionados o sobre el alcance acordado para el Hito 2.
- Los defectos críticos identificados estén registrados en GitHub Issues.
- El workflow de GitHub Actions ejecute las pruebas correctamente.
- Se haya documentado la evidencia de ejecución y cobertura.
- El informe de pruebas unitarias y cobertura esté publicado en la Wiki.

### 5.5 Métricas

| Métrica | Descripción |
|---|---|
| Total de pruebas unitarias planificadas | Número de casos unitarios definidos en el plan. |
| Total de pruebas unitarias implementadas | Número de casos codificados en el repositorio. |
| Total de pruebas ejecutadas | Cantidad de pruebas ejecutadas localmente o en CI. |
| Pruebas exitosas | Casos ejecutados correctamente. |
| Pruebas fallidas | Casos que no cumplen el resultado esperado. |
| Tasa de éxito | Pruebas exitosas / pruebas ejecutadas × 100. |
| Cobertura de código | Porcentaje de código cubierto por las pruebas. |
| Defectos registrados | Número de errores reportados en GitHub Issues. |
| Defectos corregidos | Número de defectos solucionados o cerrados. |
| Ejecuciones de CI/CD | Cantidad de corridas realizadas en GitHub Actions. |

### 5.6 Ambiente de pruebas

El entorno de pruebas unitarias se configurará tomando como referencia el archivo `phpunit.xml` incluido en el repositorio de BookStack. Dicho archivo define el uso de PHPUnit, carga automática mediante `vendor/autoload.php` y una suite denominada `Application Test Suite`, que incluye el directorio completo `tests/`.

| Componente | Configuración detectada o requerida |
|---|---|
| Sistema operativo local | Windows 11 |
| Entorno alternativo | GitHub Actions sobre Ubuntu |
| Lenguaje | PHP |
| Framework | Laravel |
| Gestor de dependencias | Composer |
| Framework de pruebas | PHPUnit |
| Archivo de configuración | `phpunit.xml` |
| Bootstrap | `vendor/autoload.php` |
| Suite de pruebas | `Application Test Suite` |
| Carpeta de pruebas | `tests/` |
| Carpeta de pruebas unitarias | `tests/Unit` |
| Entorno | `APP_ENV=testing` |
| Base de datos de prueba | `DB_CONNECTION=mysql_testing` |
| Caché | `CACHE_DRIVER=array` |
| Sesión | `SESSION_DRIVER=array` |
| Cola | `QUEUE_CONNECTION=sync` |
| Servicios externos | `DISABLE_EXTERNAL_SERVICES=true` |

A diferencia del plan preliminar del Hito 1, no se asumirá SQLite en memoria, ya que el archivo `phpunit.xml` del proyecto define `mysql_testing` como conexión de base de datos para pruebas.

### 5.7 Re-testing y regresión

Cuando una prueba unitaria falle, se revisará si el fallo corresponde a un defecto real, una mala configuración del entorno o un caso de prueba mal diseñado. Luego de corregir el problema, se ejecutará nuevamente la prueba afectada.

También se ejecutará una regresión parcial cada vez que se modifique código relacionado con los componentes bajo prueba. La regresión incluirá:

- Reejecución de las pruebas unitarias del módulo modificado.
- Reejecución de pruebas relacionadas con autenticación, usuarios, configuración o utilidades.
- Confirmación de que GitHub Actions sigue ejecutándose correctamente.
- Registro de resultados y defectos asociados.

### 5.8 Criterios de suspensión y reanudación

#### 5.8.1 Criterios de suspensión

Las pruebas unitarias podrán suspenderse temporalmente si ocurre alguna de las siguientes condiciones:

- El entorno local no permite instalar dependencias.
- GitHub Actions falla por errores de configuración general.
- La base de datos de prueba no puede inicializarse.
- Más de tres pruebas críticas fallan por una misma causa no identificada.
- No se puede generar cobertura por ausencia de Xdebug o PCOV.
- Se detecta que los casos diseñados no corresponden al código real del repositorio.
- El repositorio presenta cambios estructurales que invalidan los casos ya definidos.

#### 5.8.2 Criterios de reanudación

Las pruebas se reanudarán cuando:

- El entorno sea corregido.
- Las dependencias sean instaladas correctamente.
- El workflow de GitHub Actions pueda ejecutarse.
- Los casos sean ajustados al código real.
- La base de datos de prueba esté operativa.
- El Test Leader apruebe continuar con la ejecución.

---

## 6. Casos unitarios planificados

Los casos unitarios se planifican a partir de los componentes reales detectados en el repositorio clonado. Se priorizan pruebas existentes en `tests/Unit` y componentes de bajo acoplamiento que puedan probarse sin depender de flujos completos de interfaz.

### 6.1 Pruebas unitarias existentes a ejecutar

| ID | Archivo | Objetivo | Prioridad |
|---|---|---|---|
| PU-EX-001 | `tests/Unit/ConfigTest.php` | Validar comportamiento esperado de configuración del sistema | Alta |
| PU-EX-002 | `tests/Unit/FrameworkAssumptionTest.php` | Verificar supuestos base del framework usados por BookStack | Media |
| PU-EX-003 | `tests/Unit/IpFormatterTest.php` | Validar el formateo y precisión de direcciones IP | Alta |
| PU-EX-004 | `tests/Unit/OidcIdTokenTest.php` | Validar procesamiento de token OIDC | Alta |
| PU-EX-005 | `tests/Unit/PageIncludeParserTest.php` | Validar interpretación de inclusiones de páginas | Alta |

### 6.2 Pruebas unitarias candidatas a implementar o ampliar

| ID | Componente | Caso propuesto | Resultado esperado | Prioridad |
|---|---|---|---|---|
| PU-IP-001 | `IpFormatter` | Formatear IP válida con precisión configurada | IP formateada correctamente | Alta |
| PU-IP-002 | `IpFormatter` | Formatear IP vacía o inválida | Resultado controlado según implementación | Media |
| PU-OIDC-001 | `OidcIdToken` | Validar token con estructura correcta | Token aceptado/procesado | Alta |
| PU-OIDC-002 | `OidcIdToken` | Validar token con datos incompletos | Error controlado | Alta |
| PU-PARSER-001 | `PageIncludeParser` | Procesar inclusión de página válida | Inclusión interpretada correctamente | Alta |
| PU-PARSER-002 | `PageIncludeParser` | Procesar sintaxis inválida | Error o salida controlada | Media |
| PU-CONFIG-001 | Configuración | Validar lectura de variable existente | Valor esperado | Media |
| PU-CONFIG-002 | Configuración | Validar valor por defecto cuando no existe configuración | Valor por defecto aplicado | Media |
| PU-SET-001 | `SettingService` | Obtener configuración existente | Configuración recuperada correctamente | Media |
| PU-CSP-001 | `CspService` | Construir política CSP con fuentes permitidas | Cabecera o política generada correctamente | Media |
| PU-MFA-001 | `BackupCodeService` | Generar códigos de respaldo | Códigos generados con formato esperado | Alta |
| PU-TOTP-001 | `TotpService` | Validar código TOTP correcto | Código aceptado | Alta |
| PU-ATT-001 | `AttachmentService` | Validar datos mínimos de adjunto | Adjuntos procesados o rechazados según regla | Media |
| PU-IMG-001 | `ImageService` | Validar datos mínimos de imagen | Imagen procesada o rechazada según regla | Media |

Los casos definitivos deberán ajustarse al código real y a los métodos disponibles dentro de cada clase. En caso de que una prueba requiera dependencias externas, base de datos o interacción entre varios componentes, se evaluará si corresponde mantenerla como prueba unitaria con mocks o moverla al plan de pruebas de integración.

### 6.3 Comandos de ejecución planificados

Los comandos base para ejecución serán:

| Propósito | Comando |
|---|---|
| Instalar dependencias | `composer install` |
| Ejecutar suite configurada en Composer | `composer test` |
| Ejecutar PHPUnit directamente | `vendor\bin\phpunit` |
| Ejecutar solo pruebas unitarias | `vendor\bin\phpunit tests\Unit` |
| Ejecutar con cobertura en texto | `vendor\bin\phpunit --coverage-text` |

Si el comando de cobertura falla por falta de driver, se documentará la causa y se configurará Xdebug o PCOV según disponibilidad del entorno.

---

## 7. Personal y responsabilidades

| Nombre | Rol | Responsabilidades en Hito 2 |
|---|---|---|
| Joe Daniel Flores Choquehuenca | Test Leader | Coordinar el avance general, revisar entregables y validar evidencias. |
| Mauricio Eduardo Zegarra Puma | Test Architect | Configurar entorno de pruebas, GitHub Actions y soporte de cobertura. |
| Cielo Cristal Meza Vizcarra | Test Analyst | Diseñar y ejecutar pruebas unitarias de usuarios, autenticación y permisos relacionados. |
| Rommel Abraham Chambi Velasquez | Test Analyst | Diseñar y ejecutar pruebas unitarias de configuración, servicios y componentes de contenido asociados. |
| Jeremy Joshua Perez Huamani | Test Analyst | Diseñar y ejecutar pruebas unitarias de parser, utilidades, OIDC y búsqueda relacionada. |
| Ower Frank Lopez Arela | Test Designer | Documentar casos unitarios, métricas, evidencias y trazabilidad. |

---

## 8. Cronograma

| Actividad | Responsable | Fecha inicio | Fecha fin |
|---|---|---|---|
| Revisión del Plan de Pruebas Unitarias del Hito 1 | Equipo completo | 08/06/2026 | 08/06/2026 |
| Actualización del plan para Hito 2 | Test Leader + Test Designer | 08/06/2026 | 09/06/2026 |
| Verificación de componentes reales en el repositorio | Test Architect + Analysts | 09/06/2026 | 09/06/2026 |
| Revisión de pruebas existentes en `tests/Unit` | Equipo QA | 09/06/2026 | 09/06/2026 |
| Implementación o ampliación de pruebas unitarias priorizadas | Equipo QA | 09/06/2026 | 10/06/2026 |
| Ejecución local de pruebas unitarias | Test Analysts | 09/06/2026 | 10/06/2026 |
| Generación de cobertura | Test Architect | 10/06/2026 | 10/06/2026 |
| Configuración de GitHub Actions | Test Architect | 10/06/2026 | 10/06/2026 |
| Registro de resultados en Wiki | Test Designer | 10/06/2026 | 10/06/2026 |
| Revisión final de entregables | Test Leader | 10/06/2026 | 10/06/2026 |

---

## 9. Evidencias esperadas

Para sustentar el cumplimiento del Hito 2, se deberán recopilar las siguientes evidencias:

| Evidencia | Descripción | Ubicación |
|---|---|---|
| Captura de ejecución local | Resultado de pruebas ejecutadas en consola | Informe de Pruebas Unitarias y Cobertura |
| Reporte de cobertura | Porcentaje de cobertura alcanzado | Informe de Pruebas Unitarias y Cobertura |
| Workflow de GitHub Actions | Ejecución automática de pruebas | Evidencias CI/CD – GitHub Actions |
| Issues relacionados | Defectos, tareas o mejoras registradas | GitHub Issues |
| Commits de pruebas | Cambios realizados en archivos de prueba | Repositorio del proyecto |
| Tabla de resultados | Pruebas ejecutadas, exitosas y fallidas | Informe de Pruebas Unitarias y Cobertura |
| Evidencia de cobertura mínima | Confirmación de cobertura igual o superior al 85% | Informe de Pruebas Unitarias y Cobertura |
| Evidencia de análisis del repositorio | Lista de servicios, controladores y pruebas existentes | Anexos o documentación interna del equipo |

---

## 10. Conclusión del plan

Este plan define la estrategia que seguirá el equipo Langosta para implementar, ejecutar y documentar las pruebas unitarias de BookStack durante el Hito 2. El documento parte del plan preliminar elaborado en el Hito 1, pero lo corrige y actualiza con base en la estructura real del repositorio clonado.

El ajuste principal consiste en no asumir servicios inexistentes como `BookService`, `ChapterService`, `PageService`, `PermissionService`, `SearchService` o `SlugService`, sino trabajar con componentes reales como `LoginService`, `RegistrationService`, `UserTokenService`, `SettingService`, `AttachmentService`, `ImageService`, `CspService`, `BackupCodeService`, `TotpService`, `OidcService` y pruebas existentes en `tests/Unit`.

El cumplimiento de este plan permitirá demostrar que los componentes seleccionados de BookStack han sido evaluados mediante pruebas unitarias controladas, aportando evidencia técnica sobre la calidad del sistema y sirviendo como base para el informe de pruebas unitarias, la cobertura de código, las pruebas funcionales y el plan de integración.

---

*Documento elaborado en el marco de la asignatura Pruebas de Software – UNSA 2026.*  
*Versión 1.1 – Sprint 2 – Hito 2*
