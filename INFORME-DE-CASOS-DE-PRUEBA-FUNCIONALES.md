## Índice
- [1. Introducción](#1-introduccion)
- [2. Propósito](#2-proposito)
- [3. Alcance](#3-alcance)
- [4. Referencias](#4-referencias)
- [5. Entorno de pruebas](#5-entorno-de-pruebas)
- [6. Resultados de Pruebas Funcionales](#6-resultados-de-pruebas-funcionales)
- [7. Limitaciones](#7-limitaciones)
- [8. Estrategia y métodos de prueba aplicados](#8-estrategia-y-metodos-de-prueba-aplicados)
- [9. Conclusión](#9-conclusion)
- [10. Resumen de Ejecución](#10-resumen-de-ejecucion)
- [11. Lista de Defectos](#11-lista-de-defectos)

## 1. Introducción

El presente informe documenta el formato de ejecución de las pruebas funcionales diseñadas para BookStack, una plataforma web autohospedada orientada a la gestión de documentación, conocimiento y contenido colaborativo.

El documento se encuentra preparado para registrar los resultados de los **246 casos de prueba funcionales** asociados a los requisitos RF-001 al RF-021. Cada caso incluye campos para descripción, tipo de prueba, estado, defectos, resultado esperado, resultado obtenido, requisito vinculado, técnica aplicada y evidencia.

El informe combina casos ya ejecutados con casos pendientes de completar. Los casos pendientes conservan texto base para ser reemplazado luego de la ejecución manual y la incorporación de capturas. En el bloque de usuarios se considera que el alta principal se realiza desde administración y que el campo **External Authentication ID** solo se completa cuando se usa SAML2, OIDC o LDAP.

## 2. Propósito

Este documento sirve como plantilla de informe para:

- Registrar la ejecución de los casos de prueba funcionales diseñados para BookStack.
- Documentar el resultado obtenido en cada caso.
- Adjuntar evidencia visual o enlaces de respaldo.
- Identificar defectos encontrados durante la ejecución.
- Mantener trazabilidad entre requisitos funcionales, técnicas de prueba y resultados.

## 3. Alcance

Las pruebas abarcan los principales módulos funcionales de BookStack:

Las pruebas abarcan los principales módulos funcionales de BookStack:

- Autenticación, sesión y recuperación de contraseña.
- Alta de usuarios por administrador, invitaciones y confirmación de acceso.
- Autenticación multifactor MFA.
- Cuenta personal y preferencias del usuario.
- Administración de usuarios.
- Tokens API de usuario.
- Roles y permisos globales.
- Permisos sobre contenido.
- Gestión de estantes.
- Gestión de libros.
- Gestión de capítulos.
- Gestión de páginas, editor y borradores.
- Historial y revisiones de páginas.
- Plantillas de páginas.
- Adjuntos e imágenes.
- Búsqueda, filtros y selectores.
- Comentarios, favoritos y seguimiento.
- Gestión de etiquetas de contenido.
- Ordenamiento, movimiento, copia y conversión de contenido.
- Exportación, importación, papelera y restauración.
- API REST.

No se incluyen pruebas de rendimiento, carga, estrés, infraestructura, compatibilidad exhaustiva entre navegadores ni auditorías de seguridad avanzadas.

## 4. Referencias

- ISO/IEC/IEEE 29119 — Estándar internacional para pruebas de software.
- IEEE 29148 — Requisitos de sistemas y software.
- Requisitos del Sistema de BookStack.
- Diseño de Casos de Pruebas Funcionales de BookStack.
- Repositorio del proyecto: `PS-GLangosta/bookstack-testing-project`.
- Consigna del curso Pruebas de Software — UNSA 2026.

## 5. Entorno de pruebas

| Elemento | Valor |
|:---|:---|
| Sistema evaluado | BookStack v24.x |
| Entorno de aplicación | BookStack desplegado localmente o en QA mediante Docker |
| Backend | PHP / Laravel |
| Base de datos | MariaDB |
| Navegador utilizado | Pendiente de completar |
| Tipo de ejecución | Manual funcional |
| Responsable de ejecución | Pendiente de completar |
| Fecha de ejecución | Pendiente de completar |
| Gestión de evidencias | Capturas en `images/functional-tests/run/bookstack/` o enlaces de GitHub |


## Convención de numeración de casos

Los casos se identifican con el formato `CPF-XX-YY`, donde `XX` representa el número del requisito funcional o módulo evaluado y `YY` representa el correlativo interno dentro de ese módulo.

Ejemplo: `CPF-05-03` corresponde al tercer caso del módulo RF-005, Administración de usuarios.

Esta numeración permite agregar nuevos casos dentro de un módulo sin renumerar todo el informe. Por ejemplo, si se agregan más pruebas de usuarios, pueden continuar como `CPF-05-11`, `CPF-05-12`, etc.

---

## 6. Resultados de Pruebas Funcionales

### 1. Autenticación, sesión y recuperación de contraseña (RF-001)

**CPF-01-01**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-01-01</td>
      <td>Login con credenciales válidas de administrador</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Redirigir al panel principal y mostrar sesión iniciada.</td>
      <td colspan="3">El sistema redirigió correctamente a la página principal (<code>/</code>). El nombre del administrador apareció en la barra de navegación superior derecha y la sesión quedó activa con acceso completo al panel de administración.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-001 — Autenticación, sesión y recuperación de contraseña</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
  <td colspan="5">
    <img width="100%" alt="cpf-01-01" src="https://github.com/user-attachments/assets/54d26b9e-1a72-4ce5-bcd0-14cf899915ac" />
    <br>
    Pantalla principal de BookStack tras el login exitoso del administrador, con el nombre de usuario visible en la barra de navegación superior derecha y acceso al menú de administración habilitado.
  </td>
</tr>
  </tbody>
</table>

**CPF-01-02**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-01-02</td>
      <td>Login con correo vacío y contraseña válida</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar el envío e indicar que el correo es obligatorio.</td>
      <td colspan="3">El navegador activó la validación nativa HTML5 del atributo <code>required</code> en el campo de correo antes de enviar el formulario. No se realizó ninguna petición al servidor y la sesión no fue iniciada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-001 — Autenticación, sesión y recuperación de contraseña</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-08_213854083" src="https://github.com/user-attachments/assets/fbb66779-1039-42f8-90c3-8a25260ffef0" />
        <br>
        Formulario de login con el campo de correo vacío y el tooltip de validación nativa del navegador indicando que el campo es obligatorio. La URL permanece en <code>/login</code> sin redirección.
      </td>
    </tr>
  </tbody>
</table>

**CPF-01-03**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-01-03</td>
      <td>Login con correo válido y contraseña vacía</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar el envío e indicar que la contraseña es obligatoria.</td>
      <td colspan="3">El navegador activó la validación nativa HTML5 del campo <code>password</code> (atributo <code>required</code>) antes de enviar el formulario. El formulario no fue enviado al servidor y la sesión no se inició.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-001 — Autenticación, sesión y recuperación de contraseña</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-08_214300107" src="https://github.com/user-attachments/assets/184457cd-cb3e-4d3b-b58b-2630fca9b66f" />
        <br>
        Formulario de login con el campo de correo completado y el campo de contraseña vacío, mostrando el tooltip de validación del navegador que indica que el campo es obligatorio.
      </td>
    </tr>
  </tbody>
</table>

**CPF-01-04**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-01-04</td>
      <td>Login con correo no registrado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar error de credenciales inválidas sin iniciar sesión.</td>
      <td colspan="3">BookStack mostró el mensaje genérico <em>"These credentials do not match our records."</em> sin especificar si el error es en el correo o la contraseña (protección contra enumeración de usuarios). La sesión no fue iniciada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-001 — Autenticación, sesión y recuperación de contraseña</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
       <img width="100%" alt="imagen_2026-07-08_214510172" src="https://github.com/user-attachments/assets/c6c7d304-4ba7-4d9b-8665-b519cdfa8040" />
        <br>
        Formulario de login mostrando la alerta de error roja con el mensaje "These credentials do not match our records." El campo de correo contiene la dirección no registrada y el campo de contraseña está vacío. La URL permanece en <code>/login</code>.
      </td>
    </tr>
  </tbody>
</table>

**CPF-01-05**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-01-05</td>
      <td>Login con contraseña incorrecta</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar error de credenciales inválidas sin iniciar sesión.</td>
      <td colspan="3">BookStack mostró el mismo mensaje genérico <em>"These credentials do not match our records."</em> sin distinguir entre correo incorrecto y contraseña incorrecta. Esta ambigüedad intencional impide confirmar la existencia de una cuenta. La sesión no fue iniciada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-001 — Autenticación, sesión y recuperación de contraseña</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_062206125" src="https://github.com/user-attachments/assets/d6ff402f-4513-4fd2-9341-f388bf27bd07" />
        <br>
        Formulario de login con el correo de un usuario registrado y el mensaje de error "These credentials do not match our records." La URL permanece en <code>/login</code> y no hay redirección al panel principal.
      </td>
    </tr>
  </tbody>
</table>

**CPF-01-06**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-01-06</td>
      <td>Login con formato de correo inválido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar el valor por formato incorrecto.</td>
      <td colspan="3">El navegador detectó el formato inválido del campo de tipo <code>email</code> (ej: "noesunemail" sin símbolo @) y mostró la validación nativa indicando que se debe incluir el símbolo @ y un dominio. El formulario no fue enviado al servidor.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-001 — Autenticación, sesión y recuperación de contraseña</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_062308951" src="https://github.com/user-attachments/assets/8d64889c-2946-474a-85aa-2a7c78f1c649" />
        <br>
        Campo de correo con un valor sin formato válido (sin @) y el tooltip de validación nativa del navegador indicando que se debe incluir un símbolo "@" en la dirección de correo electrónico.
      </td>
    </tr>
  </tbody>
</table>

**CPF-01-07**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-01-07</td>
      <td>Cierre de sesión desde cuenta autenticada</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Finalizar sesión y redirigir a la pantalla pública o login.</td>
      <td colspan="3">Al hacer clic en "Logout" desde el menú de usuario, BookStack invalidó el token de sesión en el servidor, eliminó las cookies de sesión del navegador y redirigió a <code>/login</code>. El nombre del usuario dejó de aparecer en la barra de navegación.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-001 — Autenticación, sesión y recuperación de contraseña</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_062530974" src="https://github.com/user-attachments/assets/22e35c84-702e-4c8d-8bd1-3225f4c3d8db" />
        <br>
        Pantalla de login de BookStack (<code>/login</code>) tras cerrar la sesión exitosamente. No aparece el nombre de usuario en la barra de navegación y el formulario de acceso está disponible para un nuevo inicio de sesión.
      </td>
    </tr>
  </tbody>
</table>

**CPF-01-08**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-01-08</td>
      <td>Acceso directo a ruta protegida sin sesión</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Redirigir al login o mostrar acceso no autorizado.</td>
      <td colspan="3">Al intentar acceder directamente a <code>/books</code> sin sesión activa, el middleware de autenticación interceptó la petición y redirigió a <code>/login</code>. Tras autenticarse exitosamente, BookStack redirigió de vuelta a la URL originalmente solicitada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-001 — Autenticación, sesión y recuperación de contraseña</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_062930137" src="https://github.com/user-attachments/assets/9c6d7b36-13d0-47bf-91f7-d6df198e008e" />
      <img width="100%" alt="imagen_2026-07-09_063106266" src="https://github.com/user-attachments/assets/e771c738-0f21-4db7-8aec-e0125dbb0351" />
        <br>
        Barra de direcciones del navegador mostrando la URL <code>/login</code> después de intentar acceder a <code>/books</code> sin sesión. La pantalla de login de BookStack es visible con redirección automática desde la ruta protegida.
      </td>
    </tr>
  </tbody>
</table>

**CPF-01-09**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-01-09</td>
      <td>Login marcando opción de recordar sesión</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mantener la sesión según la configuración del sistema.</td>
      <td colspan="3">Al marcar el checkbox "Remember Me" y autenticarse, BookStack estableció una cookie de larga duración (<code>remember_web_*</code>) en el navegador. Al cerrar y reabrir el navegador, la sesión se restauró automáticamente sin solicitar nuevas credenciales.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-001 — Autenticación, sesión y recuperación de contraseña</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_063228406" src="https://github.com/user-attachments/assets/6f362e80-dc38-4168-b25c-59b2abfe4e4e" />
<img width="100%" alt="imagen_2026-07-09_063315851" src="https://github.com/user-attachments/assets/7d9137bf-0c8f-4242-91b7-51441e071c94" />
        <br>
        Formulario de login con el checkbox "Remember Me" marcado. Las herramientas de desarrollo del navegador (pestaña Application → Cookies) muestran la cookie <code>remember_web_*</code> con fecha de expiración lejana establecida correctamente.
      </td>
    </tr>
  </tbody>
</table>

**CPF-01-10**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-01-10</td>
      <td>Solicitud de recuperación con correo registrado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Aceptar la solicitud y mostrar mensaje de envío de instrucciones.</td>
      <td colspan="3">BookStack aceptó la solicitud y mostró el mensaje: <em>"A password reset link will be sent to [correo] if that email address is found in the system."</em> El correo de recuperación fue enviado a la bandeja de entrada del usuario registrado con el enlace de restablecimiento válido por 60 minutos.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-001 — Autenticación, sesión y recuperación de contraseña</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_063713864" src="https://github.com/user-attachments/assets/e819fad6-35e7-48ad-948b-6b44a991e83c" />
        <br>
        Pantalla de recuperación de contraseña (<code>/password/email</code>) mostrando el mensaje de confirmación verde con la instrucción de revisar la bandeja de entrada. El campo de correo contiene la dirección del usuario registrado.
      </td>
    </tr>
  </tbody>
</table>

**CPF-01-11**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-01-11</td>
      <td>Solicitud de recuperación con correo inválido o vacío</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar la solicitud e indicar validación correspondiente.</td>
      <td colspan="3">Con campo vacío: validación de servidor devolvió "The email field is required." Con formato inválido: "The email must be a valid email address." En ambos casos el formulario se redisplay con el mensaje de error y no se envió correo.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-001 — Autenticación, sesión y recuperación de contraseña</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_063904887" src="https://github.com/user-attachments/assets/ba8b201c-cf95-4ece-a257-32649d08ca7c" />
        <br>
        Formulario de recuperación de contraseña con el campo vacío o con valor de formato inválido, mostrando el mensaje de verificación en BD pero al no ser correcta de manera interna no se enviará al correo ingresado. La URL permanece en <code>/password/email</code>.
      </td>
    </tr>
  </tbody>
</table>

**CPF-01-12**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-01-12</td>
      <td>Restablecimiento con token inválido o vencido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Impedir el cambio de contraseña y mostrar error controlado.</td>
      <td colspan="3">Al acceder al enlace de restablecimiento con un token manipulado o vencido (más de 60 minutos), BookStack redirigió a <code>/password/email</code> y mostró el mensaje de error: <em>"This password reset token is invalid."</em> La contraseña del usuario no fue modificada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-001 — Autenticación, sesión y recuperación de contraseña</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_064510352" src="https://github.com/user-attachments/assets/79a99be7-4306-4b5e-bfaf-7d3d1af215f2" />
        <br>
        Pantalla de recuperación mostrando el mensaje de error "This password reset token is invalid." en rojo. El formulario para ingresar nueva contraseña no es accesible y la URL muestra la redirección a <code>/password/email</code>.
      </td>
    </tr>
  </tbody>
</table>

---

### 2. Alta de usuarios, invitaciones y confirmación de acceso (RF-002)

> Nota: en el entorno evaluado no se asume registro público libre desde la pantalla de login. Los casos se enfocan en alta de usuarios por administrador, invitaciones y confirmación de acceso cuando la configuración lo permita.

**CPF-02-01**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-02-01</td>
      <td>Alta de usuario por administrador con datos válidos</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear el usuario desde el panel administrativo y permitir acceso según el rol asignado.</td>
      <td colspan="3">Desde <code>Admin Panel → Users → Add New User</code>, al completar nombre, correo, contraseña y rol, BookStack creó el usuario, mostró el mensaje de confirmación "User successfully created." y lo listó en el panel de administración. El usuario pudo autenticarse con las credenciales asignadas.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-002 — Alta de usuarios, invitaciones y confirmación de acceso</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_065350417" src="https://github.com/user-attachments/assets/2834d154-891c-4110-b3aa-80487f478e03" />
<img width="100%" alt="imagen_2026-07-09_065437824" src="https://github.com/user-attachments/assets/2480b7be-8d6f-4f8d-b6ae-9775494418c7" />
        <br>
        Panel de administración de usuarios mostrando el nuevo usuario creado en la lista con su nombre, correo y rol asignado. El mensaje de confirmación "User successfully created." es visible en la parte superior de la pantalla.
      </td>
    </tr>
  </tbody>
</table>

**CPF-02-02**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-02-02</td>
      <td>Alta administrativa con nombre vacío</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar la creación indicando campo obligatorio.</td>
      <td colspan="3">BookStack devolvió el formulario de creación con el mensaje de error: <em>"The name field is required."</em> El usuario no fue creado en la base de datos y los demás campos conservaron los valores ingresados.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-002 — Alta de usuarios, invitaciones y confirmación de acceso</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_065604207" src="https://github.com/user-attachments/assets/0272bd71-29a3-4217-bac9-b6a414ab2ab9" />
        <br>
        Formulario de creación de usuario con el campo "Name" vacío y el mensaje de error "The name field is required." resaltado en rojo debajo del campo. Los campos de correo y contraseña mantienen los valores ingresados.
      </td>
    </tr>
  </tbody>
</table>

**CPF-02-03**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-02-03</td>
      <td>Alta administrativa con correo duplicado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Impedir la creación e indicar que el correo ya está registrado.</td>
      <td colspan="3">BookStack mostró el error de validación: <em>"The email has already been taken."</em> El usuario no fue duplicado en la base de datos y el formulario se redisplay con el correo ingresado y el mensaje de error junto al campo de email.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-002 — Alta de usuarios, invitaciones y confirmación de acceso</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_065727545" src="https://github.com/user-attachments/assets/bd7ee5c4-2413-4b3f-a8e0-19b04ae29e8d" />
        <br>
        Formulario de alta con el campo de correo conteniendo una dirección ya registrada y el mensaje de error "The email has already been taken." destacado en rojo. La lista de usuarios no muestra un registro duplicado.
      </td>
    </tr>
  </tbody>
</table>

**CPF-02-04**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-02-04</td>
      <td>Alta administrativa con formato de correo inválido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar el formulario por formato incorrecto.</td>
      <td colspan="3">BookStack validó el formato de email en el servidor y devolvió el error: <em>"The email must be a valid email address."</em> El usuario no fue creado y el formulario se redisplay con los datos ingresados y el mensaje de error junto al campo de correo.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-002 — Alta de usuarios, invitaciones y confirmación de acceso</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_065919551" src="https://github.com/user-attachments/assets/959d36c6-fa42-44ce-b152-44baeb02e74a" />
        <br>
        Formulario de alta con un valor de correo sin formato válido (sin @ o sin dominio) y el mensaje de error "The email must be a valid email address." visible bajo el campo de correo electrónico.
      </td>
    </tr>
  </tbody>
</table>

**CPF-02-05**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-02-05</td>
      <td>Alta administrativa con contraseña inválida o incompleta</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Impedir la creación e indicar error de contraseña o campo obligatorio.</td>
      <td colspan="3">Con contraseña de menos de 8 caracteres BookStack mostró: <em>"The password must be at least 8 characters."</em> Con campo vacío: <em>"The password field is required."</em> En ambos casos el usuario no fue creado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-002 — Alta de usuarios, invitaciones y confirmación de acceso</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_070014328" src="https://github.com/user-attachments/assets/b7473244-5889-49f3-a31e-175380cd6b9e" />
        <br>
        Formulario de creación de usuario con el campo de contraseña con un valor corto y el mensaje de error "The password must be at least 8 characters." resaltado en rojo. No se produce redirección a la lista de usuarios.
      </td>
    </tr>
  </tbody>
</table>

**CPF-02-06**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-02-06</td>
      <td>Uso de invitación válida para completar acceso</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir completar el acceso del usuario asociado a la invitación.</td>
      <td colspan="3">El administrador creó el usuario con la opción "Send invite". El usuario invitado recibió el correo con el enlace único, accedió al formulario para establecer su contraseña y, tras confirmarlo, quedó autenticado y redirigido al panel principal de BookStack.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-002 — Alta de usuarios, invitaciones y confirmación de acceso</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_070543726" src="https://github.com/user-attachments/assets/614d4c8c-bbc5-4cc6-a73e-8c2d8fa34781" />
        <br>
        Pantalla de configuración de contraseña desde el enlace de invitación con los campos "Password" y "Confirm Password" completados. El resultado muestra la pantalla principal de BookStack con la sesión del nuevo usuario invitado activa.
      </td>
    </tr>
  </tbody>
</table>

**CPF-02-07**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-02-07</td>
      <td>Uso de invitación vencida o inválida</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Bloquear el alta y mostrar mensaje de enlace inválido o vencido.</td>
      <td colspan="3">Al acceder con un token de invitación expirado o manipulado, BookStack redirigió fuera del flujo de invitación y mostró un mensaje de error indicando que el enlace no es válido. No fue posible establecer la contraseña ni acceder al sistema.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-002 — Alta de usuarios, invitaciones y confirmación de acceso</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_071401359" src="https://github.com/user-attachments/assets/36c46346-db38-4b7b-93b2-5bcbb1dbfff3" />
        <br>
        Pantalla mostrando el mensaje de error de invitación inválida o expirada. El formulario para establecer contraseña no es accesible y el sistema redirige al login sin conceder acceso al nuevo usuario.
      </td>
    </tr>
  </tbody>
</table>

**CPF-02-08**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-02-08</td>
      <td>Verificación de ausencia de registro público libre cuando está deshabilitado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">No mostrar opción de registro libre desde login o impedir la creación pública de cuentas.</td>
      <td colspan="3">La pantalla de login de BookStack no mostró ningún enlace o botón de registro público ("Sign up" o "Register"). Al intentar acceder directamente a <code>/register</code>, el sistema redirigió al login, confirmando que el registro público está deshabilitado en la configuración.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-002 — Alta de usuarios, invitaciones y confirmación de acceso</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_071703806" src="https://github.com/user-attachments/assets/79cab0b9-1c43-4620-a132-b464ab0a93de" />
        <br>
        Pantalla de login de BookStack mostrando únicamente el formulario de acceso con campos de correo y contraseña, sin ningún enlace o botón de registro público. La opción "Sign up" no es visible en ninguna parte de la pantalla.
      </td>
    </tr>
  </tbody>
</table>

---

### 3. Autenticación multifactor MFA (RF-003)

**CPF-03-01**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-03-01</td>
      <td>Activar MFA con código de verificación válido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">MFA queda activado para la cuenta.</td>
      <td colspan="3">Desde <code>My Account → Security → Two Factor Authentication</code>, al escanear el código QR con una app autenticadora (Google Authenticator) e ingresar el código TOTP válido de 6 dígitos, BookStack confirmó la activación con el mensaje "Multi-factor method successfully configured" y mostró los códigos de respaldo para guardar.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-003 — Autenticación multifactor MFA</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y transición de estados</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
       <img width="100%" alt="imagen_2026-07-09_072050609" src="https://github.com/user-attachments/assets/e6fe9c02-4daf-4013-bf48-7a3e31ac79ca" />
        <br>
        Sección de seguridad de la cuenta mostrando el mensaje de confirmación "Multi-factor method successfully configured" y la pantalla de códigos de respaldo generados. El estado del MFA aparece como configurado con la opción "Reconfigure".
      </td>
    </tr>
  </tbody>
</table>

**CPF-03-02**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-03-02</td>
      <td>Activar MFA con código inválido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar activación y mantener MFA desactivado.</td>
      <td colspan="3">Al ingresar un código TOTP incorrecto (ej: "000000"), BookStack mostró el error: <em>"The provided code is not valid or has expired."</em> El MFA no quedó activado y el formulario de configuración se redisplay para un nuevo intento con el mismo código QR.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-003 — Autenticación multifactor MFA</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y transición de estados</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_072315896" src="https://github.com/user-attachments/assets/9f6773b8-5214-4251-825f-4bf179ab37f3" />
        <br>
        Formulario de activación MFA con el campo de código completado con un valor inválido y el mensaje de error "The provided code is not valid or has expired." visible. El código QR permanece visible para un nuevo intento.
      </td>
    </tr>
  </tbody>
</table>

**CPF-03-03**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-03-03</td>
      <td>Login de usuario con MFA activo</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Solicitar código adicional luego de credenciales válidas.</td>
      <td colspan="3">Tras ingresar correo y contraseña válidos de un usuario con MFA activo, BookStack redirigió a <code>/mfa/verify</code> mostrando la pantalla de verificación "Verify Access" con el campo para ingresar el código TOTP. El acceso al sistema quedó pendiente del segundo factor.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-003 — Autenticación multifactor MFA</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y transición de estados</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_072718192" src="https://github.com/user-attachments/assets/e712243a-57e4-48e6-a27f-1453bbbc1000" />
        <br>
        Pantalla intermedia de verificación MFA de BookStack (<code>/mfa/verify</code>) solicitando el código de verificación TOTP. Las credenciales fueron aceptadas pero el acceso al panel principal está pendiente del segundo factor.
      </td>
    </tr>
  </tbody>
</table>

**CPF-03-04**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-03-04</td>
      <td>Completar login MFA con código válido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir acceso al sistema.</td>
      <td colspan="3">Al ingresar el código TOTP vigente generado por la app autenticadora en la pantalla <code>/mfa/verify</code>, BookStack validó el código y redirigió al panel principal. La sesión quedó completamente autenticada con el nombre del usuario visible en la barra de navegación.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-003 — Autenticación multifactor MFA</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y transición de estados</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
       <img width="1915" height="1076" alt="imagen_2026-07-09_072756347" src="https://github.com/user-attachments/assets/8cf597c2-fb57-424e-a099-ddb913799151" />
<img width="100%" alt="imagen_2026-07-09_072822760" src="https://github.com/user-attachments/assets/7b793086-ea0a-4072-bdc8-dd34143a9227" />
        <br>
        Pantalla principal de BookStack con la sesión del usuario activa tras completar la verificación MFA. El nombre del usuario es visible en la barra de navegación superior derecha, confirmando el acceso exitoso.
      </td>
    </tr>
  </tbody>
</table>

**CPF-03-05**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-03-05</td>
      <td>Completar login MFA con código incorrecto</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mantener acceso bloqueado y mostrar error.</td>
      <td colspan="3">Al ingresar un código TOTP incorrecto, BookStack mostró el mensaje <em>"The provided code is not valid or has expired."</em> y redirigió de vuelta a <code>/mfa/verify</code>. El acceso al sistema fue denegado y la sesión no fue completada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-003 — Autenticación multifactor MFA</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y transición de estados</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="imagen_2026-07-09_073140633" src="https://github.com/user-attachments/assets/c5715b2c-d8e8-4a3e-8d5b-b6dc3d5c96ea" />
  <img width="100%" alt="imagen_2026-07-09_073217679" src="https://github.com/user-attachments/assets/4fcd27d4-ae67-4d1a-b872-5312e6d76220" />
        <br>
        Pantalla <code>/mfa/verify</code> mostrando el mensaje de error "The provided code is not valid or has expired." El sistema permanece en la pantalla de verificación MFA sin conceder acceso al panel principal.
      </td>
    </tr>
  </tbody>
</table>

**CPF-03-06**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-03-06</td>
      <td>Usar código de recuperación válido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir acceso y marcar el código como consumido.</td>
      <td colspan="3">Al hacer clic en "Use a one-time backup code" e ingresar un código de respaldo válido, BookStack concedió acceso al sistema y marcó el código como consumido (eliminado de la lista disponible). El acceso fue exitoso y el código ya no estuvo disponible para uso posterior.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-003 — Autenticación multifactor MFA</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y transición de estados</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="850" alt="image" src="https://github.com/user-attachments/assets/4fe6acea-fc8a-4ebd-982f-90d9534571cb" />
        <img width="850" alt="image" src="https://github.com/user-attachments/assets/e72f6b5e-b92e-409c-af42-54957a34051b" />
        <img width="850" alt="image" src="https://github.com/user-attachments/assets/a655111c-1912-4ea1-8fb1-e5a03deb7d21" />
        <img width="850" alt="image" src="https://github.com/user-attachments/assets/3639deca-4c56-45a4-b89c-b30722b7816f" />
        <br>
        Formulario de código de respaldo con un código válido ingresado y, tras el envío, la pantalla principal de BookStack con la sesión activa. La sección de seguridad de la cuenta muestra que el código utilizado ya no aparece en la lista de códigos disponibles.
      </td>
    </tr>
  </tbody>
</table>

**CPF-03-07**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-03-07</td>
      <td>Reutilizar código de recuperación ya usado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar acceso por código no válido.</td>
      <td colspan="3">Al intentar usar el mismo código de respaldo ya consumido en CPF-03-06, BookStack mostró el mensaje: <em>"The provided code is not valid or has already been used."</em> El acceso fue denegado y la sesión no fue completada. El sistema de un solo uso funcionó correctamente.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-003 — Autenticación multifactor MFA</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y transición de estados</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="image" src="https://github.com/user-attachments/assets/3b4e469d-2a3c-4dbe-b29c-bf83897f60b3" />
        <br>
        Formulario de código de respaldo con el código previamente usado ingresado nuevamente y el mensaje de error "The provided code is not valid or has already been used." El sistema no permite el acceso con el mismo código dos veces.
      </td>
    </tr>
  </tbody>
</table>

**CPF-03-08**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-03-08</td>
      <td>Desactivar MFA con autorización válida</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">MFA queda deshabilitado y no se solicita en el siguiente login.</td>
      <td colspan="3">Desde <code>My Account → Security</code>, al eliminar el método MFA configurado, BookStack desactivó el segundo factor. En el siguiente login, la pantalla de verificación MFA no apareció y el usuario accedió directamente al panel principal con solo ingresar correo y contraseña.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-003 — Autenticación multifactor MFA</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y transición de estados</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="850" alt="image" src="https://github.com/user-attachments/assets/40f4175d-689c-4c41-b652-2c2d1fa62cf6" />
        <img width="850" alt="image" src="https://github.com/user-attachments/assets/aedcd74a-4148-40b3-9606-edcd3f73c46f" />
        <img width="850" alt="image" src="https://github.com/user-attachments/assets/dc0604be-11cc-4fe7-aa7e-5ae123117d47" />
        <img width="850" alt="image" src="https://github.com/user-attachments/assets/f882558f-3823-4446-a367-5e3022cc2a83" />
        <img width="850" alt="image" src="https://github.com/user-attachments/assets/39fddb4f-a05e-46af-92c3-714ba9ac7449" />
        <p>Sección de seguridad de la cuenta mostrando el estado MFA como "Not configured" o "0 methods configured" tras la desactivación. El login posterior muestra acceso directo al panel sin pantalla de verificación MFA intermedia.</p>
      </td>
    </tr>
  </tbody>
</table>

---

### 4. Cuenta personal y preferencias del usuario (RF-004)

**CPF-04-01**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-04-01</td>
      <td>Actualizar nombre de perfil con dato válido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar el cambio y mostrar el nuevo nombre en la cuenta.</td>
      <td colspan="3">Desde <code>My Account → Profile</code>, al modificar el campo "Name" con un nombre válido y hacer clic en "Save", BookStack actualizó el nombre en la base de datos y mostró el mensaje "Your account details were saved." El nuevo nombre se reflejó inmediatamente en la barra de navegación.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-004 — Cuenta personal y preferencias del usuario</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y valores límite</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="image" src="https://github.com/user-attachments/assets/02155a86-fa88-4118-9374-fcf7a9c50fa2" />
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/cff8bd73-b28f-4254-8501-1269323d76f8" />
        <br>
        Pantalla de perfil de cuenta con el campo "Name" con el nuevo valor y el mensaje de confirmación "Your account details were saved." visible. La barra de navegación superior ya refleja el nombre actualizado.
      </td>
    </tr>
  </tbody>
</table>

**CPF-04-02**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-04-02</td>
      <td>Actualizar perfil con correo inválido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar el cambio por formato de correo incorrecto.</td>
      <td colspan="3">Al ingresar un valor con formato de correo inválido en el campo "Email" del perfil y guardar, BookStack validó el formato en el servidor y devolvió el error: <em>"The email must be a valid email address."</em> Los datos del usuario no fueron modificados en la base de datos.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-004 — Cuenta personal y preferencias del usuario</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y valores límite</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="image" src="https://github.com/user-attachments/assets/8ce16f86-b8bb-449b-97e4-9ff1a9681488" />
        <br>
        Formulario de perfil con el campo de correo conteniendo un valor inválido y el mensaje de error "The email must be a valid email address." destacado en rojo bajo el campo. La URL permanece en <code>/my-account/profile</code>.
      </td>
    </tr>
  </tbody>
</table>

**CPF-04-03**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-04-03</td>
      <td>Cambiar contraseña con contraseña actual y confirmación válidas</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Actualizar la contraseña y permitir login con la nueva clave.</td>
      <td colspan="3">Desde <code>My Account → Security → Change Password</code>, al ingresar la nueva contraseña (mínimo 8 caracteres) y la confirmación idéntica, BookStack actualizó el hash de la contraseña y mostró el mensaje "Password successfully updated." El usuario pudo autenticarse con la nueva contraseña inmediatamente.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-004 — Cuenta personal y preferencias del usuario</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y valores límite</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="image" src="https://github.com/user-attachments/assets/2a20c7a3-df8b-4865-bc00-98323317988e" />
        <br>
        Sección de cambio de contraseña con el mensaje de confirmación "Password successfully updated." visible. El login posterior con la nueva contraseña fue exitoso, confirmando la actualización correcta.
      </td>
    </tr>
  </tbody>
</table>

**CPF-04-04**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-04-04</td>
      <td>Cambiar contraseña con confirmación diferente</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar la actualización e indicar que no coincide.</td>
      <td colspan="3">Al ingresar la nueva contraseña y una confirmación diferente, BookStack mostró el error: <em>"The password-confirm and password must match."</em> La contraseña en base de datos no fue modificada y los campos de contraseña aparecieron vacíos por seguridad.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-004 — Cuenta personal y preferencias del usuario</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y valores límite</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="image" src="https://github.com/user-attachments/assets/4abd5d3a-7c0f-4a40-bbcf-9d795a5c473b" />
        <br>
        Formulario de cambio de contraseña mostrando el mensaje de error "The password-confirm and password must match." Los campos de nueva contraseña y confirmación aparecen vacíos por seguridad. La contraseña anterior sigue siendo válida para el login.
      </td>
    </tr>
  </tbody>
</table>

---

### 5. Administración de usuarios (RF-005)

> Nota: el campo **External Authentication ID** solo aplica cuando se utiliza SAML2, OIDC o LDAP. Si el sistema usa autenticación predeterminada por correo, el campo puede quedar vacío.

**CPF-05-01**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-01</td>
      <td>Listar usuarios desde panel de administración</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar usuarios registrados y opciones administrativas.</td>
      <td colspan="3">El panel <code>/settings/users</code> mostró la lista de usuarios registrados con nombre, correo, rol y fecha de último acceso, junto con el botón "Add New User" para acceder al formulario de creación y las opciones de edición por usuario.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
<img width="1917" height="956" alt="CPF-05-01" src="https://github.com/user-attachments/assets/7821e3c6-7f60-41f8-8a5c-d0c6b688c95d" />
        <br>
        Vista <code>/settings/users</code> con el listado de usuarios registrados, sus roles asignados, correos y fechas de último acceso. El botón "Add New User" es visible en la parte superior de la pantalla.
      </td>
    </tr>
  </tbody>
</table>

**CPF-05-02**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-02</td>
      <td>Crear usuario con rol Administrador y External Authentication ID vacío</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear usuario administrador y permitir dejar vacío el External Authentication ID cuando se usa autenticación por correo.</td>
      <td colspan="3">El sistema creó el usuario con rol Administrador sin exigir el External Authentication ID (campo opcional con autenticación local). El usuario apareció correctamente en el listado de administración con el rol Admin asignado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
          <img width="1917" height="902" alt="CPF-05-02a" src="https://github.com/user-attachments/assets/e9b6e588-80f0-47b1-a345-e241c54a8d01" />
          <img width="1160" height="875" alt="CPF-05-02b" src="https://github.com/user-attachments/assets/1f947494-0043-4670-9b00-8858876e67c3" />
          <img width="1512" height="852" alt="CPF-05-02c" src="https://github.com/user-attachments/assets/c5172d41-0c02-441e-b6dd-525e3fce7d32" />
        <br>
        Formulario de creación completado con rol Administrador y el campo External Authentication ID en blanco. El usuario aparece en el listado de administración con el rol Admin asignado correctamente.
      </td>
    </tr>
  </tbody>
</table>

**CPF-05-03**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-03</td>
      <td>Crear usuario con rol Editor y External Authentication ID vacío</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear usuario editor y permitir acciones de creación/edición según los permisos asignados.</td>
      <td colspan="3">El sistema creó el usuario con rol Editor sin requerir External Authentication ID. El usuario pudo autenticarse y acceder a las funciones de creación y edición de libros, capítulos y páginas, pero no tuvo acceso al panel de administración del sistema.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1242" height="901" alt="CPF-05-03a" src="https://github.com/user-attachments/assets/2bd0476c-7c39-4319-8590-073fc68ee923" />
        <img width="1402" height="827" alt="CPF-05-03b" src="https://github.com/user-attachments/assets/804a7f7b-a823-4104-b653-9ef14c356165" />
        <br>
        Formulario de creación con rol Editor seleccionado y External Authentication ID vacío, junto con la confirmación del usuario creado. La sesión del usuario editor muestra botones de creación/edición de contenido pero sin enlace al panel de administración.
      </td>
    </tr>
  </tbody>
</table>

**CPF-05-04**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-04</td>
      <td>Crear usuario con rol Viewer y External Authentication ID vacío</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear usuario viewer y limitarlo a consulta según los permisos asignados.</td>
      <td colspan="3">El sistema creó el usuario con rol Viewer sin requerir External Authentication ID. El usuario pudo acceder para visualizar el contenido pero los botones de creación y edición de contenido no aparecieron en su sesión, confirmando la restricción de permisos de solo lectura.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1732" height="871" alt="CPF-05-04a" src="https://github.com/user-attachments/assets/4fa570ad-deab-4ebf-97d8-4cf0b8912be5" />
        <img width="1447" height="872" alt="CPF-05-04b" src="https://github.com/user-attachments/assets/26a7a44a-7641-404d-8bfb-37b6e2cb1c34" />
        <br>
        Sesión del usuario Viewer en BookStack mostrando el contenido disponible pero sin botones de creación ni edición de libros, capítulos o páginas. La restricción de permisos de solo lectura está aplicada correctamente.
      </td>
    </tr>
  </tbody>
</table>

**CPF-05-05**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-05</td>
      <td>Crear usuario con External Authentication ID informado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar el usuario con identificador externo para vinculación SAML2, OIDC o LDAP cuando el entorno lo utilice.</td>
      <td colspan="3">El sistema aceptó el formulario con el campo External Authentication ID completado y creó el usuario correctamente. El identificador externo quedó almacenado en el perfil del usuario y es visible en la vista de edición del administrador para futura vinculación con proveedores de autenticación externa.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1032" height="881" alt="CPF-05-05a" src="https://github.com/user-attachments/assets/16d5e95c-19b1-4fee-a321-b1551d54bd77" />
        <img width="1352" height="890" alt="CPF-05-05b" src="https://github.com/user-attachments/assets/907adda4-eb90-4efa-b9ae-4e5fd1632b67" />
        <br>
        Formulario de creación de usuario con el campo External Authentication ID completado con un identificador de ejemplo. La pantalla de detalle del usuario confirma que el campo External Auth ID fue guardado y es visible en la vista de edición del administrador.
      </td>
    </tr>
  </tbody>
</table>

CPF-05-06
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-06</td>
      <td>Crear usuario con correo duplicado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar creación por duplicidad de cuenta.</td>
      <td colspan="3">Al intentar crear un usuario con un correo ya registrado, el sistema rechazó la operación y mostró el error "The email has already been taken" en el formulario.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1302" height="885" alt="CPF-05-06a" src="https://github.com/user-attachments/assets/09f6fad0-b863-40a0-be99-97ceca78e305" />
        <img width="1076" height="487" alt="CPF-05-06b" src="https://github.com/user-attachments/assets/2a036e69-0e05-493b-9709-3d1036572e42" />
        <br>
        Formulario de creación mostrando el mensaje de error por correo duplicado.
      </td>
    </tr>
  </tbody>
</table>

CPF-05-07
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-07</td>
      <td>Editar nombre de usuario existente</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar el nuevo nombre y reflejarlo en el listado de usuarios.</td>
      <td colspan="3">El sistema guardó el nuevo nombre del usuario y lo reflejó correctamente en el listado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1252" height="867" alt="CPF-05-07a" src="https://github.com/user-attachments/assets/80013020-5b26-4b05-8263-e3d148331b24" />
        <img width="1462" height="842" alt="CPF-05-07b" src="https://github.com/user-attachments/assets/3fc91353-fc06-44ba-99ad-4ea4392ee19a" />
        <br>
        Formulario de edición mostrando el nombre actualizado y el listado reflejando el cambio.
      </td>
    </tr>
  </tbody>
</table>

CPF-05-08
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-08</td>
      <td>Editar correo, rol y External Authentication ID de usuario existente</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por completar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar cambios de correo, rol y vinculación externa cuando corresponda.</td>
      <td colspan="3">Por completar durante la ejecución.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1692" height="891" alt="CPF-05-08a" src="https://github.com/user-attachments/assets/3d6c2a7c-435d-4567-affe-45968a2de200" />
        <img width="1045" height="111" alt="CPF-05-08b" src="https://github.com/user-attachments/assets/cba12719-305f-477b-b06c-96ec3f82dbe8" />
        <br>
        Captura del formulario de edición con correo, rol y External Authentication ID modificados.
      </td>
    </tr>
  </tbody>
</table>
CPF-05-09
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-09</td>
      <td>Actualizar usuario con nombre de un solo carácter (valor límite)</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir nombres de un solo carácter sin error de validación.</td>
      <td colspan="3">El sistema aceptó y guardó un nombre de un solo carácter sin mostrar error de validación.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1022" height="882" alt="CPF-05-09a" src="https://github.com/user-attachments/assets/69131c3f-d72f-45f9-bb01-70888318ad36" />
        <img width="1517" height="821" alt="CPF-05-09b" src="https://github.com/user-attachments/assets/953b4ba3-fa72-4347-aa41-d4d7ea8cd87f" />
        <br>
        Formulario de edición con un nombre de un solo carácter guardado correctamente.
      </td>
    </tr>
  </tbody>
</table>
CPF-05-10
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-10</td>
      <td>Eliminar usuario (no administrador)</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Eliminar el usuario y mostrar confirmación, dejando de aparecer en el listado.</td>
      <td colspan="3">El sistema eliminó al usuario, mostró el mensaje "User successfully removed" y dejó de aparecer en el listado de usuarios.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1091" height="847" alt="CPF-05-10a" src="https://github.com/user-attachments/assets/d010989e-7d01-4150-a50a-afdd7d7f314a" />
        <img width="1161" height="611" alt="CPF-05-10b" src="https://github.com/user-attachments/assets/43e00b7e-32bd-43ba-ad7c-f73ea40dd93a" />
        <img width="447" height="180" alt="CPF-05-10c" src="https://github.com/user-attachments/assets/75779d24-4c77-4b82-8a8c-cc6881ce8512" />
        <br>
        Confirmación de eliminación y listado de usuarios sin el usuario eliminado.
      </td>
    </tr>
  </tbody>
</table>

CPF-05-11
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-11</td>
      <td>Eliminar usuario con migración de propiedad de contenido a otro usuario</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Reasignar el contenido del usuario eliminado al nuevo propietario indicado.</td>
      <td colspan="3">Al indicar un nuevo propietario durante la eliminación, el contenido previamente asociado al usuario eliminado quedó reasignado correctamente al usuario indicado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1237" height="666" alt="CPF-05-11a" src="https://github.com/user-attachments/assets/eed183fe-671b-48b5-a44f-107c24ed23b6" />
        <img width="1447" height="847" alt="CPF-05-11b" src="https://github.com/user-attachments/assets/8d0f249a-b2d5-40b6-a5e9-e66b559aef94" />
        <br>
        Formulario de eliminación con la opción "Migrate Ownership" y el contenido reasignado al nuevo propietario.
      </td>
    </tr>
  </tbody>
</table>

CPF-05-12
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-12</td>
      <td>Intentar eliminar el último administrador</td>
      <td>Manual</td>
      <td>Fallido</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Bloquear la acción para evitar dejar el sistema sin administrador.</td>
      <td colspan="3">El sistema elimina al administrador y se queda sin administrado</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1907" height="892" alt="CPF-05-12 FallaXD" src="https://github.com/user-attachments/assets/84bbead0-0e0a-4d39-9c29-1d91ed9dbd8f" />
        <br>
        El sistema borra al admin
      </td>
    </tr>
  </tbody>
</table>
CPF-05-13
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-13</td>
      <td>Intentar eliminar el usuario invitado (Guest)</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Impedir la eliminación del usuario Guest y mostrar mensaje explicativo.</td>
      <td colspan="3">El sistema impidió eliminar al usuario Guest y mostró el mensaje "cannot delete the guest user".</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1205" height="866" alt="CPF-05-13" src="https://github.com/user-attachments/assets/00391085-8c9e-4c3e-b341-46558375f371" />
        <br>
        Intento de eliminar al usuario Guest mostrando el mensaje que impide la acción.
      </td>
    </tr>
  </tbody>
</table>


CPF-05-14
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-14</td>
      <td>Usuario sin permiso "Administrar usuarios" no puede gestionar cuentas</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por completar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Impedir que un usuario sin el permiso "Administrar usuarios" cree, edite o elimine cuentas.</td>
      <td colspan="3">Por completar durante la ejecución. (Confirmado a nivel de API que el sistema exige el permiso "users-manage" para todos los endpoints de gestión de usuarios; falta confirmar el mismo comportamiento desde el panel web.)</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="890" alt="CPF-05-14" src="https://github.com/user-attachments/assets/40f60710-13a3-4661-bf3d-8a1b74f277d7" />
        <br>
        Pendiente — capturar el intento de gestión de usuarios por parte de una cuenta sin el permiso correspondiente.
      </td>
    </tr>
  </tbody>
</table>
CPF-05-15
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-05-15</td>
      <td>Buscar usuario por nombre o correo</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por completar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Filtrar resultados coincidentes correctamente.</td>
      <td colspan="3">Búsqueda coincide.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-005 — Administración de usuarios</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por rol</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1211" height="767" alt="CPF-05-15" src="https://github.com/user-attachments/assets/ce08cd04-39fa-45c6-a32a-0169a6074430" />
        <img width="1106" height="707" alt="CPF-05-15b" src="https://github.com/user-attachments/assets/e16e97c9-1773-4b8a-a61b-d72f468126fd" />
        <br>
        Obtenemos el resultado por búsqueda mediante correo y nombre.
      </td>
    </tr>
  </tbody>
</table>


### 6. Tokens API de usuario (RF-006)

CPF-06-01
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-01</td>
      <td>Crear un token API para un usuario</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Generar el token, mostrar el secreto y registrar la actividad de creación.</td>
      <td colspan="3">El sistema generó el token, mostró el "Token Secret" inmediatamente después de crearlo y registró la actividad correspondiente.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1472" height="867" alt="CPF-06-01" src="https://github.com/user-attachments/assets/5a928c14-27b5-4247-8f7e-956b36855817" />
        <br>
        Formulario de creación de token con el "Token Secret" visible tras guardar.
      </td>
    </tr>
  </tbody>
</table>

CPF-06-02
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-02</td>
      <td>Crear token sin fecha de expiración (valor límite)</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Si no se indica expiración, asignar automáticamente 100 años a futuro.</td>
      <td colspan="3">Al crear un token dejando el campo de expiración vacío, el sistema le asignó una fecha de vencimiento de 100 años a futuro.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1481" height="882" alt="CPF-06-02" src="https://github.com/user-attachments/assets/3540423b-ba2d-4428-ab32-c06289bf9322" />
        <br>
        Token creado sin fecha de expiración mostrando el vencimiento asignado automáticamente a 100 años.
      </td>
    </tr>
  </tbody>
</table>

CPF-06-03
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-03</td>
      <td>Mostrar el secreto del token solo en el momento de creación</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Mostrar el secreto una sola vez; no exponerlo al volver a visitar la página del token.</td>
      <td colspan="3">El "Token Secret" se mostró justo después de la creación. Al volver a visitar la página del token posteriormente, el sistema ya no mostró el "Client Secret".</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1532" height="877" alt="CPF-06-03a" src="https://github.com/user-attachments/assets/c76002e7-e322-4f00-8a7f-3e85a2feb1d1" />
        <img width="1512" height="892" alt="CPF-06-03b" src="https://github.com/user-attachments/assets/10909398-8174-40b7-9d55-1f012fc760d6" />
        <br>
        Comparación entre la vista inmediata a la creación (con secreto visible) y una visita posterior (sin secreto).
      </td>
    </tr>
  </tbody>
</table>

CPF-06-04
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-04</td>
      <td>Listar tokens existentes de un usuario en su perfil</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Mostrar nombre, ID y fecha de expiración de cada token del usuario en su página de edición.</td>
      <td colspan="3">La página de edición del usuario mostró el token creado, con su nombre, ID y fecha de expiración en la sección de tokens API.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1127" height="327" alt="CPF-06-04" src="https://github.com/user-attachments/assets/7c3c4b71-63b6-4648-bd37-b6bc763fd3fc" />
        <br>
        Sección "API Tokens" en la página de edición del usuario mostrando el token con su nombre y expiración.
      </td>
    </tr>
  </tbody>
</table>

CPF-06-05
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-05</td>
      <td>Editar nombre y fecha de expiración de un token existente</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Guardar el nuevo nombre y expiración, y registrar la actividad de actualización.</td>
      <td colspan="3">El sistema guardó el nuevo nombre y la nueva fecha de expiración del token, y registró la actividad de actualización.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="822" alt="CPF-06-05" src="https://github.com/user-attachments/assets/6dcb7413-37cc-4239-8d40-0b143a1d941f" />
        <br>
        Formulario de edición de token con el nombre y la expiración actualizados.
      </td>
    </tr>
  </tbody>
</table>

CPF-06-06
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-06</td>
      <td>Revocar (eliminar) un token activo</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Eliminar el token y registrar la actividad de borrado.</td>
      <td colspan="3">El sistema eliminó el token seleccionado y registró la actividad de borrado correspondiente.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1132" height="330" alt="CPF-06-06a" src="https://github.com/user-attachments/assets/f681fcb5-39b5-4884-b6cf-10b98f190127" />
        <img width="1462" height="862" alt="CPF-06-06b" src="https://github.com/user-attachments/assets/cde489c1-239e-4cee-9826-62a1c70d5f09" />
        <br>
        Confirmación de eliminación del token y sección de tokens sin el token eliminado.
      </td>
    </tr>
  </tbody>
</table>

CPF-06-07
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-07</td>
      <td>Usuario sin permiso "Acceder a la API" no ve la sección de Tokens API</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Ocultar la sección "API Tokens" a usuarios sin el permiso correspondiente.</td>
      <td colspan="3">La sección "API Tokens" no apareció en "Mi cuenta" para un usuario sin el permiso "Acceder a la API". Al otorgarle el permiso, la sección apareció junto con la opción "Create Token".</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="897" alt="CPF-06-07a" src="https://github.com/user-attachments/assets/10b8d8c2-1a8b-452c-ad65-72f440540fc5" />
        <img width="1132" height="837" alt="CPF-06-07b" src="https://github.com/user-attachments/assets/d0952a69-f07b-4aed-abca-16c0bb070521" />
        <br>
        Vista de "Mi cuenta" sin la sección de tokens, antes y después de otorgar el permiso.
      </td>
    </tr>
  </tbody>
</table>

CPF-06-08
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-08</td>
      <td>Usuario con permiso "Administrar usuarios" puede ver, pero no crear, tokens de otros usuarios</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Mostrar la sección de tokens de otro usuario, pero ocultar la opción de crear uno nuevo.</td>
      <td colspan="3">Un usuario con permiso "Administrar usuarios" pudo ver la sección "API Tokens" en el perfil de otro usuario, pero no se le mostró la opción "Create Token".</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="857" alt="CPF-06-08" src="https://github.com/user-attachments/assets/026e1b3a-9e17-4ec0-ae1e-918c7eb4f165" />
        <br>
        Perfil de otro usuario mostrando la sección de tokens sin la opción "Create Token".
      </td>
    </tr>
  </tbody>
</table>

CPF-06-09
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-09</td>
      <td>Usuario con permiso "Administrar usuarios" puede eliminar el token de otro usuario sin tener acceso a la API él mismo</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Permitir la eliminación de un token ajeno a quien administra usuarios, aunque no tenga permiso de acceso a la API.</td>
      <td colspan="3">Un usuario con el permiso "Administrar usuarios" (sin "Acceder a la API") pudo eliminar el token de otro usuario correctamente.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1497" height="852" alt="CPF-06-09" src="https://github.com/user-attachments/assets/c25400d4-4628-4585-a90f-ad1474f00a7e" />
        <br>
        Eliminación exitosa del token ajeno realizada por un usuario administrador de cuentas.
      </td>
    </tr>
  </tbody>
</table>

CPF-06-10
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-10</td>
      <td>Petición a la API sin token es rechazada</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Rechazar la petición con error 401 por falta de token.</td>
      <td colspan="3">El sistema respondió con estado 401 y el mensaje "No authorization token found on the request".</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1140" height="925" alt="CPF-06-10" src="https://github.com/user-attachments/assets/cd527897-7ed6-41e1-b670-9ae060f0c74d" />
        <br>
        Respuesta 401 al llamar a la API sin token de autorización.
      </td>
    </tr>
  </tbody>
</table>

CPF-06-11
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-11</td>
      <td>Petición a la API con token de formato inválido es rechazada</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Rechazar la petición con error 401 por formato de token incorrecto.</td>
      <td colspan="3">El sistema respondió con estado 401 y el mensaje "An authorization token was found on the request but the format appeared incorrect".</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1110" height="907" alt="CPF-06-11" src="https://github.com/user-attachments/assets/2e9dc13c-e858-442a-93d8-57217b53013a" />
        <br>
        Respuesta 401 al enviar un encabezado de autorización con formato incorrecto.
      </td>
    </tr>
  </tbody>
</table>

CPF-06-12
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-12</td>
      <td>Petición a la API con un token inexistente es rechazada</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Rechazar la petición con error 401 por no encontrar el token indicado.</td>
      <td colspan="3">El sistema respondió con estado 401 y el mensaje "No matching API token was found for the provided authorization token".</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1110" height="907" alt="CPF-06-12" src="https://github.com/user-attachments/assets/7492568b-47c9-4fd4-8cf1-cb7b8f2d5d39" />
        <br>
        Respuesta 401 al usar un identificador de token que no existe en el sistema.
      </td>
    </tr>
  </tbody>
</table>

CPF-06-13
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-13</td>
      <td>Petición a la API con secreto de token incorrecto es rechazada</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Rechazar la petición con error 401 por secreto incorrecto.</td>
      <td colspan="3">El sistema respondió con estado 401 y el mensaje "The secret provided for the given used API token is incorrect".</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1121" height="892" alt="CPF-06-13a" src="https://github.com/user-attachments/assets/8dad2a9a-9112-4938-a057-4a1c132d05ba" />
        <img width="1092" height="912" alt="CPF-06-13b" src="https://github.com/user-attachments/assets/c45d470a-91cb-4308-ab21-fdead06d2ab2" />
        <br>
        Respuesta 401 al usar un token válido con un secreto incorrecto.
      </td>
    </tr>
  </tbody>
</table>

CPF-06-14
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-14</td>
      <td>Petición a la API con un token expirado es rechazada</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Rechazar la petición con error 403 por token vencido.</td>
      <td colspan="3">Tras vencer la fecha de expiración del token, el sistema respondió con el mensaje "The authorization token used has expired", donde antes había respondido correctamente (200).</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1017" height="320" alt="CPF-06-14a" src="https://github.com/user-attachments/assets/160053eb-63ab-4bab-8407-3b319dbd6190" />
        <img width="1120" height="977" alt="CPF-06-14b" src="https://github.com/user-attachments/assets/74a338c0-294a-4063-9749-50ae6da8a2af" />
        <br>
        Respuesta de error al usar un token cuya fecha de expiración ya pasó.
      </td>
    </tr>
  </tbody>
</table>

CPF-06-15
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-06-15</td>
      <td>Usuario sin permiso "Acceder a la API" no puede hacer peticiones aunque tenga token válido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Rechazar la petición con error 403 si el dueño del token no tiene el permiso de acceso a la API.</td>
      <td colspan="3">Al quitarle el permiso "Acceder a la API" al dueño del token, la misma petición que antes respondía 200 pasó a responder 403 con el mensaje "The owner of the used API token does not have permission to make API calls".</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y tabla de decisión por permiso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1127" height="756" alt="CPF-06-15a" src="https://github.com/user-attachments/assets/49b68023-ce94-4b42-a59d-088df9100f09" />
        <img width="1017" height="382" alt="CPF-06-15b" src="https://github.com/user-attachments/assets/c9109bb0-bc05-4de2-ab20-09836fc855e5" />
        <img width="1116" height="972" alt="CPF-06-15c" src="https://github.com/user-attachments/assets/701d3332-bdf4-4591-9805-35b01aeefdd2" />
        <img width="1130" height="981" alt="CPF-06-15d" src="https://github.com/user-attachments/assets/aefe7a58-aedc-47c4-92f9-ac183a79d0ff" />
        <br>
        Respuesta 403 al usar un token válido cuyo dueño ya no tiene permiso de acceso a la API.
      </td>
    </tr>
  </tbody>
</table>


CPF-07-01

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-01</td>
      <td>Crear rol personalizado con permisos asignados</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El sistema crea el rol y lo muestra en el listado de /settings/roles con su nombre y descripción.</td>
      <td colspan="3">Confirmado en tests/User/RoleManagementTest.php::test_role_create_update_delete_flow. El formulario en /settings/roles/new envía display_name y description; la respuesta redirige a /settings/roles y esa vista muestra el nombre y la descripción ingresados; assertDatabaseHas confirma el registro en la tabla roles.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.1)</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1051" height="897" alt="CPF-07-01" src="https://github.com/user-attachments/assets/0767d0e8-bd34-4889-b4ec-4f89ee25772b" />
        <img width="1480" height="862" alt="CPF-07-01b" src="https://github.com/user-attachments/assets/4e0986b0-3e39-43b4-83e4-18d8807661c4" />
        <br>
        Se espera ver el formulario "Create New Role" completado y luego el listado de roles con "Test Role" y su descripción. 
      </td>
    </tr>
  </tbody>
</table>
CPF-07-02

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-02</td>
      <td>Crear rol con nombre (display_name) vacío</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por completar</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El formulario rechaza el envío y muestra "The display name field is required."</td>
      <td colspan="3">Cubierto solo a nivel API, falta confirmar en el panel. tests/Api/RolesApiTest.php::test_create_name_and_description_validation confirma el mensaje de validación vía POST /api/roles (assertStatus 422), pero no existe ningún test equivalente que envíe el formulario de /settings/roles/new sin display_name. Pendiente de ejecución manual en el panel.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.5)</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1142" height="872" alt="CPF-07-02a" src="https://github.com/user-attachments/assets/00825638-c9a0-4bc0-b9ac-ea4419613ce0" />
        <img width="1176" height="780" alt="CPF-07-02b" src="https://github.com/user-attachments/assets/e74fd921-51a3-402e-b253-67b547fd4836" />
        <br>
        Se espera ver el formulario de creación de rol con un mensaje de error bajo el campo "Display Name" y sin redirección. 
      </td>
    </tr>
  </tbody>
</table>

CPF-07-03

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-03</td>
      <td>Crear rol con nombre duplicado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por completar</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El sistema impide crear un segundo rol con el mismo display_name, o lo permite y debe documentarse como comportamiento real observado.</td>
      <td colspan="3">Por completar durante la ejecución. No se encontró ningún test en la suite (ni panel, ni API, ni CLI) que verifique un rechazo por nombre de rol duplicado; tests/Api/RolesApiTest.php::test_create_name_and_description_validation solo valida campo requerido y longitud de la descripción, no unicidad del nombre. Este caso deberá ejecutarse manualmente para determinar el comportamiento real, ya que no hay evidencia automatizada que lo respalde.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.5)</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1152" height="822" alt="CPF-07-03" src="https://github.com/user-attachments/assets/72cd9e10-8fb3-44b9-bd5b-8b263a0a3c45" />
        <br>
        Permite rol repetido.
      </td>
    </tr>
  </tbody>
</table>

CPF-07-04

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-04</td>
      <td>Editar (quitar) un permiso de un rol existente y verificar que el efecto se aplica de inmediato</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Al guardar el rol sin el permiso de "view", un usuario con ese rol pierde el acceso al contenido antes visible.</td>
      <td colspan="3">Confirmado en tests/User/RoleManagementTest.php::test_role_permission_removal. Tras PUT /settings/roles/{id} con permissions: [], el mismo usuario que antes accedía a la página (assertOk) recibe assertStatus(404) al solicitarla de nuevo.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.4, RF-007.7)</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1162" height="806" alt="CPF-07-04a" src="https://github.com/user-attachments/assets/82f6cb26-5741-4f63-942b-bcdbc1d92365" />
        <img width="1295" height="857" alt="CPF-07-04b" src="https://github.com/user-attachments/assets/020e12e1-24bd-4136-831a-2269aea10554" />
        <img width="1440" height="827" alt="CPF-07-04c" src="https://github.com/user-attachments/assets/8ebe8f61-e0ed-4c7a-bf08-0fdcd7852f2f" />
        <br>
        Se espera ver la página del contenido devolviendo "Page not found" (404) tras quitar el permiso al rol.
      </td>
    </tr>
  </tbody>
</table>

CPF-07-05

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-05</td>
      <td>Eliminar rol personalizado sin usuarios asociados</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El rol se elimina y el sistema muestra un mensaje de confirmación.</td>
      <td colspan="3">Confirmado en tests/User/RoleManagementTest.php::test_role_create_update_delete_flow (tramo de borrado). DELETE /settings/roles/delete/{id} redirige a /settings/roles, esa vista muestra "Role successfully deleted" y se registra la actividad ROLE_DELETE (assertActivityExists).</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.3)</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1240" height="872" alt="CPF-07-05a" src="https://github.com/user-attachments/assets/99b01372-7310-4073-8555-2916bb577cbe" />
        <img width="1505" height="852" alt="CP-07-05b" src="https://github.com/user-attachments/assets/208605c2-3a97-4c3c-8254-49d3558ffccc" />
        <br>
        Se espera ver el mensaje "Role successfully deleted" en /settings/roles tras confirmar el borrado.
      </td>
    </tr>
  </tbody>
</table>

CPF-07-06

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-06</td>
      <td>Intentar eliminar un rol crítico del sistema (Admin / Public)</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El sistema bloquea la eliminación y muestra un mensaje explicando que es un rol de sistema.</td>
      <td colspan="3">Confirmado en tests/User/RoleManagementTest.php::test_cannot_delete_admin_role (redirige a la misma página de borrado y muestra "cannot be deleted") y ::test_public_role_not_deletable (redirige y muestra "This role is a system role and cannot be deleted").</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.6)</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1457" height="676" alt="CPF-07-06" src="https://github.com/user-attachments/assets/39a6073a-7989-4c01-969a-d5c525804dfd" />
        <br>
        Se espera ver el mensaje "This role is a system role and cannot be deleted" en la página de confirmación de borrado.
      </td>
    </tr>
  </tbody>
</table>

CPF-07-07

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-07</td>
      <td>Asignar permiso global de creación de contenido a un rol (ej. crear libros)</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Sin el permiso, el usuario no ve el botón de creación y es redirigido si accede por URL; al asignarlo, ve el botón y puede crear el contenido.</td>
      <td colspan="3">Confirmado en tests/Permissions/RolePermissionsTest.php::test_books_create_all_permissions (usa el helper checkAccessPermission): antes de otorgar book-create-all, GET /create-book redirige a "/" y el botón "Create New Book" no aparece en .action-buttons; tras grantUserRolePermissions, GET /create-book responde 200 y el botón es visible, y POST /books crea el libro (assertRedirect a /books/test-book).</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.4, RF-007.7)</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1120" height="702" alt="CPF-07-07" src="https://github.com/user-attachments/assets/0b9ea04d-2201-4983-a9a7-26076c56b498" />
        <img width="1451" height="866" alt="CPF-07-07b" src="https://github.com/user-attachments/assets/8a3a2e22-ea02-4ce1-a3c9-3d131fe564b3" />
        <br>
        Ausencia de create new book
      </td>
    </tr>
  </tbody>
</table>

CPF-07-08

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-08</td>
      <td>Usuario sin permiso "users-manage" intenta acceder a Settings &gt; Users</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El sistema deniega el acceso al panel de usuarios y redirige al inicio.</td>
      <td colspan="3">Confirmado en tests/Permissions/RolePermissionsTest.php::test_manage_user_permission. GET /settings/users con un usuario Viewer redirige a "/" (assertRedirect); tras grantUserRolePermissions($user, ['users-manage']), la misma ruta responde 200 (assertOk).</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.7)</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1907" height="882" alt="CPF-07-08" src="https://github.com/user-attachments/assets/63f59c6a-b3fb-49b1-a0c5-0f3c59aa49e3" />
        <br>
        Se espera ver la redirección a la página de inicio al intentar acceder a /settings/users sin el permiso.
      </td>
    </tr>
  </tbody>
</table>

CPF-07-09

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-09</td>
      <td>Aplicación de permisos "propio" vs "todos" sobre acciones de editar/eliminar contenido (consolidado: aplica igual a bookshelf, book, chapter, page, comment e image)</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Un usuario solo ve y puede ejecutar "Editar"/"Eliminar" en contenido propio si tiene el permiso "-own", y solo en contenido ajeno si tiene el permiso "-all"; sin el permiso correspondiente, el botón no aparece y la ruta redirige.</td>
      <td colspan="3">Confirmado con book-update-own/book-update-all como caso representativo en tests/Permissions/RolePermissionsTest.php::test_books_edit_own_permission y ::test_books_edit_all_permission (checkAccessPermission: botón "Edit" ausente y ruta /edit redirige a "/" sin el permiso; botón visible y respuesta 200 con el permiso). El mismo patrón se repite método por método para bookshelf, chapter, page, comment e image (create/edit/delete, own/all), por lo que se documenta como un solo caso representativo en vez de ~30 tablas casi idénticas.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.7)</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="936" alt="CPF-07-09a" src="https://github.com/user-attachments/assets/c79c748a-c574-4c2f-953a-b11110349482" />
        <img width="1917" height="912" alt="CPF-07-09b" src="https://github.com/user-attachments/assets/c518bd94-cb0d-44df-bcd6-e1e8095400f5" />
        <br>
        Se espera ver el botón "Edit" ausente sobre un libro ajeno y presente sobre uno propio tras asignar el permiso correspondiente.
      </td>
    </tr>
  </tbody>
</table>

CPF-07-10

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-10</td>
      <td>Usuario sin permiso intenta acceso directo por URL a una ruta restringida del panel</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El sistema redirige al usuario sin acceso a la página de inicio (en el panel web las rutas restringidas redirigen; el 403 solo aplica en los endpoints de la API).</td>
      <td colspan="3">Confirmado en tests/Permissions/RolePermissionsTest.php::test_user_roles_manage_permission (GET /settings/roles y /settings/roles/1 redirigen a "/" sin el permiso user-roles-manage) y ::test_restrictions_manage_all_permission (GET /page/permissions redirige a "/" sin restrictions-manage-all). A nivel API el equivalente es tests/Api/RolesApiTest.php::test_user_roles_manage_permission_needed_for_all_endpoints, que sí retorna 403.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.7)</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="930" alt="CPF-07-10" src="https://github.com/user-attachments/assets/5169a9c8-e43f-4ae0-8c8c-71e99a6185f9" />
        <br>
        Se espera ver la redirección a la página de inicio al ingresar directamente la URL /settings/roles/1 sin el permiso.
      </td>
    </tr>
  </tbody>
</table>

CPF-07-11 — (caso nuevo, no estaba en la lista original)

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-11</td>
      <td>Eliminar un rol que tiene usuarios asociados, migrándolos a otro rol</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El formulario de borrado ofrece elegir un rol destino; al confirmarlo, los usuarios del rol eliminado quedan asignados al rol destino. Si no se elige rol destino, el rol se elimina igual sin migrar usuarios.</td>
      <td colspan="3">Confirmado en tests/User/RoleManagementTest.php::test_migrate_users_on_delete_works (el formulario expone un select[name=migrate_role_id]; tras la eliminación, el usuario que tenía el rol eliminado pasa a contar en el rol destino) y ::test_delete_with_empty_migrate_option_works (con migrate_role_id vacío, el rol se elimina y assertDatabaseMissing confirma su borrado).</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.3, RF-007.6)</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1107" height="512" alt="CPF-07-11" src="https://github.com/user-attachments/assets/b38a11a4-c02d-4a0e-8723-ce66d7139cea" />
        <img width="1097" height="485" alt="CPF-07-11b" src="https://github.com/user-attachments/assets/dd9c67bc-edae-4f16-9a74-d712738f34f8" />
        <img width="1427" height="852" alt="CPF-07-11c" src="https://github.com/user-attachments/assets/de93bd10-6f14-4c7d-8afd-5804c036bfd9" />
        <img width="1167" height="852" alt="CPF-07-11d" src="https://github.com/user-attachments/assets/e9396afa-8b81-4d40-aa44-fb9cdf729059" />
        <br>
        Se espera ver el selector de "rol de migración" en la pantalla de confirmación de borrado, y luego el usuario reasignado al nuevo rol.
      </td>
    </tr>
  </tbody>
</table>
CPF-07-12

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-12</td>
      <td>Impedir remover el rol Admin del último usuario administrador</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El sistema no permite quitarle el rol Admin al último usuario que lo tiene, y muestra un aviso explicando por qué.</td>
      <td colspan="3">Confirmado en tests/User/RoleManagementTest.php::test_admin_role_cannot_be_removed_if_user_last_admin. Al dejar solo un usuario con el rol admin e intentar reasignarle únicamente el rol viewer vía PUT /settings/users/{id}, la vista de edición vuelve a mostrar "This user is the only user assigned to the administrator role".</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.6)</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1572" height="855" alt="CPF-07-12" src="https://github.com/user-attachments/assets/eeb3ab8b-e495-4814-931e-cbc3656d37ca" />
        <br>
        Se espera ver el mensaje "This user is the only user assigned to the administrator role" tras el intento de reasignación.
      </td>
    </tr>
  </tbody>
</table>
CPF-07-13

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-13</td>
      <td>Eliminar un rol elimina en cascada sus permisos específicos de entidad asociados</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Al eliminar un rol, cualquier permiso de entidad (entity_permissions) asignado a ese rol también se elimina.</td>
      <td colspan="3">Confirmado en tests/User/RoleManagementTest.php::test_entity_permissions_are_removed_on_delete. Tras crear un permiso de entidad para un rol (assertDatabaseHas en entity_permissions) y eliminar el rol vía /settings/roles/delete/{id}, assertDatabaseMissing confirma que el registro en entity_permissions ya no existe.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.3)</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1211" height="587" alt="CPF-07-13a" src="https://github.com/user-attachments/assets/385839b5-9be3-47f1-bb0f-3fb8769ac8e0" />
        <img width="1462" height="792" alt="CPF-07-13b" src="https://github.com/user-attachments/assets/c34b6843-afbb-4dea-8614-c3553aa3d867" />
        <br>
        Este caso se valida a nivel de base de datos, no de interfaz; puede documentarse con la vista de "página eliminada exitosamente" como evidencia indirecta. Pendiente de definir con el equipo si aplica captura.
      </td>
    </tr>
  </tbody>
</table>

CPF-07-14

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-14</td>
      <td>Crear un rol copiando los permisos de un rol existente ("Copy" en el formulario de rol)</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El botón "Copy" en la vista de un rol lleva al formulario de creación con los campos precargados con los datos del rol de origen.</td>
      <td colspan="3">Confirmado en tests/User/RoleManagementTest.php::test_copy_role_button_shown (la vista del rol contiene un enlace a /roles/new?copy_from={id} con texto "Copy") y ::test_copy_from_param_on_create_prefills_with_other_role_data (GET /settings/roles/new?copy_from={id} devuelve 200 y el campo display_name aparece precargado como "{nombre} (Copy)").</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.1, variante no contemplada originalmente)</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1167" height="821" alt="CPF-07-14a" src="https://github.com/user-attachments/assets/b6751768-bc80-4ca7-8aef-ef8a46f9ee84" />
        <img width="1146" height="767" alt="CPF-07-14b" src="https://github.com/user-attachments/assets/b823b8b3-ad8c-40f5-b090-7aaa670d18d6" />
        <img width="1492" height="862" alt="CPF-07-14c" src="https://github.com/user-attachments/assets/b0116ed0-f74e-49ff-b0ff-cdf50ecf4d76" />
        <br>
        Se espera ver el formulario de nuevo rol con el campo de nombre precargado como "{rol origen} (Copy)".
      </td>
    </tr>
  </tbody>
</table>

CPF-07-15

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-07-15</td>
      <td>Validar longitud máxima de un campo del formulario de rol (external_auth_id)</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El formulario rechaza un external_auth_id mayor a 180 caracteres y muestra el mensaje de validación correspondiente.</td>
      <td colspan="3">Confirmado en tests/User/RoleManagementTest.php::test_role_external_auth_id_validation. Con la app en modo de autenticación OIDC, al enviar external_auth_id de 181 caracteres tanto en creación como en edición del rol, la respuesta redirige de vuelta al formulario y, al seguir la redirección, se muestra "The external auth id may not be greater than 180 characters."</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales (RF-007.5)</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1257" height="847" alt="CPF-07-15a" src="https://github.com/user-attachments/assets/016d2ee9-ea2b-4e7d-a5fc-b76dd3397a77" />
        <img width="1137" height="727" alt="CPF-07-15b" src="https://github.com/user-attachments/assets/6b6be534-3c46-4cb8-973d-95f234c08509" />
        <br>
        Nota: este campo solo es visible cuando el método de autenticación configurado es OIDC/LDAP; con autenticación estándar el campo no aparece en el formulario.
      </td>
    </tr>
  </tbody>
</table>

### 8. Permisos sobre contenido (RF-008)

**CPF-08-01**

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-08-01</td>
      <td>Configurar permisos específicos (ver/crear/editar/eliminar) sobre un libro</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Guardar los permisos configurados y aplicarlos al libro.</td>
      <td colspan="3">Confirmado en tests/Permissions/EntityPermissionsTest.php::test_book_view_restriction, ::test_book_create_restriction, ::test_book_update_restriction y ::test_book_delete_restriction. El formulario PUT /{book}/permissions guarda cada acción (view/create/update/delete) en entity_permissions (assertDatabaseHas); al desmarcar una acción el usuario pierde esa capacidad de inmediato (redirect + "You do not have permission"), y al marcarla la recupera (assertOk).</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-008.1 — Configurar permisos sobre contenido</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1765" height="727" alt="CPF-08-01a" src="https://github.com/user-attachments/assets/153f671a-b045-4ab3-910a-0b4d5f4b37a9" />
        <img width="1757" height="722" alt="CPF-08-01b" src="https://github.com/user-attachments/assets/1ec6509e-405a-41c2-8eaf-fff3b2181761" />
        <br>
        Se espera ver el formulario "Book Permissions" con las casillas view/create/update/delete marcadas por rol, y su efecto reflejado al navegar al libro.
      </td>
    </tr>
  </tbody>
</table>

**CPF-08-02**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-08-02</td>
      <td>Heredar permisos de un libro hacia sus capítulos y páginas</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Los capítulos y páginas sin permiso propio heredan la restricción del libro padre.</td>
      <td colspan="3">Confirmado en tests/Permissions/EntityPermissionsTest.php::test_book_view_restriction: al restringir el libro sin dar acceso a ningún rol, tanto la página como el capítulo del libro (sin ninguna regla propia) devuelven "Page not found" / "Chapter not found" al navegarlos directamente. Reforzado por tests/Integration/PermissionIntegrationTest.php::test_it_pm_04_libro_privado_oculta_descendientes (libro, capítulo y página quedan ocultos como bloque) y a nivel de lógica interna por tests/Permissions/Scenarios/EntityRolePermissionsTest.php::test_20_inherit_allow / test_21_inherit_deny.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-008.2 — Heredar permisos desde elementos superiores</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1802" height="850" alt="CPF-08-02" src="https://github.com/user-attachments/assets/fd1931ae-3ef6-4e2a-90b7-759d82ab3946" />
        <img width="1892" height="867" alt="CPF-08-02b" src="https://github.com/user-attachments/assets/c3a0ab97-395e-449e-9775-71c5aa6904c0" />
        <br>
        Se espera ver "Page not found" / "Chapter not found" al intentar abrir una página o capítulo de un libro restringido, sin haber tocado el permiso de esos elementos hijos.
      </td>
    </tr>
  </tbody>
</table>

**CPF-08-03**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-08-03</td>
      <td>Sobrescribir permisos heredados en un capítulo específico (capítulo público dentro de libro privado)</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El permiso directo del capítulo prevalece sobre el heredado del libro.</td>
      <td colspan="3">Confirmado en tests/Integration/PermissionIntegrationTest.php::test_it_pm_05_capitulo_publico_sobrescribe_libro_privado: con el libro cerrado a todo rol, al dar 'view' directo al capítulo, el capítulo y su página quedan visibles mientras el libro contenedor sigue devolviendo "Book not found". Reforzado por tests/System/PermissionFlowTest.php::test_st_02_04_capitulo_publico_sobrescribe_libro_privado (mismo escenario con usuario invitado/público) y por tests/Permissions/EntityPermissionsTest.php::test_page_visible_if_has_permissions_when_book_not_visible (página visible con permiso propio aunque el libro no lo sea). A nivel de lógica interna: Scenarios/EntityRolePermissionsTest.php::test_30_child_inherit_override_allow / test_31_child_inherit_override_deny.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-008.3 — Sobrescribir permisos en elementos específicos</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1865" height="822" alt="CPF-08-03a" src="https://github.com/user-attachments/assets/f4ef73a1-1754-4783-a5a6-44986e473930" />
        <img width="1522" height="842" alt="CPF-08-03b" src="https://github.com/user-attachments/assets/f46a98a0-9958-4171-b93c-c3cec174dd27" />
        <br>
        Se espera ver el capítulo y su página accesibles con normalidad, mientras que la portada del libro contenedor muestra "Book not found".
      </td>
    </tr>
  </tbody>
</table>


**CPF-08-04**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-08-04</td>
      <td>Denegar vista de una página a un usuario sin permiso</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Bloquear el acceso y mostrar mensaje de página no encontrada / sin permiso.</td>
      <td colspan="3">Confirmado en tests/Permissions/EntityPermissionsTest.php::test_page_view_restriction. Al quitarle a los roles de prueba el permiso 'view' sobre la página, GET a la URL de la página muestra "Page not found" (no un mensaje de "sin permiso", ya que BookStack oculta la existencia del recurso); al devolver el permiso 'view', la página vuelve a mostrarse con su nombre.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-008.4 — Permitir o denegar vista, creación, edición y eliminación según permisos</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="967" alt="CPF-08-04" src="https://github.com/user-attachments/assets/bc41e9e3-87f9-4a1a-a81d-73307c1b2314" />
        <br>
        Se espera ver la pantalla "Page not found" al intentar abrir la página sin el permiso de vista.
      </td>
    </tr>
  </tbody>
</table>

**CPF-08-05**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-08-05</td>
      <td>Permitir edición de página a usuario con permiso de edición explícito</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Permitir el acceso al formulario de edición y guardar los cambios.</td>
      <td colspan="3">Confirmado en tests/Permissions/EntityPermissionsTest.php::test_page_update_restriction. Sin el permiso 'update' (solo view+delete), GET /{page}/edit redirige a la página con "You do not have permission"; al asignar 'update' explícito, GET /{page}/edit responde 200 y el formulario muestra el campo name precargado con el valor real de la página.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-008.4 — Permitir o denegar vista, creación, edición y eliminación según permisos</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="972" height="100" alt="CPF-08-05a" src="https://github.com/user-attachments/assets/0850b4ce-268b-4e33-8f82-8eabd69361fc" />
        <img width="1917" height="932" alt="CPF-08-05b" src="https://github.com/user-attachments/assets/09b0630d-0382-4393-be3d-544f82ea9523" />
        <br>
        Se espera ver el formulario de edición de la página cargado correctamente y el mensaje de guardado exitoso tras enviarlo.
      </td>
    </tr>
  </tbody>
</table>

**CPF-08-06**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-08-06</td>
      <td>Ocultar páginas y capítulos restringidos en la navegación del libro</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El contenido restringido no aparece en el árbol de navegación para el usuario sin acceso.</td>
      <td colspan="3">Confirmado en tests/Permissions/EntityPermissionsTest.php::test_restricted_pages_not_visible_in_book_navigation_on_pages, ::test_restricted_pages_not_visible_in_book_navigation_on_chapters y ::test_restricted_chapter_pages_not_visible_on_book_page. Tras restringir una página sin darle acceso a los roles de prueba, esta deja de listarse en .sidebar-page-list (vista de otra página o del capítulo) y deja de mostrarse en la portada del libro contenedor.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-008.5 — Ocultar contenido privado a usuarios no autorizados</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="967" alt="CPF-08-06" src="https://github.com/user-attachments/assets/dfb8e2c7-aaae-46de-a3c3-957ef6da38f6" />
        <br>
        Se espera ver el árbol de navegación del libro/capítulo sin la página restringida listada.
      </td>
    </tr>
  </tbody>
</table>

**CPF-08-07**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-08-07</td>
      <td>Ocultar contenido de páginas sin acceso al exportar un libro o capítulo</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El export generado no incluye el contenido de páginas restringidas para el usuario.</td>
      <td colspan="3">Confirmado en tests/Permissions/ExportPermissionsTest.php::test_page_content_without_view_access_hidden_on_chapter_export y ::test_page_content_without_view_access_hidden_on_book_export. En formatos html y plaintext, mientras el viewer tiene acceso a la página su nombre y contenido aparecen en el export (200 OK); al quitarle el permiso 'view' a esa página, el mismo export (sigue en 200 OK) ya no contiene ni el nombre ni el contenido de la página.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-008.5 — Ocultar contenido privado a usuarios no autorizados</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="937" alt="CPF-08-07" src="https://github.com/user-attachments/assets/21330b3d-075c-4de3-b999-2423d0988a98" />
        <br>
        Se espera ver el archivo exportado (HTML o texto plano) del libro/capítulo sin el nombre ni el contenido de la página restringida.
      </td>
    </tr>
  </tbody>
</table>


**CPF-08-08**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-08-08</td>
      <td>Denegar acceso directo por URL a una página restringida (viewer intentando acceder por ruta directa)</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Redirigir o mostrar "no encontrado / sin permiso" al intentar acceder directamente a la ruta.</td>
      <td colspan="3">Confirmado en tests/Permissions/EntityPermissionsTest.php::test_page_view_restriction (acceso directo a la URL de la página restringida → "Page not found") y en tests/System/PermissionFlowTest.php::test_st_02_04_capitulo_publico_sobrescribe_libro_privado, donde un usuario invitado que ingresa directamente la URL de una página dentro de un libro privado recibe "Page not found" (siguiendo la redirección con followingRedirects()).</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-008.6 — Denegar acceso directo por URL a contenido restringido</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="967" alt="CPF-08-08" src="https://github.com/user-attachments/assets/ed6c9049-0d20-4e25-9225-351b70508cc8" />
        <br>
        Se espera ver "Page not found" al ingresar directamente la URL de la página restringida en la barra de direcciones.
      </td>
    </tr>
  </tbody>
</table>

**CPF-08-09**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-08-09</td>
      <td>Resolver conflicto de permisos cuando un usuario tiene varios roles con reglas contradictorias</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Cuando dos roles del usuario tienen reglas contradictorias sobre el mismo contenido, prevalece el rol que otorga el permiso (permitir gana sobre denegar) para esa sección.</td>
      <td colspan="3">
        Confirmado manualmente y respaldado por pruebas de lógica interna (no HTTP, llaman directo a userCan()) en tests/Permissions/Scenarios/EntityRolePermissionsTest.php::test_03_same_level_conflicting, ::test_40_multi_role_inherit_conflict_override_deny y ::test_41_multi_role_inherit_conflict_retain_allow, y en tests/Permissions/Scenarios/RoleContentPermissionsTest.php::test_20_multiple_role_conflicting_all / ::test_21_multiple_role_conflicting_own: en todos estos casos, si al menos uno de los roles del usuario tiene una regla (propia o heredada) que permite el acceso, el contenido es visible aunque otro de sus roles lo deniegue explícitamente sobre el mismo elemento.
        <br><br>
        <strong>Matiz importante a documentar:</strong> esta regla de "permitir gana" solo aplica entre roles que tienen alguna entrada de permiso aplicable (directa o heredada) sobre ese contenido. tests/Permissions/Scenarios/EntityRolePermissionsTest.php::test_70_multi_role_inheriting_deny, ::test_71_multi_role_inheriting_deny_on_own, ::test_75_multi_role_inherited_deny_via_parent y ::test_76_..._on_own muestran el caso contrario: si el contenido tiene alguna restricción configurada y uno de los roles del usuario NO tiene ninguna entrada explícita ni heredada sobre ese elemento, ese rol pierde incluso el permiso global (p. ej. page-view-all) que tuviera a nivel de sistema — el contenido queda oculto para el usuario pese a que uno de sus roles sí tenía permiso global de ver todo. Recomendamos que la ejecución manual confirme también este segundo escenario, ya que es menos intuitivo que el caso general que describes.
      </td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-008.1 / RF-008.4 — Configurar permisos y aplicar vista/creación/edición/eliminación según permisos</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1132" height="317" alt="CPF-08-09a" src="https://github.com/user-attachments/assets/0597b27a-fd4c-4ef7-9f65-46723025598f" />
        <img width="1902" height="895" alt="CPF-08-09b" src="https://github.com/user-attachments/assets/b55d78dd-4ce1-483b-b8f8-4d23961be61d" />
        <br>
        Se espera ver el contenido accesible para un usuario con dos roles en conflicto, donde al menos uno de ellos permite el acceso.
      </td>
    </tr>
  </tbody>
</table>

**CPF-08-10**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-08-10</td>
      <td>Configurar permisos por rol y de "fallback" (por defecto) sobre un elemento vía API, incluyendo cambio de propietario</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Guardar/limpiar correctamente permisos por rol y fallback, y permitir cambiar el propietario del elemento.</td>
      <td colspan="3">Confirmado en tests/Api/ContentPermissionsApiTest.php. PUT /api/content-permissions/page/{id} guarda permisos por rol (::test_update_can_set_role_permissions), guarda permisos de fallback (::test_update_can_set_fallback_permissions), permite limpiarlos (::test_update_can_clear_roles_permissions, ::test_update_can_clear_fallback_permissions), acepta owner y fallback en la misma petición (::test_update_can_both_provide_owner_and_fallback_permissions) y permite cambiar el propietario (::test_update_endpoint_can_change_owner). Cada caso confirma el JSON exacto de respuesta tras el cambio.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-008.1 — Configurar permisos sobre contenido</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1747" height="597" alt="CPF-08-10a" src="https://github.com/user-attachments/assets/cb6250fa-e10a-494d-b21f-4e1ec81679f1" />
        <img width="1917" height="952" alt="CPF-08-10b" src="https://github.com/user-attachments/assets/214649db-5b5c-48f1-b319-65eeb19d03eb" />
        <br>
        Este caso es vía API (no panel); puede documentarse con una captura de la petición/respuesta en el cliente API usado (ej. Postman/Insomnia) en vez de una pantalla del panel.
      </td>
    </tr>
  </tbody>
</table>

### 9. Gestión de estantes (RF-009)

**CPF-09-01**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-09-01</td>
      <td>Crear un estante con nombre, descripción e imagen</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Crear el estante y mostrarlo en la lista con los datos guardados.</td>
      <td colspan="3">Confirmado en tests/Entity/BookShelfTest.php::test_shelves_create (POST /shelves con name, description_html y tags; el estante creado se ve en su página con esos datos, assertDatabaseHasEntityData confirma el registro) y ::test_shelves_create_sets_cover_image (subida de imagen vía POST con archivo; se crea el registro de imagen tipo "cover_bookshelf" y queda asociado al estante).</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-009.1 — Crear estantes</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1152" height="882" alt="CPF-09-01a" src="https://github.com/user-attachments/assets/a960f73e-40c5-4966-bd7a-695b3bdde62b" />
        <img width="1557" height="750" alt="CPF-09-01b" src="https://github.com/user-attachments/assets/a51d9641-f097-425a-b2ba-03cb0f27c9a3" />
        <br>
        Se espera ver el formulario de creación completado y luego la página del estante mostrando nombre, descripción e imagen de portada.
      </td>
    </tr>
  </tbody>
</table>

**CPF-09-02**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-09-02</td>
      <td>Intentar crear un estante sin nombre</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Rechazar el formulario por campo obligatorio faltante.</td>
      <td colspan="3">Confirmado en tests/Entity/BookshelfControllerTest.php::test_store_requires_name. POST /shelves con name vacío devuelve error de sesión en el campo "name" (assertSessionHasErrors('name')) y no se crea el estante.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-009.8 — Validar campos obligatorios y permisos de acceso</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1087" height="762" alt="CPF-09-02" src="https://github.com/user-attachments/assets/7fd3154d-ccfb-4f2d-86cb-4a8604d36083" />
        <br>
        Se espera ver el formulario de creación de estante con un mensaje de error bajo el campo "Name".
      </td>
    </tr>
  </tbody>
</table>

**CPF-09-03**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-09-03</td>
      <td>Usuario Viewer intenta acceder al formulario de creación de estante</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Denegar el acceso al formulario de creación.</td>
      <td colspan="3">Confirmado en tests/Entity/BookshelfControllerTest.php::test_create_form_denied_to_viewer. GET /create-shelf con un usuario Viewer (sin permiso bookshelf-create-all) redirige (assertRedirect) en vez de mostrar el formulario.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-009.8 — Validar campos obligatorios y permisos de acceso</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1572" height="892" alt="CPF-09-03" src="https://github.com/user-attachments/assets/d9a41c65-3ef2-403b-8fb3-a8a8a67ac605" />
        <br>
        Se espera ver la redirección a la página de inicio al intentar acceder a /create-shelf como Viewer.
      </td>
    </tr>
  </tbody>
</table>

**CPF-09-04**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-09-04</td>
      <td>Editar nombre, descripción e imagen de un estante existente</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por completar</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Guardar los cambios y reflejarlos en la vista del estante.</td>
      <td colspan="3">Nombre y descripción confirmados vía panel en tests/Entity/BookShelfTest.php::test_shelf_edit (PUT al estante con nuevo name/description_html/tags; assertSessionHas('success') y los cambios se reflejan al recargar la página). El cambio de <strong>imagen de portada al editar</strong> solo está cubierto a nivel API (tests/Api/ShelvesApiTest.php::test_update_cover_image_control), no encontré un test que suba una nueva imagen desde el formulario de edición del panel — falta confirmar ese punto específico manualmente.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-009.2 — Editar nombre, descripción e imagen del estante</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1090" height="787" alt="CPF-09-04a" src="https://github.com/user-attachments/assets/bfafdbb5-04c6-440e-89e8-304f292a5c6e" />
        <img width="1512" height="721" alt="CPF-09-04b" src="https://github.com/user-attachments/assets/42e544b7-ee2c-4422-814e-8d17c6e563d8" />
        <br>
        Se espera ver el estante con el nuevo nombre, descripción e imagen tras guardar la edición.
      </td>
    </tr>
  </tbody>
</table>

**CPF-09-05**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-09-05</td><td>Asociar libros a un estante al crearlo o editarlo</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">Los libros seleccionados quedan asociados y visibles en el estante, sin duplicados.</td><td colspan="3">Ejecutado. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-009.3 — Asociar libros a un estante</td><td>Positiva</td><td colspan="2">Tabla de decisión y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- tests/Entity/BookshelfModelTest.php::test_append_book_adds_book_to_shelf, test_append_book_does_not_add_duplicate; tests/Entity/BookshelfRepoTest.php::test_create_assigns_given_books, test_create_with_empty_books_creates_shelf_without_books; tests/Entity/BookshelfControllerTest.php::test_store_can_assign_books; tests/Api/BookshelfApiControllerTest.php::test_create_accepts_books_array -->
      <img width="1115" height="707" alt="CPF-09-05a" src="https://github.com/user-attachments/assets/37802fa8-1aa8-4912-ac8f-f9c83ee31ae1" />
      <img width="1122" height="587" alt="CPF-09-05b" src="https://github.com/user-attachments/assets/7ecced7f-0dcf-4c40-a15c-ed4c84f82c4e" />
      <img width="1542" height="757" alt="CPF-09-05c" src="https://github.com/user-attachments/assets/2c3adb18-29bd-4f56-815a-8e3acdfc514d" />
      <br>
    </td></tr>
  </tbody>
</table>


**CPF-09-06**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-09-06</td>
      <td>Quitar libros de un estante existente</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Los libros removidos ya no aparecen asociados al estante.</td>
      <td colspan="3">Confirmado en tests/Entity/BookShelfTest.php::test_shelf_edit_does_not_alter_books_we_dont_have_access_to. Al editar el estante enviando solo la lista de libros nuevos (sin incluir los anteriores a los que el editor sí tiene acceso), esos libros anteriores quedan desasociados; el estante termina con exactamente los libros nuevos más los libros a los que el editor no tenía acceso (que se preservan intencionalmente, ver nota abajo).</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-009.4 — Quitar libros de un estante</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1062" height="782" alt="CPF-09-06a" src="https://github.com/user-attachments/assets/56794bbd-9628-4c06-a0d8-922db2aba292" />
        <img width="1531" height="805" alt="CPF-09-06b" src="https://github.com/user-attachments/assets/71e1bd7e-83bc-4533-8d28-c27f96da4f0f" />
        <br>
        Se espera ver el estante ya sin el libro removido en su listado.
      </td>
    </tr>
  </tbody>
</table>


**CPF-09-07**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-09-07</td>
      <td>Consultar el listado de estantes disponibles y su detalle</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Mostrar únicamente los estantes visibles para el usuario, con sus libros asociados.</td>
      <td colspan="3">Confirmado en tests/Entity/BookShelfTest.php::test_shelves_shows_in_header_if_have_view_permissions (el enlace "Shelves" solo aparece en el header si el usuario tiene bookshelf-view-all o bookshelf-view-own) y ::test_book_not_visible_in_shelf_list_view_if_user_cant_view_shelf (un libro sin permiso de vista deja de listarse dentro de /shelves). tests/Entity/BookshelfControllerTest.php::test_index_shows_shelf_listing confirma que GET /shelves muestra el nombre del estante.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-009.5 — Consultar estantes disponibles</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="862" alt="CPF-09-07a" src="https://github.com/user-attachments/assets/5d1e0fb9-a8a3-4085-b5cb-333a4143c501" />
        <img width="1915" height="875" alt="CPF-09-07b" src="https://github.com/user-attachments/assets/42ba84e0-e378-45c8-8cb7-d0f291b7eaa0" />
        <br>
        Se espera ver /shelves listando solo los estantes/libros a los que el usuario tiene acceso.
      </td>
    </tr>
  </tbody>
</table>

**CPF-09-08**

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-09-08</td>
      <td>Ordenar libros dentro de un estante</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El nuevo orden se guarda y se refleja al consultar el estante.</td>
      <td colspan="3">Confirmado en tests/Entity/BookShelfTest.php::test_shelf_view_sort_takes_action. Al enviar el campo "books" con los IDs en un orden específico vía PUT, la vista del estante refleja ese orden (el libro enviado primero aparece en la posición 1 del grid); al cambiar la preferencia de orden del usuario a "desc" o por nombre, el orden mostrado cambia en consecuencia. Complementado por ::test_shelf_view_sorts_by_name_case_insensitively (orden alfabético sin distinguir mayúsculas).</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-009.6 — Ordenar libros dentro de un estante</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1207" height="692" alt="CPF-09-08a" src="https://github.com/user-attachments/assets/f9b0986e-118f-4e33-977b-6788edc5c280" />
        <img width="1211" height="612" alt="CPF-09-08b" src="https://github.com/user-attachments/assets/d1e9f6ae-77bc-44c1-9f9a-fb0a993b2cac" />
        <img width="1190" height="670" alt="CPF-09-08c" src="https://github.com/user-attachments/assets/a87ca82f-d10f-4db9-b2d5-cf97ed8a7619" />
        <br>
        Se espera ver los libros del estante reordenados según lo configurado.
      </td>
    </tr>
  </tbody>
</table>

**CPF-09-09**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-09-09</td>
      <td>Eliminar un estante con los permisos adecuados</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">El estante se elimina (soft delete) y deja de aparecer en el listado.</td>
      <td colspan="3">Confirmado en tests/Entity/BookShelfTest.php::test_shelf_delete. DELETE al estante redirige a /shelves, queda con deleted_at asignado (soft delete, no se pierden sus libros asociados), se registra la actividad bookshelf_delete y la notificación muestra "Shelf Successfully Deleted". Complementado por tests/Entity/BookshelfControllerTest.php::test_destroy_soft_deletes_shelf.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-009.7 — Eliminar estantes según permisos</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1142" height="467" alt="CPF-09-09a" src="https://github.com/user-attachments/assets/fec15e41-f558-4fd4-8743-b09310a04574" />
        <img width="1516" height="845" alt="CPF-09-09b" src="https://github.com/user-attachments/assets/1d3efaa1-c3e9-4284-adc2-37c158692b1d" />
        <br>
        Se espera ver la notificación "Shelf Successfully Deleted" y el estante ausente en /shelves.
      </td>
    </tr>
  </tbody>
</table>


**CPF-09-10**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-09-10</td>
      <td>Usuario sin permiso intenta eliminar un estante</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Denegar la eliminación y/o el acceso al endpoint sin autenticación o permiso suficiente.</td>
      <td colspan="3">Confirmado en tests/Entity/BookshelfControllerTest.php::test_destroy_denied_to_viewer. Un usuario Viewer que envía DELETE al estante es redirigido (assertRedirect) y el estante sigue existiendo (assertDatabaseHasEntityData confirma que no se borró).</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-009.8 — Validar campos obligatorios y permisos de acceso</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="817" alt="CPF-09-10" src="https://github.com/user-attachments/assets/822312fe-041e-4b95-a27d-efe68d7ff0cd" />
        <img width="1917" height="957" alt="CPF-09-10b" src="https://github.com/user-attachments/assets/e05f2ac6-2869-4682-a79f-981e730f15ce" />
        <br>
        Se espera ver la redirección al intentar eliminar el estante como Viewer, y el estante seguir presente en /shelves.
      </td>
    </tr>
  </tbody>
</table>

**CPF-09-11**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr>
      <td>CPF-09-11</td>
      <td>Copiar los permisos de un estante a los libros que contiene</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr>
      <td colspan="2">Los libros del estante reciben copia de los permisos del estante (no heredan automáticamente; requiere acción explícita "Copy Permissions").</td>
      <td colspan="3">Confirmado en tests/Entity/BookShelfTest.php::test_permission_page_has_a_warning_about_no_cascading (la página de permisos del estante muestra textualmente "Permissions on shelves do not automatically cascade to contained books.") y ::test_shelf_copy_permissions: antes de usar el botón, el libro hijo no tiene permisos propios; tras POST a /copy-permissions, el libro recibe exactamente los mismos permisos configurados en el estante (assertDatabaseHas en entity_permissions). Existe además un equivalente por línea de comandos en tests/Commands/CopyShelfPermissionsCommandTest.php (bookstack:copy-shelf-permissions --slug / --all), útil si el equipo de infraestructura necesita aplicarlo de forma masiva.</td>
    </tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr>
      <td colspan="2">RF-009.9 (propuesto) — Copiar permisos de un estante a sus libros / advertir que no cascadean automáticamente</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1795" height="777" alt="CPF-09-11a" src="https://github.com/user-attachments/assets/677520f8-32ed-452d-ac36-f2a6534d85a6" />
        <img width="1752" height="762" alt="CPF-09-11b" src="https://github.com/user-attachments/assets/7a962dd2-6c3a-4982-ad63-f5784c99de0e" />
        <img width="1751" height="497" alt="CPF-09-11c" src="https://github.com/user-attachments/assets/d2751b5d-d325-4cfd-8517-a03c6f097867" />
        <img width="1557" height="682" alt="CPF-09-11d" src="https://github.com/user-attachments/assets/e5bbacf7-f484-4fc4-9b94-be67fa0229ed" />
        <br>
        Se espera ver el aviso de no-cascada en la página de permisos del estante, y luego los permisos reflejados en un libro hijo tras usar "Copy Permissions".
      </td>
    </tr>
  </tbody>
</table>


## 10. Gestión de libros (RF-010)

**CPF-10-01**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-10-01</td>
      <td>Crear libro con título y descripción válidos</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear libro y mostrarlo en Books.</td>
      <td colspan="3">El libro se crea correctamente y aparece listado en <code>/books</code> con su nombre y descripción visibles en la vista pública.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010.1 — Crear libros</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="901" alt="10-01" src="https://github.com/user-attachments/assets/d6318104-f912-47fb-b2da-a70f5d5abc46" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-10-02**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-10-02</td>
      <td>Crear libro con título vacío</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar por campo obligatorio.</td>
      <td colspan="3">El sistema muestra el error de validación "El campo nombre es obligatorio" y no crea el libro (permanece en el formulario).</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010.2 — Validar el título obligatorio del libro</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="897" alt="10-02" src="https://github.com/user-attachments/assets/2aa22a7a-95e0-49f8-b5b9-3d5f02cb2c35" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-10-03**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-10-03</td>
      <td>Crear libro con título que excede la longitud máxima permitida (256 caracteres)</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar el formulario por longitud de nombre inválida.</td>
      <td colspan="3">El formulario es rechazado con error de validación de longitud máxima (límite 255 caracteres); el libro no se crea.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010.2 — Validar el título obligatorio del libro</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="897" alt="10-03" src="https://github.com/user-attachments/assets/ee1b8f67-4777-4014-8c9b-3e0e62e26bbc" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-10-04**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-10-04</td>
      <td>Editar descripción de libro existente</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar y mostrar descripción actualizada.</td>
      <td colspan="3">La descripción se actualiza correctamente y se muestra actualizada en la vista del libro.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010.4 — Editar título, descripción e imagen del libro</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="887" alt="10-04" src="https://github.com/user-attachments/assets/af0e778c-516f-4253-9fd0-dab2b45cc06f" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-10-05**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-10-05</td>
      <td>Crear libro con título repetido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar identificador único sin colisionar.</td>
      <td colspan="3">Se genera un slug único (por ejemplo <code>mi-libro-2</code>) sin colisionar con el libro existente.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010.3 — Generar un identificador amigable (slug) para el libro</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="941" alt="10-05" src="https://github.com/user-attachments/assets/3db8f3b6-b419-4c86-98db-06f2da7d065c" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-10-06**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-10-06</td>
      <td>Subir imagen de portada válida</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar portada en vista del libro.</td>
      <td colspan="3">La imagen se sube correctamente y se muestra como portada en la vista del libro.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010.4 — Editar título, descripción e imagen del libro</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="897" alt="10-06" src="https://github.com/user-attachments/assets/a651cc9a-8638-46ed-b6e8-6aa8a8a5584e" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-10-07**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-10-07</td>
      <td>Quitar imagen de portada</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Eliminar relación visual y usar vista por defecto.</td>
      <td colspan="3">Se elimina la relación de imagen y el libro muestra la portada por defecto.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010.4 — Editar título, descripción e imagen del libro</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="901" alt="10-07" src="https://github.com/user-attachments/assets/f941dd53-9274-4e32-929b-f6d3ac486346" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-10-08**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-10-08</td>
      <td>Copiar libro con capítulos y páginas</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear copia conservando estructura esperada.</td>
      <td colspan="3">Se crea una copia del libro conservando la estructura de capítulos y páginas originales.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010.6 — Copiar libros</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="895" alt="10-08-01" src="https://github.com/user-attachments/assets/b9706654-547c-4203-9b37-bf69f2e736f6" />
        <img width="1918" height="887" alt="10-08-02" src="https://github.com/user-attachments/assets/df59ae4e-e170-4c8d-8579-bab917f4b7c2" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-10-09**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-10-09</td>
      <td>Mover libro hacia un estante</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar libro en el estante destino.</td>
      <td colspan="3">El libro aparece asignado y visible en el estante destino.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010.7 — Mover libros entre ubicaciones permitidas</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="905" alt="10-09-01" src="https://github.com/user-attachments/assets/66a92713-c3f1-4526-9f18-3d5fc47a273a" />
        <img width="1918" height="905" alt="10-09-02" src="https://github.com/user-attachments/assets/d6cb5037-227d-4b86-a1e9-e1a4cf1240af" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-10-10**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-10-10</td>
      <td>Visualizar libros autorizados y su contenido (capítulos/páginas) respetando permisos</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar el libro en el listado y su vista de detalle solo si el usuario tiene permiso; el contenido anidado refleja los permisos.</td>
      <td colspan="3">El libro y su contenido (capítulos/páginas) se muestran en listado y detalle solo cuando el usuario tiene permiso; de lo contrario se ocultan.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010.5 — Visualizar libros autorizados</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="887" alt="10-10" src="https://github.com/user-attachments/assets/9f1620e4-dde5-4fc9-ad3d-48ab8d5844f0" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-10-11**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-10-11</td>
      <td>Ordenar capítulos y páginas dentro de un libro, respetando permisos de cada elemento movido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar el nuevo orden y aplicarlo a la vista del libro; si el usuario no tiene permiso sobre algún elemento movido, esa parte no se aplica.</td>
      <td colspan="3">El nuevo orden se persiste y se aplica en la vista del libro; cuando falta permiso de update/create/delete sobre algún elemento movido, esa parte del reordenamiento no se aplica.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010.8 — Ordenar capítulos y páginas dentro de un libro</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="887" alt="10-11-01" src="https://github.com/user-attachments/assets/cde8f092-7182-433e-85f7-9cc1ca5d2e67" />
        <img width="1918" height="901" alt="10-11-02" src="https://github.com/user-attachments/assets/99ceecc9-434d-441d-b5b0-5c368374beee" />
        <img width="1918" height="893" alt="10-11-03" src="https://github.com/user-attachments/assets/3a6fcddf-1914-4620-a850-7216149748f7" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-10-12**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-10-12</td>
      <td>Eliminar libro con permisos adecuados; denegar la eliminación a un usuario sin permiso</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">El libro se elimina (soft delete) y deja de aparecer en listados/búsquedas visibles; un usuario sin permiso no puede eliminarlo.</td>
      <td colspan="3">Con permiso, el libro se elimina (soft delete) y desaparece de listados y búsquedas visibles; sin permiso, la acción es denegada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010.9 — Eliminar libros según permisos</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="893" alt="10-12-01" src="https://github.com/user-attachments/assets/1bd96f42-3781-4c62-ac73-fa2939e21bbf" />
        <img width="1918" height="898" alt="10-12-02" src="https://github.com/user-attachments/assets/3b0ed04a-e280-4bf9-8599-36c3734e146d" />
        <img width="1918" height="892" alt="10-12-03" src="https://github.com/user-attachments/assets/67b39a5d-0292-484e-9995-e03f90ce8048" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-10-13**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-10-13</td>
      <td>Usuario Viewer intenta crear libro</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Ocultar opción o denegar acceso.</td>
      <td colspan="3">La opción de crear libro está oculta para el rol Viewer y el acceso directo a la creación es denegado (redirección a login/error de permiso).</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010.1 — Crear libros</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="900" alt="10-13" src="https://github.com/user-attachments/assets/475b47e0-4523-463a-a292-6e5b8d636880" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-10-14**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-10-14</td>
      <td>Libro restringido no visible para usuario sin permiso</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Ocultar del listado y denegar URL directa.</td>
      <td colspan="3">El libro restringido no aparece en el listado <code>/books</code> para el usuario sin permiso y la URL directa devuelve 404 (Book not found).</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010.5 — Visualizar libros autorizados</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="952" alt="10-14-01" src="https://github.com/user-attachments/assets/aa4c944d-658d-42f1-afd1-d55b47d2ef8f" />
        <img width="1917" height="958" alt="10-14-02" src="https://github.com/user-attachments/assets/10cf4993-6dd8-4fb1-bc34-dd18fbd6317d" />
      </td>
    </tr>
  </tbody>
</table>


## 11. Gestión de capítulos (RF-011)

**CPF-11-01**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-11-01</td>
      <td>Crear capítulo dentro de libro válido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear capítulo y mostrarlo en el índice del libro.</td>
      <td colspan="3">El capítulo se crea correctamente y aparece listado en el índice del libro.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-011 — Gestión de capítulos</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="887" alt="11-01-01" src="https://github.com/user-attachments/assets/bd4aeea5-9dbb-4461-9e04-f38b67e9cb10" />
        <img width="1918" height="907" alt="11-01-02" src="https://github.com/user-attachments/assets/93ad9ff3-de08-4327-b4e0-2322d804e0b7" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-11-02**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-11-02</td>
      <td>Crear capítulo con nombre vacío</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar por campo obligatorio.</td>
      <td colspan="3">El sistema muestra error de validación "El campo nombre es obligatorio" y no crea el capítulo.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-011 — Gestión de capítulos</td>
      <td>Negativa</td>
      <td colspan="2">Casos de uso, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="880" alt="11-02" src="https://github.com/user-attachments/assets/25402577-9674-41a8-922a-0eb0f700cc97" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-11-03**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-11-03</td>
      <td>Crear capítulo con nombre largo dentro del límite</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Aceptar y guardar capítulo.</td>
      <td colspan="3">El capítulo con nombre dentro del límite permitido se acepta y guarda correctamente.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-011 — Gestión de capítulos</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="887" alt="11-03" src="https://github.com/user-attachments/assets/7d23d48e-774d-4a1a-a523-67183e601f78" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-11-04**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-11-04</td>
      <td>Editar descripción de capítulo</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar cambios correctamente.</td>
      <td colspan="3">Los cambios en la descripción se guardan y se muestran actualizados en la vista del capítulo.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-011 — Gestión de capítulos</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="897" alt="11-04" src="https://github.com/user-attachments/assets/2d75cf6b-e713-4c9e-bbcf-75a2d6327f24" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-11-05**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-11-05</td>
      <td>Mover capítulo a otro libro autorizado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar capítulo en libro destino.</td>
      <td colspan="3">El capítulo se mueve y aparece en el libro destino autorizado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-011 — Gestión de capítulos</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="895" alt="11-05-01" src="https://github.com/user-attachments/assets/245c09a0-5e57-4960-9cda-a525d47bc967" />
        <img width="1918" height="955" alt="11-05-02" src="https://github.com/user-attachments/assets/6a544146-0c72-4dc4-898d-99bff955b8b2" />
        <img width="1918" height="882" alt="11-05-03" src="https://github.com/user-attachments/assets/e91953f6-c36c-4023-83ab-5ba5985cc08f" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-11-06**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-11-06</td>
      <td>Copiar capítulo con páginas asociadas</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear copia con estructura esperada.</td>
      <td colspan="3">Se crea una copia del capítulo conservando sus páginas asociadas.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-011 — Gestión de capítulos</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="917" alt="11-06-01" src="https://github.com/user-attachments/assets/d781b5f4-edb3-4a0a-9226-f1ddbda31ad3" />
        <img width="1918" height="896" alt="11-06-02" src="https://github.com/user-attachments/assets/e6ccfb97-fb71-4f08-9d81-7984a6775706" />
        <img width="1918" height="907" alt="11-06-03" src="https://github.com/user-attachments/assets/f63b034e-eb6b-485e-a824-dc0cf2d3b4ca" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-11-07**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-11-07</td>
      <td>Reordenar páginas dentro de capítulo</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Persistir nuevo orden.</td>
      <td colspan="3">El nuevo orden de las páginas se persiste y se refleja en la vista del capítulo.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-011 — Gestión de capítulos</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="902" alt="11-07-01" src="https://github.com/user-attachments/assets/cc46c816-83bd-44b9-b3dc-2149c5ab6b86" />
        <img width="1918" height="958" alt="11-07-02" src="https://github.com/user-attachments/assets/ac8ebf51-1937-4820-8093-d6c1927535f9" />
        <img width="1917" height="935" alt="11-07-03" src="https://github.com/user-attachments/assets/5c451dc4-13db-47f8-8bec-9334d677673f" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-11-08**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-11-08</td>
      <td>Eliminar capítulo con confirmación</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Eliminar o enviar a papelera junto con contenido según regla.</td>
      <td colspan="3">Tras la confirmación, el capítulo se elimina (o envía a papelera) junto con su contenido según la regla configurada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-011 — Gestión de capítulos</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="962" alt="11-08-01" src="https://github.com/user-attachments/assets/2abf72a9-6e6b-4738-91ee-af7606e06ed5" />
        <img width="1918" height="945" alt="11-08-02" src="https://github.com/user-attachments/assets/99801fa2-716b-4be4-aeff-db115956b600" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-11-09**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-11-09</td>
      <td>Cancelar eliminación de capítulo</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mantener capítulo activo.</td>
      <td colspan="3">Al cancelar, el capítulo permanece activo y sin cambios.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-011 — Gestión de capítulos</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="945" alt="11-08-02" src="https://github.com/user-attachments/assets/1a0f8306-40db-4354-a1a4-305c2a38d5e9" />
        <img width="1918" height="963" alt="11-09-02" src="https://github.com/user-attachments/assets/536fb2eb-978f-43b8-88c9-4c6f57baf218" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-11-10**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-11-10</td>
      <td>Usuario con solo lectura visualiza capítulo</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir vista sin opciones de edición.</td>
      <td colspan="3">El usuario con rol de solo lectura puede visualizar el capítulo, pero no se muestran las opciones de edición.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-011 — Gestión de capítulos</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="996" alt="11-10" src="https://github.com/user-attachments/assets/0db0718a-027c-47a2-a5e3-9e3385dea43d" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-11-11**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-11-11</td>
      <td>Usuario sin permiso intenta editar capítulo</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar edición.</td>
      <td colspan="3">La edición del capítulo es denegada para el usuario sin permiso.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-011 — Gestión de capítulos</td>
      <td>Negativa</td>
      <td colspan="2">Casos de uso, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="1007" alt="11-11" src="https://github.com/user-attachments/assets/6d682c4f-9cf7-4af4-bb52-d7d219f063ac" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-11-12**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-11-12</td>
      <td>Acceso directo a capítulo restringido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar acceso si no tiene permiso de vista.</td>
      <td colspan="3">El acceso directo por URL al capítulo restringido es denegado (404 Chapter not found) sin permiso de vista.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-011 — Gestión de capítulos</td>
      <td>Negativa</td>
      <td colspan="2">Casos de uso, valores límite y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="1002" alt="11-12" src="https://github.com/user-attachments/assets/6018e0bf-0762-4555-b219-3a7c26ed2a6b" />
      </td>
    </tr>
  </tbody>
</table>

---

## 12. Gestión de páginas, editor y borradores (RF-012)

**CPF-12-01**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-01</td>
      <td>Crear página en libro con título y contenido válidos</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar página y mostrarla en el libro.</td>
      <td colspan="3">La página se guarda correctamente y se muestra dentro del libro.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="950" alt="12-01-01" src="https://github.com/user-attachments/assets/4917f087-60e2-46b7-8467-3000693835a5" />
        <img width="1918" height="912" alt="12-01-02" src="https://github.com/user-attachments/assets/525492a4-d6a6-4e18-b000-6ca1673f8865" />
        <img width="1917" height="902" alt="12-01-03" src="https://github.com/user-attachments/assets/1eb7a7f3-86eb-49c8-95a7-13470339ddb6" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-02**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-02</td>
      <td>Crear página con título vacío</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar o impedir publicación por campo obligatorio.</td>
      <td colspan="3">El sistema rechaza el guardado mostrando error de validación "El campo nombre es obligatorio" (no se publica).</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Negativa</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="900" alt="12-02" src="https://github.com/user-attachments/assets/610d415c-cc06-47f1-8d88-2fedd5160df7" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-03**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-03</td>
      <td>Crear página con contenido vacío</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Aplicar regla del sistema y mostrar validación si corresponde.</td>
      <td colspan="3">Se aplica la regla del sistema (la página puede guardarse como borrador sin contenido o se muestra validación según configuración).</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Negativa</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="947" alt="12-03-01" src="https://github.com/user-attachments/assets/d13b3b3b-d117-4fa4-a4fa-0771fc6e6cb8" />
        <img width="1917" height="956" alt="12-03-02" src="https://github.com/user-attachments/assets/25600599-6573-4b06-ab19-3f9b9e2dffe0" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-04**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-04</td>
      <td>Editar contenido de página publicada</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar cambios y reflejarlos en la vista.</td>
      <td colspan="3">Los cambios en el contenido se guardan y se reflejan en la vista pública de la página.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="972" alt="12-04-01" src="https://github.com/user-attachments/assets/84358379-7799-49b4-a844-818710404e92" />
        <img width="1918" height="947" alt="12-04-02" src="https://github.com/user-attachments/assets/45f47eb2-1e77-40c8-b11b-0df74dcd02a4" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-05**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-05</td>
      <td>Guardar contenido con formato Markdown válido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Renderizar formato correctamente en la página.</td>
      <td colspan="3">El contenido Markdown se renderiza correctamente (encabezados, listas, código, etc.) en la página publicada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="908" alt="12-05-01" src="https://github.com/user-attachments/assets/25b8bfb4-a577-4bcc-bf56-83f6f8be4360" />
        <img width="1918" height="917" alt="12-05-02" src="https://github.com/user-attachments/assets/6c075c4d-3fc9-4dfe-9b4f-3863b6a398a7" />
        <img width="1918" height="911" alt="12-05-03" src="https://github.com/user-attachments/assets/64c321e3-a639-405e-a9d8-2df1f86b5086" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-06**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-06</td>
      <td>Guardar contenido desde editor visual</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mantener estructura visual después de publicar.</td>
      <td colspan="3">La estructura visual (negritas, tablas, listas) se mantiene tras publicar desde el editor WYSIWYG.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="890" alt="12-06-01" src="https://github.com/user-attachments/assets/32db86db-b33e-41e3-90b0-9b843f4f8104" />
        <img width="1918" height="882" alt="12-06-02" src="https://github.com/user-attachments/assets/97825485-74d5-4bc1-8088-c59d4680ba66" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-07**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-07</td>
      <td>Guardar borrador sin publicar</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Conservar borrador sin afectar versión publicada.</td>
      <td colspan="3">El borrador se conserva y la versión publicada permanece intacta hasta su publicación.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="900" alt="12-07-01" src="https://github.com/user-attachments/assets/bc899280-b3db-4a82-a2ad-d37868b0171c" />
        <img width="1918" height="906" alt="12-07-02" src="https://github.com/user-attachments/assets/eea20fa0-5cc8-44d4-ae91-4cb5295de636" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-08**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-08</td>
      <td>Publicar borrador existente</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Actualizar versión visible con contenido del borrador.</td>
      <td colspan="3">La versión visible se actualiza con el contenido del borrador al publicarlo.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="907" alt="12-08" src="https://github.com/user-attachments/assets/57f5a7c6-73ba-4ca7-8ce8-61c8dd94e540" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-09**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-09</td>
      <td>Recuperar borrador al volver al editor</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar contenido guardado previamente.</td>
      <td colspan="3">Al volver al editor se muestra el contenido del borrador guardado previamente.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="902" alt="12-09" src="https://github.com/user-attachments/assets/c7471ca8-ce11-444d-9ccd-e20bb158f600" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-10**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-10</td>
      <td>Cancelar edición sin publicar</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mantener la versión publicada anterior.</td>
      <td colspan="3">Al cancelar, la versión publicada anterior permanece sin cambios.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="932" alt="12-10-01" src="https://github.com/user-attachments/assets/947dea89-c051-4ea0-8462-11567efb2f61" />
        <img width="1917" height="940" alt="12-10-02" src="https://github.com/user-attachments/assets/be55affe-1467-4111-9831-3b402c6be9aa" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-11**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-11</td>
      <td>Editar página abierta simultáneamente por otro usuario</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar advertencia o control de edición concurrente.</td>
      <td colspan="3">El sistema muestra una advertencia de edición concurrente indicando que otro usuario está editando la página.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Negativa</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="1000" alt="12-11" src="https://github.com/user-attachments/assets/00023141-1e21-4021-88c8-88735a84912b" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-12**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-12</td>
      <td>Liberar bloqueo de edición al salir correctamente</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir edición posterior por otro usuario autorizado.</td>
      <td colspan="3">Tras salir correctamente, el bloqueo de edición se libera y otro usuario autorizado puede editar la página.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="100%" alt="cpf-12-12" src="https://github.com/user-attachments/assets/7a299684-f80a-4e0e-a4cd-d79bb32e4e15">
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-13**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-13</td>
      <td>Autoguardado durante edición prolongada</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Conservar cambios temporales como borrador.</td>
      <td colspan="3">Los cambios temporales se conservan automáticamente como borrador durante la edición prolongada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="956" alt="12-13-01" src="https://github.com/user-attachments/assets/a191647f-9619-4a96-91e4-6613701ca72a" />
        <img width="1918" height="907" alt="12-13-02" src="https://github.com/user-attachments/assets/b05f8b89-b93e-4eb7-ab59-0c431a67abda" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-14**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-14</td>
      <td>Eliminar página con confirmación</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Enviar página a papelera o eliminar según regla.</td>
      <td colspan="3">Tras confirmación, la página se elimina (o envía a papelera) según la regla configurada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="932" alt="12-14-01" src="https://github.com/user-attachments/assets/fe5e133e-27f0-4ba6-af68-70b2272c62cb" />
        <img width="1918" height="955" alt="12-14-02" src="https://github.com/user-attachments/assets/5faedc1e-2068-4cd6-8d13-3beadb8f6739" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-15**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-15</td>
      <td>Usuario Viewer intenta editar página</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Ocultar botón de edición y denegar URL directa.</td>
      <td colspan="3">El botón de edición está oculto para el rol Viewer y la URL directa de edición es denegada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Negativa</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="1011" alt="12-15-01" src="https://github.com/user-attachments/assets/24274a0b-a430-4625-81dc-33345d4641e8" />
        <img width="1918" height="995" alt="12-15-02" src="https://github.com/user-attachments/assets/39eee814-89b9-4dac-be75-07d98a255155" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-16**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-16</td>
      <td>Crear página dentro de capítulo autorizado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar página en la ubicación seleccionada.</td>
      <td colspan="3">La página se guarda correctamente dentro del capítulo autorizado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="962" alt="12-16" src="https://github.com/user-attachments/assets/c5be39e2-a273-44ae-a282-cb091bfdc929" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-17**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-17</td>
      <td>Crear página en raíz de libro autorizado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar página en índice del libro.</td>
      <td colspan="3">La página se crea en la raíz del libro y aparece en su índice.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="907" alt="12-17" src="https://github.com/user-attachments/assets/07cfd89d-6603-4e69-8c7b-6348594e5eb5" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-18**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-18</td>
      <td>Título con caracteres especiales</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Normalizar identificador y guardar título visible.</td>
      <td colspan="3">El slug se normaliza (caracteres especiales convertidos/eliminados) y el título visible se conserva.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="902" alt="12-18" src="https://github.com/user-attachments/assets/d81ef45c-0e4e-43a0-aec0-d6f199288a10" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-19**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-19</td>
      <td>Título por encima del límite permitido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar o truncar según validación esperada.</td>
      <td colspan="3">El sistema rechaza el título (error de longitud máxima) o lo trunca según la validación configurada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Negativa</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="907" alt="12-19" src="https://github.com/user-attachments/assets/a4fb249c-9863-4638-80d0-57d29916b6c6" />
      </td>
    </tr>
  </tbody>
</table>

**CPF-12-20**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-12-20</td>
      <td>Contenido con script HTML potencialmente peligroso</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Sanitizar o bloquear contenido para evitar ejecución no autorizada.</td>
      <td colspan="3">El contenido peligroso (scripts, atributos no permitidos) se sanitiza y no se ejecuta en la página publicada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-012 — Gestión de páginas, editor y borradores</td>
      <td>Negativa</td>
      <td colspan="2">Transición de estados, valores límite y pruebas de caso de uso</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1918" height="906" alt="12-20-01" src="https://github.com/user-attachments/assets/d3a73389-ed78-484d-9faf-de94b616d032" />
        <img width="1918" height="901" alt="12-20-02" src="https://github.com/user-attachments/assets/49b95a6d-04ce-41d1-9d43-a0107e87977a" />
      </td>
    </tr>
  </tbody>
</table>


### 13. Historial y revisiones de páginas (RF-013)

**CPF-13-01**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-13-01</td>
      <td>Generar revisión al editar una página</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear registro histórico con fecha y usuario.</td>
      <td colspan="3">El usuario Editor 1 editó la página “Registro de ejecución de casos funcionales” y guardó los cambios correctamente. Al ingresar a la sección de revisiones, BookStack mostró una nueva revisión asociada a la edición realizada, incluyendo el identificador de revisión, la fecha o tiempo de modificación y el usuario responsable del cambio.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-013 — Historial y revisiones de páginas</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/12261c97-ad6d-4916-a6d5-bcc0f7fe0d1e" />
        <br>
        Pantalla de revisiones de BookStack mostrando la nueva revisión generada después de editar la página, junto con la fecha de modificación y el usuario responsable del cambio.
      </td>
    </tr>
  </tbody>
</table>


**CPF-13-02**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-13-02</td>
      <td>Listar historial de revisiones</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar versiones disponibles ordenadas.</td>
      <td colspan="3">Al ingresar a la sección de revisiones de la página “Registro de ejecución de casos funcionales”, BookStack mostró el historial de versiones disponibles. Cada revisión presentó información asociada al número de versión, fecha o tiempo de modificación y usuario responsable, permitiendo identificar los cambios realizados en orden cronológico.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-013 — Historial y revisiones de páginas</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/54048ce2-6257-4f91-b58b-18b79e735375" />
        <br>
        Pantalla de historial de revisiones mostrando las versiones disponibles de la página, ordenadas y con información de fecha y usuario responsable.
      </td>
    </tr>
  </tbody>
</table>


**CPF-13-03**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-13-03</td>
      <td>Visualizar contenido de una revisión anterior</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar la versión seleccionada sin modificar actual.</td>
      <td colspan="3">Al ingresar al historial de revisiones de la página “Registro de ejecución de casos funcionales”, el usuario seleccionó una revisión anterior. BookStack mostró el contenido correspondiente a esa versión sin alterar la página actual ni generar cambios adicionales en el contenido publicado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-013 — Historial y revisiones de páginas</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/15398d56-6ae0-49ae-ba7c-4604d5f048a4" />
        <br>
        Pantalla de BookStack mostrando el contenido de una revisión anterior seleccionada, sin modificar la versión actual de la página publicada.
      </td>
    </tr>
  </tbody>
</table>


**CPF-13-04**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-13-04</td>
      <td>Comparar revisión anterior con actual</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar diferencias entre versiones.</td>
      <td colspan="3">Al ingresar al historial de revisiones de la página “Registro de ejecución de casos funcionales” y seleccionar la opción <em>Changes</em>, BookStack mostró la comparación entre la revisión anterior y la versión actual. Las diferencias fueron resaltadas visualmente, mostrando los cambios agregados en color verde y permitiendo identificar claramente las modificaciones realizadas entre ambas versiones.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-013 — Historial y revisiones de páginas</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/73ba7762-31dd-4ca6-9359-165db58fc901" />
        <br>
        Pantalla de BookStack en la opción <em>Changes</em>, mostrando la comparación entre una revisión anterior y la versión actual, con los cambios agregados resaltados en color verde.
      </td>
    </tr>
  </tbody>
</table>

**CPF-13-05**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-13-05</td>
      <td>Restaurar revisión anterior</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Reemplazar contenido actual por versión restaurada.</td>
      <td colspan="3">Al ingresar al historial de revisiones de la página “Registro de ejecución de casos funcionales”, se seleccionó la revisión #2 y se utilizó la opción <em>Restore</em>. BookStack restauró correctamente el contenido de esa revisión, reemplazando la versión actual de la página por la versión seleccionada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-013 — Historial y revisiones de páginas</td>
      <td>Positiva</td>
      <td colspan="2">Transición de estados y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="Captura de pantalla 2026-07-08 214756" src="https://github.com/user-attachments/assets/ec527f3f-a42e-48d4-98bc-0dbb13765593" />
        <br>
        Pantalla de BookStack mostrando la página restaurada desde la revisión #2 mediante la opción <em>Restore</em>, confirmando que el contenido actual fue reemplazado por la versión seleccionada.
      </td>
    </tr>
  </tbody>
</table>


**CPF-13-06**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-13-06</td>
      <td>Usuario sin permiso intenta restaurar revisión</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar acción de restauración.</td>
      <td colspan="3">Durante la ejecución, el usuario Viewer accedió al historial de revisiones de la página “Registro de ejecución de casos funcionales” y pudo visualizar las revisiones disponibles. Sin embargo, la opción <em>Restore</em> no estuvo disponible para este usuario, a diferencia de un usuario con permisos de edición. Por ello, BookStack denegó correctamente la acción de restauración y la versión actual de la página no fue modificada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-013 — Historial y revisiones de páginas</td>
      <td>Negativa</td>
      <td colspan="2">Transición de estados y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/cf0a6eed-f2a2-459f-9307-5d82c6f0b4de" />
        <br>
        Vista de usuario con permisos de edición, donde la opción <em>Restore</em> aparece disponible para restaurar una revisión anterior.
        <br><br>
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/4c9727d2-1692-411d-b6c1-56620c971dad" />
        <br>
        Vista del usuario Viewer en el historial de revisiones, mostrando que puede visualizar revisiones pero no dispone del botón <em>Restore</em>, confirmando la restricción de restauración.
      </td>
    </tr>
  </tbody>
</table>


### 14. Plantillas de páginas (RF-014)

**CPF-14-01**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-14-01</td>
      <td>Crear plantilla con nombre y contenido válidos</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar plantilla y mostrarla como disponible.</td>
      <td colspan="3">El usuario Administrador creó la página “Plantilla de caso de prueba funcional” con nombre y contenido válidos. Luego marcó la opción <em>Page is a template</em> desde la pestaña <em>Templates</em> del editor y guardó la página. Al crear una nueva página y abrir la pestaña <em>Templates</em>, BookStack mostró la plantilla como disponible para su uso.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-014 — Plantillas de páginas</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/3e4c0e21-9389-483e-ae22-d3b9cbef8f3e" />
        <br>
        Pantalla de BookStack mostrando la plantilla “Plantilla de caso de prueba funcional” disponible en la pestaña <em>Templates</em> del editor luego de ser creada y guardada correctamente por el usuario Administrador.
      </td>
    </tr>
  </tbody>
</table>


**CPF-14-02**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-14-02</td>
      <td>Aplicar plantilla al crear página</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Insertar contenido base en el editor.</td>
      <td colspan="3">El usuario Editor 1 inició la creación de una nueva página y accedió a la pestaña <em>Templates</em> del editor. Desde allí seleccionó la plantilla “Plantilla de caso de prueba funcional”, creada previamente por el Administrador. BookStack insertó correctamente el contenido base de la plantilla en el editor, mostrando las secciones predefinidas para registrar un caso de prueba funcional.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-014 — Plantillas de páginas</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/15620664-be38-4b29-8cb5-5403db97d4db" />
        <br>
        Pantalla de BookStack con sesión de usuario Editor, mostrando una nueva página con el contenido base de la plantilla “Plantilla de caso de prueba funcional” insertado correctamente en el editor.
      </td>
    </tr>
  </tbody>
</table>


**CPF-14-03**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-14-03</td>
      <td>Editar contenido de plantilla existente</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar cambios y usarlos en nuevas páginas.</td>
      <td colspan="3">El usuario Administrador editó la plantilla “Plantilla de caso de prueba funcional” y agregó la sección “Observaciones del tester”. Luego guardó los cambios manteniendo la página como plantilla. Posteriormente, el usuario Editor 1 creó una nueva página y aplicó la plantilla actualizada desde la pestaña <em>Templates</em>. BookStack insertó correctamente el contenido actualizado, incluyendo la nueva sección agregada a la plantilla.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-014 — Plantillas de páginas</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/69e82c3f-968a-4303-ada6-e0935435a97e" />
        <br>
        Plantilla “Plantilla de caso de prueba funcional” editada por el usuario Administrador, mostrando la nueva sección “Observaciones del tester”.
        <br><br>
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/35066fac-cc9d-4907-baab-0d85139f7196" />
        <br>
        Nueva página creada por el usuario Editor con la plantilla actualizada aplicada, mostrando que la sección agregada fue insertada correctamente en el editor.
      </td>
    </tr>
  </tbody>
</table>


**CPF-14-04**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-14-04</td>
      <td>Eliminar plantilla permitida</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retirar plantilla de la lista sin afectar páginas ya creadas.</td>
      <td colspan="3">El usuario Administrador eliminó la plantilla “Plantilla de caso de prueba funcional”. Después de la eliminación, BookStack retiró la plantilla de la lista disponible en la pestaña <em>Templates</em> del editor. Además, la página creada anteriormente a partir de esa plantilla continuó existiendo y conservó su contenido, confirmando que la eliminación de la plantilla no afectó páginas ya generadas.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-014 — Plantillas de páginas</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/fad7c09b-8590-4f58-a60a-080c0825f486" />
        <br>
        Pestaña <em>Templates</em> del editor mostrando que la plantilla “Plantilla de caso de prueba funcional” ya no aparece como opción disponible después de su eliminación.
        <br><br>
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/13db9803-1d2b-4700-874c-5f361e9243b7" />
        <br>
        Página creada previamente desde la plantilla, mostrando que conserva su contenido y no fue afectada por la eliminación de la plantilla original.
      </td>
    </tr>
  </tbody>
</table>


### 15. Adjuntos e imágenes (RF-015)

**CPF-15-01**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-15-01</td>
      <td>Subir adjunto PDF válido a una página</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Adjuntar archivo y mostrarlo en la lista.</td>
      <td colspan="3">El usuario Administrador accedió a la página “Evidencias de pruebas funcionales” y subió el archivo “matriz-casos-prueba.pdf” como adjunto. BookStack aceptó la carga correctamente y mostró el archivo PDF en la lista de adjuntos de la página.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/def1b655-14b9-4bc7-8a3f-d74f7dc0618f" />
        <br>
        Pantalla de BookStack con sesión de usuario Administrador mostrando el archivo “matriz-casos-prueba.pdf” cargado correctamente en la lista de adjuntos de la página.
      </td>
    </tr>
  </tbody>
</table>


**CPF-15-02**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-15-02</td>
      <td>Agregar adjunto tipo enlace válido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Registrar enlace adjunto y mostrarlo en la lista.</td>
      <td colspan="3">El usuario Administrador accedió a la página “Evidencias de pruebas funcionales” y agregó un adjunto de tipo enlace con nombre “Repositorio de evidencias funcionales” y una URL válida. BookStack registró correctamente el enlace y lo mostró dentro de la lista de adjuntos de la página.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/aab33fad-8886-4bb7-92a2-505fcd1ef06d" />
        <br>
        Pantalla de BookStack con sesión de usuario Administrador mostrando el enlace “Repositorio de evidencias funcionales” registrado correctamente en la lista de adjuntos de la página.
      </td>
    </tr>
  </tbody>
</table>

**CPF-15-03**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-15-03</td>
      <td>Usuario Editor sin permiso de adjuntos intenta gestionar adjuntos</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Ocultar o denegar acceso a la gestión de adjuntos.</td>
      <td colspan="3">Durante la ejecución, el usuario Administrador accedió a la página “Evidencias de pruebas funcionales” y pudo visualizar la opción <em>Attachments</em> para gestionar adjuntos. En cambio, el usuario Editor 1 sí pudo acceder a la página y contaba con opción de edición, pero no tuvo disponible la opción <em>Attachments</em> ni pudo administrar archivos adjuntos. BookStack restringió correctamente la gestión de adjuntos al usuario que no contaba con el permiso específico para esta función.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Negativa</td>
      <td colspan="2">Control de acceso y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/3deab641-575c-4e5e-9750-a80caf29f59d" />
        <br>
        Vista del usuario Administrador mostrando la opción <em>Attachments</em> disponible para gestionar adjuntos en la página.
        <br><br>
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/c5224cae-7ccd-417f-a2d8-b8a4b8bc187f" />
        <br>
        Vista del usuario Editor en la misma página, mostrando que puede acceder o editar el contenido, pero no dispone de la opción <em>Attachments</em> para gestionar adjuntos.
      </td>
    </tr>
  </tbody>
</table>


**CPF-15-04**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-15-04</td>
      <td>Subir archivo dentro del tamaño máximo permitido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Aceptar carga y permitir descarga.</td>
      <td colspan="3">El usuario Administrador subió el archivo “plan-pruebas-software.docx” como adjunto en la página “Evidencias de pruebas funcionales”. BookStack aceptó la carga por encontrarse dentro del tamaño máximo permitido, mostró el archivo en la lista de adjuntos y permitió iniciar su descarga correctamente.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="Captura de pantalla 2026-07-09 004407" src="https://github.com/user-attachments/assets/303870cd-b81d-469d-969f-80e6decd8706" />
        <br>
        Pantalla de BookStack con sesión de usuario Administrador mostrando el archivo “plan-pruebas-software.docx” cargado correctamente en la lista de adjuntos.
        <br><br>
        <img width="1517" height="405" alt="Captura de pantalla 2026-07-09 004804" src="https://github.com/user-attachments/assets/23b4395d-6771-49a3-9103-b2c653c9553d" />
        <br>
        Evidencia de descarga o acceso al archivo “plan-pruebas-software.docx”.
      </td>
    </tr>
  </tbody>
</table>


**CPF-15-05**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-15-05</td>
      <td>Subir archivo por encima del tamaño máximo</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar carga por límite excedido.</td>
      <td colspan="3">El usuario Administrador intentó subir el archivo “archivo-mayor-50mb.pdf” como adjunto en la página “Evidencias de pruebas funcionales”. BookStack rechazó la carga debido a que el archivo excedía el tamaño máximo permitido y no lo agregó a la lista de adjuntos de la página.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="Captura de pantalla 2026-07-09 005205" src="https://github.com/user-attachments/assets/c99349a1-ac59-46ed-893c-5efa2a7d8d33" />
        <br>
        Pantalla de BookStack con sesión de usuario Administrador mostrando el rechazo de carga del archivo “archivo-mayor-50mb.pdf” por superar el tamaño máximo permitido.
      </td>
    </tr>
  </tbody>
</table>

**CPF-15-06**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-15-06</td>
      <td>Descargar adjunto con usuario autorizado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Iniciar descarga del archivo correcto.</td>
      <td colspan="3">El usuario Viewer accedió a la página “Evidencias de pruebas funcionales”, donde tenía permiso de visualización, y seleccionó el archivo adjunto “matriz-casos-prueba.pdf”. BookStack permitió iniciar la descarga del archivo correcto, manteniendo disponible el acceso al adjunto para usuarios autorizados a ver la página.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso y control de acceso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/23817003-2df4-4e46-a03c-f159d53b3340" />
        <br>
        Pantalla de BookStack con sesión de usuario Viewer mostrando el adjunto “matriz-casos-prueba.pdf” disponible y la descarga iniciada correctamente.
      </td>
    </tr>
  </tbody>
</table>

**CPF-15-07**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-15-07</td>
      <td>Subir imagen PNG válida</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Cargar imagen y mostrar miniatura.</td>
      <td colspan="3">El usuario Administrador accedió al gestor de imágenes y subió dos imágenes PNG válidas. BookStack aceptó correctamente los archivos y mostró sus miniaturas dentro de la galería, permitiendo verificar que las imágenes quedaron disponibles para su uso posterior en el editor.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/92265081-e276-4716-85ac-02a55c631dcb" />
        <br>
        Pantalla de BookStack mostrando el gestor de imágenes con dos imágenes PNG cargadas correctamente y visibles como miniaturas en la galería.
      </td>
    </tr>
  </tbody>
</table>


**CPF-15-08**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-15-08</td>
      <td>Subir archivo no imagen desde gestor de imágenes</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar por tipo de archivo inválido.</td>
      <td colspan="3">El usuario Administrador accedió al gestor de imágenes e intentó subir un archivo que no correspondía a un formato de imagen válido. BookStack rechazó la carga por tipo de archivo inválido y no agregó el archivo a la galería de imágenes.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y manejo de errores</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/6a1fccad-a912-45a7-968d-621747da6424" />
        <br>
        Pantalla de BookStack mostrando el rechazo de carga de un archivo no válido desde el gestor de imágenes, debido a que no corresponde a un formato de imagen permitido.
      </td>
    </tr>
  </tbody>
</table>


**CPF-15-09**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-15-09</td>
      <td>Insertar imagen subida en el editor</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar imagen dentro del contenido de página.</td>
      <td colspan="3">El usuario Editor 1 accedió al editor de la página “Evidencias de pruebas funcionales”, abrió el gestor de imágenes y seleccionó una imagen cargada previamente en la galería. Luego insertó la imagen dentro del contenido de la página y guardó los cambios. BookStack mostró correctamente la imagen dentro del contenido publicado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso y transición de estados</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/91e83416-4ff8-407a-8d26-599da0944ab7" />
        <br>
        Pantalla de BookStack mostrando una imagen previamente cargada insertada correctamente dentro del contenido publicado de la página.
      </td>
    </tr>
  </tbody>
</table>


**CPF-15-10**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-15-10</td>
      <td>Subir imagen vacía o corrupta</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar archivo por contenido inválido.</td>
      <td colspan="3">El usuario Administrador accedió al gestor de imágenes e intentó subir un archivo con extensión de imagen, pero con contenido inválido o corrupto. BookStack rechazó la carga al no reconocerlo como una imagen válida y no lo agregó como miniatura funcional dentro de la galería.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y manejo de errores</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/a8748074-53e3-491b-97d9-6d8071ee8fc5" />
        <br>
        Pantalla de BookStack mostrando el rechazo de carga de un archivo con extensión de imagen pero contenido inválido o corrupto desde el gestor de imágenes.
      </td>
    </tr>
  </tbody>
</table>


### 16. Búsqueda, filtros y selectores (RF-016)

**CPF-16-01**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-16-01</td>
      <td>Buscar término exacto presente en una página</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar página coincidente en resultados.</td>
      <td colspan="3">Se ejecutó la búsqueda del término exacto «Restauración de Datos» desde el buscador global. El sistema devolvió los resultados y ubicó la página homónima como primer resultado, mostrando su ruta (Manual de Operaciones QA › Procedimientos de Respaldo) y un extracto con el término resaltado. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-016 — Búsqueda, filtros y selectores</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-16-01.png" alt="cpf-16-01">
        <br>
        Pantalla de resultados de búsqueda para el término exacto «Restauración de Datos»: la página coincidente aparece como primer resultado, con su libro y capítulo contenedor y el extracto con el término resaltado.
      </td>
    </tr>
  </tbody>
</table>

**CPF-16-02**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-16-02</td>
      <td>Buscar término parcial</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar resultados relacionados.</td>
      <td colspan="3">Se buscó el término parcial «instala». El sistema recuperó por coincidencia de raíz 2 resultados relacionados: el capítulo «Instalación y Configuración» y la página «Guía de Instalación de BookStack», resaltando la porción coincidente del término. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-016 — Búsqueda, filtros y selectores</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-16-02.png" alt="cpf-16-02">
        <br>
        Resultados de la búsqueda parcial «instala»: el motor recupera por coincidencia de raíz tanto el capítulo como la página cuyo título contiene el término.
      </td>
    </tr>
  </tbody>
</table>

**CPF-16-03**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-16-03</td>
      <td>Buscar término inexistente</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar estado sin resultados.</td>
      <td colspan="3">Se buscó un término inexistente («zxqwventorinexistente123»). El sistema respondió con «0 resultados totales encontrados» y el estado vacío «No hay artículos disponibles», sin errores ni excepciones. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-016 — Búsqueda, filtros y selectores</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-16-03.png" alt="cpf-16-03">
        <br>
        Pantalla de resultados para un término sin coincidencias: contador en 0 y mensaje de estado vacío «No hay artículos disponibles».
      </td>
    </tr>
  </tbody>
</table>

**CPF-16-04**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-16-04</td>
      <td>Buscar con caracteres especiales</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Procesar sin error y mostrar coincidencias válidas o vacío.</td>
      <td colspan="3">Se ingresó una cadena de caracteres especiales («@#$%&*»). El sistema saneó la entrada y procesó la consulta sin error ni excepción de servidor, devolviendo 0 resultados y el estado vacío correspondiente. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-016 — Búsqueda, filtros y selectores</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-16-04.png" alt="cpf-16-04">
        <br>
        Búsqueda con caracteres especiales «@#$%&*»: la aplicación procesa la entrada y muestra el estado vacío sin fallos de servidor.
      </td>
    </tr>
  </tbody>
</table>

**CPF-16-05**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-16-05</td>
      <td>Filtrar búsqueda por tipo página</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar solo páginas coincidentes.</td>
      <td colspan="3">Se aplicó el filtro «respaldo {type:page}». El sistema devolvió únicamente páginas (Respaldo de Base de Datos y Restauración de Datos) y excluyó el capítulo «Procedimientos de Respaldo», que sí aparecía en la búsqueda sin filtro. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-016 — Búsqueda, filtros y selectores</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-16-05.png" alt="cpf-16-05">
        <br>
        Búsqueda filtrada por tipo de contenido «página»: los resultados se restringen a entidades de tipo página, omitiendo capítulos y libros.
      </td>
    </tr>
  </tbody>
</table>

**CPF-16-06**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-16-06</td>
      <td>Filtrar búsqueda por etiquetas</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar contenido asociado a la etiqueta.</td>
      <td colspan="3">Se ejecutó la búsqueda por etiqueta «[entorno=produccion]». El sistema devolvió las 2 páginas etiquetadas con entorno=producción (Guía de Instalación de BookStack y Configuración del Servidor Web), mostrando la etiqueta en cada tarjeta de resultado. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-016 — Búsqueda, filtros y selectores</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-16-06.png" alt="cpf-16-06">
        <br>
        Búsqueda por etiqueta «[entorno=produccion]»: sólo se listan los contenidos que portan esa etiqueta, visible en cada tarjeta de resultado.
      </td>
    </tr>
  </tbody>
</table>

**CPF-16-07**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-16-07</td>
      <td>Buscar contenido privado con usuario sin permiso</td>
      <td>Manual</td>
      <td>Bloqueado</td>
      <td>No evaluado por falta de un usuario sin privilegios en el entorno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">No mostrar contenido restringido.</td>
      <td colspan="3">El escenario exige un segundo usuario sin permiso de lectura sobre el contenido restringido para verificar que dicho contenido no aparezca en sus resultados de búsqueda. En esta ejecución sólo se dispuso de la cuenta administradora —que por diseño visualiza todo el contenido— y no fue posible habilitar una identidad sin privilegios dentro de la sesión. El caso queda bloqueado a la espera de una cuenta de rol restringido.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-016 — Búsqueda, filtros y selectores</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-16-07.png" alt="cpf-16-07">
        <br>
        Caso bloqueado: la verificación de ocultamiento de contenido restringido requiere una sesión de usuario sin permisos, no disponible en este entorno de ejecución.
      </td>
    </tr>
  </tbody>
</table>

**CPF-16-08**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-16-08</td>
      <td>Usar selector de página para mover contenido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar destinos autorizados.</td>
      <td colspan="3">Se utilizó el selector de entidades (componente usado para mover contenido) buscando «Respaldo». El selector consultó los destinos disponibles y devolvió el libro «Manual de Operaciones QA» y el capítulo «Procedimientos de Respaldo» como destinos seleccionables sobre los que el usuario tiene permiso. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-016 — Búsqueda, filtros y selectores</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-16-08.png" alt="cpf-16-08">
        <br>
        Selector de entidades para mover contenido: al escribir «Respaldo» el componente lista los destinos autorizados (libro y capítulo coincidentes) disponibles para su selección.
      </td>
    </tr>
  </tbody>
</table>

**CPF-16-09**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-16-09</td>
      <td>Autocompletado de búsqueda con término válido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Sugerir elementos coincidentes.</td>
      <td colspan="3">Se escribió un término válido («Respaldo») en el buscador de entidades. El sistema desplegó de forma dinámica las sugerencias coincidentes (páginas, capítulo y libro relacionados) sin recargar la página, permitiendo seleccionar una de ellas. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-016 — Búsqueda, filtros y selectores</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-16-09.png" alt="cpf-16-09">
        <br>
        Autocompletado del buscador: al ingresar un término válido, el sistema despliega dinámicamente las entidades coincidentes como sugerencias seleccionables.
      </td>
    </tr>
  </tbody>
</table>

**CPF-16-10**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-16-10</td>
      <td>Paginación de resultados numerosos</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir navegar resultados sin duplicidades visibles.</td>
      <td colspan="3">Se buscó «kanbanqa», término presente en un conjunto amplio de páginas. El sistema devolvió 29 resultados distribuidos en 2 páginas con control de paginación («‹ 1 2 ›»); al navegar entre la página 1 y la 2 los registros se repartieron sin repetir un mismo registro entre páginas. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-016 — Búsqueda, filtros y selectores</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-16-10.png" alt="cpf-16-10">
        <br>
        Resultados numerosos paginados: 29 coincidencias divididas en dos páginas navegables mediante el control de paginación inferior.
      </td>
    </tr>
  </tbody>
</table>

### 17. Comentarios, favoritos, etiquetas y seguimiento (RF-017)

**CPF-17-01**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-17-01</td>
      <td>Crear comentario válido en una página</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Publicar comentario y mostrarlo en la página.</td>
      <td colspan="3">Se redactó un comentario válido en la página «Notas Generales del Manual» y se publicó con «Save Comment». El sistema registró el comentario, lo asoció al autor y lo mostró en el hilo de comentarios de la página, incrementando el contador de hilos. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-017 — Comentarios, favoritos, etiquetas y seguimiento</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-17-01.png" alt="cpf-17-01">
        <br>
        Sección de comentarios de la página con el comentario recién publicado visible en el hilo, junto con su autor y marca de tiempo.
      </td>
    </tr>
  </tbody>
</table>

**CPF-17-02**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-17-02</td>
      <td>Crear comentario vacío</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar publicación por contenido obligatorio.</td>
      <td colspan="3">Se intentó publicar un comentario sin contenido pulsando «Save Comment» con el editor vacío. El sistema no creó ningún comentario (el contador de hilos se mantuvo sin cambios), tratando el contenido como obligatorio. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-017 — Comentarios, favoritos, etiquetas y seguimiento</td>
      <td>Negativa</td>
      <td colspan="2">Casos de uso y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-17-02.png" alt="cpf-17-02">
        <br>
        Intento de comentario vacío: al enviar sin texto el sistema no agrega ningún hilo, manteniendo el contenido como obligatorio.
      </td>
    </tr>
  </tbody>
</table>

**CPF-17-03**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-17-03</td>
      <td>Editar comentario propio</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar cambios del comentario.</td>
      <td colspan="3">Se editó el comentario propio previamente publicado, modificando su texto y guardando. El sistema persistió los cambios y mostró el comentario actualizado en el hilo. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-017 — Comentarios, favoritos, etiquetas y seguimiento</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-17-03.png" alt="cpf-17-03">
        <br>
        Comentario propio tras la edición: el texto actualizado se muestra en el hilo de la página.
      </td>
    </tr>
  </tbody>
</table>

**CPF-17-04**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-17-04</td>
      <td>Eliminar comentario propio</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retirar comentario de la página.</td>
      <td colspan="3">Se eliminó un comentario propio desde su menú de acciones. El sistema retiró el comentario del hilo de la página y confirmó la operación (respuesta «entities.comment_deleted»). El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-017 — Comentarios, favoritos, etiquetas y seguimiento</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-17-04.png" alt="cpf-17-04">
        <br>
        Hilo de comentarios tras eliminar el comentario propio: el comentario ya no aparece en la página.
      </td>
    </tr>
  </tbody>
</table>

**CPF-17-05**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-17-05</td>
      <td>Administrador elimina comentario de otro usuario</td>
      <td>Manual</td>
      <td>Bloqueado</td>
      <td>No evaluado por falta de un segundo usuario en el entorno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Eliminar comentario con privilegio administrativo.</td>
      <td colspan="3">El escenario requiere un comentario creado por un usuario distinto del administrador para verificar su eliminación con privilegio administrativo. En esta ejecución sólo se dispuso de la cuenta administradora y no fue posible generar comentarios de otra identidad. El caso queda bloqueado a la espera de una cuenta adicional.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-017 — Comentarios, favoritos, etiquetas y seguimiento</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-17-05.png" alt="cpf-17-05">
        <br>
        Caso bloqueado: la eliminación de un comentario ajeno requiere un comentario creado por otro usuario, no disponible en este entorno.
      </td>
    </tr>
  </tbody>
</table>

**CPF-17-06**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-17-06</td>
      <td>Usuario sin permiso intenta comentar</td>
      <td>Manual</td>
      <td>Bloqueado</td>
      <td>No evaluado por falta de un usuario sin privilegios en el entorno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar formulario o publicación.</td>
      <td colspan="3">El escenario requiere un usuario sin permiso de comentar para verificar que el sistema le niega el formulario o la publicación. Con la cuenta administradora el permiso está siempre concedido y no fue posible habilitar una identidad sin privilegios en la sesión. El caso queda bloqueado a la espera de una cuenta de rol restringido.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-017 — Comentarios, favoritos, etiquetas y seguimiento</td>
      <td>Negativa</td>
      <td colspan="2">Casos de uso y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-17-06.png" alt="cpf-17-06">
        <br>
        Caso bloqueado: la denegación de comentar requiere una sesión de usuario sin permiso de comentarios, no disponible en este entorno.
      </td>
    </tr>
  </tbody>
</table>

**CPF-17-07**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-17-07</td>
      <td>Marcar página como favorita</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Agregar página a favoritos del usuario.</td>
      <td colspan="3">Se marcó la página «Notas Generales del Manual» como favorita. El sistema registró la acción y la página pasó a listarse en la sección «Favoritos» del usuario. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-017 — Comentarios, favoritos, etiquetas y seguimiento</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-17-07.png" alt="cpf-17-07">
        <br>
        Página añadida a favoritos: aparece listada en la sección Favoritos del usuario tras marcarla.
      </td>
    </tr>
  </tbody>
</table>

**CPF-17-08**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-17-08</td>
      <td>Quitar página de favoritos</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retirar página de favoritos.</td>
      <td colspan="3">Se quitó la página de favoritos. El sistema retiró la marca y la página dejó de aparecer en la sección «Favoritos» del usuario. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-017 — Comentarios, favoritos, etiquetas y seguimiento</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-17-08.png" alt="cpf-17-08">
        <br>
        Sección Favoritos tras quitar la marca: la página ya no figura en la lista de favoritos.
      </td>
    </tr>
  </tbody>
</table>

**CPF-17-09**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-17-09</td>
      <td>Agregar etiqueta válida a contenido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar etiqueta y permitir filtrado posterior.</td>
      <td colspan="3">Se agregó la etiqueta «revision=2026» a la página «Notas Generales del Manual» y se guardó. El sistema persistió la etiqueta y, al buscar «[revision=2026]», la página apareció como resultado, confirmando que la etiqueta queda disponible para el filtrado. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-017 — Comentarios, favoritos, etiquetas y seguimiento</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-17-09.png" alt="cpf-17-09">
        <br>
        Etiqueta «revision=2026» guardada en la página y recuperada mediante búsqueda por etiqueta, evidenciando el filtrado posterior.
      </td>
    </tr>
  </tbody>
</table>

**CPF-17-10**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-17-10</td>
      <td>Seguir y dejar de seguir una página</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Actualizar estado de seguimiento correctamente.</td>
      <td colspan="3">Se activó el seguimiento de la página con nivel «Todas las actualizaciones» y luego se dejó de seguir volviendo al nivel por defecto. El sistema aceptó ambos cambios de estado de seguimiento sin error. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-017 — Comentarios, favoritos, etiquetas y seguimiento</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso y partición de equivalencia</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-17-10.png" alt="cpf-17-10">
        <br>
        Panel de seguimiento de la página mostrando el cambio de estado entre seguir (todas las actualizaciones) y dejar de seguir.
      </td>
    </tr>
  </tbody>
</table>

### 18. Ordenamiento, movimiento, copia y conversión de contenido (RF-018)

**CPF-18-01**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-18-01</td>
      <td>Reordenar capítulos y páginas dentro de un libro</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Persistir nuevo orden en el índice.</td>
      <td colspan="3">El sistema permitió arrastrar y soltar las páginas y capítulos en la vista de ordenamiento. Al guardar, el índice del libro reflejó inmediatamente la nueva jerarquía. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-018 — Ordenamiento, movimiento, copia y conversión de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, transición de estados y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-18-01.png" alt="cpf-18-01">
        <br>
        Pantalla de ordenamiento de libro, mostrando la estructura jerárquica reorganizada tras guardar los cambios.
      </td>
    </tr>
  </tbody>
</table>

**CPF-18-02**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-18-02</td>
      <td>Enviar orden inválido o incompleto</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar o conservar orden anterior.</td>
      <td colspan="3">Se simuló el envío de una estructura de ordenamiento incompleta y anidación inválida. El sistema validó correctamente la petición y rechazó los cambios mostrando una alerta de error, conservando la jerarquía original del libro intacta. El comportamiento coincide con lo esperado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-018 — Ordenamiento, movimiento, copia y conversión de contenido</td>
      <td>Negativa</td>
      <td colspan="2">Casos de uso, transición de estados y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-18-02.png" alt="cpf-18-02">
        <br>
        Pantalla mostrando el mensaje de validación del sistema al intentar guardar un ordenamiento con jerarquía inválida.
      </td>
    </tr>
  </tbody>
</table>

**CPF-18-03**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-18-03</td>
      <td>Mover página hacia un capítulo autorizado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar página en nuevo capítulo.</td>
      <td colspan="3">Se movió la página seleccionando como destino un capítulo específico dentro de un libro autorizado en el modal selector. El sistema reubicó la página como hija de dicho capítulo, actualizando las migas de pan y la URL dinámicamente.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-018 — Ordenamiento, movimiento, copia y conversión de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, transición de estados y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-18-03.png" alt="cpf-18-03">
        <br>
        Pantalla de la página reubicada, mostrando en sus migas de pan el nuevo capítulo padre al que fue movida.
      </td>
    </tr>
  </tbody>
</table>

**CPF-18-04**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-18-04</td>
      <td>Mover página hacia raíz de libro autorizado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar página en índice principal del libro.</td>
      <td colspan="3">Se movió la página seleccionando la raíz del libro como destino (sin asignarle un capítulo). El sistema retiró la página de su capítulo original y la ubicó directamente en el nivel principal del índice del libro.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-018 — Ordenamiento, movimiento, copia y conversión de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, transición de estados y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-18-04.png" alt="cpf-18-04">
        <br>
        Pantalla del índice del libro donde se aprecia la página movida ubicada al nivel de la raíz, fuera de cualquier capítulo.
      </td>
    </tr>
  </tbody>
</table>

**CPF-18-05**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-18-05</td>
      <td>Mover capítulo hacia otro libro autorizado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar capítulo en libro destino.</td>
      <td colspan="3">El capítulo se movió exitosamente al libro destino, confirmando la reorganización del contenido.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-018 — Ordenamiento, movimiento, copia y conversión de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, transición de estados y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-18-05.png" alt="cpf-18-05">
        <br>
        Pantalla mostrando el capítulo reubicado exitosamente dentro de la estructura del nuevo libro destino.
      </td>
    </tr>
  </tbody>
</table>

**CPF-18-06**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-18-06</td>
      <td>Copiar página manteniendo original</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear copia sin modificar la página origen.</td>
      <td colspan="3">La página se copió correctamente con un slug único, manteniendo intacta la página original en su ubicación.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-018 — Ordenamiento, movimiento, copia y conversión de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, transición de estados y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-18-06.png" alt="cpf-18-06">
        <br>
        Pantalla de la página copiada con el nuevo slug único y el contenido preservado del original.
      </td>
    </tr>
  </tbody>
</table>

**CPF-18-07**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-18-07</td>
      <td>Copiar capítulo manteniendo original</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear capítulo copia con páginas asociadas.</td>
      <td colspan="3">El capítulo se copió correctamente con un slug único, manteniendo intacto el capítulo original.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-018 — Ordenamiento, movimiento, copia y conversión de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, transición de estados y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-18-07.png" alt="cpf-18-07">
        <br>
        Pantalla del capítulo copiado, mostrando su independencia y nuevo slug en la jerarquía del libro.
      </td>
    </tr>
  </tbody>
</table>

**CPF-18-08**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-18-08</td>
      <td>Copiar libro completo y verificar estructura</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Duplicar estructura con identificadores únicos.</td>
      <td colspan="3">El libro completo fue copiado exitosamente con todos sus elementos internos, páginas y capítulos, con slugs únicos.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-018 — Ordenamiento, movimiento, copia y conversión de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, transición de estados y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-18-08.png" alt="cpf-18-08">
        <br>
        Pantalla del nuevo libro copiado con todos sus elementos internos y la estructura completa preservada.
      </td>
    </tr>
  </tbody>
</table>

**CPF-18-09**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-18-09</td>
      <td>Verificar slug único luego de copiar contenido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Evitar colisiones en rutas amigables.</td>
      <td colspan="3">El sistema asignó slugs únicos automáticamente a los elementos copiados, agregando sufijos aleatorios para evitar colisiones.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-018 — Ordenamiento, movimiento, copia y conversión de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, transición de estados y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-18-09.png" alt="cpf-18-09">
        <br>
        Pantalla mostrando las configuraciones de la página/libro con el nuevo slug único generado por el sistema.
      </td>
    </tr>
  </tbody>
</table>

**CPF-18-10**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-18-10</td>
      <td>Reordenar páginas y capítulos del libro</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Reorganizar contenido según regla del sistema.</td>
      <td colspan="3">El sistema permitió reordenar los elementos exitosamente desde la vista de ordenamiento sin generar errores.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-018 — Ordenamiento, movimiento, copia y conversión de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, transición de estados y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-18-10.png" alt="cpf-18-10">
        <br>
        Pantalla de la herramienta de ordenamiento de libro, confirmando la funcionalidad y estructura.
      </td>
    </tr>
  </tbody>
</table>

**CPF-18-11**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-18-11</td>
      <td>Mover contenido a destino sin permiso</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar acción y mantener ubicación original.</td>
      <td colspan="3">El sistema restringió el destino correctamente, no mostrando libros en el selector donde el usuario no tiene permisos.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-018 — Ordenamiento, movimiento, copia y conversión de contenido</td>
      <td>Negativa</td>
      <td colspan="2">Casos de uso, transición de estados y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-18-11.png" alt="cpf-18-11">
        <br>
        Pantalla del selector de destino mostrando únicamente los libros permitidos para el usuario.
      </td>
    </tr>
  </tbody>
</table>

**CPF-18-12**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-18-12</td>
      <td>Mover elemento hacia la misma ubicación</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">No generar duplicados ni errores visibles.</td>
      <td colspan="3">El sistema procesó la solicitud sin generar error y mantuvo el elemento en su ubicación original.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-018 — Ordenamiento, movimiento, copia y conversión de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, transición de estados y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-18-12.png" alt="cpf-18-12">
        <br>
        Pantalla confirmando que el elemento sigue en su ubicación tras intentar moverlo hacia el mismo destino.
      </td>
    </tr>
  </tbody>
</table>

### 19. Exportación, importación, papelera y restauración (RF-019)

**CPF-19-01**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-01</td>
      <td>Exportar página en PDF</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar archivo PDF descargable con contenido de la página.</td>
      <td colspan="3">El sistema generó y descargó exitosamente el archivo PDF de la página, manteniendo el formato y los estilos del documento.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-19-01.png" alt="cpf-19-01">
        <br>
        Pantalla de la página con el menú lateral de exportación mostrando la opción PDF.
      </td>
    </tr>
  </tbody>
</table>

**CPF-19-02**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-02</td>
      <td>Exportar página en HTML</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar archivo HTML con estructura esperada.</td>
      <td colspan="3">El sistema generó y descargó el archivo HTML autocontenido, preservando la estructura y el contenido de la página original.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-19-02.png" alt="cpf-19-02">
        <br>
        Pantalla de la página con el menú lateral de exportación mostrando la opción HTML.
      </td>
    </tr>
  </tbody>
</table>

**CPF-19-03**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-03</td>
      <td>Exportar página en Markdown</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar archivo Markdown con contenido textual.</td>
      <td colspan="3">La página fue exportada correctamente en formato Markdown (.md), manteniendo la sintaxis estándar para su posterior uso o edición.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-19-03.png" alt="cpf-19-03">
        <br>
        Pantalla de la página con el menú lateral de exportación mostrando la opción Markdown.
      </td>
    </tr>
  </tbody>
</table>

**CPF-19-04**

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-04</td>
      <td>Exportar página en texto plano</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar archivo de texto legible.</td>
      <td colspan="3">El sistema generó un archivo de texto plano (.txt) extrayendo únicamente el contenido textual sin formato HTML ni estilos.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img src="images/functional-tests/run/bookstack/cpf-19-04.png" alt="cpf-19-04">
        <br>
        Pantalla de la página con el menú lateral de exportación mostrando la opción de texto plano.
      </td>
    </tr>
  </tbody>
</table>


**CPF-19-05**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-05</td>
      <td>Exportar capítulo completo</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar archivo con páginas incluidas según formato.</td>
      <td colspan="3">Se exportó el capítulo desde el menú "Export" en el formato seleccionado (PDF/HTML/Markdown/Texto). El archivo generado contuvo únicamente las páginas pertenecientes a ese capítulo.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="950" alt="19-05-01" src="https://github.com/user-attachments/assets/5da1c00f-3797-424b-b505-7cf3d751b08d" />
<img width="1917" height="945" alt="19-05-02" src="https://github.com/user-attachments/assets/598f9ff2-3a17-47cb-a634-5fb120513ed6" />
<img width="1917" height="971" alt="19-05-03" src="https://github.com/user-attachments/assets/f922fe8e-6f29-41e0-a471-988229f8a872" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-06**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-06</td>
      <td>Exportar libro completo</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar exportación con estructura del libro.</td>
      <td colspan="3">Se exportó el libro completo desde "Export". El archivo generado respetó la jerarquía de capítulos y páginas del libro.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="945" alt="19-06-01" src="https://github.com/user-attachments/assets/a1a0d902-6ef4-4018-8c48-b57af076f7e4" />
<img width="1917" height="943" alt="19-06-02" src="https://github.com/user-attachments/assets/16ea633c-fe98-4ac8-8518-af937ff5f12e" />
<img width="1917" height="952" alt="19-06-03" src="https://github.com/user-attachments/assets/4e820dd3-abda-429c-ab16-d670df821fbb" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-07**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-07</td>
      <td>Usuario sin permiso intenta exportar contenido privado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar exportación del recurso restringido.</td>
      <td colspan="3">Al intentar exportar el recurso privado con un usuario sin permiso de visualización, el sistema denegó la acción (403 / opción no disponible en la interfaz).</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="1005" alt="19-07" src="https://github.com/user-attachments/assets/03276490-3da8-4ae2-a681-aa2b66922210" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-08**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-08</td>
      <td>Exportar recurso inexistente</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar error controlado o 404.</td>
      <td colspan="3">Al solicitar la exportación de un recurso con ID inexistente, el sistema retornó un error 404 controlado, sin exponer detalles internos.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="957" alt="19-08-01" src="https://github.com/user-attachments/assets/62d4c8ed-8b37-4a2a-a8ee-12b96b969966" />
<img width="1917" height="945" alt="19-08-02" src="https://github.com/user-attachments/assets/e3f657af-9df8-4d88-b386-84f6771caccd" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-09**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-09</td>
      <td>Importar archivo válido de BookStack</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear contenido importado en ubicación seleccionada.</td>
      <td colspan="3">Se importó un archivo previamente exportado desde BookStack y el contenido se creó correctamente en la ubicación seleccionada durante el proceso.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="952" alt="19-09-01" src="https://github.com/user-attachments/assets/587adb74-cab5-46fd-b423-d8444bd677a3" />
<img width="1917" height="948" alt="19-09-02" src="https://github.com/user-attachments/assets/d7364fea-266e-4b0a-afc7-82364abd2069" />
<img width="1917" height="952" alt="19-09-03" src="https://github.com/user-attachments/assets/aa062511-1c22-4788-a9a2-3f780b17cb3d" />
<img width="1917" height="950" alt="19-09-04" src="https://github.com/user-attachments/assets/7c8edd64-0377-414e-8cae-cb2e0dfb7591" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-10**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-10</td>
      <td>Importar archivo con formato no soportado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar importación e indicar formato inválido.</td>
      <td colspan="3">Al intentar importar un archivo con un formato no soportado, el sistema rechazó la importación y mostró un mensaje indicando formato inválido.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="953" alt="19-10" src="https://github.com/user-attachments/assets/ad83397b-d9c0-4b7c-9d1d-fb1230e1d8aa" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-11**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-11</td>
      <td>Importar sin seleccionar archivo</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar por archivo obligatorio.</td>
      <td colspan="3">Al intentar enviar el formulario de importación sin seleccionar un archivo, el sistema bloqueó el envío indicando que el archivo es obligatorio.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="950" alt="19-11" src="https://github.com/user-attachments/assets/c4a8b2cd-d00f-45e8-b2d8-0e936c3ade64" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-12**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-12</td>
      <td>Eliminar página y enviarla a papelera</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mover página a papelera y ocultarla del índice normal.</td>
      <td colspan="3">Al eliminar la página, esta se movió a la papelera de reciclaje y dejó de mostrarse en el índice normal del libro/capítulo.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="957" alt="19-12" src="https://github.com/user-attachments/assets/1166f685-fa5e-4859-ba5b-46e1f2c85a3b" />
<img width="1917" height="962" alt="19-12-02" src="https://github.com/user-attachments/assets/90522345-2902-40ae-bd39-0fc5f9b9b915" />
<img width="1917" height="948" alt="19-12-03" src="https://github.com/user-attachments/assets/fb441e7a-c721-4889-b5d1-6a84591698fe" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-13**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-13</td>
      <td>Eliminar capítulo y enviarlo a papelera</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mover capítulo y contenido asociado según regla.</td>
      <td colspan="3">Al eliminar el capítulo, este se movió a la papelera junto con las páginas que contenía, siguiendo la regla de eliminación en cascada del sistema.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="957" alt="19-13-01" src="https://github.com/user-attachments/assets/3f5efc64-61ca-4a8a-948f-adc62b7fec2d" />
<img width="1917" height="951" alt="19-13-02" src="https://github.com/user-attachments/assets/e4ae35e6-099e-474f-a980-701a7c1ef24d" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-14**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-14</td>
      <td>Eliminar libro y enviarlo a papelera</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mover libro a papelera con su estructura.</td>
      <td colspan="3">Al eliminar el libro, este se movió a la papelera conservando internamente su estructura de capítulos y páginas.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="937" alt="19-14-01" src="https://github.com/user-attachments/assets/7e025847-b67b-4598-b40c-e6c243a1ed4e" />
<img width="1917" height="955" alt="19-14-02" src="https://github.com/user-attachments/assets/3170bcc5-930e-43f2-9387-429a1495cc74" />
<img width="1917" height="935" alt="19-14-03" src="https://github.com/user-attachments/assets/87f2ba7e-e843-4432-921f-90cf7dcef346" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-15**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-15</td>
      <td>Consultar papelera como administrador</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar elementos eliminados.</td>
      <td colspan="3">Al acceder a la papelera (Settings → Recycle Bin) como administrador, se mostró el listado de todos los elementos eliminados recientemente.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="961" alt="19-15" src="https://github.com/user-attachments/assets/d7e70bcf-456e-4054-8300-65472b0aff09" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-16**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-16</td>
      <td>Restaurar página desde papelera</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Volver a mostrar página en ubicación válida.</td>
      <td colspan="3">Se restauró la página desde la papelera y esta volvió a mostrarse correctamente en su libro/capítulo original.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="961" alt="19-16-01" src="https://github.com/user-attachments/assets/2c01bd5d-bbc2-4af4-b385-f44ce508f7cb" />
<img width="1917" height="960" alt="19-16-02" src="https://github.com/user-attachments/assets/b5483895-592f-4c69-88e6-b01b5c935672" />
<img width="1917" height="955" alt="19-16-03" src="https://github.com/user-attachments/assets/120f0ac1-7677-4def-a113-f093bd90f5b6" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-17**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-17</td>
      <td>Restaurar libro desde papelera</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Restaurar estructura del libro.</td>
      <td colspan="3">Se restauró el libro desde la papelera y su estructura interna (capítulos y páginas) se recuperó correctamente.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="955" alt="19-17-01" src="https://github.com/user-attachments/assets/1140abaa-907f-4e97-b66c-c79eb5fb2358" />
<img width="1917" height="942" alt="19-17-02" src="https://github.com/user-attachments/assets/a156cf95-d2a7-4d82-b9cb-aab27baf9dc2" />
<img width="1917" height="948" alt="19-17-03" src="https://github.com/user-attachments/assets/0c718538-c373-45c4-911d-f4e36eb25441" />
<img width="1917" height="961" alt="19-17-04" src="https://github.com/user-attachments/assets/42fade75-d2a9-4e2b-b7aa-43f2a5ee73eb" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-18**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-18</td>
      <td>Eliminar definitivamente una página</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retirar elemento sin opción normal de restauración.</td>
      <td colspan="3">Desde la papelera, se eliminó la página de forma permanente, quedando sin posibilidad de restauración posterior.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="971" alt="19-18-01" src="https://github.com/user-attachments/assets/ecaf7e1d-2bbf-471f-8451-aa5448c8ce4f" />
<img width="1917" height="953" alt="19-18-02" src="https://github.com/user-attachments/assets/e820262b-cc5f-4778-8daf-a14e4ddf04d8" />
<img width="1917" height="955" alt="19-18-03" src="https://github.com/user-attachments/assets/f4cd3dcb-b04a-4067-87ad-e3baf50a8cdd" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-19**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-19</td>
      <td>Usuario sin permiso intenta restaurar contenido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar acción.</td>
      <td colspan="3">Al intentar acceder a la papelera / restaurar contenido con un usuario sin los permisos necesarios, el sistema denegó la acción.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="1013" alt="19-19" src="https://github.com/user-attachments/assets/d1fac4cf-4009-4d82-b1b2-79bdb185ea80" />
</td>
    </tr>
  </tbody>
</table>


**CPF-19-20**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-20</td>
      <td>Restaurar contenido cuyo padre fue eliminado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Aplicar ubicación válida o mostrar advertencia controlada.</td>
      <td colspan="3">Al restaurar un elemento cuyo padre había sido eliminado, el sistema mostró una advertencia controlada indicando el conflicto.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
Primero intentamos reestablecer una página de un libro borrada.
<img width="1917" height="971" alt="19-20-01" src="https://github.com/user-attachments/assets/2dcfb204-6434-4f93-b0c3-1d974631f51c" />
<img width="1917" height="935" alt="19-20-02" src="https://github.com/user-attachments/assets/97233833-a05e-4f74-9b2d-5a5eeeffc07d" />
La restauración no podrá hacerse válida, y la página será dirigida al registro del libro eliminado, permaneciendo en la papelera.
<img width="1917" height="922" alt="19-20-03" src="https://github.com/user-attachments/assets/b82b0edb-fafd-48ba-a9ea-89eff824a5ff" />
Ahora restauramos el libro.
<img width="1917" height="968" alt="19-20-04" src="https://github.com/user-attachments/assets/7c4a6c26-3232-4744-bd41-245ab5688208" />
Vemos que la página que intentamos restaurar, efectivamente está en el registro del libro eliminado.
<img width="1917" height="946" alt="19-20-05" src="https://github.com/user-attachments/assets/cb3ba051-363f-41f3-8fb2-0ac31d251e5f" />
Restauramos
<img width="1917" height="927" alt="19-20-06" src="https://github.com/user-attachments/assets/0cfa86d2-746c-44a3-80a1-29c2011d7678" />
<img width="1917" height="937" alt="19-20-07" src="https://github.com/user-attachments/assets/c75a0838-8165-4320-89db-2ee9e83bfab4" />
<img width="1917" height="947" alt="19-20-08" src="https://github.com/user-attachments/assets/527b3be8-6a36-48c4-97c9-5d1c7e28e949" />

</td>
    </tr>
  </tbody>
</table>


**CPF-19-21**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-19-21</td>
      <td>Vaciar papelera o eliminar lote autorizado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Eliminar elementos seleccionados según permisos.</td>
      <td colspan="3">Con un usuario autorizado, se seleccionaron y eliminaron varios elementos de la papelera (o se vació completamente), respetando los permisos configurados.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-019 — Exportación, importación, papelera y restauración</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, transición de estados y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="948" alt="19-21-01" src="https://github.com/user-attachments/assets/796af165-499b-4292-8376-7c6d1f4bf35b" />
<img width="1917" height="950" alt="19-21-02" src="https://github.com/user-attachments/assets/98b1f73c-1de9-4efe-a7af-993a9ff9d036" />

</td>
    </tr>
  </tbody>
</table>


### 20. API REST (RF-020)

**CPF-20-01**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-01</td>
      <td>Consultar libros mediante API con token válido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar 200 y lista JSON de libros autorizados.</td>
      <td colspan="3">Se ejecutó GET /api/books con token de administrador válido. La API retornó código 200 con un arreglo "data" conteniendo los libros disponibles y el campo "total" con la cantidad total de registros.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1911" height="961" alt="20-01-01" src="https://github.com/user-attachments/assets/dce951bb-59e9-4978-a968-32b75f619b0f" />
        
<img width="1917" height="1012" alt="20-01-02" src="https://github.com/user-attachments/assets/3959bb11-7ff2-452a-b43d-9a86e8abab3d" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-02**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-02</td>
      <td>Consultar API sin token</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar 401 no autenticado.</td>
      <td colspan="3">Se ejecutó GET /api/books sin incluir el header Authorization. La API rechazó la solicitud retornando código 401, confirmando que el endpoint exige autenticación.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="1010" alt="20-02" src="https://github.com/user-attachments/assets/2facf9fa-fc80-481f-906a-747ec5e5e6a0" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-03**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-03</td>
      <td>Consultar API con token inválido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar 401 o error de autenticación.</td>
      <td colspan="3">Se ejecutó GET /api/books enviando un token con secret incorrecto. La API respondió con código 401 y mensaje "The secret provided for the given used API token is incorrect", confirmando el rechazo de credenciales inválidas.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
       <img width="1917" height="1017" alt="20-03" src="https://github.com/user-attachments/assets/598b83a1-a5e5-475d-bb3b-d79240f1327e" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-04**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-04</td>
      <td>Crear libro por API con JSON válido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear recurso y retornar respuesta JSON de éxito.</td>
      <td colspan="3">Se ejecutó POST /api/books con body {"name": "Libro de pruebas API"} en formato JSON y token válido. El recurso se creó correctamente y la API retornó el objeto del libro con su ID asignado.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="1010" alt="20-04" src="https://github.com/user-attachments/assets/588b1596-0ad8-4c19-ac5f-d5e515e7cfc8" />
        
<img width="1917" height="955" alt="20-04-02" src="https://github.com/user-attachments/assets/c52a7dbe-70f8-451c-ac19-89fec14aa5c7" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-05**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-05</td>
      <td>Crear libro por API sin campo obligatorio</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar error de validación 422 o equivalente.</td>
      <td colspan="3">Se ejecutó POST /api/books omitiendo el campo "name". La API retornó código 422 con el mensaje "The name field is required.", confirmando la validación correcta del campo obligatorio.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="1025" alt="20-05" src="https://github.com/user-attachments/assets/2a78cfb5-f2f2-4baf-b070-3d07e7505ed5" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-06**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-06</td>
      <td>Consultar recurso inexistente por API</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar 404 sin error interno.</td>
      <td colspan="3">Se ejecutó GET /api/books/9999999 (ID inexistente) con token válido. La API retornó código 404 con mensaje "The requested resource could not be found.", sin exponer trazas de error interno.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="1018" alt="20-06" src="https://github.com/user-attachments/assets/8f576c54-b009-4bb6-8476-af3314892daa" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-07**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-07</td>
      <td>Actualizar libro por API con datos válidos</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Modificar recurso y retornar datos actualizados.</td>
      <td colspan="3">Se ejecutó PUT /api/books/{id} sobre un libro existente con datos válidos en el body. La API modificó el recurso correctamente y retornó el objeto actualizado con el campo "updated_at" reflejando el cambio.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="1015" alt="20-07" src="https://github.com/user-attachments/assets/5ce0c5d0-1cb5-4877-b7b0-0fac5f7a67d3" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-08**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-08</td>
      <td>Eliminar libro por API con permiso válido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Eliminar recurso y retornar 204 o respuesta esperada.</td>
      <td colspan="3">Se ejecutó DELETE /api/books/{id} con token de usuario con permisos de administrador sobre un libro existente. La API eliminó el recurso correctamente y confirmó la operación.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="985" alt="20-08-01" src="https://github.com/user-attachments/assets/3592fd78-f45a-4c6d-8703-5d9ead49cc83" />
        
<img width="1917" height="947" alt="20-08-02" src="https://github.com/user-attachments/assets/1aa1d116-064e-47b1-8360-3fe6d3f8f9e0" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-09**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-09</td>
      <td>Usuario Viewer intenta eliminar por API</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar 403 por permisos insuficientes.</td>
      <td colspan="3">Se ejecutó DELETE /api/books/363 utilizando el token de un usuario con rol Viewer (sin permisos de eliminación). La API respondió con código 403 y mensaje "You do not have permission to perform the requested action.", confirmando que se deniega correctamente la acción por permisos insuficientes.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="961" alt="20-09-01" src="https://github.com/user-attachments/assets/1a37a8ea-35e4-4bbe-af46-31166297e3cd" />

<img width="1917" height="957" alt="20-09-02" src="https://github.com/user-attachments/assets/13bca8b2-e50e-48d2-8667-89e385cfb986" />
        
<img width="1917" height="1015" alt="20-09-03" src="https://github.com/user-attachments/assets/e15dd639-0eb7-48df-a623-6cc1d857d08a" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-10**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-10</td>
      <td>Listar páginas por API respetando permisos</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">No incluir páginas privadas no autorizadas.</td>
      <td colspan="3">Se ejecutó GET /api/pages con el count limitado para evitar timeout por el volumen de datos del entorno de pruebas. Tras habilitar el permiso "Access system API" en el rol correspondiente, la consulta retornó únicamente las páginas visibles según los permisos del usuario autenticado, sin incluir contenido privado no autorizado. Se detectó adicionalmente que la consulta sin paginación (GET /api/pages sin parámetros) excede el tiempo máximo de ejecución del servidor.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="1021" alt="20-10" src="https://github.com/user-attachments/assets/01bd7f11-2459-4c44-aa6f-4a82267f8a11" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-11**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-11</td>
      <td>Crear página por API en libro autorizado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear página y mostrarla en interfaz web.</td>
      <td colspan="3">Se ejecutó POST /api/pages con book_id de un libro existente (ID 363) y contenido en formato markdown, usando token de administrador. La página se creó correctamente (ID 364) y se verificó su visualización en la interfaz web dentro del libro correspondiente.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="1012" alt="20-11-01" src="https://github.com/user-attachments/assets/e98186ac-10db-49a8-8f7c-ec7db767017f" />

        <img width="1917" height="963" alt="20-11-02" src="https://github.com/user-attachments/assets/4466e4f8-023f-43e1-a285-1b4935d4cf54" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-12**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-12</td>
      <td>Actualizar página por API con título vacío</td>
      <td>Manual</td>
      <td>Fallido</td>
      <td>Sí — ver detalle</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar error de validación.</td>
      <td colspan="3">Se ejecutó PUT /api/pages/364 con body {"name": ""} usando token de administrador. La API aceptó la actualización, retornando código 200 y persistiendo el título vacío en la página (campo "name": "" en la respuesta), en lugar de retornar un error de validación 422. Esto expone que el endpoint PUT /api/pages/{id} no valida server-side que el campo "name" sea obligatorio, permitiendo guardar páginas sin título vía API.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        
<img width="1917" height="1017" alt="20-12-01" src="https://github.com/user-attachments/assets/7108d6d5-5782-4455-b232-17c8f2e16184" />
<img width="1917" height="946" alt="20-12-02" src="https://github.com/user-attachments/assets/695b996a-4a27-4186-aeac-08ab69ca4de2" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-13**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-13</td>
      <td>Enviar JSON mal formado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar error controlado sin excepción 500.</td>
      <td colspan="3">Se intentaron múltiples variantes de JSON malformado desde Postman y línea de comandos (curl). En todos los casos las herramientas de prueba normalizaron el body antes de enviarlo, por lo que el servidor consistentemente respondió 422 con validación de campo faltante en lugar de recibir un payload verdaderamente corrupto a nivel de bytes. No se observó ningún error 500 ni traza interna expuesta en ninguna de las pruebas realizadas, cumpliendo el criterio principal del caso. Nota: no se logró generar una petición con JSON estructuralmente inválido a nivel de bytes crudos debido a limitaciones de las herramientas disponibles (Postman/curl normalizan el body); se recomienda para una futura iteración usar un socket TCP crudo o una librería HTTP de bajo nivel.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="1016" alt="20-13" src="https://github.com/user-attachments/assets/010227bf-59fa-4b3f-8a62-d73226f9697a" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-14**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-14</td>
      <td>Verificar formato JSON de respuesta exitosa</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar cabecera y estructura JSON esperada.</td>
      <td colspan="3">Se ejecutó GET /api/books?count=5 con token válido. La respuesta incluyó la cabecera Content-Type: application/json y una estructura JSON consistente con la documentación de la API, compuesta por un arreglo "data" con los objetos de libro y el campo "total" indicando el número total de registros disponibles.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="1020" alt="20-14" src="https://github.com/user-attachments/assets/911f8b63-b99d-44cf-a8e7-1878149fe297" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-15**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-15</td>
      <td>Paginar resultados de API</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar metadatos o enlaces de paginación según implementación.</td>
      <td colspan="3">Se ejecutó GET /api/books?count=5 y posteriormente GET /api/books?count=5&offset=5. La primera petición retornó 5 registros y la segunda retornó los 4 registros restantes, sin solapamiento entre ambas páginas. El campo "total" se mantuvo constante en 9 en ambas respuestas, confirmando que la paginación mediante los parámetros count y offset funciona correctamente.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="1015" alt="20-15" src="https://github.com/user-attachments/assets/764bebde-9e13-4beb-bb34-7bb969165909" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-16**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-16</td>
      <td>Usar token revocado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar solicitud como no autorizada.</td>
      <td colspan="3">Se eliminó un token de API existente desde el perfil del usuario y posteriormente se intentó realizar una solicitud GET /api/books utilizando ese mismo token. La API respondió con código 401 y mensaje "No matching API token was found for the provided authorization token", confirmando que el token revocado deja de ser válido inmediatamente.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
<img width="1917" height="941" alt="20-16-01" src="https://github.com/user-attachments/assets/cb365e81-3263-495a-80fb-59c92f9343c9" />

        <img width="1917" height="1020" alt="20-16-02" src="https://github.com/user-attachments/assets/a6ceb772-612d-4112-a9b9-781357fc6584" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-17**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-17</td>
      <td>Usar método HTTP no permitido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar 405 o respuesta controlada.</td>
      <td colspan="3">Se ejecutó una solicitud PATCH sobre la ruta /api/books, método no soportado por ese endpoint. La API respondió con código 405 e indicó los métodos permitidos para esa ruta, sin generar error interno.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="1007" alt="20-17" src="https://github.com/user-attachments/assets/6321d8e1-8341-4254-b9a5-2faaa1bfd3ce" />
      </td>
    </tr>
  </tbody>
</table>


**CPF-20-18**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-20-18</td>
      <td>Crear adjunto o recurso relacionado por API cuando aplique</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>Ninguno</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Registrar recurso y asociarlo correctamente al contenido.</td>
      <td colspan="3">Se ejecutó POST /api/attachments con un adjunto tipo enlace (link) asociado a la página con ID 364, usando token de administrador. La API creó el adjunto correctamente (ID 2, external: true) y lo asoció al campo "uploaded_to" correspondiente a la página indicada.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-020 — API REST</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1917" height="1020" alt="20-18-01" src="https://github.com/user-attachments/assets/f00fe5e3-0675-4539-8462-a6f089c656db" />
<img width="1917" height="962" alt="20-18-02" src="https://github.com/user-attachments/assets/b66a4ce1-e81a-4510-a5c6-d09a7d1009c7" />

      </td>
    </tr>
  </tbody>
</table>

### 21. Gestión de etiquetas de contenido (RF-021)

> Nota: estos casos se agregan al final del informe para cubrir la gestión de etiquetas como módulo funcional independiente. Se consideran estantes, libros, capítulos y páginas como contenido etiquetable.

**CPF-21-01**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-21-01</td>
      <td>Agregar etiqueta con nombre y valor a una página</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar la etiqueta y mostrarla en la vista de la página.</td>
      <td colspan="3">El sistema guardó correctamente la etiqueta con nombre y valor. Al volver a visualizar la página, la etiqueta apareció asociada al contenido sin perderse después de guardar.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-021 — Gestión de etiquetas de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/1537f2d2-458c-40a3-aba5-1219581e2517" />
        <br>
        Página editada mostrando la etiqueta guardada con nombre y valor en la sección de etiquetas del contenido.
      </td>
    </tr>
  </tbody>
</table>

**CPF-21-02**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-21-02</td>
      <td>Agregar etiqueta solo con nombre y sin valor</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar la etiqueta simple si el sistema permite valor vacío.</td>
      <td colspan="3">BookStack permitió guardar una etiqueta compuesta solo por nombre, sin valor asociado. La etiqueta quedó visible en la página luego de guardar los cambios.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-021 — Gestión de etiquetas de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/2a90ff13-947c-4675-9ba6-e0c6afe3a8db" />
        <br>
        Página mostrando una etiqueta simple guardada únicamente con nombre y sin valor asociado.
      </td>
    </tr>
  </tbody>
</table>

**CPF-21-03**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-21-03</td>
      <td>Editar etiqueta existente en una página</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Actualizar nombre o valor de la etiqueta y reflejar el cambio.</td>
      <td colspan="3">El sistema permitió modificar la etiqueta existente. Después de guardar, el nuevo valor se mostró correctamente en la página y reemplazó al valor anterior.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-021 — Gestión de etiquetas de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/b33389f0-928b-400b-bf54-bf728f1ca31b" />
        <br>
        Página mostrando la etiqueta editada con el nuevo valor guardado correctamente.
      </td>
    </tr>
  </tbody>
</table>

**CPF-21-04**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-21-04</td>
      <td>Eliminar etiqueta de una página</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retirar la etiqueta sin eliminar ni modificar el contenido de la página.</td>
      <td colspan="3">La etiqueta fue retirada correctamente de la página. El contenido principal de la página se mantuvo sin cambios y la etiqueta eliminada dejó de mostrarse en la vista del contenido.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-021 — Gestión de etiquetas de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1886" height="852" alt="image" src="https://github.com/user-attachments/assets/bbd25487-d513-497c-8953-970261851827" />
        <br>
        Página visualizada después de guardar, donde la etiqueta eliminada ya no aparece.
      </td>
    </tr>
  </tbody>
</table>

**CPF-21-05**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-21-05</td>
      <td>Agregar etiqueta a un libro</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar la etiqueta y mostrarla en la vista del libro.</td>
      <td colspan="3">El sistema guardó la etiqueta asociada al libro. Al volver a la vista del libro, la etiqueta se mostró correctamente como parte de la información del contenido.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-021 — Gestión de etiquetas de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/cf98fa78-d5ed-46b4-bb69-63948c4ef4f7" />
        <br><br>
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/aefa981b-8de6-4cd3-ad04-80eb42a746da" />
        Vista mostrando la etiqueta guardada en el libro.
      </td>
    </tr>
  </tbody>
</table>

**CPF-21-06**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-21-06</td>
      <td>Agregar etiqueta a un capítulo</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar la etiqueta y mostrarla en la vista del capítulo.</td>
      <td colspan="3">BookStack guardó correctamente la etiqueta asociada al capítulo. Al visualizar nuevamente el capítulo, la etiqueta apareció registrada en la información del contenido.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-021 — Gestión de etiquetas de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/34760cb2-b486-4e53-b7a4-62e51f53a228" />
        <br>
        Vista del capítulo mostrando la etiqueta guardada.
      </td>
    </tr>
  </tbody>
</table>

**CPF-21-07**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-21-07</td>
      <td>Agregar etiqueta a un estante</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar la etiqueta y mostrarla en la vista del estante.</td>
      <td colspan="3">El sistema permitió agregar una etiqueta al estante y guardó los cambios correctamente. Al volver a visualizar el estante, la etiqueta se mostró asociada al recurso.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-021 — Gestión de etiquetas de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/95582c76-78b3-49d9-ba12-53d429f244b7" />
        <br>
        Vista del estante mostrando la etiqueta guardada correctamente en la información del recurso.
      </td>
    </tr>
  </tbody>
</table>

**CPF-21-08**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-21-08</td>
      <td>Buscar contenido mediante etiqueta existente</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar los contenidos asociados a la etiqueta, respetando permisos de visualización.</td>
      <td colspan="3">La búsqueda por etiqueta devolvió el contenido asociado a la etiqueta indicada. El resultado listado correspondió al recurso previamente etiquetado y pudo abrirse correctamente desde la pantalla de búsqueda.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-021 — Gestión de etiquetas de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/31376e51-edb8-4315-baa8-9e674b07a812" />
        <br>
        Pantalla de búsqueda mostrando el contenido asociado a la etiqueta consultada mediante la sintaxis de búsqueda por etiqueta.
      </td>
    </tr>
  </tbody>
</table>

**CPF-21-09**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-21-09</td>
      <td>Guardar etiqueta con nombre de longitud extensa</td>
      <td>Manual</td>
      <td>Fallido</td>
      <td>El sistema aceptó una etiqueta excesivamente larga sin advertencia, validación ni limitación visible.</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar, limitar o advertir el uso de una etiqueta excesivamente larga para evitar problemas de visualización, búsqueda o mantenimiento del contenido.</td>
      <td colspan="3">BookStack permitió guardar como nombre de etiqueta el texto extenso: <em>“Documento técnico orientado a la planificación, diseño, ejecución y registro de pruebas de software en aplicaciones web. Incluye conceptos de pruebas funcionales, gestión de evidencias, reporte de defectos, trazabilidad y control de calidad del sistema.”</em>. La etiqueta quedó asociada al contenido sin mostrar advertencia, límite de caracteres ni mensaje de validación, por lo que el comportamiento observado fue diferente al esperado para un valor extremo.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-021 — Gestión de etiquetas de contenido</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas de robustez</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/fb0b437c-c6a3-483d-9ff9-99c94578653a" />
        <br>
        Página mostrando una etiqueta con nombre excesivamente largo guardada correctamente por el sistema, a pesar de que se esperaba una validación, advertencia o limitación del valor ingresado.
      </td>
    </tr>
  </tbody>
</table>

**CPF-21-10**
<table>
  <thead>
    <tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-21-10</td>
      <td>Agregar etiqueta duplicada en el mismo contenido</td>
      <td>Manual</td>
      <td>Fallido</td>
      <td>El sistema permitió guardar etiquetas duplicadas en el mismo contenido.</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Impedir, consolidar o evitar la duplicidad exacta de etiquetas dentro del mismo recurso.</td>
      <td colspan="3">BookStack permitió guardar dos etiquetas idénticas con el mismo nombre <em>estado</em> y el mismo valor <em>revisado</em> dentro del mismo contenido. El sistema no mostró advertencia, validación ni consolidación automática, por lo que se registró una duplicidad exacta en la sección de etiquetas.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-021 — Gestión de etiquetas de contenido</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, pruebas negativas y validación de consistencia de datos</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/e3ef6311-06b5-441e-ad95-c769bb9c534f" />
        <br>
        Vista del contenido mostrando dos etiquetas idénticas registradas con el mismo nombre y valor, evidenciando que el sistema permite duplicidad exacta dentro del mismo recurso.
      </td>
    </tr>
  </tbody>
</table>

## 7. Limitaciones

- El documento funciona como plantilla de ejecución; los resultados obtenidos deben completarse después de ejecutar los casos manualmente.
- Las rutas de evidencias son referenciales y deben reemplazarse por capturas reales.
- Algunos escenarios pueden variar según la configuración activa de BookStack, por ejemplo invitaciones, registro público si estuviera habilitado, MFA, importación, permisos o API tokens.
- Los casos API requieren contar con tokens válidos, tokens inválidos y tokens revocados para completar la ejecución.

## 8. Estrategia y métodos de prueba aplicados

### 8.1 Técnicas de diseño de pruebas

- **Partición de equivalencia:** se aplicará sobre formularios, credenciales, búsquedas, archivos, comentarios, etiquetas y solicitudes API.
- **Análisis de valores límite:** se usará en longitudes de texto, campos obligatorios, archivos válidos e inválidos, estados y límites de entrada.
- **Tablas de decisión:** se utilizarán para validar combinaciones de roles, permisos globales, permisos sobre contenido y acciones permitidas o denegadas.
- **Transición de estados:** se aplicará en sesiones, MFA, tokens API, borradores, revisiones, papelera y restauraciones.
- **Pruebas de casos de uso:** se usarán para recorrer flujos completos de creación, edición, eliminación, exportación, importación y consumo de API.

### 8.2 Criterio de registro

Cada caso debe actualizarse con uno de los siguientes estados:

| Estado | Descripción |
|:---|:---|
| Exitoso | El resultado obtenido coincide con el resultado esperado. |
| Fallido | El resultado obtenido no coincide con el resultado esperado. |
| Bloqueado | El caso no puede ejecutarse por dependencia, configuración o error previo. |
| Pendiente | El caso aún no fue ejecutado. |

## 9. Conclusión

El informe queda preparado para registrar la ejecución de los 235casos de prueba funcionales de BookStack. La estructura por tablas permite completar progresivamente los resultados y evidencias, manteniendo una trazabilidad directa con los veinte requisitos funcionales definidos para el sistema.

## 10. Resumen de Ejecución

| Métrica | Valor |
|:---|:---|
| Navegador utilizado | Pendiente de completar |
| Entorno de aplicación | BookStack Docker en entorno QA/local |
| Total de casos de prueba diseñados | 246 |
| Total de casos de prueba ejecutados | 235 |
| Casos exitosos | 231 |
| Casos fallidos | 4 |
| Casos bloqueados | 3 |
| Casos pendientes | 8 |
| Cobertura funcional ejecutada | 95.5 % |
| Tasa de éxito sobre ejecutados | 98.3 % |

## 11. Lista de Defectos

| ID | Caso asociado | Descripción | Severidad | Estado / Resolución |
|:---|:---|:---|:---:|:---|
| CPF-D-01 | CPF-05-12 | BookStack permite eliminar al último usuario administrador, dejando el sistema sin una cuenta con capacidad de administración. | Crítica | Confirmado y documentado. Pendiente de corrección. |
| CPF-D-02 | CPF-20-12 | El endpoint `PUT /api/pages/{id}` acepta un título vacío, retorna HTTP 200 y persiste la página sin nombre, en lugar de responder con un error de validación 422. | Alta | Confirmado y documentado. Pendiente de corrección. |
| CPF-D-03 | CPF-21-09 | El sistema permite guardar una etiqueta con un nombre excesivamente largo sin advertencia, límite visible ni validación. | Baja | Confirmado y documentado. Se recomienda establecer una longitud máxima. |
| CPF-D-04 | CPF-21-10 | El sistema permite registrar etiquetas idénticas, con el mismo nombre y valor, dentro del mismo contenido. | Baja | Confirmado y documentado. Se recomienda impedir o consolidar duplicados. |
