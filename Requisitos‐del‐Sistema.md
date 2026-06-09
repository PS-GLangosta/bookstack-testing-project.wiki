# Requisitos del Sistema — BookStack
## Para el Proyecto de Pruebas de Software
 
**Repositorio:** PS-GLangosta/bookstack-testing-project  
**Sistema evaluado:** BookStack v24.x (PHP/Laravel)  
**Estándar de referencia:** IEEE 29148 — Requisitos de sistemas y software  
**Versión:** 1.0 — Sprint 1
 
---
 
## 1. Requisitos Funcionales (RF)
 
Derivados del análisis del código fuente de BookStack y de su documentación oficial.
Cada requisito está vinculado al módulo que lo implementa y a los casos de prueba que lo verifican.
 
---
 
### RF-01 — Gestión de libros
 
| Campo | Detalle |
|-------|---------|
| **Módulo** | `BookService` |
| **Casos de prueba** | UT-BK-01 al UT-BK-05, IT-BK-01 al IT-BK-05 |
 
- RF-01.1: El sistema debe permitir crear un libro con nombre obligatorio y descripción opcional.
- RF-01.2: Al crear un libro, el sistema debe generar automáticamente un slug único a partir del nombre.
- RF-01.3: El sistema debe permitir editar el nombre y la descripción de un libro existente.
- RF-01.4: Al eliminar un libro, el sistema debe eliminar en cascada todos sus capítulos y páginas.
- RF-01.5: El listado de libros debe filtrar el contenido según los permisos del usuario autenticado.
---
 
### RF-02 — Gestión de capítulos
 
| Campo | Detalle |
|-------|---------|
| **Módulo** | `ChapterService` |
| **Casos de prueba** | Casos de ChapterService en UT |
 
- RF-02.1: El sistema debe permitir crear capítulos dentro de un libro existente.
- RF-02.2: Los capítulos deben poder reordenarse; el orden se refleja en el campo `priority`.
- RF-02.3: Al eliminar un capítulo, el sistema debe eliminar en cascada todas sus páginas.
- RF-02.4: Un capítulo debe heredar los permisos de acceso del libro al que pertenece.
---
 
### RF-03 — Gestión de páginas
 
| Campo | Detalle |
|-------|---------|
| **Módulo** | `PageService` |
| **Casos de prueba** | UT-PG-01 al UT-PG-05 |
 
- RF-03.1: El sistema debe permitir crear páginas con contenido en formato HTML o Markdown.
- RF-03.2: Cada actualización de una página debe generar una revisión histórica que preserve el contenido anterior.
- RF-03.3: El sistema debe permitir restaurar una página a cualquier revisión histórica previa.
- RF-03.4: El sistema debe permitir exportar el contenido de una página en los formatos: texto plano, HTML y PDF.
- RF-03.5: Las páginas marcadas como borrador no deben ser visibles para usuarios que no sean su autor.
---
 
### RF-04 — Control de acceso por roles (RBAC)
 
| Campo | Detalle |
|-------|---------|
| **Módulo** | `PermissionService` |
| **Casos de prueba** | UT-PM-01 al UT-PM-05, IT-PM-01 al IT-PM-06 |
 
- RF-04.1: El sistema debe implementar tres roles base: `admin`, `editor` y `viewer`.
- RF-04.2: El rol `admin` debe tener acceso irrestricto a todo el contenido y configuración del sistema.
- RF-04.3: El rol `editor` debe poder crear y editar contenido en los libros para los que tenga permiso.
- RF-04.4: El rol `viewer` debe tener acceso de solo lectura al contenido accesible.
- RF-04.5: Los permisos deben heredarse en la jerarquía: libro → capítulo → página.
- RF-04.6: Un permiso explícito definido en un nivel inferior debe sobrescribir la herencia del nivel superior.
- RF-04.7: El contenido sin permiso explícito de acceso público debe ser inaccesible para usuarios no autenticados.
---
 
### RF-05 — Gestión de usuarios
 
| Campo | Detalle |
|-------|---------|
| **Módulo** | `UserService` |
| **Casos de prueba** | UT-US-01 al UT-US-05 |
 
- RF-05.1: El sistema debe permitir crear usuarios con nombre, email único y contraseña.
- RF-05.2: El email de un usuario debe ser único en el sistema; duplicados deben ser rechazados.
- RF-05.3: La contraseña debe tener un mínimo de 8 caracteres; valores menores deben ser rechazados.
- RF-05.4: Al eliminar un usuario, el contenido de su autoría debe reasignarse al administrador del sistema.
- RF-05.5: El sistema debe admitir autenticación externa mediante LDAP y SAML2 como proveedores de identidad.
---
 
### RF-06 — Búsqueda de contenido
 
| Campo | Detalle |
|-------|---------|
| **Módulo** | `SearchService` |
| **Casos de prueba** | Casos SearchService, ST-03 |
 
- RF-06.1: El sistema debe indexar el contenido de libros, capítulos y páginas para búsqueda de texto libre.
- RF-06.2: La búsqueda debe retornar resultados agrupados por tipo de entidad (libro, capítulo, página).
- RF-06.3: La búsqueda con término inexistente debe retornar una colección vacía sin generar errores.
- RF-06.4: El sistema debe respetar los permisos del usuario al retornar resultados de búsqueda.
---
 
### RF-07 — Generación de slugs
 
| Campo | Detalle |
|-------|---------|
| **Módulo** | `SlugService` / `SlugGenerator` |
| **Casos de prueba** | UT-SLG-01 al UT-SLG-05 |
 
- RF-07.1: El sistema debe generar slugs en minúsculas con palabras separadas por guiones a partir del nombre de cualquier entidad.
- RF-07.2: Los caracteres especiales, tildes y signos de puntuación deben ser normalizados o eliminados del slug.
- RF-07.3: Si el slug generado ya existe, el sistema debe agregar un sufijo numérico incremental para garantizar unicidad.
- RF-07.4: Los slugs no deben exceder 191 caracteres; cadenas más largas deben ser truncadas.
- RF-07.5: Una cadena vacía como entrada debe producir un error de validación.
---
 
### RF-08 — API REST
 
| Campo | Detalle |
|-------|---------|
| **Módulo** | Controladores de API (`/api/`) |
| **Casos de prueba** | IT-API-01 al IT-API-06 |
 
- RF-08.1: El sistema debe exponer una API REST para operaciones CRUD sobre libros, capítulos y páginas.
- RF-08.2: Toda solicitud a la API debe autenticarse mediante token; solicitudes sin token deben retornar HTTP 401.
- RF-08.3: Las respuestas de la API deben seguir el formato JSON con los campos: `id`, `name`, `slug`, `created_at`, `updated_at`.
- RF-08.4: La solicitud de un recurso inexistente debe retornar HTTP 404 con mensaje descriptivo.
- RF-08.5: La eliminación exitosa de un recurso debe retornar HTTP 204 sin cuerpo.
---
 
## 2. Requisitos No Funcionales (RNF)
 
Derivados de las características del sistema y del modelo de calidad ISO/IEC 25010.
 
---
 
### RNF-01 — Rendimiento
 
| Atributo ISO 25010 | Eficiencia de desempeño |
|--------------------|------------------------|
 
- RNF-01.1: La búsqueda de contenido indexado debe retornar resultados en menos de 2 segundos para bases de datos con hasta 10,000 páginas.
- RNF-01.2: Las operaciones CRUD básicas sobre libros, capítulos y páginas vía API deben completarse en menos de 500 ms bajo carga normal.
- RNF-01.3: El sistema debe soportar al menos 50 usuarios concurrentes sin degradación visible del tiempo de respuesta.
- RNF-01.4: La generación de exportaciones PDF de páginas de hasta 50,000 palabras no debe superar los 5 segundos.
---
 
### RNF-02 — Seguridad
 
| Atributo ISO 25010 | Seguridad |
|--------------------|-----------|
 
- RNF-02.1: Las contraseñas deben almacenarse con hash bcrypt; nunca en texto plano.
- RNF-02.2: El sistema debe proteger todos los endpoints contra ataques CSRF mediante tokens de formulario.
- RNF-02.3: Los tokens de API deben tener longitud mínima de 32 caracteres y generarse con entropía criptográfica.
- RNF-02.4: El acceso a contenido restringido por un usuario no autorizado debe retornar HTTP 403, nunca revelar el contenido parcialmente.
- RNF-02.5: El sistema debe sanitizar el contenido HTML de las páginas para prevenir ataques XSS.
---
 
### RNF-03 — Mantenibilidad
 
| Atributo ISO 25010 | Mantenibilidad |
|--------------------|---------------|
 
- RNF-03.1: La cobertura de pruebas unitarias del código de servicios debe ser igual o superior al 80% de líneas.
- RNF-03.2: La cobertura de ramas (branch coverage) en los servicios bajo prueba debe ser igual o superior al 70%.
- RNF-03.3: Cada clase de servicio debe tener responsabilidad única (principio SRP); no debe superar las 300 líneas de código.
- RNF-03.4: El pipeline CI/CD debe ejecutar la suite completa de pruebas en menos de 10 minutos.
---
 
### RNF-04 — Portabilidad
 
| Atributo ISO 25010 | Portabilidad |
|--------------------|-------------|
 
- RNF-04.1: El sistema debe ser instalable en Linux (Ubuntu 22.04+), macOS 13+ y Windows 10+ con WSL2.
- RNF-04.2: El sistema debe funcionar con PHP 8.1, 8.2 y 8.3 sin cambios en el código fuente.
- RNF-04.3: El sistema debe ser compatible con MySQL 8.0+, MariaDB 10.4+ y SQLite 3 (modo testing).
- RNF-04.4: El sistema debe poder desplegarse mediante Docker sin configuración adicional del entorno anfitrión.
---
 
### RNF-05 — Usabilidad
 
| Atributo ISO 25010 | Usabilidad |
|--------------------|-----------|
 
- RNF-05.1: Un usuario nuevo con rol editor debe ser capaz de crear su primer libro, capítulo y página en menos de 5 minutos sin documentación adicional.
- RNF-05.2: Los mensajes de error de validación deben indicar el campo específico que falló y la razón del fallo.
- RNF-05.3: La interfaz debe ser responsive y utilizable en dispositivos con ancho de pantalla mínimo de 320px.
---
 
### RNF-06 — Fiabilidad
 
| Atributo ISO 25010 | Fiabilidad |
|--------------------|-----------|
 
- RNF-06.1: Las operaciones de escritura (crear, editar, eliminar) deben ser atómicas; un fallo parcial no debe dejar datos en estado inconsistente.
- RNF-06.2: El sistema de revisiones históricas de páginas debe garantizar que ninguna versión previa se pierda por una actualización.
- RNF-06.3: La eliminación en cascada (libro → capítulos → páginas) debe completarse íntegramente o no ejecutarse (transacción).
---
 
## 3. Matriz de trazabilidad RF → Casos de prueba
 
| Requisito | Sprint 1 (diseño) | Sprint 2 Unit | Sprint 2 Integración | Sprint 3 Sistema |
|-----------|-------------------|---------------|----------------------|------------------|
| RF-01 | #6 | #15 | #22 | ST-01 |
| RF-02 | #6 | #15 | #22 | ST-01 |
| RF-03 | #7 | #16 | — | ST-03 |
| RF-04 | #8 | #17 | #24 | ST-02 |
| RF-05 | #8 | #17 | — | ST-04 |
| RF-06 | #9 | — | — | ST-03 |
| RF-07 | #9 | #14 | — | — |
| RF-08 | — | — | #23 | ST-06 |
| RNF-01 | — | — | — | ST-05 |
| RNF-02 | — | #17 | #24 | ST-02 |
| RNF-03 | — | #18 | — | — |
| RNF-04 | #13 | #13 | — | — |
 
> Los números de la columna Sprint 1 corresponden a issues GitHub (#6, #7, etc.).
 
---
 
*Documento de Requisitos — BookStack Testing · UNSA 2026 · Versión 1.0*  