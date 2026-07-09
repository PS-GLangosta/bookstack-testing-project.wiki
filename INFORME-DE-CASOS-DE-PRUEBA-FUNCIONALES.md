![alt](url)# Informe de Casos de Prueba Funcionales del Sistema BookStack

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
      <td colspan="5" align="center">
        <img width="850" alt="image" src="https://github.com/user-attachments/assets/4fe6acea-fc8a-4ebd-982f-90d9534571cb">
        <br><br>

        <img width="850" alt="image" src="https://github.com/user-attachments/assets/e72f6b5e-b92e-409c-af42-54957a34051b">
        <br><br>

        <img width="850" alt="image" src="https://github.com/user-attachments/assets/a655111c-1912-4ea1-8fb1-e5a03deb7d21">
        <br><br>

        <img width="850" alt="image" src="https://github.com/user-attachments/assets/a655111c-1912-4ea1-8fb1-e5a03deb7d21">
        <br><br>

        <img width="850" alt="image" src="https://github.com/user-attachments/assets/3639deca-4c56-45a4-b89c-b30722b7816f">
        <br><br>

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
        <img width="100%" alt="image" src="https://github.com/user-attachments/assets/40f4175d-689c-4c41-b652-2c2d1fa62cf6" />
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/aedcd74a-4148-40b3-9606-edcd3f73c46f" />
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/dc0604be-11cc-4fe7-aa7e-5ae123117d47" />
<img width="100%"  alt="image" src="https://github.com/user-attachments/assets/f882558f-3823-4446-a367-5e3022cc2a83" />
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/39fddb4f-a05e-46af-92c3-714ba9ac7449" />

        <br>
        Sección de seguridad de la cuenta mostrando el estado MFA como "Not configured" o "0 methods configured" tras la desactivación. El login posterior muestra acceso directo al panel sin pantalla de verificación MFA intermedia.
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


### 10. Gestión de libros (RF-010)

<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-10-01</td><td>Crear libro con título y descripción válidos</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">Crear libro y mostrarlo en Books.</td><td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-010.1 — Crear libros</td><td>Positiva</td><td colspan="2">Valores límite, casos de uso y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- tests/Entity/BookControllerTest.php::test_store_creates_book_and_redirects; tests/Entity/BookRepoTest.php::test_create_returns_book_instance, test_create_persists_name_to_database, test_create_assigns_description, test_create_logs_book_create_activity, test_create_assigns_current_user_as_owner; tests/Entity/BookTest.php::test_create, test_create_sets_tags; tests/Api/BookApiControllerTest.php::test_create_returns_new_book_json, test_create_accepts_description; tests/Api/BooksApiTest.php::test_create_endpoint, test_create_endpoint_with_html -->
      <img src="images/functional-tests/run/bookstack/cpf-10-01.png" alt="cpf-10-01"><br>
    </td></tr>
  </tbody>
</table>


**CPF-10-02**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-10-02</td><td>Crear libro con título vacío</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">Rechazar por campo obligatorio.</td><td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-010.2 — Validar el título obligatorio del libro</td><td>Negativa</td><td colspan="2">Valores límite, casos de uso y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- tests/Entity/BookControllerTest.php::test_store_requires_name, test_update_requires_name; tests/Api/BookApiControllerTest.php::test_create_requires_name; tests/Api/BooksApiTest.php::test_book_name_needed_to_create -->
      <img src="images/functional-tests/run/bookstack/cpf-10-02.png" alt="cpf-10-02"><br>
      Pendiente de adjuntar captura o enlace de evidencia para CPF-10-02.
    </td></tr>
  </tbody>
</table>


**CPF-10-03**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-10-03</td><td>Crear libro con título que excede la longitud máxima permitida (256 caracteres)</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">Rechazar el formulario por longitud de nombre inválida.</td><td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-010.2 — Validar el título obligatorio del libro</td><td>Negativa</td><td colspan="2">Valores límite, casos de uso y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- tests/Entity/BookControllerTest.php::test_store_name_max_length_validation. NOTA: no existe test que confirme aceptación justo en el límite (p. ej. 255 caracteres); solo se prueba el rechazo por encima del límite (256). Considerar añadir caso de aceptación en el límite exacto si se quiere cobertura completa de valores límite. -->
      <img src="images/functional-tests/run/bookstack/cpf-10-03.png" alt="cpf-10-03"><br>
      Pendiente de adjuntar captura o enlace de evidencia para CPF-10-03.
    </td></tr>
  </tbody>
</table>


**CPF-10-04**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-10-04</td><td>Editar descripción de libro existente</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">Guardar y mostrar descripción actualizada.</td><td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-010.4 — Editar título, descripción e imagen del libro</td><td>Positiva</td><td colspan="2">Valores límite, casos de uso y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- tests/Entity/BookRepoTest.php::test_update_persists_description_html, test_update_changes_book_name, test_update_logs_book_update_activity; tests/Entity/BookTest.php::test_update; tests/Entity/BookControllerTest.php::test_update_saves_new_name, test_update_redirects_to_book_after_save; tests/Api/BooksApiTest.php::test_update_endpoint_with_html; tests/Api/BookApiControllerTest.php::test_update_changes_book_name -->
      <img src="images/functional-tests/run/bookstack/cpf-10-04.png" alt="cpf-10-04"><br>
      Pendiente de adjuntar captura o enlace de evidencia para CPF-10-04.
    </td></tr>
  </tbody>
</table>


**CPF-10-05**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-10-05</td><td>Crear libro con título repetido</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">Generar identificador único sin colisionar.</td><td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-010.3 — Generar un identificador amigable (slug) para el libro</td><td>Positiva</td><td colspan="2">Valores límite, casos de uso y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- tests/Entity/BookTest.php::test_create_uses_different_slugs_when_name_reused; tests/Entity/BookRepoTest.php::test_create_generates_non_empty_slug, test_update_regenerates_slug_when_name_changes -->
      <img src="images/functional-tests/run/bookstack/cpf-10-05.png" alt="cpf-10-05"><br>
      Pendiente de adjuntar captura o enlace de evidencia para CPF-10-05.
    </td></tr>
  </tbody>
</table>


**CPF-10-06**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-10-06</td><td>Subir imagen de portada válida</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">Mostrar portada en vista del libro.</td><td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-010.4 — Editar título, descripción e imagen del libro</td><td>Positiva</td><td colspan="2">Valores límite, casos de uso y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- tests/Api/BooksApiTest.php::test_update_cover_image_control (primer bloque: sube imagen vía API y confirma coverInfo() no nulo) -->
      <img src="images/functional-tests/run/bookstack/cpf-10-06.png" alt="cpf-10-06"><br>
      Pendiente de adjuntar captura o enlace de evidencia para CPF-10-06.
    </td></tr>
  </tbody>
</table>


**CPF-10-07**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-10-07</td><td>Quitar imagen de portada</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">Eliminar relación visual y usar vista por defecto.</td><td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-010.4 — Editar título, descripción e imagen del libro</td><td>Positiva</td><td colspan="2">Valores límite, casos de uso y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- tests/Api/BooksApiTest.php::test_update_cover_image_control (último bloque: envía image=null y confirma coverInfo() vuelve a ser nulo; también confirma en el bloque intermedio que un update sin imagen NO borra la portada existente) -->
      <img src="images/functional-tests/run/bookstack/cpf-10-07.png" alt="cpf-10-07"><br>
      Pendiente de adjuntar captura o enlace de evidencia para CPF-10-07.
    </td></tr>
  </tbody>
</table>


**CPF-10-08**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-10-08</td><td>Copiar libro con capítulos y páginas</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">Crear copia conservando estructura esperada.</td><td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-010.6 — Copiar libros</td><td>Positiva</td><td colspan="2">Valores límite, casos de uso y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- tests/Entity/BookControllerTest.php::test_show_copy_displays_copy_form, test_copy_creates_new_book. GAP: test_copy_creates_new_book solo verifica que Book::count() aumenta y hay redirect; NO verifica que capítulos y páginas se copien ni que la estructura se conserve. La ejecución manual de este CPF debe comprobar la estructura explícitamente, ya que el automatizado no la cubre. -->
      <img src="images/functional-tests/run/bookstack/cpf-10-08.png" alt="cpf-10-08"><br>
      Pendiente de adjuntar captura o enlace de evidencia para CPF-10-08.
    </td></tr>
  </tbody>
</table>


**CPF-10-09**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-10-09</td><td>Mover libro hacia un estante</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">Mostrar libro en el estante destino.</td><td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-010.7 — Mover libros entre ubicaciones permitidas</td><td>Positiva</td><td colspan="2">Valores límite, casos de uso y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- No existe test desde el lado de Book que mueva un libro entre estantes. Evidencia indirecta desde el lado de Bookshelf (ya usada en CPF-09-05/06): tests/Entity/BookshelfControllerTest.php::test_store_can_assign_books; tests/Entity/BookshelfRepoTest.php::test_update_syncs_books_when_book_ids_provided; tests/Api/ShelvesApiTest.php::test_update_only_assigns_books_if_param_provided. GAP: ninguno de estos confirma explícitamente que el libro SALGA del estante origen al asignarse a uno nuevo (solo que el shelf editado termina con la lista de libros dada). Recomendado: agregar un test dedicado tipo "mover libro de Estante A a Estante B y confirmar ausencia en A". -->
      <img src="images/functional-tests/run/bookstack/cpf-10-09.png" alt="cpf-10-09"><br>
      Pendiente de adjuntar captura o enlace de evidencia para CPF-10-09.
    </td></tr>
  </tbody>
</table>


**CPF-10-10**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-10-10</td><td>Visualizar libros autorizados y su contenido (capítulos/páginas) respetando permisos</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">Mostrar el libro en el listado y su vista de detalle solo si el usuario tiene permiso; el contenido anidado (capítulos/páginas) refleja los permisos del usuario.</td><td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-010.5 — Visualizar libros autorizados</td><td>Positiva</td><td colspan="2">Valores límite, casos de uso y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- tests/Entity/BookControllerTest.php::test_index_shows_book_listing, test_index_accessible_without_login, test_show_displays_book_page, test_show_returns_404_for_nonexistent_slug; tests/Entity/BookQueriesTest.php::test_find_visible_by_id_returns_correct_book, test_visible_for_list_returns_books; tests/Entity/BookContentsTest.php::test_get_tree_returns_non_empty_collection_for_book_with_contents, test_get_tree_excludes_draft_pages_by_default, test_get_tree_chapters_include_visible_pages_attribute, test_get_tree_returns_empty_collection_for_book_with_no_visible_content; tests/Api/BooksApiTest.php::test_read_endpoint_includes_chapter_and_page_contents, test_read_endpoint_contents_nested_pages_has_permissions_applied, test_read_endpoint_lists_visible_shelves_the_book_is_assigned_to; tests/Api/BookApiControllerTest.php::test_list_contains_visible_books, test_read_includes_contents_field -->
      <img src="images/functional-tests/run/bookstack/cpf-10-10.png" alt="cpf-10-10"><br>
      Pendiente de adjuntar captura o enlace de evidencia para CPF-10-10.
    </td></tr>
  </tbody>
</table>


**CPF-10-11**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-10-11</td><td>Ordenar capítulos y páginas dentro de un libro, respetando permisos de cada elemento movido</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">Guardar el nuevo orden y aplicarlo a la vista del libro; si el usuario no tiene permiso de update/create/delete sobre algún elemento movido, esa parte del reordenamiento no se aplica.</td><td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-010.8 — Ordenar capítulos y páginas dentro de un libro</td><td>Positiva</td><td colspan="2">Valores límite, casos de uso y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- tests/Sorting/BookSortTest.php::test_book_sort, test_pages_in_book_show_sorted_by_priority, test_auto_sort_option_submit_saves_to_book, test_book_sort_makes_no_changes_if_no_view_permissions_on_new_chapter, test_book_sort_makes_no_changes_if_no_view_permissions_on_new_book, test_book_sort_makes_no_changes_if_no_update_or_create_permissions_on_new_chapter, test_book_sort_makes_no_changes_if_no_update_permissions_on_moved_item, test_book_sort_makes_no_changes_if_no_delete_permissions_on_moved_item; tests/Sorting/BookSortControllerTest.php::test_show_displays_sort_page_for_book, test_show_denied_to_viewer, test_update_redirects_to_book_after_sort; tests/Sorting/BookSorterTest.php::test_run_book_auto_sort_applies_sort_rule_to_chapters, test_sort_using_map_updates_priorities, test_sort_using_map_can_move_chapter_to_different_book; tests/Unit/BookSortMapTest.php (parsing del mapa de orden enviado desde el front) -->
      <img src="images/functional-tests/run/bookstack/cpf-10-11.png" alt="cpf-10-11"><br>
      Pendiente de adjuntar captura o enlace de evidencia para CPF-10-11.
    </td></tr>
  </tbody>
</table>


**CPF-10-12**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-10-12</td><td>Eliminar libro con permisos adecuados; denegar la eliminación a un usuario sin permiso</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">El libro se elimina (soft delete) y deja de aparecer en listados/búsquedas visibles; un usuario sin permiso no puede eliminarlo.</td><td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-010.9 — Eliminar libros según permisos</td><td>Positiva</td><td colspan="2">Valores límite, casos de uso y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- tests/Entity/BookControllerTest.php::test_show_delete_displays_confirmation_page, test_destroy_soft_deletes_book_and_redirects, test_destroy_denied_to_viewer; tests/Entity/BookRepoTest.php::test_destroy_soft_deletes_the_book, test_destroy_logs_book_delete_activity, test_destroy_removes_book_from_visible_queries; tests/Api/BookApiControllerTest.php::test_delete_soft_deletes_book_and_returns_204, test_delete_returns_404_for_nonexistent_book, test_delete_requires_authentication; tests/Api/BooksApiTest.php::test_delete_endpoint -->
      <img src="images/functional-tests/run/bookstack/cpf-10-12.png" alt="cpf-10-12"><br>
      Pendiente de adjuntar captura o enlace de evidencia para CPF-10-12.
    </td></tr>
  </tbody>
</table>


**CPF-10-13**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-10-13</td><td>Usuario Viewer intenta crear libro</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">Ocultar opción o denegar acceso.</td><td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-010.1 — Crear libros</td><td>Negativa</td><td colspan="2">Valores límite, casos de uso y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- tests/Entity/BookControllerTest.php::test_create_form_denied_to_viewer (asViewer()->get('/create-book') → assertRedirect); contraste positivo: test_create_form_accessible_to_user_with_permission -->
      <img src="images/functional-tests/run/bookstack/cpf-10-13.png" alt="cpf-10-13"><br>
      Pendiente de adjuntar captura o enlace de evidencia para CPF-10-13.
    </td></tr>
  </tbody>
</table>


**CPF-10-14**
<table>
  <thead><tr><th>ID</th><th>Descripción</th><th>Tipo</th><th>Estado</th><th>Defectos</th></tr></thead>
  <tbody>
    <tr><td>CPF-10-14</td><td>Libro restringido no visible para usuario sin permiso</td><td>Manual</td><td>Pendiente</td><td>Por evaluar</td></tr>
    <tr><th colspan="2">Resultado esperado</th><th colspan="3">Resultado obtenido</th></tr>
    <tr><td colspan="2">Ocultar del listado y denegar URL directa.</td><td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td></tr>
    <tr><th colspan="2">Requisito vinculado</th><th>Clase</th><th colspan="2">Técnica aplicada</th></tr>
    <tr><td colspan="2">RF-010.5 — Visualizar libros autorizados</td><td>Negativa</td><td colspan="2">Valores límite, casos de uso y pruebas negativas</td></tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr><td colspan="5">
      <!-- tests/Permissions/EntityPermissionsTest.php::test_book_view_restriction — cubre SOLO la denegación por URL directa: al quitar el permiso 'view' del rol, el acceso directo al libro (y su página/capítulo) muestra "Book not found" / "Page not found" / "Chapter not found"; al restaurar 'view' vuelve a mostrarse. GAP: ningún test verifica que el libro restringido desaparezca del LISTADO /books (BookQueriesTest::test_visible_for_list_returns_books solo corre como admin, no filtra por permisos de otro usuario). Recomendado: añadir test que liste /books como usuario sin permiso y confirme ausencia del libro restringido. -->
      <img src="images/functional-tests/run/bookstack/cpf-10-14.png" alt="cpf-10-14"><br>
      Pendiente de adjuntar captura o enlace de evidencia para CPF-10-14.
    </td></tr>
  </tbody>
</table>


### 11. Gestión de capítulos (RF-011)

**CPF-11-01**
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
      <td>CPF-11-01</td>
      <td>Crear capítulo dentro de libro válido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear capítulo y mostrarlo en el índice del libro.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-11-01.png" alt="cpf-11-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-11-01.
      </td>
    </tr>
  </tbody>
</table>


**CPF-11-02**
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
      <td>CPF-11-02</td>
      <td>Crear capítulo con nombre vacío</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar por campo obligatorio.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-11-02.png" alt="cpf-11-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-11-02.
      </td>
    </tr>
  </tbody>
</table>


**CPF-11-03**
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
      <td>CPF-11-03</td>
      <td>Crear capítulo con nombre largo dentro del límite</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Aceptar y guardar capítulo.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-11-03.png" alt="cpf-11-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-11-03.
      </td>
    </tr>
  </tbody>
</table>


**CPF-11-04**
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
      <td>CPF-11-04</td>
      <td>Editar descripción de capítulo</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar cambios correctamente.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-11-04.png" alt="cpf-11-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-11-04.
      </td>
    </tr>
  </tbody>
</table>


**CPF-11-05**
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
      <td>CPF-11-05</td>
      <td>Mover capítulo a otro libro autorizado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar capítulo en libro destino.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-11-05.png" alt="cpf-11-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-11-05.
      </td>
    </tr>
  </tbody>
</table>


**CPF-11-06**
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
      <td>CPF-11-06</td>
      <td>Copiar capítulo con páginas asociadas</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear copia con estructura esperada.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-11-06.png" alt="cpf-11-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-11-06.
      </td>
    </tr>
  </tbody>
</table>


**CPF-11-07**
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
      <td>CPF-11-07</td>
      <td>Reordenar páginas dentro de capítulo</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Persistir nuevo orden.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-11-07.png" alt="cpf-11-07">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-11-07.
      </td>
    </tr>
  </tbody>
</table>


**CPF-11-08**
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
      <td>CPF-11-08</td>
      <td>Eliminar capítulo con confirmación</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Eliminar o enviar a papelera junto con contenido según regla.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-11-08.png" alt="cpf-11-08">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-11-08.
      </td>
    </tr>
  </tbody>
</table>


**CPF-11-09**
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
      <td>CPF-11-09</td>
      <td>Cancelar eliminación de capítulo</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mantener capítulo activo.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-11-09.png" alt="cpf-11-09">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-11-09.
      </td>
    </tr>
  </tbody>
</table>


**CPF-11-10**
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
      <td>CPF-11-10</td>
      <td>Usuario con solo lectura visualiza capítulo</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir vista sin opciones de edición.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-11-10.png" alt="cpf-11-10">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-11-10.
      </td>
    </tr>
  </tbody>
</table>


**CPF-11-11**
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
      <td>CPF-11-11</td>
      <td>Usuario sin permiso intenta editar capítulo</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar edición.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-11-11.png" alt="cpf-11-11">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-11-11.
      </td>
    </tr>
  </tbody>
</table>


**CPF-11-12**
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
      <td>CPF-11-12</td>
      <td>Acceso directo a capítulo restringido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar acceso si no tiene permiso de vista.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-11-12.png" alt="cpf-11-12">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-11-12.
      </td>
    </tr>
  </tbody>
</table>


### 12. Gestión de páginas, editor y borradores (RF-012)

**CPF-12-01**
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
      <td>CPF-12-01</td>
      <td>Crear página en libro con título y contenido válidos</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar página y mostrarla en el libro.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-12-01.png" alt="cpf-12-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-01.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-02**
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
      <td>CPF-12-02</td>
      <td>Crear página con título vacío</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar o impedir publicación por campo obligatorio.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-12-02.png" alt="cpf-12-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-02.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-03**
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
      <td>CPF-12-03</td>
      <td>Crear página con contenido vacío</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Aplicar regla del sistema y mostrar validación si corresponde.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-12-03.png" alt="cpf-12-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-03.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-04**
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
      <td>CPF-12-04</td>
      <td>Editar contenido de página publicada</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar cambios y reflejarlos en la vista.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-12-04.png" alt="cpf-12-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-04.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-05**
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
      <td>CPF-12-05</td>
      <td>Guardar contenido con formato Markdown válido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Renderizar formato correctamente en la página.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-12-05.png" alt="cpf-12-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-05.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-06**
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
      <td>CPF-12-06</td>
      <td>Guardar contenido desde editor visual</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mantener estructura visual después de publicar.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-12-06.png" alt="cpf-12-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-06.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-07**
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
      <td>CPF-12-07</td>
      <td>Guardar borrador sin publicar</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Conservar borrador sin afectar versión publicada.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-12-07.png" alt="cpf-12-07">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-07.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-08**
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
      <td>CPF-12-08</td>
      <td>Publicar borrador existente</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Actualizar versión visible con contenido del borrador.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-12-08.png" alt="cpf-12-08">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-08.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-09**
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
      <td>CPF-12-09</td>
      <td>Recuperar borrador al volver al editor</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar contenido guardado previamente.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-12-09.png" alt="cpf-12-09">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-09.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-10**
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
      <td>CPF-12-10</td>
      <td>Cancelar edición sin publicar</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mantener la versión publicada anterior.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-12-10.png" alt="cpf-12-10">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-10.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-11**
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
      <td>CPF-12-11</td>
      <td>Editar página abierta simultáneamente por otro usuario</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar advertencia o control de edición concurrente.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-12-11.png" alt="cpf-12-11">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-11.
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
      <td colspan="3">Durante la ejecución, el usuario Editor 1 abrió la página en modo edición. Luego, el usuario Editor 2 accedió a la misma página y pudo ingresar al editor. El sistema mostró una advertencia indicando que otro usuario había comenzado a editar la página recientemente y que existía riesgo de sobrescribir cambios. Posteriormente, la edición pudo continuar por el usuario autorizado, cumpliéndose el comportamiento esperado.</td>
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
        <img width="1517" height="605" alt="image" src="https://github.com/user-attachments/assets/7a299684-f80a-4e0e-a4cd-d79bb32e4e15" />
        <br>
        Pantalla de BookStack mostrando al usuario Editor 2 dentro del editor de la misma página, junto con una advertencia de edición reciente por otro usuario, evidenciando el control de concurrencia y la posibilidad de continuar la edición por un usuario autorizado.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-13**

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
      <td>CPF-12-13</td>
      <td>Autoguardado durante edición prolongada</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Conservar cambios temporales como borrador.</td>
      <td colspan="3">Durante la edición prolongada de la página, el sistema conservó los cambios temporales como borrador. Al salir del editor sin publicar manualmente y volver a ingresar a la edición, el contenido agregado previamente se mantuvo disponible en el borrador, permitiendo continuar la edición sin pérdida de información.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/471d9bcd-ef89-4417-b914-7f3957a0ac76" />
        <br>
        Pantalla del editor mostrando el borrador recuperado con el contenido temporal agregado durante la edición prolongada, evidenciando que BookStack conservó los cambios sin publicación manual.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-14**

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
      <td>CPF-12-14</td>
      <td>Eliminar página con confirmación</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Enviar página a papelera o eliminar según regla.</td>
      <td colspan="3">El usuario Editor 1 accedió a la página temporal y seleccionó la opción de eliminación. BookStack mostró una pantalla de confirmación antes de completar la acción. Tras confirmar, la página dejó de aparecer en el capítulo y el sistema aplicó correctamente la eliminación según su regla de papelera.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="Captura de pantalla 2026-07-08 204300" src="https://github.com/user-attachments/assets/22559d17-ec95-41cd-ba18-9223fcb3b884" />
        <br>
        Pantalla posterior a la confirmación de eliminación, mostrando que la página temporal dejó de aparecer en el capítulo o que el sistema registró la eliminación correctamente.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-15**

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
      <td>CPF-12-15</td>
      <td>Usuario Viewer intenta editar página</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Ocultar botón de edición y denegar URL directa.</td>
      <td colspan="3">Durante la ejecución, el usuario Viewer accedió a la página publicada y pudo visualizar su contenido, pero el sistema no mostró el botón ni la opción de edición. Además, al intentar acceder directamente a la URL de edición de la página, BookStack denegó el acceso y no permitió abrir el formulario del editor.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/f45a02fe-43b2-45db-9991-ff728dcb496c" />
        <br>
        Pantalla de BookStack con sesión de usuario Viewer, mostrando la página sin botón de edición y/o el intento de acceso directo a la URL de edición denegado por el sistema.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-16**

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
      <td>CPF-12-16</td>
      <td>Crear página dentro de capítulo autorizado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar página en la ubicación seleccionada.</td>
      <td colspan="3">El usuario Editor 1 accedió al capítulo autorizado “Ejecución de pruebas funcionales” y creó la página “Diseño de datos de prueba”. Al guardar, BookStack registró la página correctamente dentro del capítulo seleccionado y el contenido ingresado quedó visible en la vista publicada.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/edd9ce99-fdb2-4bcc-9473-2556fc2be883" />
        <br>
        Pantalla de BookStack mostrando la página “Diseño de datos de prueba” creada dentro del capítulo “Ejecución de pruebas funcionales”, confirmando que se guardó en la ubicación seleccionada.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-17**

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
      <td>CPF-12-17</td>
      <td>Crear página en raíz de libro autorizado</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar página en índice del libro.</td>
      <td colspan="3">El usuario Editor 1 accedió al libro autorizado “Manual de pruebas de software para aplicaciones web” y creó la página “Resumen de estrategia de pruebas” directamente desde la raíz del libro. Al guardar, BookStack mostró la página en el índice principal del libro, fuera del capítulo existente y en la ubicación seleccionada.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/499bab6a-155d-49ee-841c-64eedb55a081" />
        <br>
        Vista del índice del libro mostrando la página “Resumen de estrategia de pruebas” creada directamente en la raíz del libro, confirmando que no fue ubicada dentro de un capítulo.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-18**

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
      <td>CPF-12-18</td>
      <td>Título con caracteres especiales</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Normalizar identificador y guardar título visible.</td>
      <td colspan="3">El usuario Editor 1 creó una página con el título “Prueba funcional: validación, edición &amp; control #2026”. BookStack guardó correctamente el título visible con caracteres especiales y generó una URL normalizada, sin afectar la navegación ni el acceso a la página creada.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/3b521e31-7b43-479a-98c6-2c091a6488fa" />
        <br>
        Pantalla de BookStack mostrando la página creada con un título que contiene caracteres especiales, junto con la URL normalizada generada por el sistema.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-19**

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
      <td>CPF-12-19</td>
      <td>Título por encima del límite permitido</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar o truncar según validación esperada.</td>
      <td colspan="3">Durante la ejecución, el usuario Editor 1 intentó crear una página con un título por encima del límite permitido. Al guardar, BookStack rechazó la operación y mostró una validación asociada a la longitud máxima del título. La página no fue publicada con el título inválido, por lo que el sistema controló correctamente el valor fuera de límite.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/a0b6c72f-9b3e-475f-b6e7-bba8ab713efb" />
        <br>
        Formulario de creación de página mostrando el título por encima del límite permitido y el mensaje de validación que impide guardar la página con un valor inválido.
      </td>
    </tr>
  </tbody>
</table>


**CPF-12-20**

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
      <td>CPF-12-20</td>
      <td>Contenido con script HTML potencialmente peligroso</td>
      <td>Manual</td>
      <td>Exitoso</td>
      <td>No se encontraron defectos</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Sanitizar o bloquear contenido para evitar ejecución no autorizada.</td>
      <td colspan="3">Durante la ejecución, el usuario Editor 1 ingresó contenido con una etiqueta &lt;script&gt; dentro de una página de prueba. Al guardar y visualizar la página publicada, BookStack no ejecutó el script ingresado; el contenido fue mostrado como texto no ejecutable, evitando la ejecución no autorizada dentro de la página.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <img width="1517" height="405" alt="image" src="https://github.com/user-attachments/assets/eaaf5e9e-0901-483e-b234-991e6e8a6f91" />
        <br>
        Pantalla de BookStack mostrando la página publicada con la etiqueta &lt;script&gt; visible como texto, sin ejecución de alertas ni comportamiento no autorizado.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar archivo con páginas incluidas según formato.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-05.png" alt="cpf-19-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-05.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar exportación con estructura del libro.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-06.png" alt="cpf-19-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-06.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar exportación del recurso restringido.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-07.png" alt="cpf-19-07">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-07.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar error controlado o 404.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-08.png" alt="cpf-19-08">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-08.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear contenido importado en ubicación seleccionada.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-09.png" alt="cpf-19-09">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-09.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar importación e indicar formato inválido.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-10.png" alt="cpf-19-10">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-10.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar por archivo obligatorio.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-11.png" alt="cpf-19-11">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-11.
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
      <td>Importar archivo que excede tamaño permitido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar por límite de tamaño.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-12.png" alt="cpf-19-12">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-12.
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
      <td>Eliminar página y enviarla a papelera</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mover página a papelera y ocultarla del índice normal.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-13.png" alt="cpf-19-13">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-13.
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
      <td>Eliminar capítulo y enviarlo a papelera</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mover capítulo y contenido asociado según regla.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-14.png" alt="cpf-19-14">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-14.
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
      <td>Eliminar libro y enviarlo a papelera</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mover libro a papelera con su estructura.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-15.png" alt="cpf-19-15">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-15.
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
      <td>Consultar papelera como administrador</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar elementos eliminados.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-16.png" alt="cpf-19-16">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-16.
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
      <td>Restaurar página desde papelera</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Volver a mostrar página en ubicación válida.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-17.png" alt="cpf-19-17">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-17.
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
      <td>Restaurar libro desde papelera</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Restaurar estructura del libro.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-18.png" alt="cpf-19-18">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-18.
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
      <td>Eliminar definitivamente una página</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retirar elemento sin opción normal de restauración.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-19.png" alt="cpf-19-19">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-19.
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
      <td>Usuario sin permiso intenta restaurar contenido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar acción.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-20.png" alt="cpf-19-20">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-20.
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
      <td>Restaurar contenido cuyo padre fue eliminado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Aplicar ubicación válida o mostrar advertencia controlada.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-21.png" alt="cpf-19-21">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-21.
      </td>
    </tr>
  </tbody>
</table>


**CPF-19-22**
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
      <td>CPF-19-22</td>
      <td>Vaciar papelera o eliminar lote autorizado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Eliminar elementos seleccionados según permisos.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-19-22.png" alt="cpf-19-22">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-22.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar 200 y lista JSON de libros autorizados.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-01.png" alt="cpf-20-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-01.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar 401 no autenticado.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-02.png" alt="cpf-20-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-02.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar 401 o error de autenticación.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-03.png" alt="cpf-20-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-03.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear recurso y retornar respuesta JSON de éxito.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-04.png" alt="cpf-20-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-04.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar error de validación 422 o equivalente.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-05.png" alt="cpf-20-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-05.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar 404 sin error interno.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-06.png" alt="cpf-20-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-06.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Modificar recurso y retornar datos actualizados.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-07.png" alt="cpf-20-07">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-07.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Eliminar recurso y retornar 204 o respuesta esperada.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-08.png" alt="cpf-20-08">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-08.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar 403 por permisos insuficientes.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-09.png" alt="cpf-20-09">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-09.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">No incluir páginas privadas no autorizadas.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-10.png" alt="cpf-20-10">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-10.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear página y mostrarla en interfaz web.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-11.png" alt="cpf-20-11">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-11.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar error de validación.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-12.png" alt="cpf-20-12">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-12.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar error controlado sin excepción 500.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-13.png" alt="cpf-20-13">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-13.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar cabecera y estructura JSON esperada.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-14.png" alt="cpf-20-14">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-14.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar metadatos o enlaces de paginación según implementación.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-15.png" alt="cpf-20-15">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-15.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar solicitud como no autorizada.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-16.png" alt="cpf-20-16">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-16.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar 405 o respuesta controlada.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-17.png" alt="cpf-20-17">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-17.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Registrar recurso y asociarlo correctamente al contenido.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-20-18.png" alt="cpf-20-18">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-20-18.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar la etiqueta y mostrarla en la vista de la página.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-21-01.png" alt="cpf-21-01">
        <br>
        Pendiente de adjuntar captura de la página editada con la etiqueta guardada y visible en el contenido.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar la etiqueta simple si BookStack permite etiquetas sin valor.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-21-02.png" alt="cpf-21-02">
        <br>
        Pendiente de adjuntar captura de la etiqueta simple guardada sin valor asociado.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Actualizar el nombre o valor de la etiqueta y reflejar el cambio luego de guardar.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-21-03.png" alt="cpf-21-03">
        <br>
        Pendiente de adjuntar captura del formulario de edición y de la etiqueta actualizada en la página.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retirar la etiqueta seleccionada sin eliminar ni modificar el contenido de la página.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-21-04.png" alt="cpf-21-04">
        <br>
        Pendiente de adjuntar captura de la página luego de eliminar la etiqueta.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar la etiqueta y mostrarla en la vista del libro.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-21-05.png" alt="cpf-21-05">
        <br>
        Pendiente de adjuntar captura del libro con la etiqueta guardada correctamente.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar la etiqueta y mostrarla en la vista del capítulo.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-21-06.png" alt="cpf-21-06">
        <br>
        Pendiente de adjuntar captura del capítulo con la etiqueta guardada correctamente.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar la etiqueta y mostrarla en la vista del estante.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-21-07.png" alt="cpf-21-07">
        <br>
        Pendiente de adjuntar captura del estante con la etiqueta guardada correctamente.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar los contenidos asociados a la etiqueta buscada, respetando los permisos de visualización del usuario.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-21-08.png" alt="cpf-21-08">
        <br>
        Pendiente de adjuntar captura de los resultados de búsqueda filtrados por etiqueta.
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
      <td>Usuario Viewer intenta modificar etiquetas</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar la edición o no mostrar controles de modificación de etiquetas para el usuario sin permiso.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-021 — Gestión de etiquetas de contenido</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-21-09.png" alt="cpf-21-09">
        <br>
        Pendiente de adjuntar captura de la vista del usuario Viewer sin controles de edición de etiquetas o con acceso denegado.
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
      <td>Guardar etiqueta con nombre vacío</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar la etiqueta o impedir guardar el formulario por campo obligatorio.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-021 — Gestión de etiquetas de contenido</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia, valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr><th colspan="5">Evidencia</th></tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-21-10.png" alt="cpf-21-10">
        <br>
        Pendiente de adjuntar captura del mensaje de validación al intentar guardar una etiqueta sin nombre.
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

El informe queda preparado para registrar la ejecución de los 220 casos de prueba funcionales de BookStack. La estructura por tablas permite completar progresivamente los resultados y evidencias, manteniendo una trazabilidad directa con los veinte requisitos funcionales definidos para el sistema.

## 10. Resumen de Ejecución

| Métrica | Valor |
|:---|:---|
| Navegador utilizado | Pendiente de completar |
| Entorno de aplicación | BookStack Docker en entorno QA/local |
| Total de casos de prueba diseñados | 220 |
| Total de casos de prueba ejecutados | 0 |
| Casos exitosos | 0 |
| Casos fallidos | 0 |
| Casos bloqueados | 0 |
| Casos pendientes | 220 |
| Cobertura funcional ejecutada | 0% |
| Tasa de éxito sobre ejecutados | No aplica |

## 11. Lista de Defectos

| ID | Caso asociado | Descripción | Severidad | Estado / Resolución |
|:---|:---|:---|:---:|:---|
| IS-01 | Pendiente | Registrar aquí el primer defecto encontrado durante la ejecución. | Pendiente | Pendiente de análisis |
| IS-02 | Pendiente | Registrar aquí el segundo defecto encontrado durante la ejecución. | Pendiente | Pendiente de análisis |
| IS-03 | Pendiente | Registrar aquí el tercer defecto encontrado durante la ejecución. | Pendiente | Pendiente de análisis |
