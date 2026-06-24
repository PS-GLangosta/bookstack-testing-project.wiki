# REQUISITOS DEL SISTEMA

## 1. Información general

- **Repositorio:** `PS-GLangosta/bookstack-testing-project`
- **Sistema evaluado:** BookStack v24.x
- **Tipo de sistema:** Plataforma wiki autohospedada para gestión de documentación
- **Estándar de referencia:** IEEE 29148 — Requisitos de sistemas y software
- **Versión:** 1.2 — Sprint 1

---

## 2. Requisitos funcionales

Los siguientes requisitos funcionales han sido derivados del análisis del sistema BookStack y de su documentación oficial. Cada requisito se vincula con un módulo funcional del sistema y con los casos de prueba que lo verifican.

### RF-01 — Gestión de libros
**Módulo:** Gestión de libros  
**Casos de prueba:** UT-BK-01 al UT-BK-05, IT-BK-01 al IT-BK-05

- RF-01.1: El sistema debe permitir crear un libro con nombre obligatorio y descripción opcional.
- RF-01.2: Al crear un libro, el sistema debe generar automáticamente un identificador amigable único a partir del nombre.
- RF-01.3: El sistema debe permitir editar el nombre y la descripción de un libro existente.
- RF-01.4: Al eliminar un libro, el sistema debe eliminar su contenido asociado conforme a las reglas de negocio definidas.
- RF-01.5: El listado de libros debe mostrar únicamente el contenido permitido para el usuario autenticado.

### RF-02 — Gestión de capítulos
**Módulo:** Gestión de capítulos  
**Casos de prueba:** UT-CH-01 al UT-CH-05

- RF-02.1: El sistema debe permitir crear capítulos dentro de un libro existente.
- RF-02.2: Los capítulos deben poder reordenarse dentro del libro.
- RF-02.3: Al eliminar un capítulo, el sistema debe eliminar su contenido asociado conforme a las reglas de negocio definidas.
- RF-02.4: Un capítulo debe respetar la configuración de acceso definida para el libro al que pertenece.

### RF-03 — Gestión de páginas
**Módulo:** Gestión de páginas  
**Casos de prueba:** UT-PG-01 al UT-PG-05

- RF-03.1: El sistema debe permitir crear páginas con contenido editable.
- RF-03.2: Cada actualización de una página debe generar una revisión histórica.
- RF-03.3: El sistema debe permitir restaurar una página a una revisión anterior.
- RF-03.4: El sistema debe permitir exportar el contenido de una página según los formatos soportados por el sistema.
- RF-03.5: Las páginas en estado borrador deben respetar las restricciones de visibilidad definidas por el sistema.

### RF-04 — Control de acceso por roles
**Módulo:** Permisos y roles  
**Casos de prueba:** UT-PM-01 al UT-PM-05, IT-PM-01 al IT-PM-06

- RF-04.1: El sistema debe permitir administrar el acceso a nivel de libro, capítulo y página.
- RF-04.2: El usuario administrador debe tener acceso completo a la administración del sistema.
- RF-04.3: El usuario editor debe poder crear y modificar contenido en los recursos autorizados.
- RF-04.4: El usuario lector debe tener acceso de solo lectura a los recursos permitidos.
- RF-04.5: Los permisos deben respetar la jerarquía de contenido definida por el sistema.
- RF-04.6: Un permiso definido en un nivel inferior debe poder sobrescribir la configuración heredada cuando aplique.
- RF-04.7: El contenido restringido no debe ser accesible para usuarios no autenticados.

### RF-05 — Gestión de usuarios
**Módulo:** Gestión de usuarios  
**Casos de prueba:** UT-US-01 al UT-US-05

- RF-05.1: El sistema debe permitir crear usuarios con nombre, correo electrónico y contraseña.
- RF-05.2: El correo electrónico de un usuario debe ser único.
- RF-05.3: El sistema debe validar la contraseña conforme a la política de seguridad definida.
- RF-05.4: El sistema debe permitir administrar la pertenencia de usuarios a grupos o roles.
- RF-05.5: El sistema debe admitir mecanismos de autenticación externa cuando estén habilitados.

### RF-06 — Búsqueda de contenido
**Módulo:** Búsqueda  
**Casos de prueba:** ST-03

- RF-06.1: El sistema debe indexar contenido de libros, capítulos y páginas para búsqueda.
- RF-06.2: La búsqueda debe retornar resultados relacionados con el texto ingresado por el usuario.
- RF-06.3: La búsqueda con un término inexistente debe retornar una respuesta vacía.
- RF-06.4: El sistema debe respetar los permisos del usuario al mostrar resultados.

### RF-07 — Identificadores amigables
**Módulo:** Slugs / identificadores amigables  
**Casos de prueba:** UT-SLG-01 al UT-SLG-05

- RF-07.1: El sistema debe generar identificadores amigables en formato legible a partir del nombre de la entidad.
- RF-07.2: El sistema debe normalizar caracteres especiales y eliminar signos no válidos.
- RF-07.3: Si el identificador ya existe, el sistema debe generar una variante única.
- RF-07.4: El sistema debe validar que el identificador generado cumpla con las restricciones de longitud.
- RF-07.5: El sistema debe rechazar entradas vacías o inválidas.

### RF-08 — API REST
**Módulo:** API  
**Casos de prueba:** IT-API-01 al IT-API-06

- RF-08.1: El sistema debe exponer una API REST para operaciones sobre los recursos principales.
- RF-08.2: Toda solicitud a la API debe autenticarse según el mecanismo definido.
- RF-08.3: La API debe responder con formato JSON.
- RF-08.4: La solicitud de un recurso inexistente debe retornar el código HTTP correspondiente.
- RF-08.5: La eliminación exitosa de un recurso debe retornar una respuesta sin contenido.

---

## 3. Requisitos no funcionales

Los siguientes requisitos no funcionales se derivan de las características del sistema y del modelo de calidad ISO/IEC 25010.

### RNF-01 — Rendimiento
**Atributo ISO 25010:** Eficiencia de desempeño

- RNF-01.1: La búsqueda de contenido indexado debe responder en un tiempo aceptable bajo carga normal.
- RNF-01.2: Las operaciones CRUD básicas vía interfaz o API deben completarse en tiempos consistentes bajo carga normal.
- RNF-01.3: El sistema debe soportar múltiples usuarios concurrentes sin degradación significativa.
- RNF-01.4: La generación de exportaciones de páginas extensas debe completarse en un tiempo razonable.

### RNF-02 — Seguridad
**Atributo ISO 25010:** Seguridad

- RNF-02.1: Las contraseñas deben almacenarse mediante un algoritmo de hashing seguro.
- RNF-02.2: El sistema debe proteger las operaciones sensibles contra ataques CSRF.
- RNF-02.3: Los tokens de acceso de la API deben generarse de forma segura.
- RNF-02.4: El acceso no autorizado a contenido restringido debe ser denegado.
- RNF-02.5: El sistema debe sanitizar contenido HTML para reducir el riesgo de XSS.

### RNF-03 — Mantenibilidad
**Atributo ISO 25010:** Mantenibilidad

- RNF-03.1: La cobertura de pruebas unitarias del código bajo prueba debe cumplir el umbral definido por el proyecto.
- RNF-03.2: El pipeline de integración continua debe ejecutar la suite de pruebas en un tiempo adecuado al proyecto.
- RNF-03.3: Las clases y módulos del sistema deben mantener una responsabilidad clara y acotada.

### RNF-04 — Portabilidad
**Atributo ISO 25010:** Portabilidad

- RNF-04.1: El sistema debe poder ejecutarse en entornos compatibles con la pila tecnológica definida por el proyecto.
- RNF-04.2: El sistema debe funcionar con las versiones de PHP soportadas por el proyecto.
- RNF-04.3: El sistema debe ser desplegable mediante Docker.
- RNF-04.4: El sistema debe poder utilizar motores de base de datos compatibles con el entorno de pruebas.

### RNF-05 — Usabilidad
**Atributo ISO 25010:** Usabilidad

- RNF-05.1: Un usuario nuevo debe poder realizar las tareas principales sin requerir asistencia adicional.
- RNF-05.2: Los mensajes de error deben ser claros y específicos.
- RNF-05.3: La interfaz debe ser usable en pantallas de distintos tamaños.

### RNF-06 — Fiabilidad
**Atributo ISO 25010:** Fiabilidad

- RNF-06.1: Las operaciones de escritura deben ser atómicas.
- RNF-06.2: El historial de revisiones de páginas debe preservarse correctamente.
- RNF-06.3: Las eliminaciones en cascada deben ejecutarse de forma consistente.

---

## 4. Matriz de trazabilidad

| Requisito | Sprint 1 (diseño) | Sprint 2 Unit | Sprint 2 Integración | Sprint 3 Sistema |
| --- | --- | --- | --- | --- |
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