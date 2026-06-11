# Diseño de Casos de Pruebas Funcionales
**Hito:** 2 – Sprint 2  
**Técnica general:** Caja negra (sin acceso al código fuente)  
**Entorno:** QA compartido – BookStack desplegado en Docker  

---

## 1. Introducción

### 1.1 Propósito
Documentar el diseño de casos de prueba funcionales de caja negra aplicados a los requisitos funcionales del sistema BookStack, siguiendo las técnicas de partición de equivalencia, análisis de valores límite, tablas de decisión y transición de estados.

### 1.2 Alcance
Se cubren los 10 requisitos funcionales identificados (RF-001 al RF-010). El diseño aquí presente corresponde al entorno QA; la ejecución manual y registro de resultados se documenta en la página **Informe de Ejecución de Casos de Pruebas Funcionales**.

### 1.3 Referencias
- Wiki: Requisitos‐del‐Sistema
- Wiki: Plan de Pruebas Unitarias – Hito 2
- Consigna del Hito 2 – Ing. Robert Edison Arisaca Mamani
- Plantilla PLANTILLA-Diseño-Casos-Pruebas-Funcionales (UNSA)

---

## 2. Requisitos funcionales a cubrir

| Código | Nombre | Prioridad | Técnica aplicada |
|--------|--------|-----------|-----------------|
| RF-001 | Autenticación | Alta | Partición de equivalencia |
| RF-002 | Gestión de estantes | Media | Análisis de valores límite |
| RF-003 | Gestión de libros | Alta | Análisis de valores límite |
| RF-004 | Gestión de capítulos | Alta | Análisis de valores límite |
| RF-005 | Gestión de páginas | Alta | Transición de estados |
| RF-006 | Búsqueda de contenido | Alta | Partición de equivalencia |
| RF-007 | Roles y permisos | Alta | Tabla de decisión |
| RF-008 | Adjuntos e imágenes | Media | Análisis de valores límite |
| RF-009 | Exportación | Media | Partición de equivalencia |
| RF-010 | Administración de usuarios | Alta | Partición de equivalencia |

---

## 3. Metodología de diseño

### 3.1 Partición de equivalencia
Se identifican clases de equivalencia válidas e inválidas para cada campo o condición de entrada. Se diseña un caso por clase, minimizando redundancia y maximizando cobertura.

### 3.2 Análisis de valores límite
Se prueban los valores exactamente en el límite, justo por debajo y justo por encima de los límites definidos para campos con restricciones numéricas o de longitud.

### 3.3 Tablas de decisión
Se modelan combinaciones de condiciones independientes que producen acciones diferentes. Cada columna de la tabla es un caso de prueba.

### 3.4 Transición de estados
Se identifican los estados válidos del sistema y las transiciones entre ellos. Se diseña un caso por transición relevante.

---

## 4. Casos de prueba funcionales

### 4.1 RF-001 — Autenticación · Partición de Equivalencia

**Clases de equivalencia identificadas:**

| Campo | Clase válida | Clases inválidas |
|-------|-------------|------------------|
| Email | Email registrado, formato correcto | No registrado · Formato incorrecto · Vacío |
| Contraseña | Contraseña correcta del usuario | Incorrecta · Vacía |

---

#### CPF-001 — Login con credenciales válidas

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-001 – Autenticación |
| **Técnica** | Partición de equivalencia – Clase válida (email ✓ + contraseña ✓) |
| **Precondición** | BookStack desplegado en QA. Usuario registrado con email `admin@bookstack.test` y contraseña `Password123!`. Sin sesión activa. |
| **Datos de entrada** | Email: `admin@bookstack.test` / Contraseña: `Password123!` |
| **Pasos** | 1. Navegar a `http://<QA_HOST>/login`. 2. Ingresar email en "Email Address". 3. Ingresar contraseña en "Password". 4. Clic en "Sign In". |
| **Resultado esperado** | Redirige al Dashboard (`/`). Nombre del usuario visible en barra superior. Sin mensajes de error. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** |<img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/f0887ce7-af19-410e-b159-2ed2c0ad9c75" /> |

---

#### CPF-002 — Login con contraseña incorrecta

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-001 – Autenticación |
| **Técnica** | Partición de equivalencia – Clase inválida (contraseña incorrecta) |
| **Precondición** | Usuario `admin@bookstack.test` existe. Sin sesión activa. |
| **Datos de entrada** | Email: `admin@bookstack.test` / Contraseña: `ClaveEquivocada999` |
| **Pasos** | 1. Navegar a `/login`. 2. Ingresar email válido. 3. Ingresar contraseña incorrecta. 4. Clic en "Sign In". |
| **Resultado esperado** | Permanece en `/login`. Mensaje: "These credentials do not match our records". Campo contraseña vacío. Sin sesión creada. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/5c670e55-00e7-443a-9062-fb91f8c40763" /> |

---

#### CPF-003 — Login con email no registrado

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-001 – Autenticación |
| **Técnica** | Partición de equivalencia – Clase inválida (usuario inexistente) |
| **Precondición** | El email `fantasma@noexiste.com` no corresponde a ningún usuario. |
| **Datos de entrada** | Email: `fantasma@noexiste.com` / Contraseña: `CualquierClave1!` |
| **Pasos** | 1. Navegar a `/login`. 2. Ingresar email no registrado. 3. Ingresar contraseña. 4. Clic en "Sign In". |
| **Resultado esperado** | Permanece en `/login`. Mismo mensaje genérico que CPF-002 (no revela si el email existe). Sin sesión creada. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/00e938e0-2890-4f54-bb21-41a97ab46734" /> |

---

### 4.2 RF-002 — Gestión de Estantes · Análisis de Valores Límite

**Límites identificados:** El nombre de un estante (shelf) tiene longitud mínima de 1 carácter y máxima de 100 caracteres según la interfaz de BookStack.

| Valor | Caso |
|-------|------|
| 0 caracteres (vacío) | Límite inferior inválido |
| 1 carácter | Límite inferior válido |
| 100 caracteres | Límite superior válido |
| 101 caracteres | Límite superior inválido |

---

#### CPF-004 — Crear estante con nombre de 1 carácter (límite mínimo válido)

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-002 – Gestión de estantes |
| **Técnica** | Análisis de valores límite – límite inferior válido |
| **Precondición** | Usuario con rol Admin autenticado en QA. |
| **Datos de entrada** | Nombre: `A` (1 carácter) / Descripción: vacía |
| **Pasos** | 1. Navegar a "Shelves" → "New Shelf". 2. Ingresar `A` en el campo Name. 3. Dejar descripción vacía. 4. Clic en "Save Shelf". |
| **Resultado esperado** | El estante se crea exitosamente. Aparece en el listado de estantes con nombre "A". |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/b41e797c-81bb-460d-b0e6-5f9729082720" /> |

---

#### CPF-005 — Crear estante con nombre de 100 caracteres (límite superior válido)

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-002 – Gestión de estantes |
| **Técnica** | Análisis de valores límite – límite superior válido |
| **Precondición** | Usuario con rol Admin autenticado en QA. |
| **Datos de entrada** | Nombre: cadena de exactamente 100 caracteres: `Estante de prueba de límite superior para verificar la restricción máxima del campo nombre QA2026` |
| **Pasos** | 1. Navegar a "Shelves" → "New Shelf". 2. Copiar y pegar la cadena de 100 caracteres en Name. 3. Clic en "Save Shelf". |
| **Resultado esperado** | El estante se crea exitosamente con el nombre completo de 100 caracteres. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="420" alt="image" src="https://github.com/user-attachments/assets/6e76b283-03dc-41e7-a4e1-f441e13563e8" /> |

---

#### CPF-006 — Crear estante con nombre vacío (límite inferior inválido)

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-002 – Gestión de estantes |
| **Técnica** | Análisis de valores límite – límite inferior inválido |
| **Precondición** | Usuario con rol Admin autenticado en QA. |
| **Datos de entrada** | Nombre: vacío (sin caracteres) |
| **Pasos** | 1. Navegar a "Shelves" → "New Shelf". 2. Dejar el campo Name completamente vacío. 3. Clic en "Save Shelf". |
| **Resultado esperado** | El sistema no crea el estante. Muestra mensaje de validación indicando que el nombre es obligatorio. Permanece en el formulario. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/eafdb785-28e2-4406-9af8-2dc0fb7d6e97" /> |

---

### 4.3 RF-003 — Gestión de Libros · Análisis de Valores Límite

**Límites identificados:** Nombre del libro: 1–255 caracteres. Descripción: opcional, máximo 1000 caracteres.

---

#### CPF-007 — Crear libro con nombre válido (clase típica)

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-003 – Gestión de libros |
| **Técnica** | Análisis de valores límite – valor nominal |
| **Precondición** | Usuario con rol Editor o Admin autenticado en QA. |
| **Datos de entrada** | Nombre: `Manual de Pruebas QA 2026` / Descripción: `Libro de prueba para el Hito 2` |
| **Pasos** | 1. Navegar a "Books" → "New Book". 2. Ingresar nombre y descripción. 3. Clic en "Save Book". |
| **Resultado esperado** | El libro se crea y aparece en el listado de libros con el nombre indicado. El slug generado refleja el nombre (ej. `manual-de-pruebas-qa-2026`). |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/e6b88417-8dbd-4fa9-b7b1-956d84536a48" /> |

---

#### CPF-008 — Crear libro con nombre vacío (límite inferior inválido)

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-003 – Gestión de libros |
| **Técnica** | Análisis de valores límite – límite inferior inválido |
| **Precondición** | Usuario con rol Editor o Admin autenticado en QA. |
| **Datos de entrada** | Nombre: vacío / Descripción: `Descripción cualquiera` |
| **Pasos** | 1. Navegar a "Books" → "New Book". 2. Dejar Name vacío. 3. Ingresar descripción. 4. Clic en "Save Book". |
| **Resultado esperado** | El libro no se crea. El sistema muestra mensaje de validación en el campo Name. Permanece en el formulario. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/9d87ca5d-b000-44ec-936d-4d63d2197ac5" />
|

---

#### CPF-009 — Eliminar libro y verificar eliminación en cascada

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-003 – Gestión de libros |
| **Técnica** | Análisis de valores límite – prueba de integridad referencial |
| **Precondición** | Usuario Admin autenticado. Existe un libro "Libro Para Eliminar CPF-009" con al menos 1 capítulo y 1 página dentro. |
| **Datos de entrada** | Libro a eliminar: `Libro Para Eliminar CPF-009` |
| **Pasos** | 1. Navegar al libro "Libro Para Eliminar CPF-009". 2. Abrir el menú de opciones del libro (···). 3. Seleccionar "Delete Book". 4. Confirmar la eliminación en el diálogo. 5. Buscar en el sistema el capítulo y la página que estaban dentro. |
| **Resultado esperado** | El libro desaparece del listado. El capítulo y la página que contenía ya no son accesibles ni aparecen en búsquedas. No quedan registros huérfanos. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="420" alt="image" src="https://github.com/user-attachments/assets/b5bec3d6-99f6-4b90-8a96-9614611903d7" /> <img width="820" height="420" alt="image" src="https://github.com/user-attachments/assets/936fe4c1-dc4a-4b1f-8f86-6dcf149e66bf" /> |

---

### 4.4 RF-004 — Gestión de Capítulos · Análisis de Valores Límite

**Límites identificados:** Nombre del capítulo: 1–255 caracteres. Un capítulo debe pertenecer a un libro existente.

---

#### CPF-010 — Crear capítulo con nombre válido dentro de un libro

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-004 – Gestión de capítulos |
| **Técnica** | Análisis de valores límite – valor nominal |
| **Precondición** | Usuario Editor o Admin autenticado. Existe un libro "Libro Base CPF" en el sistema. |
| **Datos de entrada** | Libro padre: `Libro Base CPF` / Nombre de capítulo: `Capítulo 1: Introducción` |
| **Pasos** | 1. Navegar al libro "Libro Base CPF". 2. Clic en "New Chapter". 3. Ingresar el nombre del capítulo. 4. Clic en "Save Chapter". |
| **Resultado esperado** | El capítulo aparece dentro del libro con el nombre indicado. Se genera un slug automático. El orden de presentación lo ubica al final del libro. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | 
<img width="820" height="420" alt="image" src="https://github.com/user-attachments/assets/ff34edf7-8e65-42fd-83a1-3295cbb6e2a6" />
 |

---

#### CPF-011 — Crear capítulo con nombre vacío (límite inválido)

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-004 – Gestión de capítulos |
| **Técnica** | Análisis de valores límite – límite inferior inválido |
| **Precondición** | Usuario Editor o Admin autenticado. Existe un libro "Libro Base CPF". |
| **Datos de entrada** | Nombre de capítulo: vacío |
| **Pasos** | 1. Navegar al libro "Libro Base CPF". 2. Clic en "New Chapter". 3. Dejar Name vacío. 4. Clic en "Save Chapter". |
| **Resultado esperado** | El capítulo no se crea. Mensaje de validación en el campo Name. Permanece en el formulario. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | 
<img width="820" height="420" alt="image" src="https://github.com/user-attachments/assets/026d0035-b63e-4982-b13b-daf0bb539bf0" />
|

---

#### CPF-012 — Reordenar capítulos dentro de un libro

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-004 – Gestión de capítulos |
| **Técnica** | Análisis de valores límite – transición de orden |
| **Precondición** | Usuario Admin autenticado. Libro "Libro Base CPF" con al menos 2 capítulos: "Capítulo A" (posición 1) y "Capítulo B" (posición 2). |
| **Datos de entrada** | Acción: arrastrar "Capítulo B" a la posición 1 mediante la interfaz de ordenación. |
| **Pasos** | 1. Navegar al libro "Libro Base CPF". 2. Acceder a "Sort Book Content" (icono de orden). 3. Arrastrar "Capítulo B" por encima de "Capítulo A". 4. Guardar el nuevo orden. 5. Recargar la página del libro. |
| **Resultado esperado** | "Capítulo B" aparece en primera posición y "Capítulo A" en segunda. El orden persiste tras recargar la página. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/62819a1c-0c5c-4120-a83c-0e6077ce75e4" /> |

---

### 4.5 RF-005 — Gestión de Páginas · Transición de Estados

**Diagrama de estados:**

```
[BORRADOR] ---(publicar)---> [PUBLICADA]
[PUBLICADA] ---(editar y guardar como borrador)---> [BORRADOR]
[PUBLICADA] ---(editar y actualizar)---> [PUBLICADA (nueva revisión)]
[PUBLICADA] ---(restaurar revisión anterior)---> [PUBLICADA (revisión previa)]
```

---

#### CPF-013 — Crear página y publicarla (Borrador → Publicada)

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-005 – Gestión de páginas |
| **Técnica** | Transición de estados – estado inicial a Publicada |
| **Precondición** | Usuario Editor o Admin autenticado. Existe un capítulo "Capítulo 1: Introducción" dentro de "Libro Base CPF". |
| **Datos de entrada** | Título: `Página de Bienvenida CPF-013` / Contenido: `Este es el contenido de prueba.` |
| **Pasos** | 1. Navegar al capítulo. 2. Clic en "New Page". 3. Ingresar título y contenido. 4. Clic en "Save Page" (publicar, no borrador). |
| **Resultado esperado** | La página aparece en el capítulo con el título indicado. La URL contiene el slug generado. El contenido es visible para cualquier usuario con acceso al libro. No aparece indicador de borrador. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="1919" height="907" alt="image" src="https://github.com/user-attachments/assets/aa0f1a0a-78a4-4e1b-bbf1-725e8805911a" /> <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/0a6fb01e-4b84-46dc-83b7-483b5c00c7a2" /> <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/7a0e5eaf-e99c-4a82-ad07-74cdbe4886f0" /> |

---

#### CPF-014 — Guardar página como borrador (Publicada → Borrador)

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-005 – Gestión de páginas |
| **Técnica** | Transición de estados – Publicada a Borrador |
| **Precondición** | Usuario Editor o Admin autenticado. La página `Página de Bienvenida CPF-013` existe y está publicada. |
| **Datos de entrada** | Acción: editar la página y guardar como borrador usando "Save Draft". |
| **Pasos** | 1. Navegar a "Página de Bienvenida CPF-013". 2. Clic en "Edit". 3. Modificar el contenido (agregar texto). 4. Clic en la flecha junto a "Save Page" → seleccionar "Save Draft". |
| **Resultado esperado** | La página muestra indicador visual de borrador (ej. banner "Draft"). El contenido modificado no es visible para otros usuarios hasta ser publicado. El autor ve el borrador. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/61449504-805e-4e28-b4b3-e9c4ae36bcf4" /> |

---

#### CPF-015 — Restaurar revisión anterior de una página

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-005 – Gestión de páginas |
| **Técnica** | Transición de estados – restauración de revisión histórica |
| **Precondición** | Usuario Admin autenticado. La página "Página de Bienvenida CPF-013" tiene al menos 2 revisiones en su historial (la original y la del paso CPF-014). |
| **Datos de entrada** | Acción: restaurar la primera revisión (contenido original: `Este es el contenido de prueba.`). |
| **Pasos** | 1. Navegar a la página. 2. Acceder a "Page Revisions" (menú ···). 3. Identificar la revisión más antigua. 4. Clic en "Restore" sobre esa revisión. 5. Confirmar la restauración. |
| **Resultado esperado** | El contenido de la página vuelve al estado de la revisión seleccionada. La restauración genera una nueva entrada en el historial de revisiones. El contenido nuevo (del borrador) ya no se muestra como versión actual. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/a1b62a09-c2ae-443e-877e-3d9127b17b40" /> <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/06b19b49-4e62-4685-9d27-dfd0a99ae5bd" /> |

---

### 4.6 RF-006 — Búsqueda de Contenido · Partición de Equivalencia

**Clases de equivalencia:**

| Entrada | Clase válida | Clases inválidas |
|---------|-------------|-----------------|
| Término de búsqueda | Término que existe en el contenido indexado | Término inexistente · Cadena vacía · Solo espacios |

---

#### CPF-016 — Buscar término existente y obtener resultados

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-006 – Búsqueda de contenido |
| **Técnica** | Partición de equivalencia – clase válida (término existente) |
| **Precondición** | Usuario autenticado. Existe al menos una página con la palabra "bienvenida" en su contenido (ej. la creada en CPF-013). |
| **Datos de entrada** | Término de búsqueda: `bienvenida` |
| **Pasos** | 1. Hacer clic en el campo de búsqueda en la barra superior. 2. Ingresar `bienvenida`. 3. Presionar Enter o clic en el ícono de búsqueda. |
| **Resultado esperado** | Se muestra una página de resultados con al menos 1 resultado agrupado por tipo (página). El resultado enlaza a "Página de Bienvenida CPF-013". |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="420" alt="image" src="https://github.com/user-attachments/assets/e44f41dc-4fab-477a-ab32-abd250c3bbf4" /> |

---

#### CPF-017 — Buscar término inexistente y obtener lista vacía

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-006 – Búsqueda de contenido |
| **Técnica** | Partición de equivalencia – clase inválida (término sin resultados) |
| **Precondición** | Usuario autenticado. El término `xyzqwerty99zxcv` no existe en ningún contenido del sistema. |
| **Datos de entrada** | Término de búsqueda: `xyzqwerty99zxcv` |
| **Pasos** | 1. Hacer clic en el campo de búsqueda. 2. Ingresar el término. 3. Presionar Enter. |
| **Resultado esperado** | El sistema muestra la página de resultados vacía o un mensaje indicando que no hay resultados. No genera errores ni excepciones. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/e21bab7b-debe-4c34-8ffa-666a480f7da7" /> |

---

#### CPF-018 — Verificar que búsqueda respeta permisos del usuario

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-006 – Búsqueda de contenido |
| **Técnica** | Partición de equivalencia – clase de acceso restringido |
| **Precondición** | Existe un libro "Libro Privado CPF-018" configurado como restringido (solo Admin puede verlo). Usuario `viewer@bookstack.test` autenticado. Dentro del libro hay una página con la palabra `secreto`. |
| **Datos de entrada** | Término de búsqueda: `secreto` (desde la sesión del Viewer) |
| **Pasos** | 1. Iniciar sesión como Viewer. 2. Buscar el término `secreto`. 3. Revisar los resultados obtenidos. |
| **Resultado esperado** | El Viewer no obtiene ningún resultado que corresponda al contenido del libro restringido. El contenido privado no aparece en resultados aunque el término esté en él. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | 
<img width="1919" height="911" alt="image" src="https://github.com/user-attachments/assets/cdd343aa-33be-4e80-8e35-6f59a0cf5ff6" />
|

---

### 4.7 RF-007 — Roles y Permisos · Tabla de Decisión

**Tabla de decisión — Acción: Editar una página:**

| Condición \ Regla | R1 | R2 | R3 | R4 |
|-------------------|----|----|----|----|
| Rol del usuario | Admin | Editor | Viewer | Editor |
| Permiso explícito en el libro | N/A | Heredado (sin restricción) | N/A | Denegado (override) |
| **¿Puede editar la página?** | ✅ Sí | ✅ Sí | ❌ No | ❌ No |

---

#### CPF-019 — Admin edita cualquier página sin restricción (Regla R1)

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-007 – Roles y permisos |
| **Técnica** | Tabla de decisión – Regla R1 |
| **Precondición** | Usuario Admin autenticado. Existe "Página de prueba R1" en cualquier libro. |
| **Datos de entrada** | Nuevo contenido: `Contenido editado por Admin – CPF-019` |
| **Pasos** | 1. Navegar a la página. 2. Clic en "Edit". 3. Modificar el contenido. 4. Clic en "Save Page". |
| **Resultado esperado** | El sistema guarda los cambios. El historial de revisiones registra la edición. Sin mensajes de error o restricción. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="1919" height="912" alt="image" src="https://github.com/user-attachments/assets/5386a182-7d79-4f80-8533-cefa958cfbc5" /> 
<img width="1919" height="908" alt="image" src="https://github.com/user-attachments/assets/bb9084b1-20fc-4cd2-8252-f57b092bcd9f" /> |

---

#### CPF-020 — Viewer intenta editar página y es denegado (Regla R3)

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-007 – Roles y permisos |
| **Técnica** | Tabla de decisión – Regla R3 |
| **Precondición** | Usuario `viewer@bookstack.test` con rol Viewer autenticado. Existe una página pública visible. |
| **Datos de entrada** | Acción: intentar acceder a la URL de edición de la página. |
| **Pasos** | 1. Iniciar sesión como Viewer. 2. Navegar a cualquier página. 3. Verificar presencia del botón "Edit". 4. Intentar acceder a la URL `/edit` de la página directamente. |
| **Resultado esperado** | El botón "Edit" no aparece en la interfaz para el Viewer. Acceso directo a la URL devuelve HTTP 403 o redirige con mensaje de permiso denegado. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/86798e52-6a52-4474-aa18-cf9f163cde95" /> |

---

#### CPF-021 — Editor bloqueado por permiso explícito denegado en libro (Regla R4)

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-007 – Roles y permisos |
| **Técnica** | Tabla de decisión – Regla R4 |
| **Precondición** | Admin configuró "Libro Restringido CPF-021" con permisos explícitos: rol Editor tiene solo "View" (sin Edit/Delete). Usuario `editor@bookstack.test` con rol Editor global autenticado. |
| **Datos de entrada** | Acción: intentar editar una página dentro de "Libro Restringido CPF-021". |
| **Pasos** | 1. Iniciar sesión como Editor. 2. Navegar al libro restringido. 3. Abrir una página. 4. Verificar botón Edit. 5. Intentar acceso directo a URL de edición. |
| **Resultado esperado** | Botón Edit no visible dentro del libro restringido. URL directa retorna 403. El Editor puede leer las páginas (permiso View concedido) pero no editarlas. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/42f6bc25-fe4d-4356-8958-d3fb0b20a6e5" /> |

---

### 4.8 RF-008 — Adjuntos e Imágenes · Análisis de Valores Límite

**Límites identificados:** Tamaño máximo de archivo adjunto configurado por defecto en BookStack: 50 MB. Tipos permitidos: según configuración del admin (por defecto: imágenes png/jpg/gif, pdf, docx, etc.).

---

#### CPF-022 — Subir imagen válida a una página

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-008 – Adjuntos e imágenes |
| **Técnica** | Análisis de valores límite – valor dentro del rango válido |
| **Precondición** | Usuario Editor o Admin autenticado. Existe una página editable. Se tiene una imagen PNG de tamaño menor a 50 MB. |
| **Datos de entrada** | Archivo: `logo-prueba.png` (< 1 MB, formato PNG) |
| **Pasos** | 1. Navegar a una página y clic en "Edit". 2. En el editor, clic en el ícono de imagen. 3. Seleccionar "Upload Image" y cargar `logo-prueba.png`. 4. Guardar la página. |
| **Resultado esperado** | La imagen se sube correctamente y se muestra incrustada en el contenido de la página. Se genera una URL de la imagen en el servidor de BookStack. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/9181f60e-6a66-4a55-b081-7f22de855293" /> 
<img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/f13d1052-9581-43c9-ba42-7a721f58e118" />
 |

---

#### CPF-023 — Intentar subir archivo con extensión no permitida

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-008 – Adjuntos e imágenes |
| **Técnica** | Análisis de valores límite – clase inválida (tipo no permitido) |
| **Precondición** | Usuario Editor o Admin autenticado. Se tiene un archivo `.exe` disponible. |
| **Datos de entrada** | Archivo: `malware-simulado.exe` (extensión .exe, no permitida) |
| **Pasos** | 1. Navegar a una página y clic en "Edit". 2. En el editor, acceder a la galería de imágenes o la sección de adjuntos. 3. Intentar subir `malware-simulado.exe`. |
| **Resultado esperado** | El sistema rechaza el archivo con un mensaje de error indicando que el tipo de archivo no está permitido. El archivo no se almacena en el servidor. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/e099ccc0-c338-4842-a44b-69111fbced39" /> |

---

#### CPF-024 — Adjuntar un archivo PDF válido a una página

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-008 – Adjuntos e imágenes |
| **Técnica** | Análisis de valores límite – valor nominal (adjunto de tipo documento) |
| **Precondición** | Usuario Editor o Admin autenticado. Existe una página editable. Se tiene un PDF menor a 50 MB. |
| **Datos de entrada** | Archivo: `informe-prueba.pdf` (< 5 MB, formato PDF) |
| **Pasos** | 1. Navegar a la página. 2. Acceder a la sección "Attachments" (pestaña de adjuntos). 3. Clic en "Attach a file". 4. Seleccionar `informe-prueba.pdf`. 5. Guardar la página. |
| **Resultado esperado** | El PDF aparece como adjunto en la sección de adjuntos de la página. Se puede descargar haciendo clic en el enlace generado. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/baff60aa-68f9-4af6-bab1-a773033e04cd" /> |

---

### 4.9 RF-009 — Exportación · Partición de Equivalencia

**Clases de equivalencia:** BookStack permite exportar páginas en múltiples formatos: HTML, PDF, Markdown, y texto plano. Cada formato es una clase válida. El intento de exportar sin contenido o desde un contexto sin permisos es clase inválida.

---

#### CPF-025 — Exportar página a PDF

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-009 – Exportación |
| **Técnica** | Partición de equivalencia – clase válida (formato PDF) |
| **Precondición** | Usuario autenticado con acceso a la página. Existe "Página de Bienvenida CPF-013" con contenido. |
| **Datos de entrada** | Acción: exportar la página en formato PDF. |
| **Pasos** | 1. Navegar a la página. 2. Abrir el menú de opciones (···). 3. Seleccionar "Export" → "PDF". 4. Esperar que el archivo se descargue. |
| **Resultado esperado** | Se descarga un archivo `.pdf` con el contenido de la página. El PDF abre correctamente y refleja el contenido y título de la página. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/1bc4ad29-c7d6-4215-b989-1c1ba903b56c" /> 
<img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/ad200ac7-ad83-407b-95b4-29caf7a4ec18" /> |

---

#### CPF-026 — Exportar página a Markdown

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-009 – Exportación |
| **Técnica** | Partición de equivalencia – clase válida (formato Markdown) |
| **Precondición** | Usuario autenticado con acceso a la página. |
| **Datos de entrada** | Acción: exportar en formato Markdown. |
| **Pasos** | 1. Navegar a la página. 2. Abrir el menú ···. 3. Seleccionar "Export" → "Markdown". 4. Esperar la descarga. |
| **Resultado esperado** | Se descarga un archivo `.md` con el contenido de la página convertido a sintaxis Markdown. Las etiquetas HTML del editor se convierten a equivalentes Markdown. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/cece41ca-ebab-4cd3-9316-0fd3ba90433e" /> |

---

#### CPF-027 — Viewer sin permiso intenta exportar página de libro restringido

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-009 – Exportación |
| **Técnica** | Partición de equivalencia – clase inválida (sin acceso al contenido) |
| **Precondición** | Usuario Viewer autenticado. "Libro Privado CPF-018" tiene permisos configurados: Viewer no tiene acceso. |
| **Datos de entrada** | Acción: intentar acceder a la URL de exportación directamente (`/books/<slug>/export/pdf`). |
| **Pasos** | 1. Iniciar sesión como Viewer. 2. Intentar acceder a la URL de exportación PDF de una página del libro restringido. |
| **Resultado esperado** | El sistema devuelve HTTP 403 o redirige con mensaje de permiso denegado. El PDF no se genera ni descarga. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/01e3d47c-bd31-49fe-9d4b-df3a3f6c7908" /> |

---

### 4.10 RF-010 — Administración de Usuarios · Partición de Equivalencia

**Clases de equivalencia:**

| Acción | Clase válida | Clases inválidas |
|--------|-------------|-----------------|
| Crear usuario | Email único, nombre no vacío, rol asignado | Email duplicado · Email sin formato · Nombre vacío · Sin rol |
| Asignar rol | Rol existente en el sistema | Rol inexistente |

---

#### CPF-028 — Admin crea nuevo usuario con datos válidos

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-010 – Administración de usuarios |
| **Técnica** | Partición de equivalencia – clase válida |
| **Precondición** | Usuario Admin autenticado. El email `nuevo.tester@bookstack.test` no existe en el sistema. |
| **Datos de entrada** | Nombre: `Nuevo Tester` / Email: `nuevo.tester@bookstack.test` / Rol: `Editor` / Contraseña: `TestPass123!` |
| **Pasos** | 1. Navegar a "Settings" → "Users". 2. Clic en "Add New User". 3. Completar nombre, email, contraseña y rol. 4. Clic en "Save". |
| **Resultado esperado** | El usuario aparece en el listado de usuarios. Al iniciar sesión con `nuevo.tester@bookstack.test`, el sistema permite el acceso con rol Editor. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/23d2f285-01ac-4c92-bff1-f8147e6bc5a5" />
<img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/4e865415-9946-4b3e-82a8-f6104fc707bb" /> |

---

#### CPF-029 — Admin intenta crear usuario con email ya registrado

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-010 – Administración de usuarios |
| **Técnica** | Partición de equivalencia – clase inválida (email duplicado) |
| **Precondición** | Usuario Admin autenticado. El email `admin@bookstack.test` ya existe en el sistema. |
| **Datos de entrada** | Nombre: `Duplicado Test` / Email: `admin@bookstack.test` / Rol: `Viewer` |
| **Pasos** | 1. Navegar a "Settings" → "Users". 2. Clic en "Add New User". 3. Ingresar datos con el email ya registrado. 4. Clic en "Save". |
| **Resultado esperado** | El sistema no crea el usuario. Muestra mensaje de error indicando que el email ya está en uso. Permanece en el formulario. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/db5bc719-f383-482e-a6ef-ecd99efc78f1" /> |

---

#### CPF-030 — Admin cambia rol de usuario existente

| Campo | Detalle |
|-------|---------|
| **RF vinculado** | RF-010 – Administración de usuarios |
| **Técnica** | Partición de equivalencia – clase válida (cambio de rol) |
| **Precondición** | Usuario Admin autenticado. El usuario "Nuevo Tester" (creado en CPF-028) existe con rol Editor. |
| **Datos de entrada** | Nuevo rol para "Nuevo Tester": `Viewer` |
| **Pasos** | 1. Navegar a "Settings" → "Users". 2. Clic en "Nuevo Tester". 3. En la sección de roles, desmarcar "Editor" y marcar "Viewer". 4. Clic en "Save". 5. Iniciar sesión como "Nuevo Tester" y verificar que ya no puede editar contenido. |
| **Resultado esperado** | El perfil del usuario refleja el nuevo rol Viewer. Al iniciar sesión como ese usuario, el botón "Edit" no aparece en las páginas. |
| **Resultado obtenido** | El sistema se comportó conforme al resultado esperado. |
| **Estado** | **PASS** |
| **Evidencia** | <img width="820" height="480" alt="image" src="https://github.com/user-attachments/assets/6d8eedff-ff06-4a01-bec8-e6d2436e696a" /> |

---

## 5. Matriz de trazabilidad

| RF | CPF asignados | Técnica | Casos mínimos | Casos diseñados |
|----|--------------|---------|--------------|----------------|
| RF-001 | CPF-001, CPF-002, CPF-003 | Partición de equivalencia | 3 | 3 |
| RF-002 | CPF-004, CPF-005, CPF-006 | Análisis de valores límite | 3 | 3 |
| RF-003 | CPF-007, CPF-008, CPF-009 | Análisis de valores límite | 3 | 3 |
| RF-004 | CPF-010, CPF-011, CPF-012 | Análisis de valores límite | 3 | 3 |
| RF-005 | CPF-013, CPF-014, CPF-015 | Transición de estados | 3 | 3 |
| RF-006 | CPF-016, CPF-017, CPF-018 | Partición de equivalencia | 3 | 3 |
| RF-007 | CPF-019, CPF-020, CPF-021 | Tabla de decisión | 3 | 3 |
| RF-008 | CPF-022, CPF-023, CPF-024 | Análisis de valores límite | 3 | 3 |
| RF-009 | CPF-025, CPF-026, CPF-027 | Partición de equivalencia | 3 | 3 |
| RF-010 | CPF-028, CPF-029, CPF-030 | Partición de equivalencia | 3 | 3 |
| **TOTAL** | **30 casos** | | **30** | **30** |

---

## 6. Conclusiones

- Se diseñaron 30 casos de prueba funcionales de caja negra, cubriendo los 10 RF identificados, superando el mínimo de 30 casos establecido para el Hito 2.
- Se aplicaron las cuatro técnicas indicadas por la consigna: partición de equivalencia (RF-001, RF-006, RF-009, RF-010), análisis de valores límite (RF-002, RF-003, RF-004, RF-008), tabla de decisión (RF-007) y transición de estados (RF-005).
- Los casos están diseñados para ejecución **manual** en el entorno QA compartido (BookStack Docker), sin acceso al código fuente, según la consigna del docente.
- La ejecución y registro de resultados se documentan en la página **Informe de Ejecución de Casos de Pruebas Funcionales**.

---

*Diseño de Casos de Pruebas Funcionales — BookStack Testing · UNSA 2026 · 10.Jun.2026*