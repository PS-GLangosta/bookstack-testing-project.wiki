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

Inicialmente los casos se encuentran marcados como **Pendiente**, con texto base para ser reemplazado luego de la ejecución manual y la incorporación de capturas.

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
- Registro, invitaciones y confirmación de usuarios.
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

## 6. Resultados de Pruebas Funcionales

> Nota: todos los casos están preparados con estado **Pendiente** para que el equipo reemplace el resultado obtenido, el estado, los defectos y la evidencia luego de ejecutar cada prueba.

### 1. Autenticación, sesión y recuperación de contraseña (RF-001)

**CPF-001**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-001</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-001.png" alt="cpf-001">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-001.
      </td>
    </tr>
  </tbody>
</table>


**CPF-002**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-002</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-002.png" alt="cpf-002">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-002.
      </td>
    </tr>
  </tbody>
</table>


**CPF-003**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-003</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-003.png" alt="cpf-003">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-003.
      </td>
    </tr>
  </tbody>
</table>


**CPF-004**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-004</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-004.png" alt="cpf-004">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-004.
      </td>
    </tr>
  </tbody>
</table>


**CPF-005**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-005</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-005.png" alt="cpf-005">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-005.
      </td>
    </tr>
  </tbody>
</table>


**CPF-006**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-006</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-006.png" alt="cpf-006">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-006.
      </td>
    </tr>
  </tbody>
</table>


**CPF-007**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-007</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-007.png" alt="cpf-007">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-007.
      </td>
    </tr>
  </tbody>
</table>


**CPF-008**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-008</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-008.png" alt="cpf-008">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-008.
      </td>
    </tr>
  </tbody>
</table>


**CPF-009**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-009</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-009.png" alt="cpf-009">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-009.
      </td>
    </tr>
  </tbody>
</table>


**CPF-010**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-010</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-010.png" alt="cpf-010">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-010.
      </td>
    </tr>
  </tbody>
</table>


**CPF-011**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-011</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-011.png" alt="cpf-011">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-011.
      </td>
    </tr>
  </tbody>
</table>


**CPF-012**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-012</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-012.png" alt="cpf-012">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-012.
      </td>
    </tr>
  </tbody>
</table>


### 2. Registro, invitaciones y confirmación de usuarios (RF-002)

**CPF-013**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-013</td>
      <td>Registro de usuario con datos válidos</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear la cuenta y permitir continuar el flujo definido por el sistema.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-002 — Registro, invitaciones y confirmación de usuarios</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-013.png" alt="cpf-013">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-013.
      </td>
    </tr>
  </tbody>
</table>


**CPF-014**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-014</td>
      <td>Registro con nombre vacío</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar el registro indicando campo obligatorio.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-002 — Registro, invitaciones y confirmación de usuarios</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-014.png" alt="cpf-014">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-014.
      </td>
    </tr>
  </tbody>
</table>


**CPF-015**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-015</td>
      <td>Registro con correo duplicado</td>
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
      <td colspan="2">RF-002 — Registro, invitaciones y confirmación de usuarios</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-015.png" alt="cpf-015">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-015.
      </td>
    </tr>
  </tbody>
</table>


**CPF-016**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-016</td>
      <td>Registro con formato de correo inválido</td>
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
      <td colspan="2">RF-002 — Registro, invitaciones y confirmación de usuarios</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-016.png" alt="cpf-016">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-016.
      </td>
    </tr>
  </tbody>
</table>


**CPF-017**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-017</td>
      <td>Registro con contraseña y confirmación diferentes</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Impedir el registro e indicar que las contraseñas no coinciden.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-002 — Registro, invitaciones y confirmación de usuarios</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-017.png" alt="cpf-017">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-017.
      </td>
    </tr>
  </tbody>
</table>


**CPF-018**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-018</td>
      <td>Uso de invitación válida para completar cuenta</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Permitir crear la cuenta asociada a la invitación.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-002 — Registro, invitaciones y confirmación de usuarios</td>
      <td>Positiva</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-018.png" alt="cpf-018">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-018.
      </td>
    </tr>
  </tbody>
</table>


**CPF-019**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-019</td>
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
      <td colspan="2">Bloquear el registro y mostrar mensaje de enlace inválido o vencido.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-002 — Registro, invitaciones y confirmación de usuarios</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-019.png" alt="cpf-019">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-019.
      </td>
    </tr>
  </tbody>
</table>


**CPF-020**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-020</td>
      <td>Reutilización de invitación ya consumida</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Impedir un segundo registro usando el mismo enlace.</td>
      <td colspan="3">Pendiente de ejecución. Reemplazar este texto por el comportamiento observado durante la prueba.</td>
    </tr>
    <tr>
      <th colspan="2">Requisito vinculado</th>
      <th>Clase</th>
      <th colspan="2">Técnica aplicada</th>
    </tr>
    <tr>
      <td colspan="2">RF-002 — Registro, invitaciones y confirmación de usuarios</td>
      <td>Negativa</td>
      <td colspan="2">Partición de equivalencia y pruebas de caso de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-020.png" alt="cpf-020">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-020.
      </td>
    </tr>
  </tbody>
</table>


### 3. Autenticación multifactor MFA (RF-003)

**CPF-021**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-021</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-021.png" alt="cpf-021">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-021.
      </td>
    </tr>
  </tbody>
</table>


**CPF-022**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-022</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-022.png" alt="cpf-022">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-022.
      </td>
    </tr>
  </tbody>
</table>


**CPF-023**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-023</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-023.png" alt="cpf-023">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-023.
      </td>
    </tr>
  </tbody>
</table>


**CPF-024**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-024</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-024.png" alt="cpf-024">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-024.
      </td>
    </tr>
  </tbody>
</table>


**CPF-025**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-025</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-025.png" alt="cpf-025">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-025.
      </td>
    </tr>
  </tbody>
</table>


**CPF-026**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-026</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-026.png" alt="cpf-026">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-026.
      </td>
    </tr>
  </tbody>
</table>


**CPF-027**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-027</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-027.png" alt="cpf-027">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-027.
      </td>
    </tr>
  </tbody>
</table>


**CPF-028**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-028</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-028.png" alt="cpf-028">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-028.
      </td>
    </tr>
  </tbody>
</table>


### 4. Cuenta personal y preferencias del usuario (RF-004)

**CPF-029**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-029</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-029.png" alt="cpf-029">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-029.
      </td>
    </tr>
  </tbody>
</table>


**CPF-030**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-030</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-030.png" alt="cpf-030">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-030.
      </td>
    </tr>
  </tbody>
</table>


**CPF-031**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-031</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-031.png" alt="cpf-031">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-031.
      </td>
    </tr>
  </tbody>
</table>


**CPF-032**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-032</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-032.png" alt="cpf-032">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-032.
      </td>
    </tr>
  </tbody>
</table>


### 5. Administración de usuarios (RF-005)

**CPF-033**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-033</td>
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
      <td colspan="2">Partición de equivalencia, valores límite y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-033.png" alt="cpf-033">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-033.
      </td>
    </tr>
  </tbody>
</table>


**CPF-034**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-034</td>
      <td>Crear usuario con datos válidos y rol Editor</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Crear usuario y mostrarlo en la lista.</td>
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
      <td colspan="2">Partición de equivalencia, valores límite y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-034.png" alt="cpf-034">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-034.
      </td>
    </tr>
  </tbody>
</table>


**CPF-035**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-035</td>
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
      <td colspan="2">Partición de equivalencia, valores límite y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-035.png" alt="cpf-035">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-035.
      </td>
    </tr>
  </tbody>
</table>


**CPF-036**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-036</td>
      <td>Crear usuario con correo inválido</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Rechazar creación por formato de correo.</td>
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
      <td colspan="2">Partición de equivalencia, valores límite y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-036.png" alt="cpf-036">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-036.
      </td>
    </tr>
  </tbody>
</table>


**CPF-037**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-037</td>
      <td>Crear usuario con correo ya registrado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Impedir duplicidad de cuenta.</td>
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
      <td colspan="2">Partición de equivalencia, valores límite y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-037.png" alt="cpf-037">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-037.
      </td>
    </tr>
  </tbody>
</table>


**CPF-038**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-038</td>
      <td>Asignar rol Viewer a un usuario existente</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar el rol y limitar acciones de edición.</td>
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
      <td colspan="2">Partición de equivalencia, valores límite y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-038.png" alt="cpf-038">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-038.
      </td>
    </tr>
  </tbody>
</table>


**CPF-039**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-039</td>
      <td>Editar nombre y correo de usuario existente</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Guardar cambios y reflejarlos en el perfil.</td>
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
      <td colspan="2">Partición de equivalencia, valores límite y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-039.png" alt="cpf-039">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-039.
      </td>
    </tr>
  </tbody>
</table>


**CPF-040**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-040</td>
      <td>Eliminar usuario sin contenido crítico asociado</td>
      <td>Manual</td>
      <td>Pendiente</td>
      <td>Por evaluar</td>
    </tr>
    <tr>
      <th colspan="2">Resultado esperado</th>
      <th colspan="3">Resultado obtenido</th>
    </tr>
    <tr>
      <td colspan="2">Eliminar o desactivar la cuenta según regla del sistema.</td>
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
      <td colspan="2">Partición de equivalencia, valores límite y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-040.png" alt="cpf-040">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-040.
      </td>
    </tr>
  </tbody>
</table>


**CPF-041**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-041</td>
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
      <td colspan="2">Bloquear la acción para evitar dejar el sistema sin admin.</td>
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
      <td colspan="2">Partición de equivalencia, valores límite y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-041.png" alt="cpf-041">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-041.
      </td>
    </tr>
  </tbody>
</table>


**CPF-042**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-042</td>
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
      <td colspan="2">Partición de equivalencia, valores límite y casos de uso</td>
    </tr>
    <tr>
      <th colspan="5">Evidencia</th>
    </tr>
    <tr>
      <td colspan="5">
        <!-- Reemplazar la ruta por la captura real cuando se ejecute el caso. -->
        <img src="images/functional-tests/run/bookstack/cpf-042.png" alt="cpf-042">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-042.
      </td>
    </tr>
  </tbody>
</table>


### 6. Tokens API de usuario (RF-006)

**CPF-043**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-043</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-043.png" alt="cpf-043">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-043.
      </td>
    </tr>
  </tbody>
</table>


**CPF-044**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-044</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-044.png" alt="cpf-044">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-044.
      </td>
    </tr>
  </tbody>
</table>


**CPF-045**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-045</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-045.png" alt="cpf-045">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-045.
      </td>
    </tr>
  </tbody>
</table>


**CPF-046**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-046</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-046.png" alt="cpf-046">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-046.
      </td>
    </tr>
  </tbody>
</table>


### 7. Roles y permisos globales (RF-007)

**CPF-047**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-047</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-047.png" alt="cpf-047">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-047.
      </td>
    </tr>
  </tbody>
</table>


**CPF-048**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-048</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-048.png" alt="cpf-048">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-048.
      </td>
    </tr>
  </tbody>
</table>


**CPF-049**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-049</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-049.png" alt="cpf-049">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-049.
      </td>
    </tr>
  </tbody>
</table>


**CPF-050**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-050</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-050.png" alt="cpf-050">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-050.
      </td>
    </tr>
  </tbody>
</table>


**CPF-051**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-051</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-051.png" alt="cpf-051">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-051.
      </td>
    </tr>
  </tbody>
</table>


**CPF-052**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-052</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-052.png" alt="cpf-052">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-052.
      </td>
    </tr>
  </tbody>
</table>


**CPF-053**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-053</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-053.png" alt="cpf-053">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-053.
      </td>
    </tr>
  </tbody>
</table>


**CPF-054**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-054</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-054.png" alt="cpf-054">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-054.
      </td>
    </tr>
  </tbody>
</table>


**CPF-055**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-055</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-055.png" alt="cpf-055">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-055.
      </td>
    </tr>
  </tbody>
</table>


**CPF-056**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-056</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-056.png" alt="cpf-056">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-056.
      </td>
    </tr>
  </tbody>
</table>


### 8. Permisos sobre contenido (RF-008)

**CPF-057**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-057</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-057.png" alt="cpf-057">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-057.
      </td>
    </tr>
  </tbody>
</table>


**CPF-058**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-058</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-058.png" alt="cpf-058">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-058.
      </td>
    </tr>
  </tbody>
</table>


**CPF-059**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-059</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-059.png" alt="cpf-059">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-059.
      </td>
    </tr>
  </tbody>
</table>


**CPF-060**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-060</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-060.png" alt="cpf-060">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-060.
      </td>
    </tr>
  </tbody>
</table>


**CPF-061**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-061</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-061.png" alt="cpf-061">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-061.
      </td>
    </tr>
  </tbody>
</table>


**CPF-062**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-062</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-062.png" alt="cpf-062">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-062.
      </td>
    </tr>
  </tbody>
</table>


**CPF-063**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-063</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-063.png" alt="cpf-063">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-063.
      </td>
    </tr>
  </tbody>
</table>


**CPF-064**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-064</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-064.png" alt="cpf-064">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-064.
      </td>
    </tr>
  </tbody>
</table>


### 9. Gestión de estantes (RF-009)

**CPF-065**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-065</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-065.png" alt="cpf-065">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-065.
      </td>
    </tr>
  </tbody>
</table>


**CPF-066**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-066</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-066.png" alt="cpf-066">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-066.
      </td>
    </tr>
  </tbody>
</table>


**CPF-067**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-067</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-067.png" alt="cpf-067">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-067.
      </td>
    </tr>
  </tbody>
</table>


**CPF-068**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-068</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-068.png" alt="cpf-068">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-068.
      </td>
    </tr>
  </tbody>
</table>


**CPF-069**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-069</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-069.png" alt="cpf-069">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-069.
      </td>
    </tr>
  </tbody>
</table>


**CPF-070**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-070</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-070.png" alt="cpf-070">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-070.
      </td>
    </tr>
  </tbody>
</table>


**CPF-071**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-071</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-071.png" alt="cpf-071">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-071.
      </td>
    </tr>
  </tbody>
</table>


**CPF-072**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-072</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-072.png" alt="cpf-072">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-072.
      </td>
    </tr>
  </tbody>
</table>


**CPF-073**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-073</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-073.png" alt="cpf-073">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-073.
      </td>
    </tr>
  </tbody>
</table>


**CPF-074**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-074</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-074.png" alt="cpf-074">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-074.
      </td>
    </tr>
  </tbody>
</table>


### 10. Gestión de libros (RF-010)

**CPF-075**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-075</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-075.png" alt="cpf-075">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-075.
      </td>
    </tr>
  </tbody>
</table>


**CPF-076**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-076</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-076.png" alt="cpf-076">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-076.
      </td>
    </tr>
  </tbody>
</table>


**CPF-077**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-077</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-077.png" alt="cpf-077">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-077.
      </td>
    </tr>
  </tbody>
</table>


**CPF-078**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-078</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-078.png" alt="cpf-078">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-078.
      </td>
    </tr>
  </tbody>
</table>


**CPF-079**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-079</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-079.png" alt="cpf-079">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-079.
      </td>
    </tr>
  </tbody>
</table>


**CPF-080**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-080</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-080.png" alt="cpf-080">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-080.
      </td>
    </tr>
  </tbody>
</table>


**CPF-081**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-081</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-081.png" alt="cpf-081">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-081.
      </td>
    </tr>
  </tbody>
</table>


**CPF-082**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-082</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-082.png" alt="cpf-082">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-082.
      </td>
    </tr>
  </tbody>
</table>


**CPF-083**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-083</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-083.png" alt="cpf-083">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-083.
      </td>
    </tr>
  </tbody>
</table>


**CPF-084**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-084</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-084.png" alt="cpf-084">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-084.
      </td>
    </tr>
  </tbody>
</table>


**CPF-085**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-085</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-085.png" alt="cpf-085">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-085.
      </td>
    </tr>
  </tbody>
</table>


**CPF-086**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-086</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-086.png" alt="cpf-086">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-086.
      </td>
    </tr>
  </tbody>
</table>


**CPF-087**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-087</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-087.png" alt="cpf-087">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-087.
      </td>
    </tr>
  </tbody>
</table>


**CPF-088**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-088</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-088.png" alt="cpf-088">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-088.
      </td>
    </tr>
  </tbody>
</table>


### 11. Gestión de capítulos (RF-011)

**CPF-089**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-089</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-089.png" alt="cpf-089">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-089.
      </td>
    </tr>
  </tbody>
</table>


**CPF-090**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-090</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-090.png" alt="cpf-090">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-090.
      </td>
    </tr>
  </tbody>
</table>


**CPF-091**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-091</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-091.png" alt="cpf-091">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-091.
      </td>
    </tr>
  </tbody>
</table>


**CPF-092**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-092</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-092.png" alt="cpf-092">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-092.
      </td>
    </tr>
  </tbody>
</table>


**CPF-093**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-093</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-093.png" alt="cpf-093">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-093.
      </td>
    </tr>
  </tbody>
</table>


**CPF-094**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-094</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-094.png" alt="cpf-094">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-094.
      </td>
    </tr>
  </tbody>
</table>


**CPF-095**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-095</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-095.png" alt="cpf-095">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-095.
      </td>
    </tr>
  </tbody>
</table>


**CPF-096**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-096</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-096.png" alt="cpf-096">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-096.
      </td>
    </tr>
  </tbody>
</table>


**CPF-097**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-097</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-097.png" alt="cpf-097">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-097.
      </td>
    </tr>
  </tbody>
</table>


**CPF-098**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-098</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-098.png" alt="cpf-098">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-098.
      </td>
    </tr>
  </tbody>
</table>


**CPF-099**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-099</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-099.png" alt="cpf-099">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-099.
      </td>
    </tr>
  </tbody>
</table>


**CPF-100**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-100</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-100.png" alt="cpf-100">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-100.
      </td>
    </tr>
  </tbody>
</table>


### 12. Gestión de páginas, editor y borradores (RF-012)

**CPF-101**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-101</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-101.png" alt="cpf-101">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-101.
      </td>
    </tr>
  </tbody>
</table>


**CPF-102**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-102</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-102.png" alt="cpf-102">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-102.
      </td>
    </tr>
  </tbody>
</table>


**CPF-103**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-103</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-103.png" alt="cpf-103">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-103.
      </td>
    </tr>
  </tbody>
</table>


**CPF-104**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-104</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-104.png" alt="cpf-104">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-104.
      </td>
    </tr>
  </tbody>
</table>


**CPF-105**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-105</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-105.png" alt="cpf-105">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-105.
      </td>
    </tr>
  </tbody>
</table>


**CPF-106**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-106</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-106.png" alt="cpf-106">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-106.
      </td>
    </tr>
  </tbody>
</table>


**CPF-107**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-107</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-107.png" alt="cpf-107">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-107.
      </td>
    </tr>
  </tbody>
</table>


**CPF-108**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-108</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-108.png" alt="cpf-108">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-108.
      </td>
    </tr>
  </tbody>
</table>


**CPF-109**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-109</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-109.png" alt="cpf-109">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-109.
      </td>
    </tr>
  </tbody>
</table>


**CPF-110**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-110</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-110.png" alt="cpf-110">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-110.
      </td>
    </tr>
  </tbody>
</table>


**CPF-111**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-111</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-111.png" alt="cpf-111">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-111.
      </td>
    </tr>
  </tbody>
</table>


**CPF-112**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-112</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-112.png" alt="cpf-112">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-112.
      </td>
    </tr>
  </tbody>
</table>


**CPF-113**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-113</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-113.png" alt="cpf-113">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-113.
      </td>
    </tr>
  </tbody>
</table>


**CPF-114**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-114</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-114.png" alt="cpf-114">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-114.
      </td>
    </tr>
  </tbody>
</table>


**CPF-115**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-115</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-115.png" alt="cpf-115">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-115.
      </td>
    </tr>
  </tbody>
</table>


**CPF-116**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-116</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-116.png" alt="cpf-116">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-116.
      </td>
    </tr>
  </tbody>
</table>


**CPF-117**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-117</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-117.png" alt="cpf-117">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-117.
      </td>
    </tr>
  </tbody>
</table>


**CPF-118**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-118</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-118.png" alt="cpf-118">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-118.
      </td>
    </tr>
  </tbody>
</table>


**CPF-119**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-119</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-119.png" alt="cpf-119">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-119.
      </td>
    </tr>
  </tbody>
</table>


**CPF-120**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-120</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-120.png" alt="cpf-120">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-120.
      </td>
    </tr>
  </tbody>
</table>


### 13. Historial y revisiones de páginas (RF-013)

**CPF-121**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-121</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-121.png" alt="cpf-121">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-121.
      </td>
    </tr>
  </tbody>
</table>


**CPF-122**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-122</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-122.png" alt="cpf-122">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-122.
      </td>
    </tr>
  </tbody>
</table>


**CPF-123**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-123</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-123.png" alt="cpf-123">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-123.
      </td>
    </tr>
  </tbody>
</table>


**CPF-124**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-124</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-124.png" alt="cpf-124">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-124.
      </td>
    </tr>
  </tbody>
</table>


**CPF-125**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-125</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-125.png" alt="cpf-125">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-125.
      </td>
    </tr>
  </tbody>
</table>


**CPF-126**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-126</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-126.png" alt="cpf-126">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-126.
      </td>
    </tr>
  </tbody>
</table>


### 14. Plantillas de páginas (RF-014)

**CPF-127**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-127</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-127.png" alt="cpf-127">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-127.
      </td>
    </tr>
  </tbody>
</table>


**CPF-128**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-128</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-128.png" alt="cpf-128">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-128.
      </td>
    </tr>
  </tbody>
</table>


**CPF-129**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-129</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-129.png" alt="cpf-129">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-129.
      </td>
    </tr>
  </tbody>
</table>


**CPF-130**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-130</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-130.png" alt="cpf-130">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-130.
      </td>
    </tr>
  </tbody>
</table>


### 15. Adjuntos e imágenes (RF-015)

**CPF-131**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-131</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-131.png" alt="cpf-131">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-131.
      </td>
    </tr>
  </tbody>
</table>


**CPF-132**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-132</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-132.png" alt="cpf-132">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-132.
      </td>
    </tr>
  </tbody>
</table>


**CPF-133**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-133</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-133.png" alt="cpf-133">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-133.
      </td>
    </tr>
  </tbody>
</table>


**CPF-134**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-134</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-134.png" alt="cpf-134">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-134.
      </td>
    </tr>
  </tbody>
</table>


**CPF-135**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-135</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-135.png" alt="cpf-135">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-135.
      </td>
    </tr>
  </tbody>
</table>


**CPF-136**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-136</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-136.png" alt="cpf-136">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-136.
      </td>
    </tr>
  </tbody>
</table>


**CPF-137**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-137</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-137.png" alt="cpf-137">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-137.
      </td>
    </tr>
  </tbody>
</table>


**CPF-138**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-138</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-138.png" alt="cpf-138">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-138.
      </td>
    </tr>
  </tbody>
</table>


**CPF-139**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-139</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-139.png" alt="cpf-139">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-139.
      </td>
    </tr>
  </tbody>
</table>


**CPF-140**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-140</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-140.png" alt="cpf-140">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-140.
      </td>
    </tr>
  </tbody>
</table>


**CPF-141**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-141</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-141.png" alt="cpf-141">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-141.
      </td>
    </tr>
  </tbody>
</table>


**CPF-142**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-142</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-142.png" alt="cpf-142">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-142.
      </td>
    </tr>
  </tbody>
</table>


**CPF-143**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-143</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-143.png" alt="cpf-143">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-143.
      </td>
    </tr>
  </tbody>
</table>


**CPF-144**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-144</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-144.png" alt="cpf-144">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-144.
      </td>
    </tr>
  </tbody>
</table>


**CPF-145**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-145</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-145.png" alt="cpf-145">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-145.
      </td>
    </tr>
  </tbody>
</table>


**CPF-146**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-146</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-146.png" alt="cpf-146">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-146.
      </td>
    </tr>
  </tbody>
</table>


**CPF-147**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-147</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-147.png" alt="cpf-147">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-147.
      </td>
    </tr>
  </tbody>
</table>


**CPF-148**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-148</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-148.png" alt="cpf-148">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-148.
      </td>
    </tr>
  </tbody>
</table>


### 16. Búsqueda, filtros y selectores (RF-016)

**CPF-149**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-149</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-149.png" alt="cpf-149">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-149.
      </td>
    </tr>
  </tbody>
</table>


**CPF-150**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-150</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-150.png" alt="cpf-150">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-150.
      </td>
    </tr>
  </tbody>
</table>


**CPF-151**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-151</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-151.png" alt="cpf-151">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-151.
      </td>
    </tr>
  </tbody>
</table>


**CPF-152**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-152</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-152.png" alt="cpf-152">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-152.
      </td>
    </tr>
  </tbody>
</table>


**CPF-153**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-153</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-153.png" alt="cpf-153">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-153.
      </td>
    </tr>
  </tbody>
</table>


**CPF-154**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-154</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-154.png" alt="cpf-154">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-154.
      </td>
    </tr>
  </tbody>
</table>


**CPF-155**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-155</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-155.png" alt="cpf-155">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-155.
      </td>
    </tr>
  </tbody>
</table>


**CPF-156**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-156</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-156.png" alt="cpf-156">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-156.
      </td>
    </tr>
  </tbody>
</table>


**CPF-157**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-157</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-157.png" alt="cpf-157">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-157.
      </td>
    </tr>
  </tbody>
</table>


**CPF-158**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-158</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-158.png" alt="cpf-158">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-158.
      </td>
    </tr>
  </tbody>
</table>


### 17. Comentarios, favoritos, etiquetas y seguimiento (RF-017)

**CPF-159**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-159</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-159.png" alt="cpf-159">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-159.
      </td>
    </tr>
  </tbody>
</table>


**CPF-160**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-160</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-160.png" alt="cpf-160">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-160.
      </td>
    </tr>
  </tbody>
</table>


**CPF-161**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-161</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-161.png" alt="cpf-161">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-161.
      </td>
    </tr>
  </tbody>
</table>


**CPF-162**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-162</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-162.png" alt="cpf-162">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-162.
      </td>
    </tr>
  </tbody>
</table>


**CPF-163**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-163</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-163.png" alt="cpf-163">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-163.
      </td>
    </tr>
  </tbody>
</table>


**CPF-164**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-164</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-164.png" alt="cpf-164">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-164.
      </td>
    </tr>
  </tbody>
</table>


**CPF-165**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-165</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-165.png" alt="cpf-165">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-165.
      </td>
    </tr>
  </tbody>
</table>


**CPF-166**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-166</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-166.png" alt="cpf-166">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-166.
      </td>
    </tr>
  </tbody>
</table>


**CPF-167**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-167</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-167.png" alt="cpf-167">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-167.
      </td>
    </tr>
  </tbody>
</table>


**CPF-168**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-168</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-168.png" alt="cpf-168">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-168.
      </td>
    </tr>
  </tbody>
</table>


### 18. Ordenamiento, movimiento, copia y conversión de contenido (RF-018)

**CPF-169**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-169</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-169.png" alt="cpf-169">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-169.
      </td>
    </tr>
  </tbody>
</table>


**CPF-170**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-170</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-170.png" alt="cpf-170">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-170.
      </td>
    </tr>
  </tbody>
</table>


**CPF-171**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-171</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-171.png" alt="cpf-171">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-171.
      </td>
    </tr>
  </tbody>
</table>


**CPF-172**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-172</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-172.png" alt="cpf-172">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-172.
      </td>
    </tr>
  </tbody>
</table>


**CPF-173**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-173</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-173.png" alt="cpf-173">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-173.
      </td>
    </tr>
  </tbody>
</table>


**CPF-174**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-174</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-174.png" alt="cpf-174">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-174.
      </td>
    </tr>
  </tbody>
</table>


**CPF-175**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-175</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-175.png" alt="cpf-175">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-175.
      </td>
    </tr>
  </tbody>
</table>


**CPF-176**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-176</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-176.png" alt="cpf-176">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-176.
      </td>
    </tr>
  </tbody>
</table>


**CPF-177**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-177</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-177.png" alt="cpf-177">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-177.
      </td>
    </tr>
  </tbody>
</table>


**CPF-178**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-178</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-178.png" alt="cpf-178">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-178.
      </td>
    </tr>
  </tbody>
</table>


**CPF-179**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-179</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-179.png" alt="cpf-179">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-179.
      </td>
    </tr>
  </tbody>
</table>


**CPF-180**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-180</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-180.png" alt="cpf-180">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-180.
      </td>
    </tr>
  </tbody>
</table>


### 19. Exportación, importación, papelera y restauración (RF-019)

**CPF-181**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-181</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-181.png" alt="cpf-181">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-181.
      </td>
    </tr>
  </tbody>
</table>


**CPF-182**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-182</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-182.png" alt="cpf-182">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-182.
      </td>
    </tr>
  </tbody>
</table>


**CPF-183**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-183</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-183.png" alt="cpf-183">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-183.
      </td>
    </tr>
  </tbody>
</table>


**CPF-184**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-184</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-184.png" alt="cpf-184">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-184.
      </td>
    </tr>
  </tbody>
</table>


**CPF-185**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-185</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-185.png" alt="cpf-185">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-185.
      </td>
    </tr>
  </tbody>
</table>


**CPF-186**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-186</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-186.png" alt="cpf-186">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-186.
      </td>
    </tr>
  </tbody>
</table>


**CPF-187**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-187</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-187.png" alt="cpf-187">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-187.
      </td>
    </tr>
  </tbody>
</table>


**CPF-188**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-188</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-188.png" alt="cpf-188">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-188.
      </td>
    </tr>
  </tbody>
</table>


**CPF-189**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-189</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-189.png" alt="cpf-189">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-189.
      </td>
    </tr>
  </tbody>
</table>


**CPF-190**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-190</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-190.png" alt="cpf-190">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-190.
      </td>
    </tr>
  </tbody>
</table>


**CPF-191**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-191</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-191.png" alt="cpf-191">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-191.
      </td>
    </tr>
  </tbody>
</table>


**CPF-192**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-192</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-192.png" alt="cpf-192">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-192.
      </td>
    </tr>
  </tbody>
</table>


**CPF-193**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-193</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-193.png" alt="cpf-193">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-193.
      </td>
    </tr>
  </tbody>
</table>


**CPF-194**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-194</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-194.png" alt="cpf-194">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-194.
      </td>
    </tr>
  </tbody>
</table>


**CPF-195**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-195</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-195.png" alt="cpf-195">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-195.
      </td>
    </tr>
  </tbody>
</table>


**CPF-196**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-196</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-196.png" alt="cpf-196">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-196.
      </td>
    </tr>
  </tbody>
</table>


**CPF-197**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-197</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-197.png" alt="cpf-197">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-197.
      </td>
    </tr>
  </tbody>
</table>


**CPF-198**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-198</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-198.png" alt="cpf-198">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-198.
      </td>
    </tr>
  </tbody>
</table>


**CPF-199**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-199</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-199.png" alt="cpf-199">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-199.
      </td>
    </tr>
  </tbody>
</table>


**CPF-200**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-200</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-200.png" alt="cpf-200">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-200.
      </td>
    </tr>
  </tbody>
</table>


**CPF-201**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-201</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-201.png" alt="cpf-201">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-201.
      </td>
    </tr>
  </tbody>
</table>


**CPF-202**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-202</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-202.png" alt="cpf-202">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-202.
      </td>
    </tr>
  </tbody>
</table>


### 20. API REST (RF-020)

**CPF-203**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-203</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-203.png" alt="cpf-203">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-203.
      </td>
    </tr>
  </tbody>
</table>


**CPF-204**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-204</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-204.png" alt="cpf-204">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-204.
      </td>
    </tr>
  </tbody>
</table>


**CPF-205**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-205</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-205.png" alt="cpf-205">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-205.
      </td>
    </tr>
  </tbody>
</table>


**CPF-206**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-206</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-206.png" alt="cpf-206">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-206.
      </td>
    </tr>
  </tbody>
</table>


**CPF-207**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-207</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-207.png" alt="cpf-207">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-207.
      </td>
    </tr>
  </tbody>
</table>


**CPF-208**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-208</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-208.png" alt="cpf-208">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-208.
      </td>
    </tr>
  </tbody>
</table>


**CPF-209**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-209</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-209.png" alt="cpf-209">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-209.
      </td>
    </tr>
  </tbody>
</table>


**CPF-210**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-210</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-210.png" alt="cpf-210">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-210.
      </td>
    </tr>
  </tbody>
</table>


**CPF-211**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-211</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-211.png" alt="cpf-211">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-211.
      </td>
    </tr>
  </tbody>
</table>


**CPF-212**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-212</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-212.png" alt="cpf-212">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-212.
      </td>
    </tr>
  </tbody>
</table>


**CPF-213**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-213</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-213.png" alt="cpf-213">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-213.
      </td>
    </tr>
  </tbody>
</table>


**CPF-214**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-214</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-214.png" alt="cpf-214">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-214.
      </td>
    </tr>
  </tbody>
</table>


**CPF-215**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-215</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-215.png" alt="cpf-215">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-215.
      </td>
    </tr>
  </tbody>
</table>


**CPF-216**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-216</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-216.png" alt="cpf-216">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-216.
      </td>
    </tr>
  </tbody>
</table>


**CPF-217**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-217</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-217.png" alt="cpf-217">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-217.
      </td>
    </tr>
  </tbody>
</table>


**CPF-218**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-218</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-218.png" alt="cpf-218">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-218.
      </td>
    </tr>
  </tbody>
</table>


**CPF-219**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-219</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-219.png" alt="cpf-219">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-219.
      </td>
    </tr>
  </tbody>
</table>


**CPF-220**
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descripción</th>
      <th>Tipo</th>
      <th>Estado</th>
      <th>Defectos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPF-220</td>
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
        <img src="images/functional-tests/run/bookstack/cpf-220.png" alt="cpf-220">
        <br>
        Pendiente de adjuntar captura o enlace de evidencia para CPF-220.
      </td>
    </tr>
  </tbody>
</table>


## 7. Limitaciones

- El documento funciona como plantilla de ejecución; los resultados obtenidos deben completarse después de ejecutar los casos manualmente.
- Las rutas de evidencias son referenciales y deben reemplazarse por capturas reales.
- Algunos escenarios pueden variar según la configuración activa de BookStack, por ejemplo registro público, MFA, importación, permisos o API tokens.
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
