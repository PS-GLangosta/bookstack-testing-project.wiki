# Plan de Pruebas de Aceptación de Usuario (UAT)
## BookStack Testing Project · UNSA 2026
 
> **Sprint:** 3 – 4 &nbsp;|&nbsp; **Issue:** [#39](../issues/39) &nbsp;|&nbsp; **Ejecutado en:** Issue [#45](../issues/45) · PR [#68](../pull/68)
 
---
 
## 1. Objetivo
 
Verificar que BookStack cumple los criterios de aceptación definidos para los flujos de negocio críticos, desde la perspectiva del usuario final, considerando los tres roles del sistema: Administrador, Editor y Viewer.
 
---
 
## 2. Alcance
 
| Categoría | Descripción |
|-----------|-------------|
| Sistema bajo prueba | BookStack v26.05-dev |
| Entorno | Pruebas automatizadas con `DatabaseTransactions` + entorno Railway para validación manual |
| Roles evaluados | Administrador · Editor · Viewer |
| Flujos cubiertos | Gestión de contenido, control de acceso, búsqueda, exportación, gestión de usuarios |
 
### Fuera del alcance UAT
- Autenticación LDAP / SAML / OAuth (evaluado en pruebas de integración)
- Autenticación multifactor (MFA / TOTP)
- Importación/exportación masiva de contenido
---
 
## 3. Roles y responsabilidades
 
| Rol | Responsable |
|-----|-------------|
| Diseño de escenarios UAT | cmezav · JDaelfc |
| Implementación automatizada | cmezav · jperezh04 |
| Revisión y aprobación | JDaelfc (Test Leader) |
| Ejecución manual en Railway | MauricioZegarra |
 
---
 
## 4. Criterios de aceptación global
 
| Criterio | Umbral |
|----------|--------|
| Tasa de aceptación mínima | ≥ 95% de escenarios aprobados |
| Defectos bloqueantes | 0 abiertos al momento de la aceptación |
| Tiempo de respuesta de búsqueda | Resultado visible en < 5s |
| Flujos críticos ejecutables | 100% en entorno de prueba |
 
---
 
## 5. Escenarios definidos
 
### 5.1 Escenarios UAT — Flujos de negocio
 
| ID | Escenario | Rol | Criterio principal |
|----|-----------|-----|--------------------|
| UAT-01 | Admin crea jerarquía completa y gestiona contenido | Administrador | Libro → Capítulo → Página visible y navegable |
| UAT-02 | Editor accede a libro permitido, crea y edita páginas | Editor | Operaciones de escritura dentro del permiso asignado |
| UAT-03 | Viewer lee contenido público, exporta y no puede editar | Viewer | Acceso de solo lectura + exportación habilitada |
| UAT-04 | Admin crea usuario, asigna rol y valida permisos | Administrador | Permisos resultantes corresponden al rol asignado |
| UAT-05 | Búsqueda retorna resultado relevante en tiempo aceptable | Cualquier rol | Indexación correcta y tiempo de respuesta < 5s |
| UAT-06 | Instalación limpia tiene archivos base documentados | Sistema | Estructura de archivos de configuración íntegra |
 
### 5.2 Casos funcionales complementarios
 
| ID | Escenario | Tipo |
|----|-----------|------|
| CF-11 | Crear libro sin nombre no registra libro vacío | Negativo |
| CF-12 | Crear capítulo sin nombre no registra capítulo vacío | Negativo |
| CF-13 | Crear página sin nombre no publica página vacía | Negativo |
| CF-14 | Viewer no puede eliminar página pública | Control de acceso |
| CF-15 | Admin actualiza nombre y descripción de libro | Positivo |
| CF-16 | Admin actualiza nombre y descripción de capítulo | Positivo |
| CF-17 | Búsqueda con término inexistente retorna sin error | Negativo |
| CF-18 | Admin crea varias páginas en un mismo capítulo | Positivo |
| CF-19 | Admin exporta página en texto plano | Positivo |
| CF-20 | Viewer no puede acceder a edición de libro | Control de acceso |
 
---
 
## 6. Estrategia de ejecución
 
### Automatizada (principal)
- Framework: PHPUnit 11 sobre Laravel 12
- Ubicación: `tests/UAT/Issue45UatTest.php`
- Aislamiento: `DatabaseTransactions` — cada test prepara y revierte sus propios datos
- Comando: `php artisan test tests/UAT/Issue45UatTest.php`
### Manual en producción (complementaria)
- Entorno: BookStack desplegado en Railway
- Ejecutar los 6 escenarios UAT navegando la UI real antes de la defensa
- Registrar resultado como comentario en el issue [#45](../issues/45)
---
 
## 7. Resultado
 
Ver [[INFORME-DE-PRUEBAS-DE-ACEPTACION-DE-USUARIO-(UAT)]] para el detalle completo de la ejecución.
 
| Resumen | Valor |
|---------|-------|
| Tests ejecutados | 16 |
| Aprobados | 16 |
| Rechazados | 0 |
| Tasa de aceptación | **100%** |
| Veredicto | ✅ **SISTEMA ACEPTADO** |
 
---
 
*Issue [#39](../issues/39) — Plan de Pruebas de Aceptación · BookStack Testing · UNSA 2026*