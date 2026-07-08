# Informe de Casos de Prueba Funcionales del Sistema BookStack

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

El documento se encuentra preparado para registrar los resultados de los **220 casos de prueba funcionales** asociados a los requisitos RF-001 al RF-020. Cada caso incluye campos para descripción, tipo de prueba, estado, defectos, resultado esperado, resultado obtenido, requisito vinculado, técnica aplicada y evidencia.

Inicialmente los casos se encuentran marcados como **Pendiente**, con texto base para ser reemplazado luego de la ejecución manual y la incorporación de capturas. En el bloque de usuarios se considera que el alta principal se realiza desde administración y que el campo **External Authentication ID** solo se completa cuando se usa SAML2, OIDC o LDAP.

## 2. Propósito

Este documento sirve como plantilla de informe para:

- Registrar la ejecución de los casos de prueba funcionales diseñados para BookStack.
- Documentar el resultado obtenido en cada caso.
- Adjuntar evidencia visual o enlaces de respaldo.
- Identificar defectos encontrados durante la ejecución.
- Mantener trazabilidad entre requisitos funcionales, técnicas de prueba y resultados.

## 3. Alcance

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
- Comentarios, favoritos, etiquetas y seguimiento.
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

> Nota: todos los casos están preparados con estado **Pendiente** para que el equipo reemplace el resultado obtenido, el estado, los defectos y la evidencia luego de ejecutar cada prueba.

### 1. Autenticación, sesión y recuperación de contraseña (RF-001)

**CPF-01-01**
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
      <td>CPF-01-01</td>
      <td>Login con credenciales válidas de administrador</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Redirigir al panel principal y mostrar sesión iniciada.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-01-01.png" alt="cpf-01-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-01-01.
      </td>
    </tr>
  </tbody>
</table>


**CPF-01-02**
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
      <td>CPF-01-02</td>
      <td>Login con correo vacío y contraseña válida</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar el envío e indicar que el correo es obligatorio.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-01-02.png" alt="cpf-01-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-01-02.
      </td>
    </tr>
  </tbody>
</table>


**CPF-01-03**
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
      <td>CPF-01-03</td>
      <td>Login con correo válido y contraseña vacía</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar el envío e indicar que la contraseña es obligatoria.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-01-03.png" alt="cpf-01-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-01-03.
      </td>
    </tr>
  </tbody>
</table>


**CPF-01-04**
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
      <td>CPF-01-04</td>
      <td>Login con correo no registrado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar error de credenciales inválidas sin iniciar sesión.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-01-04.png" alt="cpf-01-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-01-04.
      </td>
    </tr>
  </tbody>
</table>


**CPF-01-05**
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
      <td>CPF-01-05</td>
      <td>Login con contraseña incorrecta</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar error de credenciales inválidas sin iniciar sesión.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-01-05.png" alt="cpf-01-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-01-05.
      </td>
    </tr>
  </tbody>
</table>


**CPF-01-06**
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
      <td>CPF-01-06</td>
      <td>Login con formato de correo inválido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar el valor por formato incorrecto.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-01-06.png" alt="cpf-01-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-01-06.
      </td>
    </tr>
  </tbody>
</table>


**CPF-01-07**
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
      <td>CPF-01-07</td>
      <td>Cierre de sesión desde cuenta autenticada</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Finalizar sesión y redirigir a la pantalla pública o login.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-01-07.png" alt="cpf-01-07">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-01-07.
      </td>
    </tr>
  </tbody>
</table>


**CPF-01-08**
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
      <td>CPF-01-08</td>
      <td>Acceso directo a ruta protegida sin sesión</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Redirigir al login o mostrar acceso no autorizado.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-01-08.png" alt="cpf-01-08">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-01-08.
      </td>
    </tr>
  </tbody>
</table>


**CPF-01-09**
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
      <td>CPF-01-09</td>
      <td>Login marcando opción de recordar sesión</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mantener la sesión según la configuración del sistema.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-01-09.png" alt="cpf-01-09">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-01-09.
      </td>
    </tr>
  </tbody>
</table>


**CPF-01-10**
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
      <td>CPF-01-10</td>
      <td>Solicitud de recuperación con correo registrado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Aceptar la solicitud y mostrar mensaje de envío de instrucciones.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-01-10.png" alt="cpf-01-10">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-01-10.
      </td>
    </tr>
  </tbody>
</table>


**CPF-01-11**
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
      <td>CPF-01-11</td>
      <td>Solicitud de recuperación con correo inválido o vacío</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar la solicitud e indicar validación correspondiente.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-01-11.png" alt="cpf-01-11">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-01-11.
      </td>
    </tr>
  </tbody>
</table>


**CPF-01-12**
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
      <td>CPF-01-12</td>
      <td>Restablecimiento con token inválido o vencido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Impedir el cambio de contraseña y mostrar error controlado.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-01-12.png" alt="cpf-01-12">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-01-12.
      </td>
    </tr>
  </tbody>
</table>


### 2. Alta de usuarios, invitaciones y confirmación de acceso (RF-002)

> Nota: en el entorno evaluado no se asume registro público libre desde la pantalla de login. Los casos se enfocan en alta de usuarios por administrador, invitaciones y confirmación de acceso cuando la configuración lo permita.

**CPF-02-01**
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
      <td>CPF-02-01</td>
      <td>Alta de usuario por administrador con datos válidos</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear el usuario desde el panel administrativo y permitir acceso según el rol asignado.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-02-01.png" alt="cpf-02-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-02-01.
      </td>
    </tr>
  </tbody>
</table>


**CPF-02-02**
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
      <td>CPF-02-02</td>
      <td>Alta administrativa con nombre vacío</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar la creación indicando campo obligatorio.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-02-02.png" alt="cpf-02-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-02-02.
      </td>
    </tr>
  </tbody>
</table>


**CPF-02-03**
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
      <td>CPF-02-03</td>
      <td>Alta administrativa con correo duplicado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Impedir la creación e indicar que el correo ya está registrado.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-02-03.png" alt="cpf-02-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-02-03.
      </td>
    </tr>
  </tbody>
</table>


**CPF-02-04**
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
      <td>CPF-02-04</td>
      <td>Alta administrativa con formato de correo inválido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar el formulario por formato incorrecto.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-02-04.png" alt="cpf-02-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-02-04.
      </td>
    </tr>
  </tbody>
</table>


**CPF-02-05**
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
      <td>CPF-02-05</td>
      <td>Alta administrativa con contraseña inválida o incompleta</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Impedir la creación e indicar error de contraseña o campo obligatorio.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-02-05.png" alt="cpf-02-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-02-05.
      </td>
    </tr>
  </tbody>
</table>


**CPF-02-06**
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
      <td>CPF-02-06</td>
      <td>Uso de invitación válida para completar acceso</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir completar el acceso del usuario asociado a la invitación.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-02-06.png" alt="cpf-02-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-02-06.
      </td>
    </tr>
  </tbody>
</table>


**CPF-02-07**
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
      <td>CPF-02-07</td>
      <td>Uso de invitación vencida o inválida</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Bloquear el alta y mostrar mensaje de enlace inválido o vencido.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-02-07.png" alt="cpf-02-07">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-02-07.
      </td>
    </tr>
  </tbody>
</table>


**CPF-02-08**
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
      <td>CPF-02-08</td>
      <td>Verificación de ausencia de registro público libre cuando está deshabilitado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">No mostrar opción de registro libre desde login o impedir la creación pública de cuentas.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-02-08.png" alt="cpf-02-08">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-02-08.
      </td>
    </tr>
  </tbody>
</table>


### 3. Autenticación multifactor MFA (RF-003)

**CPF-03-01**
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
      <td>CPF-03-01</td>
      <td>Activar MFA con código de verificación válido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">MFA queda activado para la cuenta.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-03-01.png" alt="cpf-03-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-03-01.
      </td>
    </tr>
  </tbody>
</table>


**CPF-03-02**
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
      <td>CPF-03-02</td>
      <td>Activar MFA con código inválido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar activación y mantener MFA desactivado.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-03-02.png" alt="cpf-03-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-03-02.
      </td>
    </tr>
  </tbody>
</table>


**CPF-03-03**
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
      <td>CPF-03-03</td>
      <td>Login de usuario con MFA activo</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Solicitar código adicional luego de credenciales válidas.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-03-03.png" alt="cpf-03-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-03-03.
      </td>
    </tr>
  </tbody>
</table>


**CPF-03-04**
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
      <td>CPF-03-04</td>
      <td>Completar login MFA con código válido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir acceso al sistema.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-03-04.png" alt="cpf-03-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-03-04.
      </td>
    </tr>
  </tbody>
</table>


**CPF-03-05**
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
      <td>CPF-03-05</td>
      <td>Completar login MFA con código incorrecto</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mantener acceso bloqueado y mostrar error.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-03-05.png" alt="cpf-03-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-03-05.
      </td>
    </tr>
  </tbody>
</table>


**CPF-03-06**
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
      <td>CPF-03-06</td>
      <td>Usar código de recuperación válido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir acceso y marcar el código como consumido.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-03-06.png" alt="cpf-03-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-03-06.
      </td>
    </tr>
  </tbody>
</table>


**CPF-03-07**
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
      <td>CPF-03-07</td>
      <td>Reutilizar código de recuperación ya usado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar acceso por código no válido.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-03-07.png" alt="cpf-03-07">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-03-07.
      </td>
    </tr>
  </tbody>
</table>


**CPF-03-08**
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
      <td>CPF-03-08</td>
      <td>Desactivar MFA con autorización válida</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">MFA queda deshabilitado y no se solicita en el siguiente login.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-03-08.png" alt="cpf-03-08">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-03-08.
      </td>
    </tr>
  </tbody>
</table>


### 4. Cuenta personal y preferencias del usuario (RF-004)

**CPF-04-01**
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
      <td>CPF-04-01</td>
      <td>Actualizar nombre de perfil con dato válido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar el cambio y mostrar el nuevo nombre en la cuenta.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-04-01.png" alt="cpf-04-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-04-01.
      </td>
    </tr>
  </tbody>
</table>


**CPF-04-02**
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
      <td>CPF-04-02</td>
      <td>Actualizar perfil con correo inválido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar el cambio por formato de correo incorrecto.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-04-02.png" alt="cpf-04-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-04-02.
      </td>
    </tr>
  </tbody>
</table>


**CPF-04-03**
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
      <td>CPF-04-03</td>
      <td>Cambiar contraseña con contraseña actual y confirmación válidas</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Actualizar la contraseña y permitir login con la nueva clave.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-04-03.png" alt="cpf-04-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-04-03.
      </td>
    </tr>
  </tbody>
</table>


**CPF-04-04**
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
      <td>CPF-04-04</td>
      <td>Cambiar contraseña con confirmación diferente</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar la actualización e indicar que no coincide.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-04-04.png" alt="cpf-04-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-04-04.
      </td>
    </tr>
  </tbody>
</table>


### 5. Administración de usuarios (RF-005)

> Nota: el campo **External Authentication ID** solo aplica cuando se utiliza SAML2, OIDC o LDAP. Si el sistema usa autenticación predeterminada por correo, el campo puede quedar vacío.


**CPF-05-01**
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
      <td>CPF-05-01</td>
      <td>Listar usuarios desde panel de administración</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar usuarios registrados y opciones administrativas.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-05-01.png" alt="cpf-05-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-05-01.
      </td>
    </tr>
  </tbody>
</table>


**CPF-05-02**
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
      <td>CPF-05-02</td>
      <td>Crear usuario con rol Administrador y External Authentication ID vacío</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear usuario administrador y permitir dejar vacío el External Authentication ID cuando se usa autenticación por correo.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-05-02.png" alt="cpf-05-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-05-02.
      </td>
    </tr>
  </tbody>
</table>


**CPF-05-03**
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
      <td>CPF-05-03</td>
      <td>Crear usuario con rol Editor y External Authentication ID vacío</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear usuario editor y permitir acciones de creación/edición según los permisos asignados.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-05-03.png" alt="cpf-05-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-05-03.
      </td>
    </tr>
  </tbody>
</table>


**CPF-05-04**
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
      <td>CPF-05-04</td>
      <td>Crear usuario con rol Viewer y External Authentication ID vacío</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear usuario viewer y limitarlo a consulta según los permisos asignados.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-05-04.png" alt="cpf-05-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-05-04.
      </td>
    </tr>
  </tbody>
</table>


**CPF-05-05**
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
      <td>CPF-05-05</td>
      <td>Crear usuario con External Authentication ID informado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar el usuario con identificador externo para vinculación SAML2, OIDC o LDAP cuando el entorno lo utilice.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-05-05.png" alt="cpf-05-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-05-05.
      </td>
    </tr>
  </tbody>
</table>


**CPF-05-06**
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
      <td>CPF-05-06</td>
      <td>Crear usuario con nombre vacío</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar creación por campo obligatorio.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-05-06.png" alt="cpf-05-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-05-06.
      </td>
    </tr>
  </tbody>
</table>


**CPF-05-07**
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
      <td>CPF-05-07</td>
      <td>Crear usuario con correo inválido o duplicado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar creación por formato incorrecto o por duplicidad de cuenta.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-05-07.png" alt="cpf-05-07">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-05-07.
      </td>
    </tr>
  </tbody>
</table>


**CPF-05-08**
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
      <td>CPF-05-08</td>
      <td>Editar nombre, correo, rol y External Authentication ID de usuario existente</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar cambios y reflejar rol y vinculación externa cuando corresponda.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-05-08.png" alt="cpf-05-08">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-05-08.
      </td>
    </tr>
  </tbody>
</table>


**CPF-05-09**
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
      <td>CPF-05-09</td>
      <td>Intentar eliminar el último administrador</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Bloquear la acción para evitar dejar el sistema sin administrador.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-05-09.png" alt="cpf-05-09">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-05-09.
      </td>
    </tr>
  </tbody>
</table>


**CPF-05-10**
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
      <td>CPF-05-10</td>
      <td>Buscar usuario por nombre o correo</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Filtrar resultados coincidentes correctamente.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-05-10.png" alt="cpf-05-10">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-05-10.
      </td>
    </tr>
  </tbody>
</table>


### 6. Tokens API de usuario (RF-006)

**CPF-06-01**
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
      <td>CPF-06-01</td>
      <td>Crear token API con nombre válido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar token y mostrarlo una sola vez.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y transición de estados</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-06-01.png" alt="cpf-06-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-06-01.
      </td>
    </tr>
  </tbody>
</table>


**CPF-06-02**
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
      <td>CPF-06-02</td>
      <td>Crear token API con nombre vacío</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar creación por campo obligatorio.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y transición de estados</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-06-02.png" alt="cpf-06-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-06-02.
      </td>
    </tr>
  </tbody>
</table>


**CPF-06-03**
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
      <td>CPF-06-03</td>
      <td>Consultar lista de tokens existentes</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar tokens registrados sin exponer secreto completo.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y transición de estados</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-06-03.png" alt="cpf-06-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-06-03.
      </td>
    </tr>
  </tbody>
</table>


**CPF-06-04**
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
      <td>CPF-06-04</td>
      <td>Revocar token activo y usarlo luego en API</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Revocar token y rechazar solicitudes posteriores.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-006 — Tokens API de usuario</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y transición de estados</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-06-04.png" alt="cpf-06-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-06-04.
      </td>
    </tr>
  </tbody>
</table>


### 7. Roles y permisos globales (RF-007)

**CPF-07-01**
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
      <td>CPF-07-01</td>
      <td>Crear rol personalizado con permisos de lectura</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear rol y mostrarlo en la lista.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-07-01.png" alt="cpf-07-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-07-01.
      </td>
    </tr>
  </tbody>
</table>


**CPF-07-02**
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
      <td>CPF-07-02</td>
      <td>Crear rol con nombre vacío</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar el formulario por campo obligatorio.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-07-02.png" alt="cpf-07-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-07-02.
      </td>
    </tr>
  </tbody>
</table>


**CPF-07-03**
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
      <td>CPF-07-03</td>
      <td>Crear rol con nombre duplicado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Impedir duplicidad de rol.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-07-03.png" alt="cpf-07-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-07-03.
      </td>
    </tr>
  </tbody>
</table>


**CPF-07-04**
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
      <td>CPF-07-04</td>
      <td>Editar permisos de un rol existente</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar cambios y aplicar permisos actualizados.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-07-04.png" alt="cpf-07-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-07-04.
      </td>
    </tr>
  </tbody>
</table>


**CPF-07-05**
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
      <td>CPF-07-05</td>
      <td>Eliminar rol personalizado sin usuarios asociados</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Eliminar rol correctamente.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-07-05.png" alt="cpf-07-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-07-05.
      </td>
    </tr>
  </tbody>
</table>


**CPF-07-06**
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
      <td>CPF-07-06</td>
      <td>Intentar eliminar rol crítico del sistema</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Bloquear eliminación o mostrar advertencia.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-07-06.png" alt="cpf-07-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-07-06.
      </td>
    </tr>
  </tbody>
</table>


**CPF-07-07**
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
      <td>CPF-07-07</td>
      <td>Asignar permiso global de creación de contenido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir al usuario crear contenido autorizado.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-07-07.png" alt="cpf-07-07">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-07-07.
      </td>
    </tr>
  </tbody>
</table>


**CPF-07-08**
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
      <td>CPF-07-08</td>
      <td>Usuario Viewer intenta acceder a Settings</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar acceso al panel administrativo.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-07-08.png" alt="cpf-07-08">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-07-08.
      </td>
    </tr>
  </tbody>
</table>


**CPF-07-09**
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
      <td>CPF-07-09</td>
      <td>Usuario Editor accede a funciones de edición permitidas</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar opciones de edición en contenido autorizado.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-07-09.png" alt="cpf-07-09">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-07-09.
      </td>
    </tr>
  </tbody>
</table>


**CPF-07-10**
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
      <td>CPF-07-10</td>
      <td>Usuario sin permiso accede directo a ruta restringida</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar 403 o redirigir con acceso denegado.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-007 — Roles y permisos globales</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-07-10.png" alt="cpf-07-10">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-07-10.
      </td>
    </tr>
  </tbody>
</table>


### 8. Permisos sobre contenido (RF-008)

**CPF-08-01**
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
      <td>CPF-08-01</td>
      <td>Contenido público visible para usuario autorizado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar contenido en listado y vista detalle.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-008 — Permisos sobre contenido</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-08-01.png" alt="cpf-08-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-08-01.
      </td>
    </tr>
  </tbody>
</table>


**CPF-08-02**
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
      <td>CPF-08-02</td>
      <td>Contenido privado oculto para usuario sin permiso</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">No mostrar contenido en listados ni búsqueda.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-008 — Permisos sobre contenido</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-08-02.png" alt="cpf-08-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-08-02.
      </td>
    </tr>
  </tbody>
</table>


**CPF-08-03**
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
      <td>CPF-08-03</td>
      <td>Acceso directo por URL a contenido restringido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar acceso con 403 o mensaje equivalente.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-008 — Permisos sobre contenido</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-08-03.png" alt="cpf-08-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-08-03.
      </td>
    </tr>
  </tbody>
</table>


**CPF-08-04**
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
      <td>CPF-08-04</td>
      <td>Permiso heredado desde libro hacia capítulo</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Aplicar la misma restricción en el capítulo.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-008 — Permisos sobre contenido</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-08-04.png" alt="cpf-08-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-08-04.
      </td>
    </tr>
  </tbody>
</table>


**CPF-08-05**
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
      <td>CPF-08-05</td>
      <td>Permiso específico de capítulo sobrescribe herencia</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Aplicar permiso directo sobre el heredado.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-008 — Permisos sobre contenido</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-08-05.png" alt="cpf-08-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-08-05.
      </td>
    </tr>
  </tbody>
</table>


**CPF-08-06**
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
      <td>CPF-08-06</td>
      <td>Página con permiso directo de solo lectura</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir ver pero ocultar edición.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-008 — Permisos sobre contenido</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-08-06.png" alt="cpf-08-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-08-06.
      </td>
    </tr>
  </tbody>
</table>


**CPF-08-07**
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
      <td>CPF-08-07</td>
      <td>Editor intenta editar página con permiso denegado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Bloquear edición y acceso directo al formulario.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-008 — Permisos sobre contenido</td>
      <td>Negativa</td>
      <td colspan="2">Tabla de decisión</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-08-07.png" alt="cpf-08-07">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-08-07.
      </td>
    </tr>
  </tbody>
</table>


**CPF-08-08**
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
      <td>CPF-08-08</td>
      <td>Administrador accede a contenido restringido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir acceso completo por privilegio administrativo.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-008 — Permisos sobre contenido</td>
      <td>Positiva</td>
      <td colspan="2">Tabla de decisión</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-08-08.png" alt="cpf-08-08">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-08-08.
      </td>
    </tr>
  </tbody>
</table>


### 9. Gestión de estantes (RF-009)

**CPF-09-01**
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
      <td>CPF-09-01</td>
      <td>Crear estante con nombre y descripción válidos</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear estante y mostrarlo en el listado.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-009 — Gestión de estantes</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, partición de equivalencia y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-09-01.png" alt="cpf-09-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-09-01.
      </td>
    </tr>
  </tbody>
</table>


**CPF-09-02**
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
      <td>CPF-09-02</td>
      <td>Crear estante con nombre vacío</td>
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
      <td colspan="2">RF-009 — Gestión de estantes</td>
      <td>Negativa</td>
      <td colspan="2">Casos de uso, partición de equivalencia y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-09-02.png" alt="cpf-09-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-09-02.
      </td>
    </tr>
  </tbody>
</table>


**CPF-09-03**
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
      <td>CPF-09-03</td>
      <td>Crear estante con nombre largo dentro del límite</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Aceptar y guardar el estante.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-009 — Gestión de estantes</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, partición de equivalencia y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-09-03.png" alt="cpf-09-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-09-03.
      </td>
    </tr>
  </tbody>
</table>


**CPF-09-04**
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
      <td>CPF-09-04</td>
      <td>Editar descripción e imagen del estante</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar cambios y mostrarlos en detalle.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-009 — Gestión de estantes</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, partición de equivalencia y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-09-04.png" alt="cpf-09-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-09-04.
      </td>
    </tr>
  </tbody>
</table>


**CPF-09-05**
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
      <td>CPF-09-05</td>
      <td>Asociar libro existente al estante</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar libro dentro del estante.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-009 — Gestión de estantes</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, partición de equivalencia y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-09-05.png" alt="cpf-09-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-09-05.
      </td>
    </tr>
  </tbody>
</table>


**CPF-09-06**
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
      <td>CPF-09-06</td>
      <td>Quitar libro asociado del estante</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retirar relación sin eliminar el libro.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-009 — Gestión de estantes</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, partición de equivalencia y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-09-06.png" alt="cpf-09-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-09-06.
      </td>
    </tr>
  </tbody>
</table>


**CPF-09-07**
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
      <td>CPF-09-07</td>
      <td>Reordenar libros dentro del estante</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Persistir el nuevo orden.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-009 — Gestión de estantes</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, partición de equivalencia y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-09-07.png" alt="cpf-09-07">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-09-07.
      </td>
    </tr>
  </tbody>
</table>


**CPF-09-08**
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
      <td>CPF-09-08</td>
      <td>Eliminar estante con confirmación</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Eliminar estante sin borrar indebidamente libros asociados.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-009 — Gestión de estantes</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, partición de equivalencia y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-09-08.png" alt="cpf-09-08">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-09-08.
      </td>
    </tr>
  </tbody>
</table>


**CPF-09-09**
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
      <td>CPF-09-09</td>
      <td>Usuario Viewer intenta editar estante</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Ocultar o denegar acciones de edición.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-009 — Gestión de estantes</td>
      <td>Negativa</td>
      <td colspan="2">Casos de uso, partición de equivalencia y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-09-09.png" alt="cpf-09-09">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-09-09.
      </td>
    </tr>
  </tbody>
</table>


**CPF-09-10**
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
      <td>CPF-09-10</td>
      <td>Acceso directo a edición de estante sin permiso</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retornar 403 o acceso denegado.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-009 — Gestión de estantes</td>
      <td>Negativa</td>
      <td colspan="2">Casos de uso, partición de equivalencia y valores límite</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-09-10.png" alt="cpf-09-10">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-09-10.
      </td>
    </tr>
  </tbody>
</table>


### 10. Gestión de libros (RF-010)

**CPF-10-01**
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
      <td>CPF-10-01</td>
      <td>Crear libro con título y descripción válidos</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear libro y mostrarlo en Books.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010 — Gestión de libros</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-10-01.png" alt="cpf-10-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-10-01.
      </td>
    </tr>
  </tbody>
</table>


**CPF-10-02**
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
      <td>CPF-10-02</td>
      <td>Crear libro con título vacío</td>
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
      <td colspan="2">RF-010 — Gestión de libros</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-10-02.png" alt="cpf-10-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-10-02.
      </td>
    </tr>
  </tbody>
</table>


**CPF-10-03**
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
      <td>CPF-10-03</td>
      <td>Crear libro con título en límite máximo permitido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Aceptar el valor si cumple el límite.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010 — Gestión de libros</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-10-03.png" alt="cpf-10-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-10-03.
      </td>
    </tr>
  </tbody>
</table>


**CPF-10-04**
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
      <td>CPF-10-04</td>
      <td>Editar descripción de libro existente</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar y mostrar descripción actualizada.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010 — Gestión de libros</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-10-04.png" alt="cpf-10-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-10-04.
      </td>
    </tr>
  </tbody>
</table>


**CPF-10-05**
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
      <td>CPF-10-05</td>
      <td>Crear libro con título repetido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar identificador único sin colisionar.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010 — Gestión de libros</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-10-05.png" alt="cpf-10-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-10-05.
      </td>
    </tr>
  </tbody>
</table>


**CPF-10-06**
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
      <td>CPF-10-06</td>
      <td>Subir imagen de portada válida</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar portada en vista del libro.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010 — Gestión de libros</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-10-06.png" alt="cpf-10-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-10-06.
      </td>
    </tr>
  </tbody>
</table>


**CPF-10-07**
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
      <td>CPF-10-07</td>
      <td>Quitar imagen de portada</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Eliminar relación visual y usar vista por defecto.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010 — Gestión de libros</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-10-07.png" alt="cpf-10-07">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-10-07.
      </td>
    </tr>
  </tbody>
</table>


**CPF-10-08**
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
      <td>CPF-10-08</td>
      <td>Copiar libro con capítulos y páginas</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear copia conservando estructura esperada.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010 — Gestión de libros</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-10-08.png" alt="cpf-10-08">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-10-08.
      </td>
    </tr>
  </tbody>
</table>


**CPF-10-09**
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
      <td>CPF-10-09</td>
      <td>Mover libro hacia un estante</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar libro en el estante destino.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010 — Gestión de libros</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-10-09.png" alt="cpf-10-09">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-10-09.
      </td>
    </tr>
  </tbody>
</table>


**CPF-10-10**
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
      <td>CPF-10-10</td>
      <td>Ordenar contenido interno del libro</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar nuevo orden de capítulos y páginas.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010 — Gestión de libros</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-10-10.png" alt="cpf-10-10">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-10-10.
      </td>
    </tr>
  </tbody>
</table>


**CPF-10-11**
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
      <td>CPF-10-11</td>
      <td>Eliminar libro con confirmación</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Enviar a papelera o eliminar según regla configurada.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010 — Gestión de libros</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-10-11.png" alt="cpf-10-11">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-10-11.
      </td>
    </tr>
  </tbody>
</table>


**CPF-10-12**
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
      <td>CPF-10-12</td>
      <td>Cancelar eliminación de libro</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mantener libro sin cambios.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010 — Gestión de libros</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-10-12.png" alt="cpf-10-12">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-10-12.
      </td>
    </tr>
  </tbody>
</table>


**CPF-10-13**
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
      <td>CPF-10-13</td>
      <td>Usuario Viewer intenta crear libro</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Ocultar opción o denegar acceso.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010 — Gestión de libros</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-10-13.png" alt="cpf-10-13">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-10-13.
      </td>
    </tr>
  </tbody>
</table>


**CPF-10-14**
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
      <td>CPF-10-14</td>
      <td>Libro restringido no visible para usuario sin permiso</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Ocultar del listado y denegar URL directa.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-010 — Gestión de libros</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, casos de uso y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-10-14.png" alt="cpf-10-14">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-10-14.
      </td>
    </tr>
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
      <td>CPF-12-12</td>
      <td>Liberar bloqueo de edición al salir correctamente</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir edición posterior por otro usuario autorizado.</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-12-12.png" alt="cpf-12-12">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-12.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Conservar cambios temporales como borrador.</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-12-13.png" alt="cpf-12-13">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-13.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Enviar página a papelera o eliminar según regla.</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-12-14.png" alt="cpf-12-14">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-14.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Ocultar botón de edición y denegar URL directa.</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-12-15.png" alt="cpf-12-15">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-15.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar página en la ubicación seleccionada.</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-12-16.png" alt="cpf-12-16">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-16.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar página en índice del libro.</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-12-17.png" alt="cpf-12-17">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-17.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Normalizar identificador y guardar título visible.</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-12-18.png" alt="cpf-12-18">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-18.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar o truncar según validación esperada.</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-12-19.png" alt="cpf-12-19">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-19.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Sanitizar o bloquear contenido para evitar ejecución no autorizada.</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-12-20.png" alt="cpf-12-20">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-12-20.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear registro histórico con fecha y usuario.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-13-01.png" alt="cpf-13-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-13-01.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar versiones disponibles ordenadas.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-13-02.png" alt="cpf-13-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-13-02.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar la versión seleccionada sin modificar actual.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-13-03.png" alt="cpf-13-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-13-03.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar diferencias entre versiones.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-13-04.png" alt="cpf-13-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-13-04.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Reemplazar contenido actual por versión restaurada.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-13-05.png" alt="cpf-13-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-13-05.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar acción de restauración.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-13-06.png" alt="cpf-13-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-13-06.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar plantilla y mostrarla como disponible.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-14-01.png" alt="cpf-14-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-14-01.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Insertar contenido base en el editor.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-14-02.png" alt="cpf-14-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-14-02.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar cambios y usarlos en nuevas páginas.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-14-03.png" alt="cpf-14-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-14-03.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retirar plantilla de la lista sin afectar páginas ya creadas.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-14-04.png" alt="cpf-14-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-14-04.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Adjuntar archivo y mostrarlo en la lista.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-01.png" alt="cpf-15-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-01.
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
      <td>Intentar subir adjunto sin seleccionar archivo</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar acción e indicar archivo obligatorio.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-02.png" alt="cpf-15-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-02.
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
      <td>Subir archivo con extensión no permitida</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Bloquear subida por tipo inválido.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-03.png" alt="cpf-15-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-03.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Aceptar carga y permitir descarga.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-04.png" alt="cpf-15-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-04.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar carga por límite excedido.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-05.png" alt="cpf-15-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-05.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Iniciar descarga del archivo correcto.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-06.png" alt="cpf-15-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-06.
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
      <td>Eliminar adjunto con permiso de edición</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retirar archivo de la página.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-07.png" alt="cpf-15-07">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-07.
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
      <td>Viewer intenta eliminar adjunto</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar acción de eliminación.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-08.png" alt="cpf-15-08">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-08.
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
      <td>Subir imagen PNG válida</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Cargar imagen y mostrar miniatura.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-09.png" alt="cpf-15-09">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-09.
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
      <td>Subir archivo no imagen desde gestor de imágenes</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar por tipo de archivo inválido.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-10.png" alt="cpf-15-10">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-10.
      </td>
    </tr>
  </tbody>
</table>


**CPF-15-11**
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
      <td>CPF-15-11</td>
      <td>Insertar imagen subida en el editor</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar imagen dentro del contenido de página.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-11.png" alt="cpf-15-11">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-11.
      </td>
    </tr>
  </tbody>
</table>


**CPF-15-12**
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
      <td>CPF-15-12</td>
      <td>Buscar imagen en galería</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar coincidencias por nombre o metadatos.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-12.png" alt="cpf-15-12">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-12.
      </td>
    </tr>
  </tbody>
</table>


**CPF-15-13**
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
      <td>CPF-15-13</td>
      <td>Eliminar imagen no utilizada</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retirar imagen de la galería según permisos.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-13.png" alt="cpf-15-13">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-13.
      </td>
    </tr>
  </tbody>
</table>


**CPF-15-14**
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
      <td>CPF-15-14</td>
      <td>Acceso directo a imagen restringida sin permiso</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar o bloquear visualización según control de acceso.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-14.png" alt="cpf-15-14">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-14.
      </td>
    </tr>
  </tbody>
</table>


**CPF-15-15**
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
      <td>CPF-15-15</td>
      <td>Subir imagen con nombre duplicado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar archivo sin colisionar con imagen existente.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-15.png" alt="cpf-15-15">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-15.
      </td>
    </tr>
  </tbody>
</table>


**CPF-15-16**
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
      <td>CPF-15-16</td>
      <td>Subir imagen vacía o corrupta</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar archivo por contenido inválido.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-16.png" alt="cpf-15-16">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-16.
      </td>
    </tr>
  </tbody>
</table>


**CPF-15-17**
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
      <td>CPF-15-17</td>
      <td>Insertar imagen y cancelar edición</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">No publicar referencia si los cambios no se guardan.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Negativa</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-17.png" alt="cpf-15-17">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-17.
      </td>
    </tr>
  </tbody>
</table>


**CPF-15-18**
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
      <td>CPF-15-18</td>
      <td>Ver adjuntos en página solo lectura</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir descarga si tiene permiso de vista.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-015 — Adjuntos e imágenes</td>
      <td>Positiva</td>
      <td colspan="2">Valores límite, partición de equivalencia y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-15-18.png" alt="cpf-15-18">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-15-18.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar página coincidente en resultados.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-16-01.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar resultados relacionados.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-16-02.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar estado sin resultados.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-16-03.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Procesar sin error y mostrar coincidencias válidas o vacío.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-16-04.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar solo páginas coincidentes.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-16-05.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar contenido asociado a la etiqueta.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-16-06.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">No mostrar contenido restringido.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-16-07.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar destinos autorizados.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-16-08.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Sugerir elementos coincidentes.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-16-09.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir navegar resultados sin duplicidades visibles.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-16-10.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Publicar comentario y mostrarlo en la página.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-17-01.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar publicación por contenido obligatorio.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-17-02.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar cambios del comentario.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-17-03.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retirar comentario de la página.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-17-04.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Eliminar comentario con privilegio administrativo.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-17-05.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar formulario o publicación.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-17-06.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Agregar página a favoritos del usuario.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-17-07.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Retirar página de favoritos.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-17-08.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar etiqueta y permitir filtrado posterior.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-17-09.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Actualizar estado de seguimiento correctamente.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        Pendiente de adjuntar captura o enlace de evidencia para CPF-17-10.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Persistir nuevo orden en el índice.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-18-01.png" alt="cpf-18-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-18-01.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar o conservar orden anterior.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-18-02.png" alt="cpf-18-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-18-02.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar página en nuevo capítulo.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-18-03.png" alt="cpf-18-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-18-03.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Mostrar página en índice principal del libro.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-18-04.png" alt="cpf-18-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-18-04.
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
      <td colspan="2">RF-018 — Ordenamiento, movimiento, copia y conversión de contenido</td>
      <td>Positiva</td>
      <td colspan="2">Casos de uso, transición de estados y pruebas negativas</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-18-05.png" alt="cpf-18-05">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-18-05.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear copia sin modificar la página origen.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-18-06.png" alt="cpf-18-06">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-18-06.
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
      <td>Copiar capítulo con páginas internas</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear capítulo copia con páginas asociadas.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-18-07.png" alt="cpf-18-07">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-18-07.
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
      <td>Copiar libro completo</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Duplicar estructura con identificadores únicos.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-18-08.png" alt="cpf-18-08">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-18-08.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Evitar colisiones en rutas amigables.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-18-09.png" alt="cpf-18-09">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-18-09.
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
      <td>Convertir página en capítulo cuando aplique</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Reorganizar contenido según regla del sistema.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-18-10.png" alt="cpf-18-10">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-18-10.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Denegar acción y mantener ubicación original.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-18-11.png" alt="cpf-18-11">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-18-11.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">No generar duplicados ni errores visibles.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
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
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-18-12.png" alt="cpf-18-12">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-18-12.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar archivo PDF descargable con contenido de la página.</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-19-01.png" alt="cpf-19-01">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-01.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar archivo HTML con estructura esperada.</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-19-02.png" alt="cpf-19-02">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-02.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar archivo Markdown con contenido textual.</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-19-03.png" alt="cpf-19-03">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-03.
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
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Generar archivo de texto legible.</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-19-04.png" alt="cpf-19-04">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-19-04.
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
