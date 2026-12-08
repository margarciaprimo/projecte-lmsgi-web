# Registro de actividades de inteligencia artificial — IP Explorer

## IA-1
 1. main sirve para organizar el contenido principal dentro del body, y div sirve para agrupar contenido, listas, 2. <nav> 3. ventajas del SEO y facilidad en la busqueda posterior de las secciones. Ahora corrige mis respuestas
 2. Frase aprendida: He aprendido que el HTML semántico permite organizar mejor el contenido de una web mediante etiquetas como `<main>` y `<nav>`. A diferencia de `<div>`, estas etiquetas aportan significado y facilitan la comprensión y la accesibilidad de la página.

## IA-2 
Lista de las 3 mejoras que he hecho en mi proyecto IP Explorer:

1. Mejora de la navegación: he organizado las páginas con un menú común para facilitar el acceso a las diferentes secciones de la web.

2. Mejora de la accesibilidad: he utilizado HTML semántico y he revisado aspectos como los encabezados, los textos alternativos de las imágenes y la estructura del contenido.

3. Mejora de la documentación: he organizado la información del proyecto en archivos Markdown, incluyendo la memoria, los wireframes, la auditoría de accesibilidad y el informe de errores.

## IA-3

### 2. Decisiones sobre las sugerencias

Después de revisar las sugerencias de Gemini, he decidido aceptar las tres porque pueden mejorar la usabilidad y la accesibilidad de IP Explorer.

| Sugerencia | Decisión | Motivo |
|---|---|---|
| Cambiar «Detalle de IP» por «Estructura de la IP». | Aceptada | El nuevo nombre es más claro para los usuarios principiantes y explica mejor el contenido de la página. |
| Añadir `aria-current="page"` y destacar visualmente la página activa. | Aceptada | Ayuda a identificar en qué página se encuentra el usuario y facilita la navegación, especialmente para las personas que utilizan lectores de pantalla. |
| Revisar las rutas de los enlaces del menú. | Aceptada | Evita errores al navegar entre la página principal y las páginas de la carpeta `pages/`. |

He aceptado las tres propuestas porque son mejoras útiles para el proyecto. Antes de darlas por terminadas, tengo que comprobar que los cambios funcionan correctamente.

### 3. Evidencia: menú antes y después

**Menú antes de las mejoras:**

- Inicio
- Tipos de IP
- Detalle de IP
- Rangos IP

**Menú después de las mejoras propuestas:**

- Inicio
- Tipos de IP
- Estructura de la IP
- Rangos IP

Además, se propone indicar cuál es la página activa mediante `aria-current="page"` y comprobar que todos los enlaces funcionan correctamente.

**Conclusión:** la evaluación me ha permitido detectar que puedo mejorar el nombre de una sección, facilitar la orientación del usuario y prevenir errores en la navegación. Las mejoras se aplicarán y comprobarán en el código del proyecto.

## IA-4

#### Mini glosario

1. **HTML:** lenguaje que utilizamos para organizar el contenido de una página web, como los títulos, los párrafos, las imágenes y los enlaces.

2. **`lang`:** atributo que indica el idioma principal del documento HTML. Por ejemplo, `lang="es"` indica que la página está en español.

3. **`alt`:** atributo que proporciona un texto alternativo para describir una imagen cuando no se puede ver o cuando se utiliza un lector de pantalla.

4. **`meta viewport`:** etiqueta que ayuda a que la página se adapte al ancho de la pantalla del dispositivo, especialmente en móviles.

5. **Etiqueta semántica:** etiqueta HTML que describe el significado de una parte de la página, como `<nav>` para la navegación o `<main>` para el contenido principal.

#### Evidencia

He utilizado GitHub Copilot en VS Code para pedir una explicación del código HTML de mi página principal. La herramienta me ha ayudado a comprender mejor las etiquetas y los atributos utilizados. He guardado una captura del chat como evidencia de la actividad.

## IA-5

## Objetivo

Generar y comprender un menú de navegación HTML semántico y accesible para el proyecto IP Explorer.

## Código original generado por Copilot

Se incluye el código original proporcionado por GitHub Copilot, con la cabecera, el menú de navegación, el atributo `aria-label`, el atributo `aria-current="page"` y el enlace «Saltar al contenido».

## Código final revisado

He revisado el código generado y he adaptado las rutas de los enlaces a la estructura de IP Explorer. Las páginas secundarias utilizan rutas relativas desde la carpeta `pages/`. También se ha tenido en cuenta que el enlace para saltar al contenido debe apuntar al identificador `contenido` del elemento principal.

## Informe del validador HTML

- Herramienta: validador HTML del W3C.
- Archivo validado: `index.html`.
- Resultado: pendiente de completar con el resultado real.
- Correcciones: pendientes de registrar según los resultados de la validación.

## Conclusión

Esta actividad me ha permitido aprender cómo generar un menú accesible con GitHub Copilot y comprender la utilidad de los atributos `aria-label` y `aria-current`. También he aprendido a utilizar enlaces para saltar directamente al contenido principal y a comprobar el HTML con un validador.

## Evidencias adjuntas

1. Código original generado por Copilot.
2. Código final revisado e integrado en el proyecto.
3. Captura del resultado del validador HTML.


## IA-6. 

### 1. Lista de errores detectados

He revisado el código HTML generado por Copilot y he identificado cinco posibles errores o problemas.

| N.º | Error detectado | Corrección |
|---|---|---|
| 1 | La imagen no tiene el atributo `alt`. | Añadir un texto alternativo descriptivo si la imagen aporta información, o `alt=""` si es decorativa. |
| 2 | Se utiliza un `<h3>` después de un `<h1>` sin un encabezado `<h2>` previo. | Cambiar el `<h3>` por un `<h2>` para mantener una jerarquía de títulos más clara. |
| 3 | La primera fila de la tabla utiliza `<td>` en lugar de `<th>`. | Utilizar `<th scope="col">` para los encabezados «Dirección» y «Tipo». |
| 4 | El campo de texto del formulario no tiene una etiqueta `<label>` asociada. | Añadir una etiqueta visible vinculada al campo mediante los atributos `for` e `id`. |
| 5 | El formulario no especifica los atributos `method` ni `action`. | Revisar el funcionamiento previsto y especificar estos atributos cuando sea necesario. Su ausencia no constituye por sí sola un error de HTML. |

### 2. Otros problemas identificados por Copilot

Además de los cinco puntos iniciales, Copilot señaló otros aspectos que se podrían mejorar:

- **Falta de `<main>`:** el contenido principal no está identificado mediante esta etiqueta semántica.
- **Falta del atributo `name` en el campo:** el valor del campo no se incluirá en los datos enviados por el formulario si no tiene este atributo.
- **Falta de `<caption>` en la tabla:** añadir un título ayudaría a comprender qué información presenta.

### 3. Correcciones propuestas

Las principales correcciones consisten en añadir el texto alternativo de la imagen, organizar los encabezados, utilizar encabezados semánticos en la tabla y asociar una etiqueta al campo del formulario.

También se propone identificar el contenido principal mediante `<main>` y añadir un título a la tabla cuando resulte útil.

### 4. Verificación con Copilot

He pedido a GitHub Copilot que revisara mi lista. La herramienta confirmó que los problemas de la imagen, la tabla y la etiqueta del campo son problemas reales de accesibilidad. También explicó que la jerarquía de encabezados debe mejorarse, aunque saltarse un nivel no siempre supone automáticamente un incumplimiento, y que los atributos `method` y `action` no son obligatorios en todos los formularios.

### 5. Puntuación

**Puntuación: 4/5.**

He identificado los problemas de la imagen, la jerarquía de encabezados, la tabla y la etiqueta del formulario. El quinto punto, relativo a `method` y `action`, no es necesariamente un error, sino una mejora que depende del funcionamiento previsto.


## IA-7. 

### 1. Ejemplo de tabla accesible generado por Copilot

He pedido a GitHub Copilot una tabla HTML accesible para mostrar rangos de direcciones IPv4. La propuesta incluye tres rangos privados: `10.0.0.0/8`, `172.16.0.0/12` y `192.168.0.0/16`.

Copilot ha utilizado las siguientes etiquetas:

- `<table>`: organiza los datos en filas y columnas.
- `<caption>`: proporciona un título descriptivo para la tabla.
- `<thead>`: agrupa la fila de encabezados.
- `<th scope="col">`: identifica los encabezados de las columnas.
- `<tbody>`: agrupa las filas de datos.
- `<tr>`: representa una fila.
- `<td>`: contiene cada dato de la tabla.

### 2. Tabla final para IP Explorer

```html
<table>
  <caption>Ejemplos de rangos de direcciones IPv4</caption>
  <thead>
    <tr>
      <th scope="col">Rango IPv4</th>
      <th scope="col">Prefijo</th>
      <th scope="col">Tipo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>10.0.0.0 – 10.255.255.255</td>
      <td>/8</td>
      <td>Privado</td>
    </tr>
    <tr>
      <td>172.16.0.0 – 172.31.255.255</td>
      <td>/12</td>
      <td>Privado</td>
    </tr>
    <tr>
      <td>192.168.0.0 – 192.168.255.255</td>
      <td>/16</td>
      <td>Privado</td>
    </tr>
  </tbody>
</table>
```

### 3. Ficha detallada

La página `pages/detalle-ip.html` explica las características de las direcciones IPv4. Su contenido debe estar organizado mediante títulos claros y una estructura HTML semántica para facilitar la lectura y la comprensión.

La tabla de rangos permite consultar varios bloques de direcciones, mientras que la página de detalle sirve para explicar las características de una dirección IP.

### 4. Evidencia de Copilot

He utilizado GitHub Copilot para obtener un ejemplo de tabla accesible. La respuesta me ha permitido comprender la función de las etiquetas de encabezado y la importancia de asociar correctamente los títulos con los datos.

**Evidencia:** captura de pantalla de la respuesta de Copilot.

### 5. Conclusión

He aprendido que las tablas HTML deben tener una estructura clara y que etiquetas como `<caption>`, `<thead>` y `<th scope="col">` ayudan a comprender la información, especialmente al utilizar tecnologías de asistencia.


IA-8

# IA-8. Explícame como si tuviera 12 años

## Ficha 1. Ruta relativa

**¿Qué he aprendido?**

Una ruta relativa indica dónde se encuentra un archivo tomando como referencia la ubicación del archivo actual. Sirve para enlazar páginas, imágenes y otros recursos de una web.

**Analogía cotidiana:**

Es como dar indicaciones para encontrar una habitación dentro de una casa. Las indicaciones cambian dependiendo de dónde estés.

**Ejemplo en mi proyecto:**

Desde `index.html`, para acceder a la página de tipos de IP utilizo:

```html
<a href="pages/tipos-ip.html">Tipos de IP</a>
```

Desde una página situada dentro de `pages/`, utilizo `../index.html` para volver a la página principal.

**Error típico:**

Olvidar que una página está dentro de una subcarpeta y escribir una ruta incorrecta, provocando que el enlace no funcione.

## Ficha 2. JSON

**¿Qué he aprendido?**

JSON es un formato de texto que permite organizar información mediante pares de clave y valor. Es útil para almacenar y compartir datos de forma estructurada.

**Analogía cotidiana:**

Es como una ficha con campos: nombre, edad y ciudad. Cada dato tiene una etiqueta que indica qué información contiene.

**Ejemplo en mi proyecto:**

Una dirección IPv4 podría representarse así:

```json
{
  "direccion": "192.168.1.10",
  "tipo": "privada",
  "prefijo": 24
}
```

Este ejemplo representa los datos de una dirección IP y su prefijo. Es un ejemplo de formato, no una función implementada actualmente en la web.

**Error típico:**

Olvidar las comillas de las claves o utilizar comas incorrectamente, haciendo que el JSON no tenga una sintaxis válida.

## Ficha 3. Diseño responsive

**¿Qué he aprendido?**

El diseño responsive permite que una web se adapte a diferentes tamaños de pantalla, como ordenadores, tabletas y móviles.

**Analogía cotidiana:**

Es como una mochila que se organiza de manera diferente según el espacio disponible, para que todo siga siendo fácil de encontrar.

**Ejemplo en mi proyecto:**

IP Explorer debe poder consultarse desde un ordenador o un móvil. Para ello, los contenidos, las imágenes, los enlaces y las tablas deben adaptarse al ancho de la pantalla.

Tailwind CSS permite aplicar estilos diferentes según el tamaño del dispositivo.


## IA-9

### Objetivo

Comprobar mis conocimientos sobre HTML semántico, accesibilidad y navegación web mediante un test generado por Gemini.

### Realización

He pedido a Gemini un test de diez preguntas tipo test, con cuatro opciones por pregunta y nivel principiante. He respondido a las preguntas antes de consultar las soluciones y después he revisado las correcciones y explicaciones.

### Resultado obtenido

- **Nota:** pendiente de completar con el resultado real.
- **Preguntas falladas:** pendiente de revisar la corrección de Gemini.
- **Temas que necesito repasar:** pendiente de identificar según mis errores.

### Plan de repaso

1. Repasar las etiquetas semánticas, como `<header>`, `<nav>`, `<main>` y `<footer>`.
2. Revisar la accesibilidad de las imágenes, los formularios y las tablas HTML.
3. Practicar la navegación mediante enlaces y rutas relativas.
4. Comprender la utilidad de los atributos `alt`, `aria-label` y `aria-current`.

### Conclusión

La actividad me permite comprobar qué conceptos de HTML semántico, accesibilidad y navegación comprendo mejor y cuáles necesito seguir practicando.

### Evidencia

Captura del resultado final del test, con la nota obtenida y las correcciones de Gemini.


## IA-10. Revisión crítica: ¿la IA se equivocó?

### 1. Respuesta de la IA revisada

Durante la actividad IA-6, Copilot indicó que la ausencia de los atributos `method` y `action` en un formulario era un posible problema, aunque aclaró que no siempre constituye un error HTML.

### 2. Contraste de la información

He revisado esta afirmación y he comprobado que los atributos `method` y `action` no son obligatorios en todos los formularios HTML.

Si no se especifica `method`, el navegador utiliza `GET` por defecto. Si no se especifica `action`, el formulario se envía a la URL del documento actual.

Por tanto, la ausencia de estos atributos no hace que el código sea automáticamente incorrecto, aunque pueden ser necesarios para conseguir el comportamiento deseado.


### 3. Conclusión

La respuesta de Copilot era razonable, pero necesitaba una aclaración para no confundir una mejora de configuración con un error obligatorio de HTML. Esta revisión me ha enseñado que debo contrastar las respuestas de la inteligencia artificial con documentación técnica fiable y no aceptar automáticamente todo lo que genera.



## Registro de uso de IA

| Fecha | Herramienta | Prompt (resumen) | Qué aprendí | Cómo lo verifiqué | Qué modifiqué yo |
|---|---|---|---|---|---|
| 12/10 | Gemini | Explicar HTML semántico. | Para qué sirven las etiquetas HTML. | Contestando sus preguntas. | Escribí un resumen con mis palabras. |
| 12/10 | Gemini | Revisar la descripción de IP Explorer. | Qué información faltaba del proyecto. | Revisando las preguntas. | Completé la descripción. |
| 12/10 | Gemini | Evaluar el menú. | Cómo mejorar la navegación. | Revisando sus sugerencias. | Elegí las mejoras que aplicaría. |
| 22/10 | Copilot | Explicar mi HTML. | Qué significan algunas etiquetas y atributos. | Revisando el código. | Hice un pequeño glosario. |
| 22/10 | Copilot | Crear un menú accesible. | Cómo mejorar los enlaces y la navegación. | Revisando el código generado. | Adapté el ejemplo al proyecto. |
| 22/10 | Copilot | Encontrar errores en HTML. | Errores de accesibilidad y estructura. | Comparando mi lista con su respuesta. | Anoté los errores y las correcciones. |
| 22/10 | Copilot y Gemini | Revisar una tabla accesible. | Cómo organizar correctamente una tabla. | Revisando las explicaciones. | Preparé un ejemplo para IP Explorer. |
| 22/10 | Gemini | Explicar rutas relativas, JSON y diseño responsive. | Entender mejor estos tres conceptos. | Revisando los ejemplos. | Hice tres fichas. |
| 22/10 | Gemini | Hacer un test de HTML. | Qué temas necesito repasar. | Revisando las respuestas. | Preparé un plan de repaso. |
| 22/10 | Copilot y MDN | Comprobar una respuesta sobre formularios. | Que no todas las mejoras son errores obligatorios. | Consultando MDN. | Escribí mi conclusión. |