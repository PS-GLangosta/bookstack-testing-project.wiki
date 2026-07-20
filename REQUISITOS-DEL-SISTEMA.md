# REQUISITOS DEL SISTEMA

## 1. Información general

- **Repositorio:** `PS-GLangosta/bookstack-testing-project`
- **Sistema evaluado:** BookStack v26.05-dev
- **Tipo de sistema:** Plataforma wiki autohospedada para gestión de documentación y conocimiento
- **Estándar de referencia:** IEEE 29148 — Requisitos de sistemas y software
- **Versión:** 3.0 — requisitos consolidados con el catálogo funcional vigente
- **Enfoque:** requisitos funcionales derivados de módulos visibles del sistema, rutas funcionales, formularios, permisos, validaciones y flujos principales de usuario

---

## 2. Introducción

BookStack es una aplicación web orientada a la creación, organización, consulta y administración de documentación interna. El sistema permite estructurar el contenido mediante estantes, libros, capítulos y páginas. Además, incorpora funciones de autenticación, gestión de usuarios, roles, permisos, adjuntos, imágenes, comentarios, etiquetas, revisiones, exportaciones, importaciones, papelera y operaciones mediante API REST.

El presente documento define los requisitos funcionales principales del sistema con el objetivo de servir como base para el diseño de casos de prueba funcionales de caja negra. Cada requisito agrupa un módulo funcional verificable y permite establecer trazabilidad posterior con los casos de prueba funcionales, técnicas de diseño, resultados esperados y evidencias de ejecución.

---

## 3. Alcance

Los requisitos descritos abarcan las funcionalidades principales de BookStack desde la perspectiva del usuario no autenticado, usuario autenticado, editor, administrador y consumidor de API.

El alcance incluye:

- Autenticación, sesión y recuperación de contraseña.
- Alta de usuarios, invitaciones y confirmación de acceso.
- Autenticación multifactor.
- Administración de usuarios, roles y permisos.
- Gestión de estantes, libros, capítulos y páginas.
- Edición, borradores, revisiones y plantillas.
- Adjuntos, imágenes, comentarios, etiquetas y favoritos.
- Búsqueda, ordenamiento, movimiento y copia de contenido.
- Exportación, importación, eliminación y restauración.
- Uso de API REST y tokens de acceso.

No se consideran dentro del alcance principal las pruebas de rendimiento, pruebas de infraestructura, auditorías de seguridad avanzadas ni pruebas de despliegue en producción.

---

## 4. Actores del sistema

| Actor | Descripción |
| --- | --- |
| Usuario no autenticado | Persona que accede al sistema sin iniciar sesión. Puede visualizar contenido público si está permitido y acceder a formularios de autenticación. |
| Usuario autenticado | Persona con cuenta activa que puede acceder al contenido autorizado, gestionar su perfil y realizar acciones según sus permisos. |
| Editor | Usuario con permisos para crear, modificar, ordenar, copiar o eliminar contenido dentro de los espacios autorizados. |
| Administrador | Usuario con privilegios para gestionar usuarios, roles, permisos, configuración del sistema y contenido global. |
| Consumidor de API | Cliente externo o usuario técnico que interactúa con BookStack mediante endpoints API autorizados. |

---

## 5. Requisitos funcionales

Los siguientes requisitos funcionales han sido organizados por módulo para permitir una trazabilidad más amplia con los casos de prueba funcionales. La separación en veintiún requisitos facilita el diseño de una batería de pruebas funcionales más representativa del sistema.

---

### RF-001 — Autenticación, sesión y recuperación de contraseña

**Módulo:** Autenticación  
**Prioridad:** Alta

El sistema debe permitir que los usuarios registrados inicien sesión, cierren sesión y recuperen el acceso a su cuenta mediante los mecanismos habilitados.

**Subrequisitos:**

- RF-001.1: El sistema debe permitir iniciar sesión con credenciales válidas.
- RF-001.2: El sistema debe rechazar credenciales incorrectas.
- RF-001.3: El sistema debe validar campos obligatorios en el formulario de inicio de sesión.
- RF-001.4: El sistema debe cerrar la sesión del usuario cuando este seleccione la opción correspondiente.
- RF-001.5: El sistema debe impedir el acceso a rutas protegidas cuando el usuario no está autenticado.
- RF-001.6: El sistema debe permitir solicitar recuperación de contraseña cuando el mecanismo esté habilitado.
- RF-001.7: El sistema debe validar el formato del correo en la recuperación de contraseña.
- RF-001.8: El sistema debe rechazar enlaces de recuperación inválidos, vencidos o ya utilizados.

**Criterios de aceptación:**

- El acceso solo se concede con credenciales válidas.
- Los datos incorrectos o incompletos generan mensajes de error controlados.
- La sesión se invalida correctamente al cerrar sesión.
- Las rutas privadas no son accesibles sin autenticación.

---

### RF-002 — Alta de usuarios, invitaciones y confirmación de acceso

**Módulo:** Registro e invitaciones  
**Prioridad:** Media

El sistema debe permitir la creación de cuentas mediante registro directo, invitación o mecanismos configurados por el administrador.

**Subrequisitos:**

- RF-002.1: El sistema debe permitir registrar nuevos usuarios cuando la configuración lo permita.
- RF-002.2: El sistema debe validar los campos obligatorios del formulario de registro.
- RF-002.3: El sistema debe validar el formato del correo electrónico.
- RF-002.4: El sistema debe impedir registros duplicados cuando corresponda.
- RF-002.5: El sistema debe permitir completar el registro mediante una invitación válida.
- RF-002.6: El sistema debe rechazar invitaciones inválidas, vencidas o ya utilizadas.
- RF-002.7: El sistema debe confirmar la cuenta cuando el flujo de confirmación esté habilitado.

**Criterios de aceptación:**

- Los usuarios se crean únicamente con datos válidos.
- Las invitaciones permiten completar el registro una sola vez.
- Los enlaces inválidos o expirados no permiten activar cuentas.

---

### RF-003 — Autenticación multifactor MFA

**Módulo:** Seguridad de cuenta  
**Prioridad:** Alta

El sistema debe permitir configurar y utilizar autenticación multifactor como medida adicional de protección para las cuentas de usuario.

**Subrequisitos:**

- RF-003.1: El sistema debe permitir activar MFA desde la cuenta del usuario.
- RF-003.2: El sistema debe validar el código de verificación durante la configuración.
- RF-003.3: El sistema debe solicitar código MFA al iniciar sesión cuando esté activado.
- RF-003.4: El sistema debe rechazar códigos MFA inválidos, vacíos o vencidos.
- RF-003.5: El sistema debe permitir utilizar códigos de recuperación cuando estén disponibles.
- RF-003.6: El sistema debe permitir desactivar MFA con autorización válida.

**Criterios de aceptación:**

- La autenticación MFA solo se completa con un código válido.
- El usuario no puede acceder si falla la verificación adicional.
- La desactivación de MFA requiere una acción autorizada.

---

### RF-004 — Cuenta personal y preferencias del usuario

**Módulo:** Cuenta de usuario  
**Prioridad:** Media

El sistema debe permitir que cada usuario autenticado gestione datos básicos de su cuenta y preferencias personales.

**Subrequisitos:**

- RF-004.1: El sistema debe permitir consultar la información de perfil.
- RF-004.2: El sistema debe permitir editar datos personales permitidos.
- RF-004.3: El sistema debe validar campos obligatorios del perfil.
- RF-004.4: El sistema debe validar formato de correo cuando este pueda modificarse.
- RF-004.5: El sistema debe permitir cambiar la contraseña con confirmación válida.
- RF-004.6: El sistema debe conservar las preferencias configuradas por el usuario.

**Criterios de aceptación:**

- Los cambios válidos se guardan correctamente.
- Los datos inválidos o incompletos son rechazados.
- La nueva configuración se mantiene después de actualizar la sesión.

---

### RF-005 — Administración de usuarios

**Módulo:** Gestión de usuarios  
**Prioridad:** Alta

El sistema debe permitir al administrador crear, consultar, editar, deshabilitar o eliminar usuarios del sistema.

**Subrequisitos:**

- RF-005.1: El sistema debe permitir crear usuarios desde el panel de administración.
- RF-005.2: El sistema debe permitir consultar la lista de usuarios registrados.
- RF-005.3: El sistema debe permitir editar datos de usuarios existentes.
- RF-005.4: El sistema debe permitir asignar o modificar roles de usuario.
- RF-005.5: El sistema debe validar nombre, correo, contraseña y rol del usuario.
- RF-005.6: El sistema debe impedir crear usuarios con correo duplicado cuando aplique.
- RF-005.7: El sistema debe permitir eliminar o deshabilitar usuarios según las reglas del sistema.
- RF-005.8: El sistema debe impedir que usuarios sin permiso administren cuentas.

**Criterios de aceptación:**

- Solo los administradores pueden gestionar usuarios.
- El sistema impide crear usuarios con datos inválidos.
- La asignación de roles se guarda correctamente.
- Un usuario eliminado o deshabilitado no conserva acceso no autorizado.

---

### RF-006 — Tokens API de usuario

**Módulo:** Tokens API  
**Prioridad:** Media

El sistema debe permitir que usuarios autorizados creen, consulten y revoquen tokens de API para interactuar con el sistema mediante servicios externos.

**Subrequisitos:**

- RF-006.1: El sistema debe permitir crear tokens API.
- RF-006.2: El sistema debe mostrar el token generado solo en el momento permitido.
- RF-006.3: El sistema debe listar tokens existentes del usuario.
- RF-006.4: El sistema debe permitir revocar tokens activos.
- RF-006.5: El sistema debe rechazar operaciones con tokens revocados.
- RF-006.6: El sistema debe impedir la gestión de tokens sin autorización.

**Criterios de aceptación:**

- El token se genera únicamente para usuarios autorizados.
- El token revocado deja de permitir acceso.
- El sistema no expone tokens completos fuera del momento permitido.

---

### RF-007 — Roles y permisos globales

**Módulo:** Roles y permisos  
**Prioridad:** Alta

El sistema debe permitir al administrador gestionar roles y permisos globales para controlar las acciones disponibles dentro de BookStack.

**Subrequisitos:**

- RF-007.1: El sistema debe permitir crear roles.
- RF-007.2: El sistema debe permitir editar roles existentes.
- RF-007.3: El sistema debe permitir eliminar roles cuando sea válido.
- RF-007.4: El sistema debe permitir asignar permisos globales a un rol.
- RF-007.5: El sistema debe impedir roles duplicados o inválidos.
- RF-007.6: El sistema debe prevenir eliminación de roles críticos o en uso cuando corresponda.
- RF-007.7: El sistema debe aplicar los permisos del rol a las acciones visibles y ejecutables por el usuario.

**Criterios de aceptación:**

- Solo el administrador puede modificar roles.
- Los permisos asignados afectan correctamente las acciones disponibles.
- Los usuarios sin permisos no pueden acceder a funciones restringidas.

---

### RF-008 — Permisos sobre contenido

**Módulo:** Permisos de contenido  
**Prioridad:** Alta

El sistema debe permitir restringir o conceder acceso sobre estantes, libros, capítulos y páginas mediante permisos específicos.

**Subrequisitos:**

- RF-008.1: El sistema debe permitir configurar permisos sobre contenido.
- RF-008.2: El sistema debe permitir heredar permisos desde elementos superiores.
- RF-008.3: El sistema debe permitir sobrescribir permisos en elementos específicos.
- RF-008.4: El sistema debe permitir o denegar vista, creación, edición y eliminación según permisos.
- RF-008.5: El sistema debe ocultar contenido privado a usuarios no autorizados.
- RF-008.6: El sistema debe denegar acceso directo por URL a contenido restringido.

**Criterios de aceptación:**

- El contenido privado no es visible para usuarios sin autorización.
- Los permisos directos se aplican sobre los heredados cuando corresponda.
- El acceso directo a rutas restringidas es denegado.

---

### RF-009 — Gestión de estantes

**Módulo:** Estantes  
**Prioridad:** Media

El sistema debe permitir crear, consultar, editar, ordenar y eliminar estantes como contenedores superiores de organización documental.

**Subrequisitos:**

- RF-009.1: El sistema debe permitir crear estantes.
- RF-009.2: El sistema debe permitir editar nombre, descripción e imagen del estante.
- RF-009.3: El sistema debe permitir asociar libros a un estante.
- RF-009.4: El sistema debe permitir quitar libros de un estante.
- RF-009.5: El sistema debe permitir consultar estantes disponibles.
- RF-009.6: El sistema debe permitir ordenar libros dentro de un estante.
- RF-009.7: El sistema debe permitir eliminar estantes según permisos.
- RF-009.8: El sistema debe validar campos obligatorios y permisos de acceso.

**Criterios de aceptación:**

- Los estantes se crean con datos válidos.
- Los libros asociados se muestran correctamente.
- Los usuarios sin permiso no pueden modificar estantes.

---

### RF-010 — Gestión de libros

**Módulo:** Libros  
**Prioridad:** Alta

El sistema debe permitir crear, visualizar, editar, copiar, mover, ordenar y eliminar libros como unidades principales de contenido.

**Subrequisitos:**

- RF-010.1: El sistema debe permitir crear libros.
- RF-010.2: El sistema debe validar el título obligatorio del libro.
- RF-010.3: El sistema debe generar un identificador amigable o slug para el libro.
- RF-010.4: El sistema debe permitir editar título, descripción e imagen del libro.
- RF-010.5: El sistema debe permitir visualizar libros autorizados.
- RF-010.6: El sistema debe permitir copiar libros.
- RF-010.7: El sistema debe permitir mover libros entre ubicaciones permitidas.
- RF-010.8: El sistema debe permitir ordenar capítulos y páginas dentro de un libro.
- RF-010.9: El sistema debe permitir eliminar libros según permisos.

**Criterios de aceptación:**

- Los libros creados aparecen en la ubicación correspondiente.
- Los datos inválidos son rechazados.
- Solo usuarios autorizados pueden editar o eliminar libros.
- Las acciones de copiar, mover u ordenar conservan la estructura esperada.

---

### RF-011 — Gestión de capítulos

**Módulo:** Capítulos  
**Prioridad:** Alta

El sistema debe permitir crear, visualizar, editar, mover, copiar, ordenar y eliminar capítulos dentro de libros autorizados.

**Subrequisitos:**

- RF-011.1: El sistema debe permitir crear capítulos dentro de libros existentes.
- RF-011.2: El sistema debe validar el nombre obligatorio del capítulo.
- RF-011.3: El sistema debe permitir editar nombre y descripción del capítulo.
- RF-011.4: El sistema debe permitir consultar capítulos visibles.
- RF-011.5: El sistema debe permitir mover capítulos entre libros permitidos.
- RF-011.6: El sistema debe permitir copiar capítulos.
- RF-011.7: El sistema debe permitir ordenar páginas dentro del capítulo.
- RF-011.8: El sistema debe permitir eliminar capítulos según permisos.

**Criterios de aceptación:**

- Los capítulos se crean únicamente dentro de libros válidos.
- Los capítulos restringidos no se muestran a usuarios no autorizados.
- La edición y eliminación requieren permisos adecuados.
- Las páginas asociadas mantienen su relación después de mover o copiar.

---

### RF-012 — Gestión de páginas, editor y borradores

**Módulo:** Páginas  
**Prioridad:** Alta

El sistema debe permitir crear, editar, guardar, publicar y administrar páginas de documentación mediante el editor disponible.

**Subrequisitos:**

- RF-012.1: El sistema debe permitir crear páginas dentro de libros o capítulos.
- RF-012.2: El sistema debe validar el título obligatorio de la página.
- RF-012.3: El sistema debe permitir editar título y contenido.
- RF-012.4: El sistema debe permitir guardar borradores.
- RF-012.5: El sistema debe permitir publicar cambios.
- RF-012.6: El sistema debe permitir recuperar borradores existentes.
- RF-012.7: El sistema debe controlar edición concurrente o bloqueo de edición cuando aplique.
- RF-012.8: El sistema debe permitir cancelar edición sin publicar cambios.
- RF-012.9: El sistema debe permitir eliminar páginas según permisos.
- RF-012.10: El sistema debe impedir que usuarios sin permiso editen o publiquen contenido.

**Criterios de aceptación:**

- Las páginas se guardan y publican correctamente.
- El sistema conserva borradores cuando corresponde.
- Los campos vacíos o inválidos son rechazados.
- Los cambios cancelados no sobrescriben la versión publicada.

---

### RF-013 — Historial y revisiones de páginas

**Módulo:** Revisiones  
**Prioridad:** Media

El sistema debe permitir consultar el historial de cambios de una página, comparar versiones y restaurar revisiones anteriores.

**Subrequisitos:**

- RF-013.1: El sistema debe listar revisiones de una página.
- RF-013.2: El sistema debe mostrar detalles de una revisión.
- RF-013.3: El sistema debe permitir comparar versiones.
- RF-013.4: El sistema debe permitir restaurar una versión anterior.
- RF-013.5: El sistema debe identificar usuario y fecha de modificación.
- RF-013.6: El sistema debe restringir el acceso al historial según permisos.

**Criterios de aceptación:**

- El historial muestra versiones registradas correctamente.
- La restauración reemplaza el contenido actual por la versión seleccionada.
- Las revisiones no son visibles para usuarios sin permiso.

---

### RF-014 — Plantillas de páginas

**Módulo:** Plantillas  
**Prioridad:** Baja

El sistema debe permitir crear y utilizar plantillas de páginas para reutilizar estructuras de contenido.

**Subrequisitos:**

- RF-014.1: El sistema debe permitir crear plantillas.
- RF-014.2: El sistema debe permitir editar plantillas existentes.
- RF-014.3: El sistema debe permitir utilizar plantillas al crear páginas.
- RF-014.4: El sistema debe permitir eliminar plantillas permitidas.
- RF-014.5: El sistema debe validar nombre y contenido de plantilla.
- RF-014.6: El sistema debe restringir la gestión de plantillas según permisos.

**Criterios de aceptación:**

- Las plantillas creadas aparecen disponibles al crear páginas.
- El contenido de la plantilla se inserta correctamente.
- Solo usuarios autorizados pueden administrar plantillas.

---

### RF-015 — Adjuntos e imágenes

**Módulo:** Archivos e imágenes  
**Prioridad:** Alta

El sistema debe permitir subir, consultar, insertar, descargar y eliminar archivos adjuntos e imágenes relacionados con el contenido.

**Subrequisitos:**

- RF-015.1: El sistema debe permitir subir archivos adjuntos a páginas.
- RF-015.2: El sistema debe permitir descargar archivos adjuntos.
- RF-015.3: El sistema debe permitir eliminar adjuntos según permisos.
- RF-015.4: El sistema debe permitir subir imágenes.
- RF-015.5: El sistema debe permitir insertar imágenes en páginas.
- RF-015.6: El sistema debe permitir consultar galería o listado de imágenes.
- RF-015.7: El sistema debe validar tamaño, formato y tipo de archivo.
- RF-015.8: El sistema debe rechazar archivos no permitidos.
- RF-015.9: El sistema debe impedir que usuarios sin permiso suban o eliminen archivos.

**Criterios de aceptación:**

- Los archivos válidos se suben correctamente.
- Los archivos inválidos o no permitidos son rechazados.
- Las imágenes insertadas se visualizan correctamente en el contenido.

---

### RF-016 — Búsqueda, filtros y selectores

**Módulo:** Búsqueda  
**Prioridad:** Media

El sistema debe permitir buscar contenido y seleccionar entidades mediante buscadores, filtros o componentes de selección.

**Subrequisitos:**

- RF-016.1: El sistema debe permitir buscar libros, capítulos, páginas y estantes.
- RF-016.2: El sistema debe permitir buscar por términos completos o parciales.
- RF-016.3: El sistema debe mostrar resultados relacionados con la búsqueda.
- RF-016.4: El sistema debe manejar búsquedas sin resultados.
- RF-016.5: El sistema debe respetar permisos en los resultados.
- RF-016.6: El sistema debe permitir usar selectores de contenido para mover, copiar o vincular elementos.

**Criterios de aceptación:**

- La búsqueda devuelve coincidencias válidas.
- El sistema muestra mensaje adecuado cuando no hay resultados.
- El contenido restringido no aparece a usuarios sin permiso.

---

### RF-017 — Comentarios, favoritos, etiquetas y seguimiento

**Módulo:** Interacción con contenido  
**Prioridad:** Media

El sistema debe permitir que usuarios autorizados interactúen con el contenido mediante comentarios, favoritos, etiquetas y seguimiento.

**Subrequisitos:**

- RF-017.1: El sistema debe permitir crear comentarios en páginas.
- RF-017.2: El sistema debe permitir editar o eliminar comentarios permitidos.
- RF-017.3: El sistema debe rechazar comentarios vacíos o no autorizados.
- RF-017.4: El sistema debe permitir marcar y desmarcar favoritos.
- RF-017.5: El sistema debe permitir agregar y quitar etiquetas.
- RF-017.6: El sistema debe permitir seguir o dejar de seguir contenido.
- RF-017.7: El sistema debe validar permisos sobre contenido antes de permitir interacciones.

**Criterios de aceptación:**

- Los comentarios válidos se publican correctamente.
- Los favoritos y seguimientos se actualizan correctamente.
- Las etiquetas se guardan y muestran asociadas al contenido correspondiente.

---

### RF-018 — Ordenamiento, movimiento, copia y conversión de contenido

**Módulo:** Reorganización de contenido  
**Prioridad:** Media

El sistema debe permitir reorganizar la estructura del contenido mediante operaciones de ordenamiento, movimiento, copia y conversión.

**Subrequisitos:**

- RF-018.1: El sistema debe permitir ordenar libros, capítulos y páginas.
- RF-018.2: El sistema debe permitir mover páginas entre capítulos o libros.
- RF-018.3: El sistema debe permitir mover capítulos entre libros.
- RF-018.4: El sistema debe permitir copiar páginas.
- RF-018.5: El sistema debe permitir copiar capítulos.
- RF-018.6: El sistema debe permitir copiar libros.
- RF-018.7: El sistema debe permitir convertir o reorganizar contenido cuando la función esté disponible.
- RF-018.8: El sistema debe validar destino, permisos y consistencia de jerarquía.

**Criterios de aceptación:**

- El nuevo orden se guarda y persiste.
- El contenido movido aparece en su nueva ubicación.
- El contenido copiado mantiene datos esperados sin afectar el original.
- Las operaciones hacia destinos no autorizados son rechazadas.

---

### RF-019 — Exportación, importación, papelera y restauración

**Módulo:** Exportación, importación y papelera  
**Prioridad:** Alta

El sistema debe permitir exportar contenido en formatos disponibles, importar información cuando la función esté habilitada y recuperar elementos eliminados desde la papelera.

**Subrequisitos:**

- RF-019.1: El sistema debe permitir exportar páginas en formatos disponibles.
- RF-019.2: El sistema debe permitir exportar capítulos en formatos disponibles.
- RF-019.3: El sistema debe permitir exportar libros en formatos disponibles.
- RF-019.4: El sistema debe permitir descargar exportaciones generadas.
- RF-019.5: El sistema debe impedir exportar contenido restringido sin permisos.
- RF-019.6: El sistema debe permitir importar contenido mediante archivos o flujos habilitados.
- RF-019.7: El sistema debe aceptar solo formatos de importación permitidos.
- RF-019.8: El sistema debe permitir eliminar elementos y enviarlos a papelera.
- RF-019.9: El sistema debe permitir consultar elementos eliminados.
- RF-019.10: El sistema debe permitir restaurar contenido eliminado.
- RF-019.11: El sistema debe permitir eliminar definitivamente cuando corresponda.
- RF-019.12: El sistema debe validar permisos, formatos y existencia del contenido.

**Criterios de aceptación:**

- La exportación genera archivos válidos.
- Los usuarios sin permiso no pueden exportar contenido restringido.
- La importación acepta solo formatos permitidos.
- Los elementos restaurados regresan a una ubicación válida.

---

### RF-020 — API REST

**Módulo:** API REST  
**Prioridad:** Alta

El sistema debe permitir operaciones funcionales mediante API REST para consultar, crear, actualizar o eliminar recursos autorizados.

**Subrequisitos:**

- RF-020.1: El sistema debe autenticar solicitudes mediante token API.
- RF-020.2: El sistema debe rechazar solicitudes sin token o con token inválido.
- RF-020.3: El sistema debe responder en formato JSON.
- RF-020.4: El sistema debe permitir consultar recursos disponibles mediante endpoints autorizados.
- RF-020.5: El sistema debe permitir crear recursos mediante endpoints permitidos.
- RF-020.6: El sistema debe permitir actualizar recursos existentes.
- RF-020.7: El sistema debe permitir eliminar recursos autorizados.
- RF-020.8: El sistema debe validar parámetros obligatorios.
- RF-020.9: El sistema debe responder adecuadamente ante recursos inexistentes.
- RF-020.10: El sistema debe respetar restricciones de acceso sobre contenido privado.

**Criterios de aceptación:**

- Las solicitudes con token válido reciben respuesta autorizada.
- Las solicitudes sin token o con token inválido son rechazadas.
- Los datos inválidos generan respuestas de error controladas.
- La API no expone contenido restringido a consumidores no autorizados.

---

### RF-021 — Gestión de etiquetas de contenido

**Módulo:** Etiquetas  
**Prioridad:** Media

El sistema debe permitir administrar etiquetas asociadas a estantes, libros, capítulos y páginas para clasificar y localizar contenido.

> **Nota de trazabilidad:** RF-017 incluye la validación básica de agregar una etiqueta como interacción con el contenido. RF-021 amplía esta cobertura y evalúa de forma independiente el ciclo completo de gestión de etiquetas.

**Subrequisitos:**

- RF-021.1: El sistema debe permitir agregar etiquetas con nombre y valor al contenido autorizado.
- RF-021.2: El sistema debe permitir guardar etiquetas solo con nombre cuando el valor sea opcional.
- RF-021.3: El sistema debe permitir editar etiquetas existentes.
- RF-021.4: El sistema debe permitir eliminar etiquetas sin modificar el contenido principal.
- RF-021.5: El sistema debe permitir etiquetar estantes, libros, capítulos y páginas.
- RF-021.6: El sistema debe permitir localizar contenido mediante etiquetas, respetando los permisos de visualización.
- RF-021.7: El sistema debe validar longitudes extremas y duplicados exactos para conservar la consistencia de los datos.

**Criterios de aceptación:**

- Las etiquetas creadas o editadas persisten después de guardar el contenido.
- Eliminar una etiqueta no elimina ni altera el recurso asociado.
- La búsqueda por etiqueta solo muestra contenido visible para el usuario.
- Los datos extremos o duplicados generan una validación o un comportamiento controlado.

---

## 6. Requisitos no funcionales

Los siguientes requisitos no funcionales se consideran como apoyo para el diseño de pruebas, aunque el documento se centra en requisitos funcionales.

### RNF-001 — Usabilidad

- RNF-001.1: El sistema debe mostrar mensajes claros ante errores de validación.
- RNF-001.2: La interfaz debe permitir ejecutar las acciones principales desde un navegador moderno.
- RNF-001.3: Los formularios deben indicar campos obligatorios o errores cuando corresponda.

### RNF-002 — Seguridad

- RNF-002.1: Las operaciones restringidas deben protegerse mediante autenticación y autorización.
- RNF-002.2: El acceso no autorizado a contenido restringido debe ser denegado.
- RNF-002.3: Las respuestas de error no deben exponer información sensible del servidor o base de datos.
- RNF-002.4: Los tokens API deben generarse y revocarse de forma segura.

### RNF-003 — Integridad de datos

- RNF-003.1: El sistema debe conservar la integridad jerárquica entre estantes, libros, capítulos y páginas.
- RNF-003.2: Las operaciones de movimiento, copia, eliminación y restauración deben mantener relaciones consistentes.
- RNF-003.3: El historial de revisiones de páginas debe preservarse correctamente.

### RNF-004 — Fiabilidad

- RNF-004.1: Las operaciones de escritura deben ejecutarse de forma consistente.
- RNF-004.2: Las acciones canceladas por el usuario no deben modificar información persistida.
- RNF-004.3: El sistema debe responder de forma controlada ante entradas inválidas o recursos inexistentes.

### RNF-005 — Portabilidad

- RNF-005.1: El sistema debe poder ejecutarse en entornos compatibles con la pila tecnológica del proyecto.
- RNF-005.2: El sistema debe ser desplegable mediante Docker.
- RNF-005.3: El sistema debe funcionar con la base de datos configurada para el entorno de pruebas.

---

## 7. Matriz de trazabilidad de casos de prueba funcionales

La siguiente matriz refleja el catálogo vigente de casos de prueba funcionales y mantiene la trazabilidad por requisito.

| Requisito | Módulo | Cantidad de CPF diseñados |
| --- | --- | ---: |
| RF-001 | Autenticación, sesión y recuperación de contraseña | 12 |
| RF-002 | Alta de usuarios, invitaciones y confirmación de acceso | 8 |
| RF-003 | Autenticación multifactor MFA | 8 |
| RF-004 | Cuenta personal y preferencias del usuario | 4 |
| RF-005 | Administración de usuarios | 15 |
| RF-006 | Tokens API de usuario | 15 |
| RF-007 | Roles y permisos globales | 15 |
| RF-008 | Permisos sobre contenido | 10 |
| RF-009 | Gestión de estantes | 11 |
| RF-010 | Gestión de libros | 14 |
| RF-011 | Gestión de capítulos | 12 |
| RF-012 | Gestión de páginas, editor y borradores | 20 |
| RF-013 | Historial y revisiones de páginas | 6 |
| RF-014 | Plantillas de páginas | 4 |
| RF-015 | Adjuntos e imágenes | 18 |
| RF-016 | Búsqueda, filtros y selectores | 10 |
| RF-017 | Comentarios, favoritos, etiquetas y seguimiento | 10 |
| RF-018 | Ordenamiento, movimiento, copia y conversión de contenido | 12 |
| RF-019 | Exportación, importación, papelera y restauración | 22 |
| RF-020 | API REST | 18 |
| RF-021 | Gestión de etiquetas de contenido | 10 |
| **Total diseñado** |  | **254** |

---

## 8. Técnicas de prueba aplicables

Para el diseño de casos de prueba funcionales se aplicarán principalmente técnicas de caja negra.

| Técnica | Uso previsto |
| --- | --- |
| Partición de equivalencia | Validar grupos de datos válidos e inválidos en formularios, API, búsquedas y permisos. |
| Valores límite | Evaluar longitudes mínimas, máximas, campos vacíos, tamaños de archivo, cantidades y límites de entrada. |
| Tabla de decisión | Evaluar combinaciones de permisos, roles, estados de contenido y accesos permitidos o denegados. |
| Transición de estados | Evaluar borradores, publicación, eliminación, restauración, sesiones, MFA y tokens API. |
| Casos de uso | Evaluar flujos completos como crear contenido, editar página, subir archivo, exportar o restaurar. |
| Pruebas negativas | Verificar rechazo de datos inválidos, accesos no autorizados, rutas restringidas y recursos inexistentes. |

---

## 9. Conclusión

Los requisitos funcionales definidos representan los módulos principales de BookStack y permiten construir un diseño de pruebas funcionales más completo, trazable y defendible. La separación por **21 requisitos funcionales** evita agrupar demasiadas funciones en categorías generales y mantiene trazabilidad directa con los **254 casos de prueba funcionales diseñados**.

Esta estructura permite evaluar el sistema no solo desde operaciones básicas de creación, edición y eliminación, sino también desde autenticación, permisos, validaciones, archivos, revisiones, etiquetas, exportaciones, API REST y control de acceso sobre contenido restringido.