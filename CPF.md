# Diseño de Casos de Pruebas Funcionales

**Sistema evaluado:** BookStack v26.05-dev  
**Repositorio:** `PS-GLangosta/bookstack-testing-project`  
**Técnica general:** Caja negra  
**Entorno:** QA local/compartido con BookStack desplegado en Docker, PHP, Laravel y MariaDB  
**Cantidad total de casos diseñados:** 246  
**Versión:** 4.1 – Catálogo final  

---

## Índice

- [1. Propósito](#1-proposito)
- [2. Alcance de las pruebas](#2-alcance-de-las-pruebas)
- [3. Referencias](#3-referencias)
- [4. Criterios de entrada y salida](#4-criterios-de-entrada-y-salida)
- [5. Entorno y datos de prueba](#5-entorno-y-datos-de-prueba)
- [6. Técnicas de prueba](#6-tecnicas-de-prueba)
- [7. Convención de numeración](#7-convencion-de-numeracion)
- [8. Requisitos funcionales cubiertos](#8-requisitos-funcionales-cubiertos)
- [9. Diseño de casos de prueba](#9-diseno-de-casos-de-prueba)
- [10. Matriz de trazabilidad](#10-matriz-de-trazabilidad)
- [11. Métodos y herramientas](#11-metodos-y-herramientas)
- [12. Conclusiones](#12-conclusiones)

---


## 1. Propósito

El propósito de este documento es definir y estructurar el diseño de casos de prueba funcionales para BookStack, con el fin de verificar que las funcionalidades principales del sistema cumplan los requisitos funcionales identificados.

El catálogo evolucionó durante el proyecto: en el Hito 2 se planteó una primera versión de 30 casos funcionales y, luego de revisar los módulos reales de BookStack y ampliar la trazabilidad, en el Hito 3 se consolidaron 246 casos distribuidos entre RF-001 y RF-021.

El diseño se basa en pruebas de caja negra, por lo que los casos se formulan desde el comportamiento observable del sistema: entradas, acciones del usuario, respuestas esperadas, validaciones, permisos, estados y flujos principales.

Entre los objetivos específicos se incluyen:

- Establecer casos de prueba basados directamente en los requisitos funcionales del sistema.
- Aplicar técnicas de diseño como partición de equivalencia, análisis de valores límite, tablas de decisión, transición de estados y casos de uso.
- Diseñar un catálogo amplio de pruebas funcionales para cubrir módulos críticos de BookStack.
- Mantener trazabilidad entre requisitos funcionales, técnicas de prueba y casos diseñados.
- Servir de base para la ejecución manual, el registro de resultados, las evidencias y los defectos documentados en el informe funcional.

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

La fase de ejecución vinculada a este diseño se controla mediante los siguientes criterios:

- Los 246 casos deben mantener trazabilidad con RF-001 a RF-021.
- Cada caso ejecutado debe registrar resultado obtenido, estado y evidencia.
- Los casos fallidos deben asociarse con un defecto documentado.
- Los casos bloqueados deben indicar la condición o dato de prueba faltante.
- Los casos pendientes deben permanecer identificados para una ejecución posterior.
- El resumen final debe diferenciar claramente casos diseñados, ejecutados, exitosos, fallidos, bloqueados y pendientes.

---

## 5. Entorno y datos de prueba

### 5.1 Entorno de pruebas

| Elemento | Descripción |
|---|---|
| Sistema | BookStack v26.05-dev |
| Despliegue | Docker |
| Backend | PHP 8.4 / Laravel 12 |
| Base de datos | MariaDB 11.4 |
| Navegadores utilizados | Google Chrome y Opera (ambos basados en Chromium) |
| Gestión de evidencias | GitHub Wiki, capturas de pantalla y comentarios en PR/issue |
| Tipo de ejecución | Manual funcional de caja negra |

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


## 7. Convención de numeración

Para facilitar el mantenimiento del catálogo, los casos se numeran de forma independiente por requisito funcional o módulo probado. Se utiliza el formato:

`CPF-XX-YY`

Donde:

- `CPF` identifica que se trata de un caso de prueba funcional.
- `XX` corresponde al número del requisito funcional o módulo evaluado. Por ejemplo, `01` corresponde a RF-001, `05` corresponde a RF-005 y `20` corresponde a RF-020.
- `YY` corresponde al correlativo interno del caso dentro de ese módulo.

Ejemplo: `CPF-05-03` representa el tercer caso del módulo RF-005, Administración de usuarios.

Esta convención evita que los casos dependan de una numeración global única. Si más adelante se agregan nuevos escenarios al módulo de usuarios, se puede continuar con `CPF-05-16`, `CPF-05-17`, etc., sin tener que renumerar los casos de libros, capítulos, páginas, exportación o API.

---

## 8. Requisitos funcionales cubiertos

| Código | Requisito funcional | Prioridad | Técnica principal | Casos diseñados |
|---|---|---|---|---:|
| RF-001 | Autenticación, sesión y recuperación de contraseña | Alta | Partición de equivalencia, valores límite y pruebas negativas | 12 |
| RF-002 | Alta de usuarios, invitaciones y confirmación de acceso | Media | Partición de equivalencia y casos de uso | 8 |
| RF-003 | Autenticación multifactor MFA | Alta | Tabla de decisión y transición de estados | 8 |
| RF-004 | Cuenta personal y preferencias del usuario | Media | Partición de equivalencia y valores límite | 4 |
| RF-005 | Administración de usuarios | Alta | Partición de equivalencia, valores límite y casos de uso | 15 |
| RF-006 | Tokens API de usuario | Media | Partición de equivalencia y transición de estados | 15 |
| RF-007 | Roles y permisos globales | Alta | Tabla de decisión y pruebas negativas | 15 |
| RF-008 | Permisos sobre contenido | Alta | Tabla de decisión | 10 |
| RF-009 | Gestión de estantes | Media | Casos de uso, partición de equivalencia y valores límite | 11 |
| RF-010 | Gestión de libros | Alta | Valores límite, casos de uso y pruebas negativas | 14 |
| RF-011 | Gestión de capítulos | Alta | Casos de uso, valores límite y pruebas negativas | 12 |
| RF-012 | Gestión de páginas, editor y borradores | Alta | Transición de estados, valores límite y casos de uso | 20 |
| RF-013 | Historial y revisiones de páginas | Alta | Transición de estados y casos de uso | 6 |
| RF-014 | Plantillas de páginas | Media | Casos de uso y partición de equivalencia | 4 |
| RF-015 | Adjuntos e imágenes | Alta | Valores límite, partición de equivalencia y pruebas negativas | 10 |
| RF-016 | Búsqueda, filtros y selectores | Alta | Partición de equivalencia y pruebas negativas | 10 |
| RF-017 | Comentarios, favoritos, etiquetas y seguimiento | Media | Casos de uso y partición de equivalencia | 10 |
| RF-018 | Ordenamiento, movimiento, copia y conversión | Alta | Casos de uso, transición de estados y pruebas negativas | 12 |
| RF-019 | Exportación, importación, papelera y restauración | Alta | Partición de equivalencia, transición de estados y valores límite | 22 |
| RF-020 | API REST | Alta | Partición de equivalencia, pruebas negativas y valores límite | 18 |
| RF-021 | Gestión de etiquetas de contenido | Media | Partición de equivalencia, valores límite, casos de uso y pruebas negativas | 10 |
| **Total** |  |  |  | **246** |

---

## 9. Diseño de casos de prueba

### 9.1 RF-001 — Autenticación, sesión y recuperación de contraseña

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
| 1 | CPF-01-01 | Login con credenciales válidas de administrador | Redirigir al panel principal y mostrar sesión iniciada. | f+ |
| 2 | CPF-01-02 | Login con correo vacío y contraseña válida | Rechazar el envío e indicar que el correo es obligatorio. | f- |
| 3 | CPF-01-03 | Login con correo válido y contraseña vacía | Rechazar el envío e indicar que la contraseña es obligatoria. | f- |
| 4 | CPF-01-04 | Login con correo no registrado | Mostrar error de credenciales inválidas sin iniciar sesión. | f- |
| 5 | CPF-01-05 | Login con contraseña incorrecta | Mostrar error de credenciales inválidas sin iniciar sesión. | f- |
| 6 | CPF-01-06 | Login con formato de correo inválido | Rechazar el valor por formato incorrecto. | f- |
| 7 | CPF-01-07 | Cierre de sesión desde cuenta autenticada | Finalizar sesión y redirigir a la pantalla pública o login. | f+ |
| 8 | CPF-01-08 | Acceso directo a ruta protegida sin sesión | Redirigir al login o mostrar acceso no autorizado. | f- |
| 9 | CPF-01-09 | Login marcando opción de recordar sesión | Mantener la sesión según la configuración del sistema. | f+ |
| 10 | CPF-01-10 | Solicitud de recuperación con correo registrado | Aceptar la solicitud y mostrar mensaje de envío de instrucciones. | f+ |
| 11 | CPF-01-11 | Solicitud de recuperación con correo inválido o vacío | Rechazar la solicitud e indicar validación correspondiente. | f- |
| 12 | CPF-01-12 | Restablecimiento con token inválido o vencido | Impedir el cambio de contraseña y mostrar error controlado. | f- |

---

### 9.2 RF-002 — Alta de usuarios, invitaciones y confirmación de acceso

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
| 1 | CPF-02-01 | Alta de usuario por administrador con datos válidos | Crear el usuario desde el panel administrativo y permitir acceso según el rol asignado. | f+ |
| 2 | CPF-02-02 | Alta administrativa con nombre vacío | Rechazar la creación indicando campo obligatorio. | f- |
| 3 | CPF-02-03 | Alta administrativa con correo duplicado | Impedir la creación e indicar que el correo ya está registrado. | f- |
| 4 | CPF-02-04 | Alta administrativa con formato de correo inválido | Rechazar el formulario por formato incorrecto. | f- |
| 5 | CPF-02-05 | Alta administrativa con contraseña inválida o incompleta | Impedir la creación e indicar error de contraseña o campo obligatorio. | f- |
| 6 | CPF-02-06 | Uso de invitación válida para completar acceso | Permitir completar el acceso del usuario asociado a la invitación. | f+ |
| 7 | CPF-02-07 | Uso de invitación vencida o inválida | Bloquear el alta y mostrar mensaje de enlace inválido o vencido. | f- |
| 8 | CPF-02-08 | Verificación de ausencia de registro público libre cuando está deshabilitado | No mostrar opción de registro libre desde login o impedir la creación pública de cuentas. | f- |

---

### 9.3 RF-003 — Autenticación multifactor MFA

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
| 1 | CPF-03-01 | Activar MFA con código de verificación válido | MFA queda activado para la cuenta. | f+ |
| 2 | CPF-03-02 | Activar MFA con código inválido | Rechazar activación y mantener MFA desactivado. | f- |
| 3 | CPF-03-03 | Login de usuario con MFA activo | Solicitar código adicional luego de credenciales válidas. | f+ |
| 4 | CPF-03-04 | Completar login MFA con código válido | Permitir acceso al sistema. | f+ |
| 5 | CPF-03-05 | Completar login MFA con código incorrecto | Mantener acceso bloqueado y mostrar error. | f- |
| 6 | CPF-03-06 | Usar código de recuperación válido | Permitir acceso y marcar el código como consumido. | f+ |
| 7 | CPF-03-07 | Reutilizar código de recuperación ya usado | Rechazar acceso por código no válido. | f- |
| 8 | CPF-03-08 | Desactivar MFA con autorización válida | MFA queda deshabilitado y no se solicita en el siguiente login. | f+ |

---

### 9.4 RF-004 — Cuenta personal y preferencias del usuario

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
| 1 | CPF-04-01 | Actualizar nombre de perfil con dato válido | Guardar el cambio y mostrar el nuevo nombre en la cuenta. | f+ |
| 2 | CPF-04-02 | Actualizar perfil con correo inválido | Rechazar el cambio por formato de correo incorrecto. | f- |
| 3 | CPF-04-03 | Cambiar contraseña con contraseña actual y confirmación válidas | Actualizar la contraseña y permitir login con la nueva clave. | f+ |
| 4 | CPF-04-04 | Cambiar contraseña con confirmación diferente | Rechazar la actualización e indicar que no coincide. | f- |

---

### 9.5 RF-005 — Administración de usuarios

| Campo | Detalle |
| :--- | :--- |
| **ID de funcionalidad** | RF-005 |
| **Funcionalidad** | Administración de usuarios |
| **Descripción** | Permite validar creación, consulta, edición, asignación de roles, eliminación de usuarios y manejo del campo External Authentication ID por parte del administrador. |
| **Requisito asociado** | RF-005 – Administración de usuarios |
| **Precondiciones** | Administrador autenticado en Settings > Users. Existen roles Admin, Editor y Viewer. |
| **Datos de entrada** | Nombre, correo, contraseña, roles, usuario existente, usuario nuevo y External Authentication ID opcional. |
| **Pasos generales de ejecución** | 1. Acceder a administración de usuarios. <br>2. Ejecutar creación, edición, búsqueda, cambio de rol o eliminación. <br>3. Guardar o confirmar. <br>4. Validar resultado en la interfaz y acceso del usuario. |
| **Técnicas de prueba** | Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol |
| **Prioridad** | Alta |

**Nota sobre External Authentication ID**

El campo **External Authentication ID** se utiliza únicamente cuando BookStack está integrado con un sistema externo de autenticación, como SAML2, OIDC o LDAP. Si el entorno usa autenticación predeterminada por correo y contraseña, el campo puede quedar vacío y no debe bloquear la creación del usuario.

**Análisis de técnicas**


| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Partición de equivalencia | Se evalúan entradas válidas e inválidas para la creación, edición, búsqueda y eliminación de usuarios, considerando diferentes roles y condiciones de autenticación. |
| Análisis de valores límite | Se verifican casos límite como nombres de un carácter, campos obligatorios vacíos y validaciones sobre el correo electrónico. |
| Casos de uso | Se validan los flujos completos de administración de usuarios, incluyendo creación, modificación, búsqueda, eliminación y reasignación de contenido. |
| Tabla de decisión | Se analizan las acciones permitidas o restringidas según el rol, los permisos del usuario y condiciones específicas, como impedir eliminar el último administrador o el usuario Guest. |

### Tabla de decisión

| Condición / Regla | R1 (Happy Path) | R2 | R3 | R4 | R5 | R6 | R7 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| El usuario posee el permiso **Administrar usuarios** | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ |
| El nombre de usuario cumple las validaciones | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ |
| El correo electrónico cumple las validaciones | ✓ | ✓ | ✗ | ✗ | ✓ | ✓ | ✓ |
| El **External Authentication ID** cumple las validaciones | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| El usuario a eliminar es el último administrador | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ |
| El usuario a eliminar corresponde a **Guest** | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ |
| **Acciones** | | | | | | | |
| Crear o actualizar correctamente el usuario | ✓ | ✗ | ✗ | ✗ | ✗ | — | — |
| Mostrar error de validación | ✗ | ✓ | ✓ | ✓ | ✗ | — | — |
| Denegar acceso al módulo de administración de usuarios | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ |
| Bloquear la eliminación del último administrador | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ |
| Bloquear la eliminación del usuario **Guest** | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ |

### Criterios de validación utilizados

| Campo | Valor válido | Valor inválido |
| :--- | :--- | :--- |
| Nombre de usuario | Cadena no vacía. Se aceptan nombres de un carácter (caso límite). | Vacío. |
| Correo electrónico | Formato válido y no registrado previamente en el sistema. | Formato incorrecto o correo ya registrado. |
| External Authentication ID | Vacío (autenticación local) o un identificador válido para SAML2, OIDC o LDAP. | Valor que exceda la longitud máxima permitida o formato no aceptado por el sistema. |
| Permiso **Administrar usuarios** | El usuario posee el permiso requerido para acceder al módulo y gestionar cuentas. | El usuario no posee el permiso, por lo que se deniega el acceso a las funciones administrativas. |
| Eliminación de usuarios | El usuario a eliminar no es el último administrador ni corresponde al usuario **Guest**. | Se intenta eliminar al último administrador del sistema o al usuario **Guest**. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-05-01 | Listar usuarios desde el panel de administración | Mostrar los usuarios registrados con sus opciones de gestión. | f+ |
| 2 | CPF-05-02 | Crear usuario con rol Administrador y External Authentication ID vacío | Crear correctamente el usuario administrador permitiendo el identificador externo vacío cuando se utiliza autenticación por correo. | f+ |
| 3 | CPF-05-03 | Crear usuario con External Authentication ID informado | Registrar correctamente el identificador externo para autenticación mediante SAML2, OIDC o LDAP. | f+ |
| 4 | CPF-05-04 | Crear usuario con nombre vacío | Rechazar la creación por tratarse de un campo obligatorio. | f- |
| 5 | CPF-05-05 | Crear usuario con correo de formato inválido | Rechazar la creación indicando formato de correo inválido. | f- |
| 6 | CPF-05-06 | Crear usuario con correo duplicado | Impedir la creación por duplicidad de correo electrónico. | f- |
| 7 | CPF-05-07 | Editar nombre de un usuario existente | Guardar el nuevo nombre y reflejar el cambio en el listado de usuarios. | f+ |
| 8 | CPF-05-08 | Editar correo, rol y External Authentication ID de un usuario | Guardar correctamente los cambios realizados. | f+ |
| 9 | CPF-05-09 | Actualizar usuario con nombre de un solo carácter | Aceptar el valor límite y guardar el cambio correctamente. | f+ |
| 10 | CPF-05-10 | Eliminar un usuario que no es administrador | Eliminar el usuario y retirarlo del listado. | f+ |
| 11 | CPF-05-11 | Eliminar usuario reasignando la propiedad de su contenido | Reasignar correctamente el contenido al nuevo propietario indicado. | f+ |
| 12 | CPF-05-12 | Intentar eliminar el último administrador del sistema | Bloquear la operación para evitar dejar el sistema sin administradores. | f- |
| 13 | CPF-05-13 | Intentar eliminar el usuario Guest | Impedir la eliminación del usuario Guest mostrando el mensaje correspondiente. | f- |
| 14 | CPF-05-14 | Usuario sin permiso "Administrar usuarios" intenta gestionar cuentas | Denegar la creación, edición y eliminación de usuarios. | f- |
| 15 | CPF-05-15 | Buscar usuario por nombre o correo | Mostrar únicamente los usuarios que coincidan con el criterio de búsqueda. | f+ |

---

### 9.6 RF-006 — Tokens API de usuario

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

### Técnicas aplicadas

| Técnica | Aplicación en este requisito |
| :--- | :--- |
| Partición de equivalencia | Se evalúan distintos tipos de tokens y solicitudes, considerando tokens válidos, inexistentes, expirados, con formato incorrecto y usuarios con o sin permiso de acceso a la API. |
| Análisis de valores límite | Se verifica el comportamiento cuando no se especifica una fecha de expiración, asignando el valor por defecto establecido por el sistema. |
| Casos de uso | Se validan los flujos completos de creación, consulta, actualización, revocación y utilización de tokens API. |
| Transición de estados | Se comprueba el cambio de estado de un token durante su ciclo de vida (creado, activo, expirado y revocado), verificando que el sistema responda correctamente en cada transición. |

### Tabla de decisión

| Condición / Regla | R1 (Happy Path) | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| El usuario posee el permiso **Acceder a la API** | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ |
| El token existe | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ |
| El token está vigente | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ |
| El token no ha sido revocado | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| El formato del token es válido | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ |
| El secreto del token es correcto | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ |
| **Acciones** | | | | | | | | |
| Permitir el acceso a la API | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Rechazar la solicitud | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

### Criterios de validación utilizados

| Elemento | Valor válido | Valor inválido |
| :--- | :--- | :--- |
| Nombre del token | Cadena de texto válida que identifica el token. | Vacío o formato no aceptado por el sistema (si aplica). |
| Fecha de expiración | Fecha futura o sin especificar (el sistema asigna automáticamente el valor por defecto). | Fecha ya vencida al momento de utilizar el token. |
| Token API | Existe en el sistema y pertenece al usuario correspondiente. | Token inexistente o eliminado (revocado). |
| Formato del token | Cumple la estructura generada por el sistema. | Token incompleto, alterado o con formato incorrecto. |
| Secreto del token | Coincide exactamente con el generado durante su creación. | Secreto modificado o incorrecto. |
| Permiso **Acceder a la API** | El usuario posee el permiso requerido para realizar solicitudes mediante la API. | El usuario no posee el permiso, aunque el token sea válido. |

### Transición de estados del token API

| Estado actual | Evento | Estado siguiente |
| :--- | :--- | :--- |
| Creado | El token es generado y queda disponible para su utilización. | Activo |
| Activo | Se alcanza la fecha de expiración configurada. | Expirado |
| Activo | El usuario revoca o elimina el token. | Revocado |
| Expirado | El usuario genera un nuevo token. | Creado |
| Revocado | El usuario genera un nuevo token. | Creado |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-06-01 | Crear un token API para un usuario | Generar el token y mostrar el secreto únicamente durante su creación. | f+ |
| 2 | CPF-06-02 | Crear un token sin fecha de expiración | Asignar automáticamente una expiración de largo plazo. | f+ |
| 3 | CPF-06-03 | Visualizar el secreto del token después de creado | No volver a mostrar el secreto del token. | f+ |
| 4 | CPF-06-04 | Listar los tokens API de un usuario | Mostrar correctamente el nombre, identificador y fecha de expiración. | f+ |
| 5 | CPF-06-05 | Editar nombre y fecha de expiración de un token | Guardar correctamente las modificaciones realizadas. | f+ |
| 6 | CPF-06-06 | Revocar un token API activo | Eliminar el token e impedir su uso posterior. | f+ |
| 7 | CPF-06-07 | Usuario sin permiso "Acceder a la API" visualiza su perfil | Ocultar la sección de Tokens API. | f- |
| 8 | CPF-06-08 | Administrador visualiza los tokens de otro usuario | Permitir la visualización, pero impedir la creación de nuevos tokens. | f- |
| 9 | CPF-06-09 | Administrador elimina el token de otro usuario | Eliminar correctamente el token seleccionado. | f+ |
| 10 | CPF-06-10 | Realizar una petición a la API sin token | Rechazar la solicitud con error de autenticación. | f- |
| 11 | CPF-06-11 | Realizar una petición con un token de formato inválido | Rechazar la solicitud por token inválido. | f- |
| 12 | CPF-06-12 | Realizar una petición con un token inexistente | Rechazar la solicitud por token no registrado. | f- |
| 13 | CPF-06-13 | Realizar una petición con un secreto incorrecto | Rechazar la solicitud por credenciales inválidas. | f- |
| 14 | CPF-06-14 | Utilizar un token API expirado | Denegar el acceso indicando que el token ha expirado. | f- |
| 15 | CPF-06-15 | Usuario sin permiso "Acceder a la API" utiliza un token válido | Rechazar la petición por falta de permisos. | f- |

---

### 9.7 RF-007 — Roles y permisos globales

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

### Tabla de decisión

| Condición / Regla | R1 (Happy Path) | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| El usuario posee permisos para administrar roles | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ |
| El nombre del rol es válido | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| El nombre del rol no está duplicado | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ |
| El rol corresponde a un rol del sistema (Admin/Public) | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ | ✗ |
| El rol tiene usuarios asociados | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ |
| El usuario intenta acceder a una función restringida sin permiso | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ | ✓ | ✓ |
| **Acciones** | | | | | | | | |
| Crear o actualizar el rol | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Mostrar error de validación | ✗ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Denegar acceso a la funcionalidad | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ | ✓ | ✓ |
| Bloquear eliminación del rol | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ | ✗ |
| Solicitar reasignación de usuarios antes de eliminar el rol | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ |

### Criterios de validación utilizados

| Elemento | Valor válido | Valor inválido |
| :--- | :--- | :--- |
| Nombre del rol | Cadena no vacía de hasta 100 caracteres. Puede contener letras, números, espacios y caracteres especiales permitidos (por ejemplo: `-`, `_`). Debe ser único dentro del sistema. | Nombre vacío, que exceda la longitud máxima permitida o que ya exista otro rol con el mismo nombre. |
| Permisos asignados | Uno o más permisos válidos seleccionados de la lista definida por el sistema. | Permisos inexistentes, inválidos o sin seleccionar cuando la operación los requiere. |
| Administración de roles | El usuario posee el permiso requerido para crear, editar o eliminar roles. | El usuario no posee permisos suficientes para administrar roles. |
| Eliminación de roles | El rol corresponde a un rol personalizado permitido para su eliminación. | Se intenta eliminar un rol del sistema (por ejemplo, **Admin** o **Public**) o un rol cuya eliminación está restringida. |
| Roles con usuarios asociados | Los usuarios son reasignados correctamente antes de eliminar el rol. | Se intenta eliminar el rol sin realizar la reasignación requerida. |
| Acceso a funcionalidades administrativas | El usuario posee los permisos necesarios para acceder a **Settings** y administrar roles. | El usuario intenta acceder o modificar funcionalidades administrativas sin autorización. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-07-01 | Crear un rol personalizado con permisos asignados | Crear el rol y mostrarlo correctamente en la lista de roles. | f+ |
| 2 | CPF-07-02 | Crear un rol con nombre vacío | Rechazar la creación por campo obligatorio. | f- |
| 3 | CPF-07-03 | Crear un rol con nombre duplicado | Impedir la creación de un rol duplicado. | f- |
| 4 | CPF-07-04 | Modificar los permisos de un rol existente | Guardar los cambios y aplicar inmediatamente los nuevos permisos. | f+ |
| 5 | CPF-07-05 | Eliminar un rol personalizado sin usuarios asociados | Eliminar correctamente el rol. | f+ |
| 6 | CPF-07-06 | Intentar eliminar un rol crítico del sistema | Bloquear la eliminación del rol. | f- |
| 7 | CPF-07-07 | Asignar permisos globales de creación de contenido | Permitir la creación de contenido según los permisos asignados. | f+ |
| 8 | CPF-07-08 | Usuario sin permiso "users-manage" intenta acceder a Settings | Denegar el acceso al panel de administración. | f- |
| 9 | CPF-07-09 | Validar permisos sobre contenido propio y ajeno | Permitir únicamente las acciones autorizadas según el tipo de permiso. | f+ |
| 10 | CPF-07-10 | Usuario sin permiso accede directamente a una ruta restringida | Redirigir o denegar el acceso a la ruta protegida. | f- |
| 11 | CPF-07-11 | Eliminar un rol con usuarios asociados | Reasignar correctamente los usuarios al rol seleccionado antes de eliminarlo. | f+ |
| 12 | CPF-07-12 | Intentar retirar el rol Admin al último administrador | Bloquear la operación mostrando el mensaje correspondiente. | f- |
| 13 | CPF-07-13 | Eliminar un rol con permisos de entidad asociados | Eliminar también los permisos vinculados al rol. | f+ |
| 14 | CPF-07-14 | Crear un rol copiando otro existente | Crear el nuevo rol heredando correctamente la configuración del rol origen. | f+ |
| 15 | CPF-07-15 | Registrar un External Authentication ID superior al límite permitido | Rechazar el valor por exceder la longitud máxima permitida. | f- |


---

### 9.8 RF-008 — Permisos sobre contenido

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
| Tabla de decisión | Se validan combinaciones de usuario, rol, permisos asignados, tipo de contenido (estante, libro, capítulo o página), configuración heredada y acción solicitada (ver, crear, editar o eliminar). Permite verificar que el sistema aplique correctamente las reglas de autorización cuando existen múltiples condiciones simultáneas. |
| Partición de equivalencia | Se evalúan diferentes clases de configuración de permisos, considerando contenido público, privado, restringido, permisos heredados y permisos explícitos. También se consideran usuarios con permisos suficientes e insuficientes para validar accesos permitidos y denegados. |
| Casos de uso | Se validan flujos completos de interacción con contenido, incluyendo navegación entre estantes, libros, capítulos y páginas, acceso mediante interfaz, edición, eliminación y acceso directo mediante URL. |
| Matriz de acceso de permisos | Se comprueba la relación entre usuario, rol, recurso y acción permitida, verificando que cada combinación aplique correctamente las reglas de autorización definidas por el sistema. |
| Pruebas negativas | Se fuerzan escenarios no autorizados, como usuarios sin permisos intentando visualizar, modificar, eliminar o acceder mediante rutas directas a contenido restringido, verificando que el sistema mantenga la protección del recurso. |

### Tabla de decisión

| Condición / Regla | R1 (Happy Path) | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| El usuario posee el permiso requerido para la acción solicitada (`View`, `Create`, `Edit` o `Delete`) | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ | ✓ | ✓ |
| El contenido solicitado corresponde a un recurso público | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| El contenido solicitado corresponde a un recurso privado o restringido | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| El usuario obtiene el permiso mediante herencia del recurso padre (estante, libro o capítulo) | ✓ | ✓ | ✗ | ✓ | ✗ | ✓ | ✗ | ✗ |
| El usuario posee un permiso asignado directamente sobre el recurso solicitado | ✓ | ✗ | ✓ | ✗ | ✓ | ✗ | ✓ | ✓ |
| El usuario pertenece a un rol con permisos suficientes para realizar la acción | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ | ✓ | ✓ |
| Existen permisos contradictorios entre roles o asignaciones directas | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ |
| El usuario intenta acceder al recurso mediante URL directa sin permiso `View` | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ | ✗ | ✓ |
| **Acciones** | | | | | | | | |
| Permitir la acción solicitada sobre el contenido | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ | ✓ | ✗ |
| Aplicar permisos heredados del recurso padre | ✗ | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ |
| Aplicar permisos explícitos configurados sobre el recurso | ✗ | ✗ | ✓ | ✗ | ✓ | ✗ | ✗ | ✗ |
| Resolver conflicto de permisos aplicando la regla de prioridad definida por el sistema | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ |
| Denegar acceso y mostrar mensaje de contenido no disponible o sin permisos | ✗ | ✗ | ✗ | ✓ | ✗ | ✓ | ✗ | ✓ |

### Criterios de validación utilizados

| Elemento | Valor válido | Valor inválido |
| :--- | :--- | :--- |
| Permisos sobre contenido | El recurso permite configurar permisos específicos de visualización (`View`), creación (`Create`), edición (`Edit`) y eliminación (`Delete`) sobre estantes, libros, capítulos y páginas. El usuario solo puede ejecutar acciones que tenga asignadas mediante su rol o permiso explícito. | El recurso tiene permisos inexistentes, incompletos o el usuario intenta ejecutar una acción (`View`, `Create`, `Edit` o `Delete`) que no tiene asignada. |
| Visibilidad del contenido | Un usuario puede visualizar un estante, libro, capítulo o página cuando posee el permiso `View` mediante un rol, permiso explícito o herencia desde el recurso padre. | Un usuario sin permiso `View` visualiza contenido privado o restringido, ya sea desde la interfaz o mediante una URL directa. |
| Herencia de permisos | Los capítulos y páginas que no poseen una configuración propia utilizan los permisos definidos en su recurso padre (por ejemplo, un capítulo hereda los permisos del libro al que pertenece). | Un capítulo o página ignora los permisos heredados del recurso padre o permite acceso a usuarios que no tienen autorización. |
| Permisos explícitos sobre recursos | Cuando un recurso tiene permisos configurados directamente, estos se aplican según la regla de prioridad definida por el sistema sobre los permisos heredados. | El sistema continúa aplicando permisos heredados cuando existe una configuración explícita diferente para el recurso. |
| Permisos asignados por rol | Un usuario con un rol autorizado puede realizar únicamente las acciones incluidas en los permisos de dicho rol. Por ejemplo, un usuario con permiso `View` puede consultar contenido, pero no modificarlo. | Un usuario con un rol sin permisos suficientes puede crear, editar o eliminar contenido restringido. |
| Acceso directo mediante URL | El usuario accede al contenido mediante una ruta directa únicamente si posee permisos efectivos sobre el recurso solicitado. | Un usuario sin permisos accede al contenido ingresando manualmente la URL del estante, libro, capítulo o página restringida. |
| Conflicto entre permisos | Cuando un usuario posee múltiples roles o permisos con configuraciones diferentes, el sistema aplica siempre la misma regla de resolución definida (por ejemplo, prioridad del permiso explícito más específico). | El resultado cambia dependiendo del orden de asignación de roles o permite una acción no autorizada por una interpretación incorrecta de permisos. |
| Exportación de contenido | Al exportar un libro o capítulo, el sistema incluye únicamente estantes, libros, capítulos y páginas que el usuario tiene autorizados mediante el permiso correspondiente. | El archivo exportado contiene páginas o capítulos restringidos a los cuales el usuario no tiene permiso de acceso. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-08-01 | Configurar permisos específicos (ver/crear/editar/eliminar) sobre un libro | Guardar los permisos configurados y aplicarlos al libro. | f+ |
| 2 | CPF-08-02 | Heredar permisos de un libro hacia sus capítulos y páginas | Los capítulos y páginas sin permiso propio heredan la restricción del libro padre. | f+ |
| 3 | CPF-08-03 | Sobrescribir permisos heredados en un capítulo específico (capítulo público dentro de libro privado) | El permiso directo del capítulo prevalece sobre el heredado del libro. | f+ |
| 4 | CPF-08-04 | Denegar vista de una página a un usuario sin permiso | Bloquear el acceso y mostrar mensaje de página no encontrada / sin permiso. | f- |
| 5 | CPF-08-05 | Permitir edición de página a usuario con permiso de edición explícito | Permitir el acceso al formulario de edición y guardar los cambios. | f+ |
| 6 | CPF-08-06 | Ocultar páginas y capítulos restringidos en la navegación del libro | El contenido restringido no aparece en el árbol de navegación para el usuario sin acceso. | f- |
| 7 | CPF-08-07 | Ocultar contenido de páginas sin acceso al exportar un libro o capítulo | El export generado no incluye el contenido de páginas restringidas para el usuario. | f- |
| 8 | CPF-08-08 | Denegar acceso directo por URL a una página restringida (viewer intentando acceder por ruta directa) | Redirigir o mostrar "no encontrado / sin permiso" al intentar acceder directamente a la ruta. | f- |
| 9 | CPF-08-09 | Resolver conflicto de permisos cuando un usuario tiene varios roles con reglas contradictorias | Aplicar la regla de resolución de conflictos definida (p. ej. permitir prevalece salvo denegación explícita más específica) de forma consistente. | f- |
| 10 | CPF-08-10 | Configurar permisos por rol y de "fallback" (por defecto) sobre un elemento vía API, incluyendo cambio de propietario | Guardar/limpiar correctamente permisos por rol y fallback, y permitir cambiar el propietario del elemento. | f+ |

---

### 9.9 RF-009 — Gestión de estantes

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
| Partición de equivalencia | Se evalúan diferentes grupos de entradas para la gestión de estantes, considerando nombres válidos e inválidos, descripciones, imágenes, libros existentes, libros no seleccionados, permisos suficientes e insuficientes y acciones autorizadas o restringidas. |
| Análisis de valores límite | Se verifican valores extremos de los campos del estante, como nombre vacío, nombre con longitud mínima, nombre que alcanza la longitud máxima permitida, descripción vacía, descripción con exceso de caracteres e imágenes con formatos o tamaños no permitidos. |
| Casos de uso | Se validan los flujos completos de creación, edición, consulta, asociación de libros, eliminación, ordenamiento y copia de permisos desde la acción inicial hasta la confirmación del resultado esperado. |
| Tabla de decisión | Se validan combinaciones entre permisos del usuario, existencia del estante, disponibilidad de libros, acción solicitada y restricciones de eliminación para verificar que el sistema permita o rechace correctamente cada operación. |
| Pruebas negativas | Se ejecutan escenarios donde usuarios sin permisos intentan crear, editar o eliminar estantes, además de probar datos inválidos, libros inexistentes y acciones no autorizadas. |

### Tabla de decisión

| Condición / Regla | R1 (Happy Path) | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| El usuario posee permiso para administrar estantes | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ |
| El nombre del estante cumple las validaciones requeridas | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| La descripción cumple las restricciones definidas | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ |
| La imagen del estante tiene un formato y tamaño permitido | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ |
| Los libros seleccionados existen en el sistema | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ |
| El usuario tiene permiso para modificar el estante existente | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ |
| El usuario tiene permiso para eliminar el estante | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ |
| La operación corresponde a una acción permitida sobre el estante | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✗ |
| **Acciones** | | | | | | | | |
| Crear o actualizar correctamente el estante | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Mostrar error de validación del formulario | ✗ | ✓ | ✗ | ✓ | ✓ | ✓ | ✗ | ✗ |
| Denegar acceso por falta de permisos | ✗ | ✗ | ✓ | ✗ | ✗ | ✗ | ✗ | ✓ |
| Asociar únicamente libros existentes seleccionados | ✓ | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ |
| Permitir eliminación del estante mediante soft delete | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ |

### Criterios de validación utilizados

| Elemento | Valor válido | Valor inválido |
| :--- | :--- | :--- |
| Nombre del estante | Cadena de texto obligatoria con longitud mínima de 1 carácter y máxima de 255 caracteres. Puede contener letras, números, espacios y caracteres especiales aceptados por la validación del sistema. | Campo vacío, valor con 0 caracteres, nombre que exceda los 255 caracteres o caracteres rechazados por la validación del sistema. |
| Descripción del estante | Cadena de texto opcional con una longitud máxima de 255 caracteres. Puede contener letras, números, espacios y caracteres especiales permitidos. | Descripción con más de 255 caracteres o contenido que no cumpla las reglas de validación del sistema. |
| Imagen del estante | Archivo de imagen con formato permitido por el sistema y tamaño menor o igual al límite configurado en PHP mediante `upload_max_filesize` y `post_max_size`. | Archivo que no corresponde a una imagen válida, extensión no soportada o tamaño superior al permitido por la configuración de carga de archivos. |
| Creación de estantes | Usuario autenticado con permiso para crear estantes y datos obligatorios completos (nombre válido y demás campos dentro de sus restricciones). | Usuario sin permisos intenta crear un estante, se envía el formulario sin nombre o se registran datos que incumplen las validaciones. |
| Edición de estantes | Usuario autorizado puede modificar los datos existentes del estante, incluyendo nombre, descripción, imagen y libros asociados. Los cambios deben guardarse correctamente. | Usuario sin permisos intenta editar un estante, se modifica un estante inexistente o se ingresan datos inválidos durante la actualización. |
| Asociación de libros | Se pueden asociar únicamente libros existentes dentro del sistema. Cada libro seleccionado debe quedar vinculado al estante una sola vez. | Se intenta asociar un libro eliminado, inexistente o registrar múltiples asociaciones del mismo libro dentro del mismo estante. |
| Ordenamiento de libros | El usuario puede establecer una posición válida para los libros asociados al estante. El orden guardado debe mantenerse al volver a consultar el estante. | Se asignan posiciones inválidas, se ordenan libros que no pertenecen al estante o los cambios no persisten después de guardar. |
| Eliminación del estante | Usuario con permiso de eliminación puede ejecutar la eliminación lógica (`soft delete`) del estante. El estante deja de aparecer en los listados activos. | Usuario sin permisos intenta eliminar el estante, se intenta eliminar un estante inexistente o el sistema elimina físicamente registros que deben conservarse. |
| Visualización de estantes | El usuario puede visualizar únicamente estantes donde posee permiso de visualización (`View`) y puede acceder a los libros asociados que también tenga autorizados. | El usuario visualiza estantes privados o libros restringidos sin contar con permisos efectivos. |
| Copia de permisos del estante | Al ejecutar explícitamente la acción **"Copy Permissions"**, los libros contenidos reciben una copia de los permisos configurados en el estante. | Los libros reciben permisos automáticamente sin ejecutar la acción de copia o se copian permisos diferentes a los configurados en el estante. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-09-01 | Crear un estante con nombre, descripción e imagen | Crear el estante y mostrarlo en la lista con los datos guardados. | f+ |
| 2 | CPF-09-02 | Intentar crear un estante sin nombre | Rechazar el formulario por campo obligatorio faltante. | f- |
| 3 | CPF-09-03 | Usuario Viewer intenta acceder al formulario de creación de estante | Denegar el acceso al formulario de creación. | f- |
| 4 | CPF-09-04 | Editar nombre, descripción e imagen de un estante existente | Guardar los cambios y reflejarlos en la vista del estante. | f+ |
| 5 | CPF-09-05 | Asociar libros a un estante al crearlo o editarlo | Los libros seleccionados quedan asociados y visibles en el estante, sin duplicados. | f+ |
| 6 | CPF-09-06 | Quitar libros de un estante existente | Los libros removidos ya no aparecen asociados al estante. | f+ |
| 7 | CPF-09-07 | Consultar el listado de estantes disponibles y su detalle | Mostrar únicamente los estantes visibles para el usuario, con sus libros asociados. | f+ |
| 8 | CPF-09-08 | Ordenar libros dentro de un estante | El nuevo orden se guarda y se refleja al consultar el estante. | f+ |
| 9 | CPF-09-09 | Eliminar un estante con los permisos adecuados | El estante se elimina (soft delete) y deja de aparecer en el listado. | f+ |
| 10 | CPF-09-10 | Usuario sin permiso intenta eliminar un estante | Denegar la eliminación y/o el acceso al endpoint sin autenticación o permiso suficiente. | f- |
| 11 | CPF-09-11 | Copiar los permisos de un estante a los libros que contiene | Los libros del estante reciben copia de los permisos del estante (no heredan automáticamente; requiere acción explícita "Copy Permissions"). | f+ |


---

### 9.10 RF-010 — Gestión de libros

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
| Partición de equivalencia | Se evalúan diferentes grupos de entradas para la gestión de libros, considerando títulos válidos e inválidos, descripciones, imágenes de portada, ubicación del libro, permisos del usuario y existencia de recursos relacionados como capítulos y páginas. |
| Análisis de valores límite | Se verifican valores extremos de los campos del libro, como título vacío, título con longitud mínima, título con longitud máxima permitida de 255 caracteres, título que supera el límite permitido, descripción vacía, descripción con exceso de caracteres y archivos de imagen con restricciones de formato o tamaño. |
| Casos de uso | Se validan los flujos completos de creación, edición, copia, movimiento, ordenamiento, actualización de imagen de portada, eliminación y consulta de libros desde la acción inicial hasta la confirmación del resultado esperado. |
| Tabla de decisión | Se evalúan combinaciones entre permisos del usuario, existencia del libro, ubicación del recurso, elementos asociados (capítulos y páginas) y acción solicitada para determinar si la operación debe permitirse o rechazarse. |
| Pruebas negativas | Se prueban escenarios donde usuarios sin permisos intentan crear, editar, mover o eliminar libros, además de ingresar datos inválidos o acceder mediante rutas directas sin autorización. |

### Tabla de decisión

| Condición / Regla | R1 (Happy Path) | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| El usuario posee permisos para gestionar libros | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ |
| El título del libro cumple las validaciones requeridas | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| La descripción cumple la longitud máxima permitida | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ |
| La imagen de portada tiene formato y tamaño permitido | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ |
| El estante destino existe al mover el libro | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ |
| El usuario posee permisos sobre capítulos y páginas asociados | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ |
| El usuario tiene permiso de eliminación sobre el libro | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ |
| El usuario intenta acceder a un libro restringido mediante URL directa | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ |
| **Acciones** | | | | | | | | |
| Crear o actualizar correctamente el libro | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Mostrar error de validación del formulario | ✗ | ✓ | ✗ | ✓ | ✓ | ✗ | ✗ | ✗ |
| Denegar acceso por falta de permisos | ✗ | ✗ | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ |
| Mover el libro al estante seleccionado | ✓ | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ |
| Bloquear eliminación no autorizada | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ |

### Criterios de validación utilizados

| Elemento | Valor válido | Valor inválido |
| :--- | :--- | :--- |
| Título del libro | Cadena de texto obligatoria con longitud mínima de 1 carácter y máxima de 255 caracteres. Puede contener letras, números, espacios y caracteres especiales aceptados por el sistema. | Campo vacío, título con 0 caracteres, título superior a 255 caracteres o caracteres rechazados por la validación del sistema. |
| Descripción del libro | Texto opcional con una longitud máxima de 255 caracteres. Puede contener letras, números, espacios y caracteres especiales permitidos. | Descripción superior a 255 caracteres o contenido rechazado por la validación del sistema. |
| Imagen de portada | Archivo de imagen válido con extensión permitida por el sistema y tamaño dentro de los límites configurados para carga de archivos en PHP (`upload_max_filesize` y `post_max_size`). | Archivo con formato no permitido, archivo corrupto o tamaño superior al límite configurado para carga de archivos. |
| Creación de libros | Usuario autenticado con permiso de creación de libros y datos obligatorios completos. El libro debe registrarse y aparecer en el listado de libros disponibles. | Usuario sin permiso intenta crear un libro, se envía el formulario sin título o se registran datos inválidos. |
| Edición de libros | Usuario autorizado puede modificar título, descripción, imagen de portada, ubicación y configuración permitida del libro existente. | Usuario sin permiso intenta modificar un libro o se actualiza un libro inexistente. |
| Copia de libros | El sistema genera un nuevo libro con identificador diferente conservando la estructura definida de capítulos y páginas sin sobrescribir el libro original. | La copia reemplaza el libro original, genera un identificador duplicado o no conserva la estructura esperada. |
| Movimiento de libros | El libro puede trasladarse únicamente hacia un estante existente donde el usuario tenga permisos de modificación. | Se intenta mover el libro hacia un estante inexistente o donde el usuario no posee permisos suficientes. |
| Ordenamiento de capítulos y páginas | El usuario autorizado puede modificar el orden de los elementos pertenecientes al libro y los cambios se mantienen después de guardar. | Usuario sin permisos modifica el orden o el sistema permite mover elementos restringidos sin autorización. |
| Eliminación de libros | Usuario con permiso de eliminación puede ejecutar la eliminación lógica (`soft delete`). El libro deja de aparecer en listados activos y búsquedas visibles. | Usuario sin permisos elimina un libro o el sistema elimina físicamente información que debe conservarse. |
| Visualización del libro | El usuario puede visualizar el libro y sus capítulos/páginas únicamente si posee permisos efectivos sobre el recurso. | Usuario sin permiso visualiza el libro, sus capítulos o páginas mediante listado o URL directa. |
| Permisos sobre contenido asociado | Los capítulos y páginas mantienen las reglas de permisos definidas para cada elemento al visualizar, ordenar o modificar el libro. | El sistema muestra o permite modificar capítulos y páginas restringidas sin permisos correspondientes. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-10-01 | Crear libro con título y descripción válidos | Crear libro y mostrarlo en Books. | f+ |
| 2 | CPF-10-02 | Crear libro con título vacío | Rechazar por campo obligatorio. | f- |
| 3 | CPF-10-03 | Crear libro con título que excede la longitud máxima permitida (256 caracteres) | Rechazar el formulario por longitud de nombre inválida. | f- |
| 4 | CPF-10-04 | Editar descripción de libro existente | Guardar y mostrar descripción actualizada. | f+ |
| 5 | CPF-10-05 | Crear libro con título repetido | Generar identificador único sin colisionar. | f+ |
| 6 | CPF-10-06 | Subir imagen de portada válida | Mostrar portada en vista del libro. | f+ |
| 7 | CPF-10-07 | Quitar imagen de portada | Eliminar relación visual y usar vista por defecto. | f+ |
| 8 | CPF-10-08 | Copiar libro con capítulos y páginas | Crear copia conservando estructura esperada. | f+ |
| 9 | CPF-10-09 | Mover libro hacia un estante | Mostrar libro en el estante destino. | f+ |
| 10 | CPF-10-10 | Visualizar libros autorizados y su contenido (capítulos/páginas) respetando permisos | Mostrar el libro en el listado y su vista de detalle solo si el usuario tiene permiso; el contenido anidado (capítulos/páginas) refleja los permisos del usuario. | f+ |
| 11 | CPF-10-11 | Ordenar capítulos y páginas dentro de un libro, respetando permisos de cada elemento movido | Guardar el nuevo orden y aplicarlo a la vista del libro; si el usuario no tiene permiso de update/create/delete sobre algún elemento movido, esa parte del reordenamiento no se aplica. | f+ |
| 12 | CPF-10-12 | Eliminar libro con permisos adecuados; denegar la eliminación a un usuario sin permiso | El libro se elimina (soft delete) y deja de aparecer en listados/búsquedas visibles; un usuario sin permiso no puede eliminarlo. | f+ |
| 13 | CPF-10-13 | Usuario Viewer intenta crear libro | Ocultar opción o denegar acceso. | f- |
| 14 | CPF-10-14 | Libro restringido no visible para usuario sin permiso | Ocultar del listado y denegar URL directa. | f- |

---

### 9.11 RF-011 — Gestión de capítulos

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
| 1 | CPF-11-01 | Crear capítulo dentro de libro válido | Crear capítulo y mostrarlo en el índice del libro. | f+ |
| 2 | CPF-11-02 | Crear capítulo con nombre vacío | Rechazar por campo obligatorio. | f- |
| 3 | CPF-11-03 | Crear capítulo con nombre largo dentro del límite | Aceptar y guardar capítulo. | f+ |
| 4 | CPF-11-04 | Editar descripción de capítulo | Guardar cambios correctamente. | f+ |
| 5 | CPF-11-05 | Mover capítulo a otro libro autorizado | Mostrar capítulo en libro destino. | f+ |
| 6 | CPF-11-06 | Copiar capítulo con páginas asociadas | Crear copia con estructura esperada. | f+ |
| 7 | CPF-11-07 | Reordenar páginas dentro de capítulo | Persistir nuevo orden. | f+ |
| 8 | CPF-11-08 | Eliminar capítulo con confirmación | Eliminar o enviar a papelera junto con contenido según regla. | f+ |
| 9 | CPF-11-09 | Cancelar eliminación de capítulo | Mantener capítulo activo. | f+ |
| 10 | CPF-11-10 | Usuario con solo lectura visualiza capítulo | Permitir vista sin opciones de edición. | f+ |
| 11 | CPF-11-11 | Usuario sin permiso intenta editar capítulo | Denegar edición. | f- |
| 12 | CPF-11-12 | Acceso directo a capítulo restringido | Denegar acceso si no tiene permiso de vista. | f- |

---

### 9.12 RF-012 — Gestión de páginas, editor y borradores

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
| 1 | CPF-12-01 | Crear página en libro con título y contenido válidos | Guardar página y mostrarla en el libro. | f+ |
| 2 | CPF-12-02 | Crear página con título vacío | Rechazar o impedir publicación por campo obligatorio. | f- |
| 3 | CPF-12-03 | Crear página con contenido vacío | Aplicar regla del sistema y mostrar validación si corresponde. | f- |
| 4 | CPF-12-04 | Editar contenido de página publicada | Guardar cambios y reflejarlos en la vista. | f+ |
| 5 | CPF-12-05 | Guardar contenido con formato Markdown válido | Renderizar formato correctamente en la página. | f+ |
| 6 | CPF-12-06 | Guardar contenido desde editor visual | Mantener estructura visual después de publicar. | f+ |
| 7 | CPF-12-07 | Guardar borrador sin publicar | Conservar borrador sin afectar versión publicada. | f+ |
| 8 | CPF-12-08 | Publicar borrador existente | Actualizar versión visible con contenido del borrador. | f+ |
| 9 | CPF-12-09 | Recuperar borrador al volver al editor | Mostrar contenido guardado previamente. | f+ |
| 10 | CPF-12-10 | Cancelar edición sin publicar | Mantener la versión publicada anterior. | f+ |
| 11 | CPF-12-11 | Editar página abierta simultáneamente por otro usuario | Mostrar advertencia o control de edición concurrente. | f- |
| 12 | CPF-12-12 | Liberar bloqueo de edición al salir correctamente | Permitir edición posterior por otro usuario autorizado. | f+ |
| 13 | CPF-12-13 | Autoguardado durante edición prolongada | Conservar cambios temporales como borrador. | f+ |
| 14 | CPF-12-14 | Eliminar página con confirmación | Enviar página a papelera o eliminar según regla. | f+ |
| 15 | CPF-12-15 | Usuario Viewer intenta editar página | Ocultar botón de edición y denegar URL directa. | f- |
| 16 | CPF-12-16 | Crear página dentro de capítulo autorizado | Guardar página en la ubicación seleccionada. | f+ |
| 17 | CPF-12-17 | Crear página en raíz de libro autorizado | Mostrar página en índice del libro. | f+ |
| 18 | CPF-12-18 | Título con caracteres especiales | Normalizar identificador y guardar título visible. | f+ |
| 19 | CPF-12-19 | Título por encima del límite permitido | Rechazar o truncar según validación esperada. | f- |
| 20 | CPF-12-20 | Contenido con script HTML potencialmente peligroso | Sanitizar o bloquear contenido para evitar ejecución no autorizada. | f- |

---

### 9.13 RF-013 — Historial y revisiones de páginas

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
| 1 | CPF-13-01 | Generar revisión al editar una página | Crear registro histórico con fecha y usuario. | f+ |
| 2 | CPF-13-02 | Listar historial de revisiones | Mostrar versiones disponibles ordenadas. | f+ |
| 3 | CPF-13-03 | Visualizar contenido de una revisión anterior | Mostrar la versión seleccionada sin modificar actual. | f+ |
| 4 | CPF-13-04 | Comparar revisión anterior con actual | Mostrar diferencias entre versiones. | f+ |
| 5 | CPF-13-05 | Restaurar revisión anterior | Reemplazar contenido actual por versión restaurada. | f+ |
| 6 | CPF-13-06 | Usuario sin permiso intenta restaurar revisión | Denegar acción de restauración. | f- |

---

### 9.14 RF-014 — Plantillas de páginas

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
| 1 | CPF-14-01 | Crear plantilla con nombre y contenido válidos | Guardar plantilla y mostrarla como disponible. | f+ |
| 2 | CPF-14-02 | Aplicar plantilla al crear página | Insertar contenido base en el editor. | f+ |
| 3 | CPF-14-03 | Editar contenido de plantilla existente | Guardar cambios y usarlos en nuevas páginas. | f+ |
| 4 | CPF-14-04 | Eliminar plantilla permitida | Retirar plantilla de la lista sin afectar páginas ya creadas. | f+ |

---

### 9.15 RF-015 — Adjuntos e imágenes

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
| Partición de equivalencia | Se separan archivos válidos e inválidos según su tipo, contenido y formato. También se diferencian enlaces válidos, archivos no compatibles, imágenes válidas e imágenes corruptas. |
| Análisis de valores límite | Se comprueba la aceptación de archivos dentro del tamaño máximo configurado y el rechazo de archivos que exceden dicho límite. |
| Control de acceso | Se valida que solo los usuarios con permisos específicos puedan gestionar adjuntos, mientras que los usuarios autorizados para visualizar una página puedan descargar sus archivos cuando corresponda. |
| Casos de uso | Se recorren flujos completos como subir un adjunto, agregar un enlace, descargar un archivo, cargar una imagen e insertarla dentro de una página. |
| Transición de estados | Se verifica el cambio de una imagen desde el estado de archivo cargado en la galería hasta quedar insertada y publicada dentro del contenido de una página. |
| Manejo de errores | Se comprueba que BookStack rechace archivos demasiado grandes, formatos no permitidos, archivos que no son imágenes y archivos de imagen vacíos o corruptos. |


**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CPF-15-01 | Subir adjunto PDF válido a una página | Adjuntar archivo y mostrarlo en la lista. | f+ |
| 2 | CPF-15-02 | Agregar adjunto tipo enlace válido | Registrar enlace adjunto y mostrarlo en la lista. | f+ |
| 3 | CPF-15-03 | Usuario Editor sin permiso de adjuntos intenta gestionar adjuntos | Ocultar o denegar acceso a la gestión de adjuntos. | f- |
| 4 | CPF-15-04 | Subir archivo dentro del tamaño máximo permitido | Aceptar carga y permitir descarga. | f+ |
| 5 | CPF-15-05 | Subir archivo por encima del tamaño máximo | Rechazar carga por límite excedido. | f- |
| 6 | CPF-15-06 | Descargar adjunto con usuario autorizado | Iniciar descarga del archivo correcto. | f+ |
| 7 | CPF-15-07 | Subir imagen PNG válida | Cargar imagen y mostrar miniatura. | f+ |
| 8 | CPF-15-08 | Subir archivo no imagen desde gestor de imágenes | Rechazar por tipo de archivo inválido. | f- |
| 9 | CPF-15-09 | Insertar imagen subida en el editor | Mostrar imagen dentro del contenido de página. | f+ |
| 10 | CPF-15-10 | Subir imagen vacía o corrupta | Rechazar archivo por contenido inválido. | f- |

---

### 9.16 RF-016 — Búsqueda, filtros y selectores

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
| 1 | CPF-16-01 | Buscar término exacto presente en una página | Mostrar página coincidente en resultados. | f+ |
| 2 | CPF-16-02 | Buscar término parcial | Mostrar resultados relacionados. | f+ |
| 3 | CPF-16-03 | Buscar término inexistente | Mostrar estado sin resultados. | f- |
| 4 | CPF-16-04 | Buscar con caracteres especiales | Procesar sin error y mostrar coincidencias válidas o vacío. | f- |
| 5 | CPF-16-05 | Filtrar búsqueda por tipo página | Mostrar solo páginas coincidentes. | f+ |
| 6 | CPF-16-06 | Filtrar búsqueda por etiquetas | Mostrar contenido asociado a la etiqueta. | f+ |
| 7 | CPF-16-07 | Buscar contenido privado con usuario sin permiso | No mostrar contenido restringido. | f- |
| 8 | CPF-16-08 | Usar selector de página para mover contenido | Mostrar destinos autorizados. | f+ |
| 9 | CPF-16-09 | Autocompletado de búsqueda con término válido | Sugerir elementos coincidentes. | f+ |
| 10 | CPF-16-10 | Paginación de resultados numerosos | Permitir navegar resultados sin duplicidades visibles. | f+ |

---

### 9.17 RF-017 — Comentarios, favoritos, etiquetas y seguimiento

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
| 1 | CPF-17-01 | Crear comentario válido en una página | Publicar comentario y mostrarlo en la página. | f+ |
| 2 | CPF-17-02 | Crear comentario vacío | Rechazar publicación por contenido obligatorio. | f- |
| 3 | CPF-17-03 | Editar comentario propio | Guardar cambios del comentario. | f+ |
| 4 | CPF-17-04 | Eliminar comentario propio | Retirar comentario de la página. | f+ |
| 5 | CPF-17-05 | Administrador elimina comentario de otro usuario | Eliminar comentario con privilegio administrativo. | f+ |
| 6 | CPF-17-06 | Usuario sin permiso intenta comentar | Denegar formulario o publicación. | f- |
| 7 | CPF-17-07 | Marcar página como favorita | Agregar página a favoritos del usuario. | f+ |
| 8 | CPF-17-08 | Quitar página de favoritos | Retirar página de favoritos. | f+ |
| 9 | CPF-17-09 | Agregar etiqueta válida a contenido | Guardar etiqueta y permitir filtrado posterior. | f+ |
| 10 | CPF-17-10 | Seguir y dejar de seguir una página | Actualizar estado de seguimiento correctamente. | f+ |

---

### 9.18 RF-018 — Ordenamiento, movimiento, copia y conversión de contenido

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
| 1 | CPF-18-01 | Reordenar capítulos y páginas dentro de un libro | Persistir nuevo orden en el índice. | f+ |
| 2 | CPF-18-02 | Enviar orden inválido o incompleto | Rechazar o conservar orden anterior. | f- |
| 3 | CPF-18-03 | Mover página hacia un capítulo autorizado | Mostrar página en nuevo capítulo. | f+ |
| 4 | CPF-18-04 | Mover página hacia raíz de libro autorizado | Mostrar página en índice principal del libro. | f+ |
| 5 | CPF-18-05 | Mover capítulo hacia otro libro autorizado | Mostrar capítulo en libro destino. | f+ |
| 6 | CPF-18-06 | Copiar página manteniendo original | Crear copia sin modificar la página origen. | f+ |
| 7 | CPF-18-07 | Copiar capítulo con páginas internas | Crear capítulo copia con páginas asociadas. | f+ |
| 8 | CPF-18-08 | Copiar libro completo | Duplicar estructura con identificadores únicos. | f+ |
| 9 | CPF-18-09 | Verificar slug único luego de copiar contenido | Evitar colisiones en rutas amigables. | f+ |
| 10 | CPF-18-10 | Convertir página en capítulo cuando aplique | Reorganizar contenido según regla del sistema. | f+ |
| 11 | CPF-18-11 | Mover contenido a destino sin permiso | Denegar acción y mantener ubicación original. | f- |
| 12 | CPF-18-12 | Mover elemento hacia la misma ubicación | No generar duplicados ni errores visibles. | f+ |

---

### 9.19 RF-019 — Exportación, importación, papelera y restauración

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
| 1 | CPF-19-01 | Exportar página en PDF | Generar archivo PDF descargable con contenido de la página. | f+ |
| 2 | CPF-19-02 | Exportar página en HTML | Generar archivo HTML con estructura esperada. | f+ |
| 3 | CPF-19-03 | Exportar página en Markdown | Generar archivo Markdown con contenido textual. | f+ |
| 4 | CPF-19-04 | Exportar página en texto plano | Generar archivo de texto legible. | f+ |
| 5 | CPF-19-05 | Exportar capítulo completo | Generar archivo con páginas incluidas según formato. | f+ |
| 6 | CPF-19-06 | Exportar libro completo | Generar exportación con estructura del libro. | f+ |
| 7 | CPF-19-07 | Usuario sin permiso intenta exportar contenido privado | Denegar exportación del recurso restringido. | f- |
| 8 | CPF-19-08 | Exportar recurso inexistente | Retornar error controlado o 404. | f- |
| 9 | CPF-19-09 | Importar archivo válido de BookStack | Crear contenido importado en ubicación seleccionada. | f+ |
| 10 | CPF-19-10 | Importar archivo con formato no soportado | Rechazar importación e indicar formato inválido. | f- |
| 11 | CPF-19-11 | Importar sin seleccionar archivo | Rechazar por archivo obligatorio. | f- |
| 12 | CPF-19-12 | Importar archivo que excede tamaño permitido | Rechazar por límite de tamaño. | f- |
| 13 | CPF-19-13 | Eliminar página y enviarla a papelera | Mover página a papelera y ocultarla del índice normal. | f+ |
| 14 | CPF-19-14 | Eliminar capítulo y enviarlo a papelera | Mover capítulo y contenido asociado según regla. | f+ |
| 15 | CPF-19-15 | Eliminar libro y enviarlo a papelera | Mover libro a papelera con su estructura. | f+ |
| 16 | CPF-19-16 | Consultar papelera como administrador | Mostrar elementos eliminados. | f+ |
| 17 | CPF-19-17 | Restaurar página desde papelera | Volver a mostrar página en ubicación válida. | f+ |
| 18 | CPF-19-18 | Restaurar libro desde papelera | Restaurar estructura del libro. | f+ |
| 19 | CPF-19-19 | Eliminar definitivamente una página | Retirar elemento sin opción normal de restauración. | f+ |
| 20 | CPF-19-20 | Usuario sin permiso intenta restaurar contenido | Denegar acción. | f- |
| 21 | CPF-19-21 | Restaurar contenido cuyo padre fue eliminado | Aplicar ubicación válida o mostrar advertencia controlada. | f- |
| 22 | CPF-19-22 | Vaciar papelera o eliminar lote autorizado | Eliminar elementos seleccionados según permisos. | f+ |

---

### 9.20 RF-020 — API REST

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
| 1 | CPF-20-01 | Consultar libros mediante API con token válido | Retornar 200 y lista JSON de libros autorizados. | f+ |
| 2 | CPF-20-02 | Consultar API sin token | Retornar 401 no autenticado. | f- |
| 3 | CPF-20-03 | Consultar API con token inválido | Retornar 401 o error de autenticación. | f- |
| 4 | CPF-20-04 | Crear libro por API con JSON válido | Crear recurso y retornar respuesta JSON de éxito. | f+ |
| 5 | CPF-20-05 | Crear libro por API sin campo obligatorio | Retornar error de validación 422 o equivalente. | f- |
| 6 | CPF-20-06 | Consultar recurso inexistente por API | Retornar 404 sin error interno. | f- |
| 7 | CPF-20-07 | Actualizar libro por API con datos válidos | Modificar recurso y retornar datos actualizados. | f+ |
| 8 | CPF-20-08 | Eliminar libro por API con permiso válido | Eliminar recurso y retornar 204 o respuesta esperada. | f+ |
| 9 | CPF-20-09 | Usuario Viewer intenta eliminar por API | Retornar 403 por permisos insuficientes. | f- |
| 10 | CPF-20-10 | Listar páginas por API respetando permisos | No incluir páginas privadas no autorizadas. | f+ |
| 11 | CPF-20-11 | Crear página por API en libro autorizado | Crear página y mostrarla en interfaz web. | f+ |
| 12 | CPF-20-12 | Actualizar página por API con título vacío | Retornar error de validación. | f- |
| 13 | CPF-20-13 | Enviar JSON mal formado | Retornar error controlado sin excepción 500. | f- |
| 14 | CPF-20-14 | Verificar formato JSON de respuesta exitosa | Retornar cabecera y estructura JSON esperada. | f+ |
| 15 | CPF-20-15 | Paginar resultados de API | Retornar metadatos o enlaces de paginación según implementación. | f+ |
| 16 | CPF-20-16 | Usar token revocado | Rechazar solicitud como no autorizada. | f- |
| 17 | CPF-20-17 | Usar método HTTP no permitido | Retornar 405 o respuesta controlada. | f- |
| 18 | CPF-20-18 | Crear adjunto o recurso relacionado por API cuando aplique | Registrar recurso y asociarlo correctamente al contenido. | f+ |

---

### 9.21 RF-021 — Gestión de etiquetas de contenido

| Campo | Detalle |
|:---|:---|
| **ID de funcionalidad** | RF-021 |
| **Funcionalidad** | Gestión de etiquetas de contenido |
| **Descripción** | Permite crear, editar, eliminar y consultar etiquetas asociadas a estantes, libros, capítulos y páginas. |
| **Requisito asociado** | RF-021 – Gestión de etiquetas de contenido |
| **Precondiciones** | Existe contenido editable y usuarios con permisos de edición y visualización. |
| **Datos de entrada** | Nombres y valores de etiqueta válidos, vacíos, extensos y duplicados. |
| **Pasos generales de ejecución** | 1. Abrir un recurso autorizado. <br>2. Agregar, modificar o eliminar etiquetas. <br>3. Guardar el contenido. <br>4. Verificar persistencia, búsqueda y validaciones. |
| **Técnicas de prueba** | Partición de equivalencia, valores límite, casos de uso y pruebas negativas |
| **Prioridad** | Media |

**Análisis de técnicas**

| Técnica | Aplicación en este requisito |
|:---|:---|
| Partición de equivalencia | Se separan etiquetas válidas, incompletas y duplicadas. |
| Análisis de valores límite | Se evalúan nombres de longitud extensa y valores vacíos. |
| Casos de uso | Se recorren los flujos de alta, edición, eliminación y búsqueda por etiqueta. |
| Pruebas negativas | Se valida el comportamiento ante duplicados y datos extremos. |

**Catálogo de pruebas**

| #CP | ID | Datos de entrada / Escenario | Resultado esperado | Obs |
|:---|:---|:---|:---|:---|
| 1 | CPF-21-01 | Agregar etiqueta con nombre y valor a una página | Guardar la etiqueta y mostrarla en la vista de la página. | f+ |
| 2 | CPF-21-02 | Agregar etiqueta solo con nombre y sin valor | Guardar la etiqueta simple si el sistema permite valor vacío. | f+ |
| 3 | CPF-21-03 | Editar etiqueta existente en una página | Actualizar el nombre o valor y reflejar el cambio. | f+ |
| 4 | CPF-21-04 | Eliminar etiqueta de una página | Retirar la etiqueta sin modificar el contenido de la página. | f+ |
| 5 | CPF-21-05 | Agregar etiqueta a un libro | Guardar la etiqueta y mostrarla en la vista del libro. | f+ |
| 6 | CPF-21-06 | Agregar etiqueta a un capítulo | Guardar la etiqueta y mostrarla en la vista del capítulo. | f+ |
| 7 | CPF-21-07 | Agregar etiqueta a un estante | Guardar la etiqueta y mostrarla en la vista del estante. | f+ |
| 8 | CPF-21-08 | Buscar contenido mediante etiqueta existente | Mostrar el contenido asociado, respetando los permisos. | f+ |
| 9 | CPF-21-09 | Guardar etiqueta con nombre de longitud extensa | Rechazar, limitar o advertir el uso de una etiqueta excesivamente larga. | f- |
| 10 | CPF-21-10 | Agregar etiqueta duplicada en el mismo contenido | Impedir, consolidar o evitar la duplicidad exacta. | f- |

---

## 10. Matriz de trazabilidad

| RF | Casos de prueba asociados | Técnica aplicada | Casos mínimos | Casos diseñados |
|---|---|---|---:|---:|
| RF-001 | CPF-01-01 al CPF-01-12 | Partición de equivalencia, valores límite y pruebas negativas | 3 | 12 |
| RF-002 | CPF-02-01 al CPF-02-08 | Partición de equivalencia y casos de uso | 3 | 8 |
| RF-003 | CPF-03-01 al CPF-03-08 | Tabla de decisión y transición de estados | 3 | 8 |
| RF-004 | CPF-04-01 al CPF-04-04 | Partición de equivalencia y valores límite | 3 | 4 |
| RF-005 | CPF-05-01 al CPF-05-15 | Partición de equivalencia, valores límite y casos de uso | 3 | 15 |
| RF-006 | CPF-06-01 al CPF-06-15 | Partición de equivalencia y transición de estados | 3 | 15 |
| RF-007 | CPF-07-01 al CPF-07-15 | Tabla de decisión y pruebas negativas | 3 | 15 |
| RF-008 | CPF-08-01 al CPF-08-10 | Tabla de decisión | 3 | 10 |
| RF-009 | CPF-09-01 al CPF-09-11 | Casos de uso, partición de equivalencia y valores límite | 3 | 11 |
| RF-010 | CPF-10-01 al CPF-10-14 | Valores límite, casos de uso y pruebas negativas | 3 | 14 |
| RF-011 | CPF-11-01 al CPF-11-12 | Casos de uso, valores límite y pruebas negativas | 3 | 12 |
| RF-012 | CPF-12-01 al CPF-12-20 | Transición de estados, valores límite y casos de uso | 3 | 20 |
| RF-013 | CPF-13-01 al CPF-13-06 | Transición de estados y casos de uso | 3 | 6 |
| RF-014 | CPF-14-01 al CPF-14-04 | Casos de uso y partición de equivalencia | 3 | 4 |
| RF-015 | CPF-15-01 al CPF-15-10 | Valores límite, partición de equivalencia y pruebas negativas | 3 | 10 |
| RF-016 | CPF-16-01 al CPF-16-10 | Partición de equivalencia y pruebas negativas | 3 | 10 |
| RF-017 | CPF-17-01 al CPF-17-10 | Casos de uso y partición de equivalencia | 3 | 10 |
| RF-018 | CPF-18-01 al CPF-18-12 | Casos de uso, transición de estados y pruebas negativas | 3 | 12 |
| RF-019 | CPF-19-01 al CPF-19-22 | Partición de equivalencia, transición de estados y valores límite | 3 | 22 |
| RF-020 | CPF-20-01 al CPF-20-18 | Partición de equivalencia, pruebas negativas y valores límite | 3 | 18 |
| RF-021 | CPF-21-01 al CPF-21-10 | Partición de equivalencia, valores límite, casos de uso y pruebas negativas | 3 | 10 |
| **TOTAL** | **CPF-01-01 al CPF-21-10** | **Numeración independiente por RF** | **63** | **246** |

---


## 11. Métodos y herramientas

### 11.1 Gestión y planificación

- **Gestión de documentación:** GitHub Wiki.
- **Gestión de incidencias:** GitHub Issues.
- **Seguimiento de cambios:** Pull Requests del repositorio.
- **Control de versiones:** Git.
- **Evidencias:** Capturas de pantalla, comentarios en issue/PR y registros del entorno.

### 11.2 Ejecución manual

La ejecución de los casos se realizará desde el navegador web, validando los resultados visibles en la interfaz de BookStack y, cuando sea necesario, mediante rutas directas o respuestas de API.

### 11.3 Herramientas de apoyo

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

## 12. Conclusiones

Se diseñaron **246 casos de prueba funcionales de caja negra** para BookStack, distribuidos en **21 requisitos funcionales**. El catálogo cubre autenticación, usuarios, roles, permisos, estantes, libros, capítulos, páginas, adjuntos, imágenes, búsqueda, comentarios, etiquetas, exportación, importación, papelera y API REST.

La numeración modular `CPF-XX-YY` permite identificar directamente el requisito funcional asociado a cada caso y facilita agregar nuevos escenarios sin renumerar todo el catálogo.

El diseño mantiene trazabilidad entre los requisitos funcionales, las técnicas de prueba y los casos diseñados. Esto permite realizar la ejecución por módulos y priorizar funcionalidades críticas como autenticación, permisos, gestión de páginas, archivos, etiquetas, exportación y API REST.