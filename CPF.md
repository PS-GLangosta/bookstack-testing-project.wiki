# Diseño de Casos de Pruebas Funcionales
**Hito:** 2 – Sprint 2  
**Sistema evaluado:** BookStack v24.x  
**Repositorio:** `PS-GLangosta/bookstack-testing-project`  
**Técnica general:** Caja negra  
**Entorno:** QA local/compartido con BookStack desplegado en Docker, PHP, Laravel y MariaDB  
**Cantidad total de casos diseñados:** 220  
**Versión:** 2.0 – Ampliación de diseño funcional  

---

## Índice

- [1. Propósito](#1-proposito)
- [2. Alcance de las pruebas](#2-alcance-de-las-pruebas)
- [3. Referencias](#3-referencias)
- [4. Criterios de entrada y salida](#4-criterios-de-entrada-y-salida)
- [5. Entorno y datos de prueba](#5-entorno-y-datos-de-prueba)
- [6. Técnicas de prueba](#6-tecnicas-de-prueba)
- [7. Requisitos funcionales cubiertos](#7-requisitos-funcionales-cubiertos)
- [8. Diseño de casos de prueba](#8-diseno-de-casos-de-prueba)
- [9. Matriz de trazabilidad](#9-matriz-de-trazabilidad)
- [10. Métodos y herramientas](#10-metodos-y-herramientas)
- [11. Conclusiones](#11-conclusiones)

---


## 1. Propósito

El propósito de este documento es definir y estructurar el diseño de casos de prueba funcionales para BookStack, con el fin de verificar que las funcionalidades principales del sistema cumplan los requisitos funcionales identificados.

El diseño se basa en pruebas de caja negra, por lo que los casos se formulan desde el comportamiento observable del sistema: entradas, acciones del usuario, respuestas esperadas, validaciones, permisos, estados y flujos principales.

Entre los objetivos específicos se incluyen:

- Establecer casos de prueba basados directamente en los requisitos funcionales del sistema.
- Aplicar técnicas de diseño como partición de equivalencia, análisis de valores límite, tablas de decisión, transición de estados y casos de uso.
- Diseñar un catálogo amplio de pruebas funcionales para cubrir módulos críticos de BookStack.
- Mantener trazabilidad entre requisitos funcionales, técnicas de prueba y casos diseñados.
- Facilitar la posterior ejecución manual y documentación de evidencias en el informe funcional.

---

## 2. Alcance de las pruebas

### 2.1 Funcionalidades en alcance

Las pruebas funcionales diseñadas abarcan los módulos principales de BookStack:

- Autenticación, sesión y recuperación de contraseña.
- Alta de usuarios por administrador, invitaciones y confirmación de acceso.
- Autenticación multifactor.
- Cuenta personal y preferencias.
- Administración de usuarios.
- Tokens API de usuario.
- Roles y permisos globales.
- Permisos sobre contenido.
- Gestión de estantes, libros, capítulos y páginas.
- Editor, borradores y revisiones.
- Plantillas de páginas.
- Adjuntos e imágenes.
- Búsqueda, filtros y selectores.
- Comentarios, favoritos, etiquetas y seguimiento.
- Ordenamiento, movimiento, copia y conversión de contenido.
- Exportación, importación, papelera y restauración.
- API REST.

### 2.2 Funcionalidades fuera de alcance

No forman parte de este diseño funcional:

- Pruebas de rendimiento, carga o estrés.
- Pruebas de infraestructura de despliegue.
- Auditoría de seguridad avanzada.
- Pruebas de compatibilidad exhaustiva entre navegadores.
- Pruebas internas de código fuente o cobertura unitaria.
- Pruebas de integraciones externas no habilitadas en el entorno QA.

---

## 3. Referencias

1. **ISO/IEC/IEEE 29119:** estándar internacional para pruebas de software.
2. **IEEE 29148:** referencia para especificación de requisitos de sistemas y software.
3. **Wiki del proyecto:** Requisitos del Sistema.
4. **Wiki del proyecto:** Informe de Casos de Prueba Funcionales.
5. **Repositorio del proyecto:** `PS-GLangosta/bookstack-testing-project`.
6. **Sistema bajo prueba:** BookStack desplegado en entorno Docker.
7. **Consigna del curso:** Pruebas de Software – UNSA 2026.

---

## 4. Criterios de entrada y salida

### 4.1 Criterios de entrada

Para iniciar la ejecución posterior de los casos diseñados se requiere:

- BookStack desplegado correctamente en el entorno de pruebas.
- Base de datos inicializada y migraciones aplicadas.
- Cuentas de prueba disponibles para los roles Administrador, Editor y Viewer.
- Contenido base creado: estantes, libros, capítulos y páginas.
- Configuración de permisos preparada para escenarios públicos, privados y restringidos.
- Navegador web actualizado.
- Acceso a GitHub Wiki o repositorio para registrar evidencias y defectos.

### 4.2 Criterios de salida

La fase de ejecución podrá considerarse concluida cuando:

- Se hayan ejecutado los casos funcionales seleccionados para evidencia.
- Se hayan registrado los resultados obtenidos.
- Se hayan documentado los defectos encontrados.
- Se hayan asociado las evidencias principales por módulo funcional.
- Se haya actualizado el informe de ejecución con resumen, estados y limitaciones.

---

## 5. Entorno y datos de prueba

### 5.1 Entorno de pruebas

| Elemento | Descripción |
|---|---|
| Sistema | BookStack v24.x |
| Despliegue | Docker |
| Backend | PHP / Laravel |
| Base de datos | MariaDB |
| Navegador base | Google Chrome o Microsoft Edge |
| Gestión de evidencias | GitHub Wiki, capturas de pantalla y comentarios en PR/issue |
| Tipo de ejecución | Manual funcional |

### 5.2 Datos de prueba

| Dato | Valor referencial |
|---|---|
| Usuario administrador | `admin@bookstack.test` |
| Usuario editor | `editor@bookstack.test` |
| Usuario viewer | `viewer@bookstack.test` |
| Contraseña de prueba | `Password123!` |
| Libro base | `Libro Funcional QA` |
| Capítulo base | `Capítulo Funcional QA` |
| Página base | `Página Funcional QA` |
| Estante base | `Estante Funcional QA` |
| Archivo válido | `documento-prueba.pdf` |
| Imagen válida | `imagen-prueba.png` |
| Archivo inválido | `archivo-prueba.exe` |

Los datos pueden ajustarse durante la ejecución siempre que se mantenga la intención del caso de prueba.

---

## 6. Técnicas de prueba

### 6.1 Partición de equivalencia

Se agrupan entradas válidas e inválidas para reducir redundancia sin perder cobertura. Se aplica en credenciales, formularios, búsquedas, API, comentarios, etiquetas y carga de archivos.

### 6.2 Análisis de valores límite

Se evalúan valores en los extremos de los rangos permitidos. Se aplica en longitud de textos, campos obligatorios, tamaño de archivos, cantidad de resultados, límites de entrada y datos requeridos por API.

### 6.3 Tablas de decisión

Se utilizan para validar combinaciones de permisos, roles, estados de autenticación, contenido privado y acciones permitidas o denegadas.

### 6.4 Transición de estados

Se aplica en sesiones, MFA, tokens API, borradores, publicación de páginas, revisiones, eliminación, papelera, restauración y revocación.

### 6.5 Pruebas de casos de uso

Se recorren flujos completos de usuario, como crear un libro, editar una página, subir una imagen, exportar contenido, restaurar desde papelera o consumir la API.

---

## 7. Requisitos funcionales cubiertos

| Código | Requisito funcional | Prioridad | Técnica principal | Casos diseñados |
|---|---|---|---|---:|
| RF-001 | Autenticación, sesión y recuperación de contraseña | Alta | Partición de equivalencia, valores límite y pruebas negativas | 12 |
| RF-002 | Alta de usuarios, invitaciones y confirmación de acceso | Media | Partición de equivalencia y pruebas de caso de uso | 8 |
| RF-003 | Autenticación multifactor MFA | Alta | Tabla de decisión y transición de estados | 8 |
| RF-004 | Cuenta personal y preferencias del usuario | Media | Partición de equivalencia y valores límite | 4 |
| RF-005 | Administración de usuarios | Alta | Partición de equivalencia, valores límite y casos de uso | 10 |
| RF-006 | Tokens API de usuario | Media | Partición de equivalencia y transición de estados | 4 |
| RF-007 | Roles y permisos globales | Alta | Tabla de decisión y pruebas negativas | 10 |
| RF-008 | Permisos sobre contenido | Alta | Tabla de decisión | 8 |
| RF-009 | Gestión de estantes | Media | Casos de uso, partición de equivalencia y valores límite | 10 |
| RF-010 | Gestión de libros | Alta | Valores límite, casos de uso y pruebas negativas | 14 |
| RF-011 | Gestión de capítulos | Alta | Casos de uso, valores límite y pruebas negativas | 12 |
| RF-012 | Gestión de páginas, editor y borradores | Alta | Transición de estados, valores límite y pruebas de caso de uso | 20 |
| RF-013 | Historial y revisiones de páginas | Alta | Transición de estados y casos de uso | 6 |
| RF-014 | Plantillas de páginas | Media | Casos de uso y partición de equivalencia | 4 |
| RF-015 | Adjuntos e imágenes | Alta | Valores límite, partición de equivalencia y pruebas negativas | 18 |
| RF-016 | Búsqueda, filtros y selectores | Alta | Partición de equivalencia y pruebas negativas | 10 |
| RF-017 | Comentarios, favoritos, etiquetas y seguimiento | Media | Casos de uso y partición de equivalencia | 10 |
| RF-018 | Ordenamiento, movimiento, copia y conversión de contenido | Alta | Casos de uso, transición de estados y pruebas negativas | 12 |
| RF-019 | Exportación, importación, papelera y restauración | Alta | Partición de equivalencia, transición de estados y valores límite | 22 |
| RF-020 | API REST | Alta | Partición de equivalencia, pruebas negativas y valores límite | 18 |
| **Total** |  |  |  | **220** |

---

## 8. Diseño de casos de prueba

### 8.1 RF-001 — Autenticación, sesión y recuperación de contraseña

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-001 |
| **Funcionalidad** | Autenticación y control de sesión |
| **Descripción** | Permite validar el ingreso, cierre de sesión, protección de rutas y recuperación de contraseña para usuarios registrados. |
| **Requisito asociado** | RF-001 – Autenticación, sesión y recuperación de contraseña |
| **Precondiciones** | BookStack desplegado en Docker. Existen usuarios de prueba administrador, editor y viewer. No debe existir sesión activa al iniciar los casos de login. |
| **Datos de entrada** | Credenciales válidas e inválidas, correos registrados/no registrados, formularios de login y recuperación de contraseña. |
| **Pasos generales de ejecución** | 1. Acceder al formulario de login o recuperación. <br>2. Ingresar los datos indicados en cada escenario. <br>3. Ejecutar la acción principal. <br>4. Verificar redirección, mensaje, acceso o bloqueo. |
| **Técnicas de prueba** | Partición de equivalencia, valores límite y pruebas negativas |
| **Prioridad** | Alta |


**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Partición de equivalencia | Se separan escenarios válidos e inválidos para formularios, permisos, recursos y acciones principales. |
| Análisis de valores límite | Se consideran campos vacíos, longitudes máximas, tamaños permitidos o datos fuera de rango. |
| Pruebas negativas | Se fuerzan entradas inválidas, permisos insuficientes o rutas no autorizadas para verificar control de errores. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-001 | Login con credenciales válidas de administrador | Redirigir al panel principal y mostrar sesión iniciada. | f+ |
| 2 | CPF-002 | Login con correo vacío y contraseña válida | Rechazar el envío e indicar que el correo es obligatorio. | f- |
| 3 | CPF-003 | Login con correo válido y contraseña vacía | Rechazar el envío e indicar que la contraseña es obligatoria. | f- |
| 4 | CPF-004 | Login con correo no registrado | Mostrar error de credenciales inválidas sin iniciar sesión. | f- |
| 5 | CPF-005 | Login con contraseña incorrecta | Mostrar error de credenciales inválidas sin iniciar sesión. | f- |
| 6 | CPF-006 | Login con formato de correo inválido | Rechazar el valor por formato incorrecto. | f- |
| 7 | CPF-007 | Cierre de sesión desde cuenta autenticada | Finalizar sesión y redirigir a la pantalla pública o login. | f+ |
| 8 | CPF-008 | Acceso directo a ruta protegida sin sesión | Redirigir al login o mostrar acceso no autorizado. | f- |
| 9 | CPF-009 | Login marcando opción de recordar sesión | Mantener la sesión según la configuración del sistema. | f+ |
| 10 | CPF-010 | Solicitud de recuperación con correo registrado | Aceptar la solicitud y mostrar mensaje de envío de instrucciones. | f+ |
| 11 | CPF-011 | Solicitud de recuperación con correo inválido o vacío | Rechazar la solicitud e indicar validación correspondiente. | f- |
| 12 | CPF-012 | Restablecimiento con token inválido o vencido | Impedir el cambio de contraseña y mostrar error controlado. | f- |

---

### 8.2 RF-002 — Alta de usuarios, invitaciones y confirmación de acceso

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-002 |
| **Funcionalidad** | Alta de usuarios e invitaciones |
| **Descripción** | Permite validar la incorporación de usuarios al sistema mediante creación administrativa, invitaciones y confirmación de acceso según la configuración activa de BookStack. En el entorno evaluado no se asume registro público libre desde la pantalla de login. |
| **Requisito asociado** | RF-002 – Alta de usuarios, invitaciones y confirmación de acceso |
| **Precondiciones** | Existe un administrador autenticado con acceso a Settings > Users. El login público está disponible. Las invitaciones o el registro público solo aplican si la configuración del sistema los habilita. |
| **Datos de entrada** | Nombre, correo electrónico, contraseña, roles, enlace de invitación y configuración de acceso. |
| **Pasos generales de ejecución** | 1. Ingresar al sistema como administrador. <br>2. Acceder al módulo de usuarios o usar un enlace de invitación cuando corresponda. <br>3. Completar datos según el escenario. <br>4. Guardar, confirmar o validar el rechazo. <br>5. Verificar que el usuario pueda acceder solo según el flujo configurado. |
| **Técnicas de prueba** | Partición de equivalencia y pruebas de caso de uso |
| **Prioridad** | Media |

**Nota de alcance funcional**

En el entorno revisado se considera como flujo principal la creación de usuarios desde el panel administrativo. Las rutas o funciones relacionadas con registro, invitación o confirmación pueden existir en BookStack, pero su disponibilidad depende de la configuración del sistema. Por ello, los casos no asumen que exista un registro público libre visible desde la pantalla de login.

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Partición de equivalencia | Se separan escenarios válidos e inválidos para formularios, permisos, recursos y acciones principales. |
| Casos de uso | Se recorren flujos completos desde la acción inicial hasta la verificación del resultado esperado. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-013 | Alta de usuario por administrador con datos válidos | Crear el usuario desde el panel administrativo y permitir acceso según el rol asignado. | f+ |
| 2 | CPF-014 | Alta administrativa con nombre vacío | Rechazar la creación indicando campo obligatorio. | f- |
| 3 | CPF-015 | Alta administrativa con correo duplicado | Impedir la creación e indicar que el correo ya está registrado. | f- |
| 4 | CPF-016 | Alta administrativa con formato de correo inválido | Rechazar el formulario por formato incorrecto. | f- |
| 5 | CPF-017 | Alta administrativa con contraseña inválida o incompleta | Impedir la creación e indicar error de contraseña o campo obligatorio. | f- |
| 6 | CPF-018 | Uso de invitación válida para completar acceso | Permitir completar el acceso del usuario asociado a la invitación. | f+ |
| 7 | CPF-019 | Uso de invitación vencida o inválida | Bloquear el alta y mostrar mensaje de enlace inválido o vencido. | f- |
| 8 | CPF-020 | Verificación de ausencia de registro público libre cuando está deshabilitado | No mostrar opción de registro libre desde login o impedir la creación pública de cuentas. | f- |

---

### 8.3 RF-003 — Autenticación multifactor MFA

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-003 |
| **Funcionalidad** | Autenticación multifactor |
| **Descripción** | Permite validar activación, verificación, uso de códigos y desactivación de MFA. |
| **Requisito asociado** | RF-003 – Autenticación multifactor MFA |
| **Precondiciones** | Usuario autenticado con acceso a configuración de cuenta. Aplicación de autenticación disponible para generar códigos. |
| **Datos de entrada** | Código TOTP válido, código inválido, códigos de recuperación y credenciales de usuario. |
| **Pasos generales de ejecución** | 1. Acceder a configuración de MFA. <br>2. Activar, verificar o desactivar MFA según el caso. <br>3. Iniciar sesión cuando corresponda. <br>4. Validar bloqueo o acceso. |
| **Técnicas de prueba** | Tabla de decisión y transición de estados |
| **Prioridad** | Alta |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Tabla de decisión | Se validan combinaciones de rol, permiso, estado del recurso y acción solicitada. |
| Transición de estados | Se revisan cambios entre estados como activo/inactivo, borrador/publicado, vigente/revocado o eliminado/restaurado. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-021 | Activar MFA con código de verificación válido | MFA queda activado para la cuenta. | f+ |
| 2 | CPF-022 | Activar MFA con código inválido | Rechazar activación y mantener MFA desactivado. | f- |
| 3 | CPF-023 | Login de usuario con MFA activo | Solicitar código adicional luego de credenciales válidas. | f+ |
| 4 | CPF-024 | Completar login MFA con código válido | Permitir acceso al sistema. | f+ |
| 5 | CPF-025 | Completar login MFA con código incorrecto | Mantener acceso bloqueado y mostrar error. | f- |
| 6 | CPF-026 | Usar código de recuperación válido | Permitir acceso y marcar el código como consumido. | f+ |
| 7 | CPF-027 | Reutilizar código de recuperación ya usado | Rechazar acceso por código no válido. | f- |
| 8 | CPF-028 | Desactivar MFA con autorización válida | MFA queda deshabilitado y no se solicita en el siguiente login. | f+ |

---

### 8.4 RF-004 — Cuenta personal y preferencias del usuario

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-004 |
| **Funcionalidad** | Cuenta personal |
| **Descripción** | Permite validar edición de perfil, cambio de contraseña y preferencias de usuario. |
| **Requisito asociado** | RF-004 – Cuenta personal y preferencias del usuario |
| **Precondiciones** | Usuario autenticado en BookStack con acceso a su perfil. |
| **Datos de entrada** | Nombre, correo, contraseña actual, nueva contraseña, confirmación y preferencias disponibles. |
| **Pasos generales de ejecución** | 1. Entrar a la cuenta personal. <br>2. Modificar datos o preferencias. <br>3. Guardar cambios. <br>4. Verificar persistencia o rechazo. |
| **Técnicas de prueba** | Partición de equivalencia y valores límite |
| **Prioridad** | Media |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Partición de equivalencia | Se separan escenarios válidos e inválidos para formularios, permisos, recursos y acciones principales. |
| Análisis de valores límite | Se consideran campos vacíos, longitudes máximas, tamaños permitidos o datos fuera de rango. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-029 | Actualizar nombre de perfil con dato válido | Guardar el cambio y mostrar el nuevo nombre en la cuenta. | f+ |
| 2 | CPF-030 | Actualizar perfil con correo inválido | Rechazar el cambio por formato de correo incorrecto. | f- |
| 3 | CPF-031 | Cambiar contraseña con contraseña actual y confirmación válidas | Actualizar la contraseña y permitir login con la nueva clave. | f+ |
| 4 | CPF-032 | Cambiar contraseña con confirmación diferente | Rechazar la actualización e indicar que no coincide. | f- |

---

### 8.5 RF-005 — Administración de usuarios

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-005 |
| **Funcionalidad** | Administración de usuarios |
| **Descripción** | Permite validar creación, consulta, edición, asignación de roles, eliminación de usuarios y manejo del campo External Authentication ID por parte del administrador. |
| **Requisito asociado** | RF-005 – Administración de usuarios |
| **Precondiciones** | Administrador autenticado en Settings > Users. Existen roles Admin, Editor y Viewer. |
| **Datos de entrada** | Nombre, correo, contraseña, roles, usuario existente, usuario nuevo y External Authentication ID opcional. |
| **Pasos generales de ejecución** | 1. Acceder a administración de usuarios. <br>2. Ejecutar creación, edición, búsqueda, cambio de rol o eliminación. <br>3. Guardar o confirmar. <br>4. Validar resultado en la interfaz y acceso del usuario. |
| **Técnicas de prueba** | Partición de equivalencia, valores límite y casos de uso |
| **Prioridad** | Alta |

**Nota sobre External Authentication ID**

El campo **External Authentication ID** se utiliza únicamente cuando BookStack está integrado con un sistema externo de autenticación, como SAML2, OIDC o LDAP. Si el entorno usa autenticación predeterminada por correo y contraseña, el campo puede quedar vacío y no debe bloquear la creación del usuario.

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Partición de equivalencia | Se separan escenarios válidos e inválidos para formularios, permisos, recursos y acciones principales. |
| Análisis de valores límite | Se consideran campos vacíos, longitudes máximas, tamaños permitidos o datos fuera de rango. |
| Casos de uso | Se recorren flujos completos desde la acción inicial hasta la verificación del resultado esperado. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-033 | Listar usuarios desde panel de administración | Mostrar usuarios registrados y opciones administrativas. | f+ |
| 2 | CPF-034 | Crear usuario con datos válidos, rol Editor y External Authentication ID vacío | Crear usuario y mostrarlo en la lista, permitiendo dejar vacío el identificador externo cuando se usa autenticación por correo. | f+ |
| 3 | CPF-035 | Crear usuario con nombre vacío | Rechazar creación por campo obligatorio. | f- |
| 4 | CPF-036 | Crear usuario con correo inválido | Rechazar creación por formato de correo. | f- |
| 5 | CPF-037 | Crear usuario con correo ya registrado | Impedir duplicidad de cuenta. | f- |
| 6 | CPF-038 | Asignar rol Viewer a un usuario existente | Guardar el rol y limitar acciones de edición. | f+ |
| 7 | CPF-039 | Editar nombre, correo y External Authentication ID de usuario existente | Guardar cambios y reflejar la vinculación externa cuando se use SAML2, OIDC o LDAP. | f+ |
| 8 | CPF-040 | Eliminar usuario sin contenido crítico asociado | Eliminar o desactivar la cuenta según regla del sistema. | f+ |
| 9 | CPF-041 | Intentar eliminar el último administrador | Bloquear la acción para evitar dejar el sistema sin admin. | f- |
| 10 | CPF-042 | Buscar usuario por nombre o correo | Filtrar resultados coincidentes correctamente. | f+ |

---

### 8.6 RF-006 — Tokens API de usuario

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-006 |
| **Funcionalidad** | Tokens API |
| **Descripción** | Permite validar generación, consulta y revocación de tokens API de usuario. |
| **Requisito asociado** | RF-006 – Tokens API de usuario |
| **Precondiciones** | Usuario autorizado autenticado con acceso a su configuración de tokens API. |
| **Datos de entrada** | Nombre de token, token generado, token revocado y solicitud API. |
| **Pasos generales de ejecución** | 1. Acceder a tokens API. <br>2. Crear, consultar o revocar token. <br>3. Usar token en una solicitud. <br>4. Validar acceso o rechazo. |
| **Técnicas de prueba** | Partición de equivalencia y transición de estados |
| **Prioridad** | Media |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Partición de equivalencia | Se separan escenarios válidos e inválidos para formularios, permisos, recursos y acciones principales. |
| Transición de estados | Se revisan cambios entre estados como activo/inactivo, borrador/publicado, vigente/revocado o eliminado/restaurado. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-043 | Crear token API con nombre válido | Generar token y mostrarlo una sola vez. | f+ |
| 2 | CPF-044 | Crear token API con nombre vacío | Rechazar creación por campo obligatorio. | f- |
| 3 | CPF-045 | Consultar lista de tokens existentes | Mostrar tokens registrados sin exponer secreto completo. | f+ |
| 4 | CPF-046 | Revocar token activo y usarlo luego en API | Revocar token y rechazar solicitudes posteriores. | f- |

---

### 8.7 RF-007 — Roles y permisos globales

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-007 |
| **Funcionalidad** | Roles y permisos globales |
| **Descripción** | Permite validar gestión de roles, asignación de permisos y restricciones globales de acceso. |
| **Requisito asociado** | RF-007 – Roles y permisos globales |
| **Precondiciones** | Administrador autenticado con acceso a Settings > Roles. Usuarios de prueba con roles Admin, Editor y Viewer. |
| **Datos de entrada** | Nombre de rol, conjunto de permisos, usuario asignado y rutas restringidas. |
| **Pasos generales de ejecución** | 1. Acceder a roles. <br>2. Crear, editar o eliminar rol según escenario. <br>3. Asignar permisos. <br>4. Probar acceso con usuario correspondiente. |
| **Técnicas de prueba** | Tabla de decisión y pruebas negativas |
| **Prioridad** | Alta |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Tabla de decisión | Se validan combinaciones de rol, permiso, estado del recurso y acción solicitada. |
| Pruebas negativas | Se fuerzan entradas inválidas, permisos insuficientes o rutas no autorizadas para verificar control de errores. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-047 | Crear rol personalizado con permisos de lectura | Crear rol y mostrarlo en la lista. | f+ |
| 2 | CPF-048 | Crear rol con nombre vacío | Rechazar el formulario por campo obligatorio. | f- |
| 3 | CPF-049 | Crear rol con nombre duplicado | Impedir duplicidad de rol. | f- |
| 4 | CPF-050 | Editar permisos de un rol existente | Guardar cambios y aplicar permisos actualizados. | f+ |
| 5 | CPF-051 | Eliminar rol personalizado sin usuarios asociados | Eliminar rol correctamente. | f+ |
| 6 | CPF-052 | Intentar eliminar rol crítico del sistema | Bloquear eliminación o mostrar advertencia. | f- |
| 7 | CPF-053 | Asignar permiso global de creación de contenido | Permitir al usuario crear contenido autorizado. | f+ |
| 8 | CPF-054 | Usuario Viewer intenta acceder a Settings | Denegar acceso al panel administrativo. | f- |
| 9 | CPF-055 | Usuario Editor accede a funciones de edición permitidas | Mostrar opciones de edición en contenido autorizado. | f+ |
| 10 | CPF-056 | Usuario sin permiso accede directo a ruta restringida | Retornar 403 o redirigir con acceso denegado. | f- |

---

### 8.8 RF-008 — Permisos sobre contenido

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-008 |
| **Funcionalidad** | Permisos sobre contenido |
| **Descripción** | Permite validar permisos heredados y permisos explícitos en estantes, libros, capítulos y páginas. |
| **Requisito asociado** | RF-008 – Permisos sobre contenido |
| **Precondiciones** | Existen libros, capítulos y páginas con permisos públicos, privados y restringidos. Usuarios Admin, Editor y Viewer disponibles. |
| **Datos de entrada** | Configuración de permisos View/Create/Edit/Delete, usuario autenticado y URL directa al contenido. |
| **Pasos generales de ejecución** | 1. Configurar permisos sobre contenido. <br>2. Acceder con usuarios de distintos roles. <br>3. Intentar vista, edición o acceso directo. <br>4. Verificar permiso concedido o denegado. |
| **Técnicas de prueba** | Tabla de decisión |
| **Prioridad** | Alta |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Tabla de decisión | Se validan combinaciones de rol, permiso, estado del recurso y acción solicitada. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-057 | Contenido público visible para usuario autorizado | Mostrar contenido en listado y vista detalle. | f+ |
| 2 | CPF-058 | Contenido privado oculto para usuario sin permiso | No mostrar contenido en listados ni búsqueda. | f- |
| 3 | CPF-059 | Acceso directo por URL a contenido restringido | Denegar acceso con 403 o mensaje equivalente. | f- |
| 4 | CPF-060 | Permiso heredado desde libro hacia capítulo | Aplicar la misma restricción en el capítulo. | f+ |
| 5 | CPF-061 | Permiso específico de capítulo sobrescribe herencia | Aplicar permiso directo sobre el heredado. | f+ |
| 6 | CPF-062 | Página con permiso directo de solo lectura | Permitir ver pero ocultar edición. | f+ |
| 7 | CPF-063 | Editor intenta editar página con permiso denegado | Bloquear edición y acceso directo al formulario. | f- |
| 8 | CPF-064 | Administrador accede a contenido restringido | Permitir acceso completo por privilegio administrativo. | f+ |

---

### 8.9 RF-009 — Gestión de estantes

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-009 |
| **Funcionalidad** | Gestión de estantes |
| **Descripción** | Permite validar creación, edición, asociación de libros, ordenamiento y eliminación de estantes. |
| **Requisito asociado** | RF-009 – Gestión de estantes |
| **Precondiciones** | Administrador o editor autorizado autenticado. Existen libros disponibles para asociar. |
| **Datos de entrada** | Nombre de estante, descripción, imagen, libros asociados y permisos del usuario. |
| **Pasos generales de ejecución** | 1. Acceder a Shelves. <br>2. Crear, editar, asociar libros, ordenar o eliminar. <br>3. Guardar cambios. <br>4. Verificar estructura visible. |
| **Técnicas de prueba** | Casos de uso, partición de equivalencia y valores límite |
| **Prioridad** | Media |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Partición de equivalencia | Se separan escenarios válidos e inválidos para formularios, permisos, recursos y acciones principales. |
| Análisis de valores límite | Se consideran campos vacíos, longitudes máximas, tamaños permitidos o datos fuera de rango. |
| Casos de uso | Se recorren flujos completos desde la acción inicial hasta la verificación del resultado esperado. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-065 | Crear estante con nombre y descripción válidos | Crear estante y mostrarlo en el listado. | f+ |
| 2 | CPF-066 | Crear estante con nombre vacío | Rechazar por campo obligatorio. | f- |
| 3 | CPF-067 | Crear estante con nombre largo dentro del límite | Aceptar y guardar el estante. | f+ |
| 4 | CPF-068 | Editar descripción e imagen del estante | Guardar cambios y mostrarlos en detalle. | f+ |
| 5 | CPF-069 | Asociar libro existente al estante | Mostrar libro dentro del estante. | f+ |
| 6 | CPF-070 | Quitar libro asociado del estante | Retirar relación sin eliminar el libro. | f+ |
| 7 | CPF-071 | Reordenar libros dentro del estante | Persistir el nuevo orden. | f+ |
| 8 | CPF-072 | Eliminar estante con confirmación | Eliminar estante sin borrar indebidamente libros asociados. | f+ |
| 9 | CPF-073 | Usuario Viewer intenta editar estante | Ocultar o denegar acciones de edición. | f- |
| 10 | CPF-074 | Acceso directo a edición de estante sin permiso | Retornar 403 o acceso denegado. | f- |

---

### 8.10 RF-010 — Gestión de libros

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-010 |
| **Funcionalidad** | Gestión de libros |
| **Descripción** | Permite validar creación, edición, copia, movimiento, ordenamiento, imagen y eliminación de libros. |
| **Requisito asociado** | RF-010 – Gestión de libros |
| **Precondiciones** | Usuario autorizado autenticado. Existen estantes, capítulos y páginas de prueba. |
| **Datos de entrada** | Título, descripción, imagen de portada, ubicación, permisos y confirmaciones. |
| **Pasos generales de ejecución** | 1. Acceder a Books. <br>2. Crear, editar, copiar, mover, ordenar o eliminar libro. <br>3. Confirmar acción. <br>4. Verificar persistencia y permisos. |
| **Técnicas de prueba** | Valores límite, casos de uso y pruebas negativas |
| **Prioridad** | Alta |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Análisis de valores límite | Se consideran campos vacíos, longitudes máximas, tamaños permitidos o datos fuera de rango. |
| Casos de uso | Se recorren flujos completos desde la acción inicial hasta la verificación del resultado esperado. |
| Pruebas negativas | Se fuerzan entradas inválidas, permisos insuficientes o rutas no autorizadas para verificar control de errores. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-075 | Crear libro con título y descripción válidos | Crear libro y mostrarlo en Books. | f+ |
| 2 | CPF-076 | Crear libro con título vacío | Rechazar por campo obligatorio. | f- |
| 3 | CPF-077 | Crear libro con título en límite máximo permitido | Aceptar el valor si cumple el límite. | f+ |
| 4 | CPF-078 | Editar descripción de libro existente | Guardar y mostrar descripción actualizada. | f+ |
| 5 | CPF-079 | Crear libro con título repetido | Generar identificador único sin colisionar. | f+ |
| 6 | CPF-080 | Subir imagen de portada válida | Mostrar portada en vista del libro. | f+ |
| 7 | CPF-081 | Quitar imagen de portada | Eliminar relación visual y usar vista por defecto. | f+ |
| 8 | CPF-082 | Copiar libro con capítulos y páginas | Crear copia conservando estructura esperada. | f+ |
| 9 | CPF-083 | Mover libro hacia un estante | Mostrar libro en el estante destino. | f+ |
| 10 | CPF-084 | Ordenar contenido interno del libro | Guardar nuevo orden de capítulos y páginas. | f+ |
| 11 | CPF-085 | Eliminar libro con confirmación | Enviar a papelera o eliminar según regla configurada. | f+ |
| 12 | CPF-086 | Cancelar eliminación de libro | Mantener libro sin cambios. | f+ |
| 13 | CPF-087 | Usuario Viewer intenta crear libro | Ocultar opción o denegar acceso. | f- |
| 14 | CPF-088 | Libro restringido no visible para usuario sin permiso | Ocultar del listado y denegar URL directa. | f- |

---

### 8.11 RF-011 — Gestión de capítulos

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-011 |
| **Funcionalidad** | Gestión de capítulos |
| **Descripción** | Permite validar creación, edición, movimiento, copia, ordenamiento y eliminación de capítulos. |
| **Requisito asociado** | RF-011 – Gestión de capítulos |
| **Precondiciones** | Existe un libro editable. Usuario con permisos de edición autenticado. |
| **Datos de entrada** | Nombre de capítulo, descripción, libro origen/destino y permisos. |
| **Pasos generales de ejecución** | 1. Acceder a un libro. <br>2. Crear, editar, mover, copiar, ordenar o eliminar capítulo. <br>3. Guardar o confirmar. <br>4. Verificar ubicación y permisos. |
| **Técnicas de prueba** | Casos de uso, valores límite y pruebas negativas |
| **Prioridad** | Alta |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Análisis de valores límite | Se consideran campos vacíos, longitudes máximas, tamaños permitidos o datos fuera de rango. |
| Casos de uso | Se recorren flujos completos desde la acción inicial hasta la verificación del resultado esperado. |
| Pruebas negativas | Se fuerzan entradas inválidas, permisos insuficientes o rutas no autorizadas para verificar control de errores. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-089 | Crear capítulo dentro de libro válido | Crear capítulo y mostrarlo en el índice del libro. | f+ |
| 2 | CPF-090 | Crear capítulo con nombre vacío | Rechazar por campo obligatorio. | f- |
| 3 | CPF-091 | Crear capítulo con nombre largo dentro del límite | Aceptar y guardar capítulo. | f+ |
| 4 | CPF-092 | Editar descripción de capítulo | Guardar cambios correctamente. | f+ |
| 5 | CPF-093 | Mover capítulo a otro libro autorizado | Mostrar capítulo en libro destino. | f+ |
| 6 | CPF-094 | Copiar capítulo con páginas asociadas | Crear copia con estructura esperada. | f+ |
| 7 | CPF-095 | Reordenar páginas dentro de capítulo | Persistir nuevo orden. | f+ |
| 8 | CPF-096 | Eliminar capítulo con confirmación | Eliminar o enviar a papelera junto con contenido según regla. | f+ |
| 9 | CPF-097 | Cancelar eliminación de capítulo | Mantener capítulo activo. | f+ |
| 10 | CPF-098 | Usuario con solo lectura visualiza capítulo | Permitir vista sin opciones de edición. | f+ |
| 11 | CPF-099 | Usuario sin permiso intenta editar capítulo | Denegar edición. | f- |
| 12 | CPF-100 | Acceso directo a capítulo restringido | Denegar acceso si no tiene permiso de vista. | f- |

---

### 8.12 RF-012 — Gestión de páginas, editor y borradores

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-012 |
| **Funcionalidad** | Páginas, editor y borradores |
| **Descripción** | Permite validar creación, edición, autoguardado, borradores, publicación, cancelación, bloqueo y eliminación de páginas. |
| **Requisito asociado** | RF-012 – Gestión de páginas, editor y borradores |
| **Precondiciones** | Existe libro o capítulo editable. Usuario Editor o Admin autenticado. |
| **Datos de entrada** | Título, contenido, editor, borrador, versión publicada y permisos. |
| **Pasos generales de ejecución** | 1. Abrir editor de página. <br>2. Crear, editar, guardar, publicar o cancelar según el caso. <br>3. Verificar estado de borrador/publicación. <br>4. Validar permisos y contenido. |
| **Técnicas de prueba** | Transición de estados, valores límite y pruebas de caso de uso |
| **Prioridad** | Alta |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Análisis de valores límite | Se consideran campos vacíos, longitudes máximas, tamaños permitidos o datos fuera de rango. |
| Transición de estados | Se revisan cambios entre estados como activo/inactivo, borrador/publicado, vigente/revocado o eliminado/restaurado. |
| Casos de uso | Se recorren flujos completos desde la acción inicial hasta la verificación del resultado esperado. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-101 | Crear página en libro con título y contenido válidos | Guardar página y mostrarla en el libro. | f+ |
| 2 | CPF-102 | Crear página con título vacío | Rechazar o impedir publicación por campo obligatorio. | f- |
| 3 | CPF-103 | Crear página con contenido vacío | Aplicar regla del sistema y mostrar validación si corresponde. | f- |
| 4 | CPF-104 | Editar contenido de página publicada | Guardar cambios y reflejarlos en la vista. | f+ |
| 5 | CPF-105 | Guardar contenido con formato Markdown válido | Renderizar formato correctamente en la página. | f+ |
| 6 | CPF-106 | Guardar contenido desde editor visual | Mantener estructura visual después de publicar. | f+ |
| 7 | CPF-107 | Guardar borrador sin publicar | Conservar borrador sin afectar versión publicada. | f+ |
| 8 | CPF-108 | Publicar borrador existente | Actualizar versión visible con contenido del borrador. | f+ |
| 9 | CPF-109 | Recuperar borrador al volver al editor | Mostrar contenido guardado previamente. | f+ |
| 10 | CPF-110 | Cancelar edición sin publicar | Mantener la versión publicada anterior. | f+ |
| 11 | CPF-111 | Editar página abierta simultáneamente por otro usuario | Mostrar advertencia o control de edición concurrente. | f- |
| 12 | CPF-112 | Liberar bloqueo de edición al salir correctamente | Permitir edición posterior por otro usuario autorizado. | f+ |
| 13 | CPF-113 | Autoguardado durante edición prolongada | Conservar cambios temporales como borrador. | f+ |
| 14 | CPF-114 | Eliminar página con confirmación | Enviar página a papelera o eliminar según regla. | f+ |
| 15 | CPF-115 | Usuario Viewer intenta editar página | Ocultar botón de edición y denegar URL directa. | f- |
| 16 | CPF-116 | Crear página dentro de capítulo autorizado | Guardar página en la ubicación seleccionada. | f+ |
| 17 | CPF-117 | Crear página en raíz de libro autorizado | Mostrar página en índice del libro. | f+ |
| 18 | CPF-118 | Título con caracteres especiales | Normalizar identificador y guardar título visible. | f+ |
| 19 | CPF-119 | Título por encima del límite permitido | Rechazar o truncar según validación esperada. | f- |
| 20 | CPF-120 | Contenido con script HTML potencialmente peligroso | Sanitizar o bloquear contenido para evitar ejecución no autorizada. | f- |

---

### 8.13 RF-013 — Historial y revisiones de páginas

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-013 |
| **Funcionalidad** | Revisiones de páginas |
| **Descripción** | Permite validar generación, consulta, comparación y restauración de revisiones de página. |
| **Requisito asociado** | RF-013 – Historial y revisiones de páginas |
| **Precondiciones** | Existe una página con al menos dos ediciones publicadas. Usuario con permiso de edición autenticado. |
| **Datos de entrada** | Versiones de página, contenido anterior, contenido actual y usuario modificador. |
| **Pasos generales de ejecución** | 1. Abrir página con historial. <br>2. Acceder a revisiones. <br>3. Ver, comparar o restaurar. <br>4. Verificar contenido y permisos. |
| **Técnicas de prueba** | Transición de estados y casos de uso |
| **Prioridad** | Alta |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Transición de estados | Se revisan cambios entre estados como activo/inactivo, borrador/publicado, vigente/revocado o eliminado/restaurado. |
| Casos de uso | Se recorren flujos completos desde la acción inicial hasta la verificación del resultado esperado. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-121 | Generar revisión al editar una página | Crear registro histórico con fecha y usuario. | f+ |
| 2 | CPF-122 | Listar historial de revisiones | Mostrar versiones disponibles ordenadas. | f+ |
| 3 | CPF-123 | Visualizar contenido de una revisión anterior | Mostrar la versión seleccionada sin modificar actual. | f+ |
| 4 | CPF-124 | Comparar revisión anterior con actual | Mostrar diferencias entre versiones. | f+ |
| 5 | CPF-125 | Restaurar revisión anterior | Reemplazar contenido actual por versión restaurada. | f+ |
| 6 | CPF-126 | Usuario sin permiso intenta restaurar revisión | Denegar acción de restauración. | f- |

---

### 8.14 RF-014 — Plantillas de páginas

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-014 |
| **Funcionalidad** | Plantillas de páginas |
| **Descripción** | Permite validar creación, edición, aplicación y eliminación de plantillas de página. |
| **Requisito asociado** | RF-014 – Plantillas de páginas |
| **Precondiciones** | Usuario autorizado autenticado. Función de plantillas disponible. |
| **Datos de entrada** | Nombre de plantilla, contenido de plantilla y página nueva. |
| **Pasos generales de ejecución** | 1. Acceder a plantillas. <br>2. Crear, editar, aplicar o eliminar plantilla. <br>3. Verificar disponibilidad y contenido insertado. |
| **Técnicas de prueba** | Casos de uso y partición de equivalencia |
| **Prioridad** | Media |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Partición de equivalencia | Se separan escenarios válidos e inválidos para formularios, permisos, recursos y acciones principales. |
| Casos de uso | Se recorren flujos completos desde la acción inicial hasta la verificación del resultado esperado. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-127 | Crear plantilla con nombre y contenido válidos | Guardar plantilla y mostrarla como disponible. | f+ |
| 2 | CPF-128 | Aplicar plantilla al crear página | Insertar contenido base en el editor. | f+ |
| 3 | CPF-129 | Editar contenido de plantilla existente | Guardar cambios y usarlos en nuevas páginas. | f+ |
| 4 | CPF-130 | Eliminar plantilla permitida | Retirar plantilla de la lista sin afectar páginas ya creadas. | f+ |

---

### 8.15 RF-015 — Adjuntos e imágenes

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-015 |
| **Funcionalidad** | Adjuntos e imágenes |
| **Descripción** | Permite validar carga, descarga, inserción, consulta y eliminación de archivos adjuntos e imágenes. |
| **Requisito asociado** | RF-015 – Adjuntos e imágenes |
| **Precondiciones** | Existe una página editable. Usuario con permiso de edición autenticado. Configuración de subida de archivos activa. |
| **Datos de entrada** | Archivos PNG, JPG, PDF, archivo no permitido, archivo vacío y archivo sobre límite de tamaño. |
| **Pasos generales de ejecución** | 1. Abrir una página editable. <br>2. Usar gestor de adjuntos o imágenes. <br>3. Subir, insertar, descargar o eliminar. <br>4. Verificar resultado o error. |
| **Técnicas de prueba** | Valores límite, partición de equivalencia y pruebas negativas |
| **Prioridad** | Alta |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Partición de equivalencia | Se separan escenarios válidos e inválidos para formularios, permisos, recursos y acciones principales. |
| Análisis de valores límite | Se consideran campos vacíos, longitudes máximas, tamaños permitidos o datos fuera de rango. |
| Pruebas negativas | Se fuerzan entradas inválidas, permisos insuficientes o rutas no autorizadas para verificar control de errores. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-131 | Subir adjunto PDF válido a una página | Adjuntar archivo y mostrarlo en la lista. | f+ |
| 2 | CPF-132 | Intentar subir adjunto sin seleccionar archivo | Rechazar acción e indicar archivo obligatorio. | f- |
| 3 | CPF-133 | Subir archivo con extensión no permitida | Bloquear subida por tipo inválido. | f- |
| 4 | CPF-134 | Subir archivo dentro del tamaño máximo permitido | Aceptar carga y permitir descarga. | f+ |
| 5 | CPF-135 | Subir archivo por encima del tamaño máximo | Rechazar carga por límite excedido. | f- |
| 6 | CPF-136 | Descargar adjunto con usuario autorizado | Iniciar descarga del archivo correcto. | f+ |
| 7 | CPF-137 | Eliminar adjunto con permiso de edición | Retirar archivo de la página. | f+ |
| 8 | CPF-138 | Viewer intenta eliminar adjunto | Denegar acción de eliminación. | f- |
| 9 | CPF-139 | Subir imagen PNG válida | Cargar imagen y mostrar miniatura. | f+ |
| 10 | CPF-140 | Subir archivo no imagen desde gestor de imágenes | Rechazar por tipo de archivo inválido. | f- |
| 11 | CPF-141 | Insertar imagen subida en el editor | Mostrar imagen dentro del contenido de página. | f+ |
| 12 | CPF-142 | Buscar imagen en galería | Mostrar coincidencias por nombre o metadatos. | f+ |
| 13 | CPF-143 | Eliminar imagen no utilizada | Retirar imagen de la galería según permisos. | f+ |
| 14 | CPF-144 | Acceso directo a imagen restringida sin permiso | Denegar o bloquear visualización según control de acceso. | f- |
| 15 | CPF-145 | Subir imagen con nombre duplicado | Guardar archivo sin colisionar con imagen existente. | f+ |
| 16 | CPF-146 | Subir imagen vacía o corrupta | Rechazar archivo por contenido inválido. | f- |
| 17 | CPF-147 | Insertar imagen y cancelar edición | No publicar referencia si los cambios no se guardan. | f- |
| 18 | CPF-148 | Ver adjuntos en página solo lectura | Permitir descarga si tiene permiso de vista. | f+ |

---

### 8.16 RF-016 — Búsqueda, filtros y selectores

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-016 |
| **Funcionalidad** | Búsqueda y selectores |
| **Descripción** | Permite validar búsqueda global, filtros, resultados vacíos, permisos y selectores de contenido. |
| **Requisito asociado** | RF-016 – Búsqueda, filtros y selectores |
| **Precondiciones** | Existen estantes, libros, capítulos y páginas con contenido indexado. Algunos contenidos están restringidos. |
| **Datos de entrada** | Términos exactos, parciales, inexistentes, caracteres especiales, filtros y usuario con diferentes permisos. |
| **Pasos generales de ejecución** | 1. Ejecutar búsqueda global o usar selector. <br>2. Aplicar término, filtro o tipo de contenido. <br>3. Verificar resultados y restricciones de permisos. |
| **Técnicas de prueba** | Partición de equivalencia y pruebas negativas |
| **Prioridad** | Alta |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Partición de equivalencia | Se separan escenarios válidos e inválidos para formularios, permisos, recursos y acciones principales. |
| Pruebas negativas | Se fuerzan entradas inválidas, permisos insuficientes o rutas no autorizadas para verificar control de errores. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-149 | Buscar término exacto presente en una página | Mostrar página coincidente en resultados. | f+ |
| 2 | CPF-150 | Buscar término parcial | Mostrar resultados relacionados. | f+ |
| 3 | CPF-151 | Buscar término inexistente | Mostrar estado sin resultados. | f- |
| 4 | CPF-152 | Buscar con caracteres especiales | Procesar sin error y mostrar coincidencias válidas o vacío. | f- |
| 5 | CPF-153 | Filtrar búsqueda por tipo página | Mostrar solo páginas coincidentes. | f+ |
| 6 | CPF-154 | Filtrar búsqueda por etiquetas | Mostrar contenido asociado a la etiqueta. | f+ |
| 7 | CPF-155 | Buscar contenido privado con usuario sin permiso | No mostrar contenido restringido. | f- |
| 8 | CPF-156 | Usar selector de página para mover contenido | Mostrar destinos autorizados. | f+ |
| 9 | CPF-157 | Autocompletado de búsqueda con término válido | Sugerir elementos coincidentes. | f+ |
| 10 | CPF-158 | Paginación de resultados numerosos | Permitir navegar resultados sin duplicidades visibles. | f+ |

---

### 8.17 RF-017 — Comentarios, favoritos, etiquetas y seguimiento

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-017 |
| **Funcionalidad** | Interacción con contenido |
| **Descripción** | Permite validar comentarios, favoritos, etiquetas y seguimiento de contenido. |
| **Requisito asociado** | RF-017 – Comentarios, favoritos, etiquetas y seguimiento |
| **Precondiciones** | Existe página visible para el usuario. Usuarios con permisos distintos autenticados. |
| **Datos de entrada** | Texto de comentario, etiquetas, contenido favorito y configuración de seguimiento. |
| **Pasos generales de ejecución** | 1. Abrir contenido autorizado. <br>2. Agregar comentario, favorito, etiqueta o seguimiento. <br>3. Editar o retirar según el caso. <br>4. Verificar persistencia. |
| **Técnicas de prueba** | Casos de uso y partición de equivalencia |
| **Prioridad** | Media |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Partición de equivalencia | Se separan escenarios válidos e inválidos para formularios, permisos, recursos y acciones principales. |
| Casos de uso | Se recorren flujos completos desde la acción inicial hasta la verificación del resultado esperado. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-159 | Crear comentario válido en una página | Publicar comentario y mostrarlo en la página. | f+ |
| 2 | CPF-160 | Crear comentario vacío | Rechazar publicación por contenido obligatorio. | f- |
| 3 | CPF-161 | Editar comentario propio | Guardar cambios del comentario. | f+ |
| 4 | CPF-162 | Eliminar comentario propio | Retirar comentario de la página. | f+ |
| 5 | CPF-163 | Administrador elimina comentario de otro usuario | Eliminar comentario con privilegio administrativo. | f+ |
| 6 | CPF-164 | Usuario sin permiso intenta comentar | Denegar formulario o publicación. | f- |
| 7 | CPF-165 | Marcar página como favorita | Agregar página a favoritos del usuario. | f+ |
| 8 | CPF-166 | Quitar página de favoritos | Retirar página de favoritos. | f+ |
| 9 | CPF-167 | Agregar etiqueta válida a contenido | Guardar etiqueta y permitir filtrado posterior. | f+ |
| 10 | CPF-168 | Seguir y dejar de seguir una página | Actualizar estado de seguimiento correctamente. | f+ |

---

### 8.18 RF-018 — Ordenamiento, movimiento, copia y conversión de contenido

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-018 |
| **Funcionalidad** | Reorganización de contenido |
| **Descripción** | Permite validar reordenamiento, movimiento, copia y conversión de elementos documentales. |
| **Requisito asociado** | RF-018 – Ordenamiento, movimiento, copia y conversión de contenido |
| **Precondiciones** | Existen libros, capítulos y páginas con permisos de edición. Usuario autorizado autenticado. |
| **Datos de entrada** | Elemento origen, destino válido, destino no autorizado, orden numérico y confirmaciones. |
| **Pasos generales de ejecución** | 1. Abrir herramientas de organización. <br>2. Seleccionar elemento origen y destino. <br>3. Ejecutar mover, copiar, ordenar o convertir. <br>4. Verificar estructura final. |
| **Técnicas de prueba** | Casos de uso, transición de estados y pruebas negativas |
| **Prioridad** | Alta |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Transición de estados | Se revisan cambios entre estados como activo/inactivo, borrador/publicado, vigente/revocado o eliminado/restaurado. |
| Casos de uso | Se recorren flujos completos desde la acción inicial hasta la verificación del resultado esperado. |
| Pruebas negativas | Se fuerzan entradas inválidas, permisos insuficientes o rutas no autorizadas para verificar control de errores. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-169 | Reordenar capítulos y páginas dentro de un libro | Persistir nuevo orden en el índice. | f+ |
| 2 | CPF-170 | Enviar orden inválido o incompleto | Rechazar o conservar orden anterior. | f- |
| 3 | CPF-171 | Mover página hacia un capítulo autorizado | Mostrar página en nuevo capítulo. | f+ |
| 4 | CPF-172 | Mover página hacia raíz de libro autorizado | Mostrar página en índice principal del libro. | f+ |
| 5 | CPF-173 | Mover capítulo hacia otro libro autorizado | Mostrar capítulo en libro destino. | f+ |
| 6 | CPF-174 | Copiar página manteniendo original | Crear copia sin modificar la página origen. | f+ |
| 7 | CPF-175 | Copiar capítulo con páginas internas | Crear capítulo copia con páginas asociadas. | f+ |
| 8 | CPF-176 | Copiar libro completo | Duplicar estructura con identificadores únicos. | f+ |
| 9 | CPF-177 | Verificar slug único luego de copiar contenido | Evitar colisiones en rutas amigables. | f+ |
| 10 | CPF-178 | Convertir página en capítulo cuando aplique | Reorganizar contenido según regla del sistema. | f+ |
| 11 | CPF-179 | Mover contenido a destino sin permiso | Denegar acción y mantener ubicación original. | f- |
| 12 | CPF-180 | Mover elemento hacia la misma ubicación | No generar duplicados ni errores visibles. | f+ |

---

### 8.19 RF-019 — Exportación, importación, papelera y restauración

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-019 |
| **Funcionalidad** | Exportación, importación y papelera |
| **Descripción** | Permite validar exportaciones, importaciones, eliminación, papelera, restauración y eliminación definitiva. |
| **Requisito asociado** | RF-019 – Exportación, importación, papelera y restauración |
| **Precondiciones** | Existen contenidos con permisos variados. Usuario autorizado autenticado. Funciones de exportación/importación disponibles. |
| **Datos de entrada** | Página, capítulo, libro, formatos PDF/HTML/Markdown/Text, archivo de importación válido e inválido. |
| **Pasos generales de ejecución** | 1. Abrir contenido o panel correspondiente. <br>2. Exportar, importar, eliminar, restaurar o eliminar definitivamente. <br>3. Verificar archivo generado, estado o ubicación. |
| **Técnicas de prueba** | Partición de equivalencia, transición de estados y valores límite |
| **Prioridad** | Alta |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Partición de equivalencia | Se separan escenarios válidos e inválidos para formularios, permisos, recursos y acciones principales. |
| Análisis de valores límite | Se consideran campos vacíos, longitudes máximas, tamaños permitidos o datos fuera de rango. |
| Transición de estados | Se revisan cambios entre estados como activo/inactivo, borrador/publicado, vigente/revocado o eliminado/restaurado. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-181 | Exportar página en PDF | Generar archivo PDF descargable con contenido de la página. | f+ |
| 2 | CPF-182 | Exportar página en HTML | Generar archivo HTML con estructura esperada. | f+ |
| 3 | CPF-183 | Exportar página en Markdown | Generar archivo Markdown con contenido textual. | f+ |
| 4 | CPF-184 | Exportar página en texto plano | Generar archivo de texto legible. | f+ |
| 5 | CPF-185 | Exportar capítulo completo | Generar archivo con páginas incluidas según formato. | f+ |
| 6 | CPF-186 | Exportar libro completo | Generar exportación con estructura del libro. | f+ |
| 7 | CPF-187 | Usuario sin permiso intenta exportar contenido privado | Denegar exportación del recurso restringido. | f- |
| 8 | CPF-188 | Exportar recurso inexistente | Retornar error controlado o 404. | f- |
| 9 | CPF-189 | Importar archivo válido de BookStack | Crear contenido importado en ubicación seleccionada. | f+ |
| 10 | CPF-190 | Importar archivo con formato no soportado | Rechazar importación e indicar formato inválido. | f- |
| 11 | CPF-191 | Importar sin seleccionar archivo | Rechazar por archivo obligatorio. | f- |
| 12 | CPF-192 | Importar archivo que excede tamaño permitido | Rechazar por límite de tamaño. | f- |
| 13 | CPF-193 | Eliminar página y enviarla a papelera | Mover página a papelera y ocultarla del índice normal. | f+ |
| 14 | CPF-194 | Eliminar capítulo y enviarlo a papelera | Mover capítulo y contenido asociado según regla. | f+ |
| 15 | CPF-195 | Eliminar libro y enviarlo a papelera | Mover libro a papelera con su estructura. | f+ |
| 16 | CPF-196 | Consultar papelera como administrador | Mostrar elementos eliminados. | f+ |
| 17 | CPF-197 | Restaurar página desde papelera | Volver a mostrar página en ubicación válida. | f+ |
| 18 | CPF-198 | Restaurar libro desde papelera | Restaurar estructura del libro. | f+ |
| 19 | CPF-199 | Eliminar definitivamente una página | Retirar elemento sin opción normal de restauración. | f+ |
| 20 | CPF-200 | Usuario sin permiso intenta restaurar contenido | Denegar acción. | f- |
| 21 | CPF-201 | Restaurar contenido cuyo padre fue eliminado | Aplicar ubicación válida o mostrar advertencia controlada. | f- |
| 22 | CPF-202 | Vaciar papelera o eliminar lote autorizado | Eliminar elementos seleccionados según permisos. | f+ |

---

### 8.20 RF-020 — API REST

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-020 |
| **Funcionalidad** | API REST |
| **Descripción** | Permite validar autenticación, respuestas JSON, operaciones CRUD, permisos, errores y consistencia de la API. |
| **Requisito asociado** | RF-020 – API REST |
| **Precondiciones** | BookStack desplegado. Token API válido generado. Existen recursos de prueba y usuarios con roles distintos. |
| **Datos de entrada** | Token válido, token inválido, JSON válido, JSON incompleto, IDs existentes/no existentes y métodos HTTP. |
| **Pasos generales de ejecución** | 1. Preparar solicitud API con método y token. <br>2. Enviar petición al endpoint correspondiente. <br>3. Verificar código HTTP, respuesta JSON y cambios en el sistema. |
| **Técnicas de prueba** | Partición de equivalencia, pruebas negativas y valores límite |
| **Prioridad** | Alta |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Partición de equivalencia | Se separan escenarios válidos e inválidos para formularios, permisos, recursos y acciones principales. |
| Análisis de valores límite | Se consideran campos vacíos, longitudes máximas, tamaños permitidos o datos fuera de rango. |
| Pruebas negativas | Se fuerzan entradas inválidas, permisos insuficientes o rutas no autorizadas para verificar control de errores. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-203 | Consultar libros mediante API con token válido | Retornar 200 y lista JSON de libros autorizados. | f+ |
| 2 | CPF-204 | Consultar API sin token | Retornar 401 no autenticado. | f- |
| 3 | CPF-205 | Consultar API con token inválido | Retornar 401 o error de autenticación. | f- |
| 4 | CPF-206 | Crear libro por API con JSON válido | Crear recurso y retornar respuesta JSON de éxito. | f+ |
| 5 | CPF-207 | Crear libro por API sin campo obligatorio | Retornar error de validación 422 o equivalente. | f- |
| 6 | CPF-208 | Consultar recurso inexistente por API | Retornar 404 sin error interno. | f- |
| 7 | CPF-209 | Actualizar libro por API con datos válidos | Modificar recurso y retornar datos actualizados. | f+ |
| 8 | CPF-210 | Eliminar libro por API con permiso válido | Eliminar recurso y retornar 204 o respuesta esperada. | f+ |
| 9 | CPF-211 | Usuario Viewer intenta eliminar por API | Retornar 403 por permisos insuficientes. | f- |
| 10 | CPF-212 | Listar páginas por API respetando permisos | No incluir páginas privadas no autorizadas. | f+ |
| 11 | CPF-213 | Crear página por API en libro autorizado | Crear página y mostrarla en interfaz web. | f+ |
| 12 | CPF-214 | Actualizar página por API con título vacío | Retornar error de validación. | f- |
| 13 | CPF-215 | Enviar JSON mal formado | Retornar error controlado sin excepción 500. | f- |
| 14 | CPF-216 | Verificar formato JSON de respuesta exitosa | Retornar cabecera y estructura JSON esperada. | f+ |
| 15 | CPF-217 | Paginar resultados de API | Retornar metadatos o enlaces de paginación según implementación. | f+ |
| 16 | CPF-218 | Usar token revocado | Rechazar solicitud como no autorizada. | f- |
| 17 | CPF-219 | Usar método HTTP no permitido | Retornar 405 o respuesta controlada. | f- |
| 18 | CPF-220 | Crear adjunto o recurso relacionado por API cuando aplique | Registrar recurso y asociarlo correctamente al contenido. | f+ |

---

## 9. Matriz de trazabilidad

| RF | Casos de prueba asociados | Técnica aplicada | Casos mínimos | Casos diseñados |
|---|---|---|---:|---:|
| RF-001 | CPF-001 al CPF-012 | Partición de equivalencia, valores límite y pruebas negativas | 3 | 12 |
| RF-002 | CPF-013 al CPF-020 | Partición de equivalencia y pruebas de caso de uso | 3 | 8 |
| RF-003 | CPF-021 al CPF-028 | Tabla de decisión y transición de estados | 3 | 8 |
| RF-004 | CPF-029 al CPF-032 | Partición de equivalencia y valores límite | 3 | 4 |
| RF-005 | CPF-033 al CPF-042 | Partición de equivalencia, valores límite y casos de uso | 3 | 10 |
| RF-006 | CPF-043 al CPF-046 | Partición de equivalencia y transición de estados | 3 | 4 |
| RF-007 | CPF-047 al CPF-056 | Tabla de decisión y pruebas negativas | 3 | 10 |
| RF-008 | CPF-057 al CPF-064 | Tabla de decisión | 3 | 8 |
| RF-009 | CPF-065 al CPF-074 | Casos de uso, partición de equivalencia y valores límite | 3 | 10 |
| RF-010 | CPF-075 al CPF-088 | Valores límite, casos de uso y pruebas negativas | 3 | 14 |
| RF-011 | CPF-089 al CPF-100 | Casos de uso, valores límite y pruebas negativas | 3 | 12 |
| RF-012 | CPF-101 al CPF-120 | Transición de estados, valores límite y pruebas de caso de uso | 3 | 20 |
| RF-013 | CPF-121 al CPF-126 | Transición de estados y casos de uso | 3 | 6 |
| RF-014 | CPF-127 al CPF-130 | Casos de uso y partición de equivalencia | 3 | 4 |
| RF-015 | CPF-131 al CPF-148 | Valores límite, partición de equivalencia y pruebas negativas | 3 | 18 |
| RF-016 | CPF-149 al CPF-158 | Partición de equivalencia y pruebas negativas | 3 | 10 |
| RF-017 | CPF-159 al CPF-168 | Casos de uso y partición de equivalencia | 3 | 10 |
| RF-018 | CPF-169 al CPF-180 | Casos de uso, transición de estados y pruebas negativas | 3 | 12 |
| RF-019 | CPF-181 al CPF-202 | Partición de equivalencia, transición de estados y valores límite | 3 | 22 |
| RF-020 | CPF-203 al CPF-220 | Partición de equivalencia, pruebas negativas y valores límite | 3 | 18 |
| **TOTAL** | **CPF-001 al CPF-220** |  | **60** | **220** |

---


## 10. Métodos y herramientas

### 10.1 Gestión y planificación

- **Gestión de documentación:** GitHub Wiki.
- **Gestión de incidencias:** GitHub Issues.
- **Seguimiento de cambios:** Pull Requests del repositorio.
- **Control de versiones:** Git.
- **Evidencias:** Capturas de pantalla, comentarios en issue/PR y registros del entorno.

### 10.2 Ejecución manual

La ejecución de los casos se realizará desde el navegador web, validando los resultados visibles en la interfaz de BookStack y, cuando sea necesario, mediante rutas directas o respuestas de API.

### 10.3 Herramientas de apoyo

| Herramienta | Uso |
|---|---|
| Docker | Despliegue del entorno BookStack |
| MariaDB | Base de datos del entorno de pruebas |
| Navegador web | Ejecución de pruebas funcionales manuales |
| PowerShell | Comandos locales de apoyo |
| GitHub Wiki | Documentación de casos, evidencias e informe |
| GitHub Issues | Registro de defectos |
| Postman o cliente HTTP | Ejecución de casos de API REST |

---

## 11. Conclusiones

Se diseñaron **220 casos de prueba funcionales de caja negra** para BookStack, distribuidos en **20 requisitos funcionales**. La cantidad de casos responde a la amplitud real del sistema, ya que BookStack no solo contempla creación de libros, capítulos y páginas, sino también autenticación, usuarios, roles, permisos, adjuntos, imágenes, búsqueda, comentarios, exportación, importación, papelera y API REST.

El diseño mantiene trazabilidad entre requisito funcional, técnica de prueba y catálogo de casos. Esto permite que la ejecución posterior pueda realizarse por módulos, priorizando funcionalidades críticas como autenticación, permisos, páginas, archivos, exportación y API.

La estructura propuesta facilita documentar un informe funcional más sólido, con una base amplia de casos diseñados y una selección razonable de casos ejecutados con evidencia.
