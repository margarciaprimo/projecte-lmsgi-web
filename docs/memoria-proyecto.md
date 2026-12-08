# Memoria descriptiva del proyecto IP Explorer

# Ficha técnica del proyecto IP Explorer

| Campo | Descripción |
|---|---|
| **Nombre y eslogan** | IP Explorer. «Explora tu IP, comprende tu red». |
| **Descripción en una frase** | Web educativa para conocer las direcciones IPv4 y aprender a interpretar sus características de red. |
| **Público objetivo** | Estudiantes de ASIR y personas que están aprendiendo informática y redes. |
| **Objetivo principal** | Permitir analizar una dirección IPv4 y comprender los datos de su red. |
| **Menú principal** | Inicio, Calculadora IPv4, Tipos de IPv4, Subredes y Guía de uso. |
| **Las 10 páginas** | Inicio, Calculadora IPv4, Tipos de IPv4, Detalle de una IP, Subredes, Rangos IPv4, Máscaras y prefijos, Guía de uso, Preguntas frecuentes y Acerca del proyecto. |
| **Funcionalidades imprescindibles** | Introducir una IPv4 y una máscara o prefijo; validar los datos; calcular la red, el broadcast y el rango de hosts; mostrar los resultados en una ficha y consultar los rangos privados. |
| **Datos JSON / XML / RSS** | JSON para ejemplos de direcciones IPv4; XML para representar rangos y realizar consultas XPath; RSS para publicar novedades educativas, si se implementa. |
| **Paleta y tipografías** | Fondo `#F7F5EF`, texto `#475569`, verde oscuro `#294B3A`, verde medio `#315B40` y verde claro `#DDE9DF`. Tipografía sans-serif. |
| **Estructura de carpetas** | `index.html`, `pages/`, `images/`, `docs/` y `evidencias/`, con posibles carpetas futuras `css/`, `js/` y `data/`. |


## A. Identidad y propósito del sitio
## B. Público objetivo
## C. Contenidos y las 10 páginas
## D. Menú de navegación
## E. Funcionalidades
## F. Diseño visual y experiencia
## G. Organización técnica y planificación
## H. Reflexión y autoevaluación


## A. Identidad y propósito del sitio

### 1. Nombre y eslogan
El proyecto se llama IP Explorer porque permite explorar y comprender información relacionada con direcciones IPv4.

Eslogan: «Explora tu IP, comprende tu red».

### 2. Descripción del sitio
IP Explorer es una web educativa centrada en el análisis de direcciones IPv4. Su función principal será permitir al usuario introducir una dirección IP y una máscara de red o prefijo CIDR para obtener información sobre la configuración de la red. También incluirá páginas informativas para aprender conceptos básicos de direccionamiento IPv4.

### 3. Necesidad que resuelve
El proyecto pretende facilitar la consulta y comprensión de datos de una dirección IPv4 sin tener que realizar manualmente todos los cálculos de red.

### 4. Objetivos
- Objetivo principal: calcular y mostrar información de una dirección IPv4.
- Objetivo secundario: explicar conceptos básicos de direccionamiento y subredes.
- Objetivo secundario: presentar los resultados de forma clara y organizada.

### 5. Acción del visitante
El visitante podrá conocer el propósito de la herramienta, acceder a la calculadora y consultar información sobre los resultados. La acción principal será introducir una dirección IPv4 y consultar sus datos.


### 6. Webs similares y diferenciación

He tomado como referencia dos herramientas de cálculo de redes:

- **W3Schools — IP Subnet Calculator:** permite introducir una dirección IPv4 y un prefijo CIDR para obtener la dirección de red, el broadcast, la máscara y el rango de hosts. Su punto fuerte es que muestra resultados concretos y ejemplos. <https://www.w3schools.com/tools/tool_subnet_calculator.php>
- **AP Interactive — Calculadora de subredes:** permite calcular información de IPv4 e IPv6, dividir redes en subredes y comprobar si una dirección pertenece a un rango. <https://apinteractive.es/tools/subnet-calculator>

IP Explorer se diferenciará por su enfoque educativo para estudiantes de ASIR, con explicaciones en español, ejemplos guiados y una presentación sencilla de los conceptos básicos. Como mejora, se priorizará que cada resultado incluya una explicación que ayude a comprenderlo, no solo el valor calculado.

### 7. Responsable
Proyecto educativo individual desarrollado por una estudiante del ciclo formativo de grado superior de ASIR.

### 8. Tono de comunicación
Se utilizará un tono claro, didáctico y técnico, pero comprensible para personas que están aprendiendo redes.


## B. Público objetivo

### 9. Usuario principal
El usuario principal será un estudiante de informática o de redes, de entre 16 y 25 años, con conocimientos básicos de direccionamiento IPv4. Utilizará principalmente un ordenador para consultar información y realizar ejercicios de redes.

### 10. Segundo perfil de usuario
El segundo perfil será una persona que esté empezando a aprender redes y necesite explicaciones sencillas para comprender las direcciones IPv4, las máscaras y las subredes.

### 11. Dudas del usuario
- ¿Qué tipo de dirección IPv4 estoy utilizando?
- ¿Qué máscara o prefijo corresponde a mi dirección?
- ¿Cuál es la dirección de red?
- ¿Cuál es la dirección de broadcast?
- ¿Cuántos hosts utilizables tiene la red?
- ¿Cómo puedo interpretar los resultados?

### 12. Accesibilidad
La web tendrá textos legibles, contraste suficiente entre texto y fondo, imágenes con texto alternativo y navegación mediante teclado. También se utilizarán etiquetas HTML semánticas y formularios con etiquetas claras.

### 13. Idiomas
La web estará inicialmente en español. Las páginas utilizarán el atributo `lang="es"` para indicar el idioma principal del contenido.

### 14. Dispositivos
Se priorizará una experiencia cómoda tanto en ordenador como en móvil. En pantallas pequeñas, el contenido y el menú se adaptarán al ancho disponible y la tabla podrá consultarse sin perder información.


## C. Contenidos y las 10 páginas

### 15/16 Lista de las 10 páginas

#### 1. Inicio — `index.html`
**Título visible:** IP Explorer.

Presentará el proyecto y explicará su finalidad educativa. Incluirá la infografía sobre la estructura de una dirección IPv4 y enlaces a las principales secciones de la web. Su objetivo será que el visitante comprenda rápidamente para qué sirve IP Explorer y pueda acceder a sus contenidos.

#### 2. Calculadora IPv4 — `pages/calculadora-ip.html`
**Título visible:** Calculadora IPv4.

Permitirá introducir una dirección IPv4 y una máscara de red decimal o un prefijo CIDR. Cuando se implemente la funcionalidad, JavaScript validará los datos y mostrará información como la dirección de red, el broadcast, el rango de hosts y el número de hosts utilizables.

#### 3. Tipos de IPv4 — `pages/tipos-ip.html`
**Título visible:** Tipos de IPv4.

Explicará las diferencias entre las direcciones privadas, públicas y loopback mediante definiciones y ejemplos. Su objetivo será ayudar al usuario a reconocer las principales categorías de direcciones IPv4 y comprender sus usos.

#### 4. Detalle de una IP — `pages/detalle-ip.html`
**Título visible:** Ficha técnica de una dirección IPv4.

Presentará una ficha de ejemplo de la dirección `192.168.1.10/24`. Incluirá el tipo de dirección, la máscara, el prefijo CIDR, la dirección de red, el broadcast, el primer y último host utilizable y el número de hosts utilizables. Los datos se organizarán mediante una lista de definiciones HTML (`dl`, `dt` y `dd`).

#### 5. Subredes — `pages/subredes.html`
**Título visible:** Subredes IPv4.

Explicará qué son las subredes, para qué sirven y cómo permiten dividir una red en redes más pequeñas. Incluirá ejemplos numéricos que ayuden a comprender la relación entre la máscara, el prefijo y el número de direcciones disponibles.

#### 6. Rangos IPv4 — `pages/rangos-ip.html`
**Título visible:** Rangos privados IPv4.

Incluirá una tabla accesible con los tres rangos privados definidos en RFC 1918. La tabla mostrará el rango de direcciones, el prefijo CIDR, la máscara de red y el uso habitual de cada rango. Su objetivo será facilitar la consulta y comparación de los rangos privados.

#### 7. Máscaras y prefijos — `pages/mascaras.html`
**Título visible:** Máscaras y prefijos CIDR.

Explicará la relación entre las máscaras de red expresadas en formato decimal y los prefijos CIDR. Incluirá ejemplos, como la equivalencia entre la máscara `255.255.255.0` y el prefijo `/24`, para facilitar la comprensión del direccionamiento IPv4.

#### 8. Guía de uso — `pages/guia.html`
**Título visible:** Guía de uso de IP Explorer.

Describirá paso a paso cómo introducir una dirección IPv4 y una máscara o prefijo en la futura calculadora. También explicará cómo interpretar los resultados obtenidos. Se incorporará cuando la calculadora esté disponible para poder documentar su funcionamiento real.

#### 9. Preguntas frecuentes — `pages/preguntas-frecuentes.html`
**Título visible:** Preguntas frecuentes sobre IPv4.

Reunirá respuestas breves a dudas habituales sobre las direcciones privadas y públicas, las máscaras, los prefijos CIDR, las subredes, la dirección de red y el broadcast. Su objetivo será resolver las dudas más comunes sin que el usuario tenga que consultar varias páginas.

#### 10. Acerca del proyecto — `pages/acerca-de.html`
**Título visible:** Acerca de IP Explorer.

Explicará la finalidad educativa del proyecto, su relación con el ciclo formativo de ASIR, las tecnologías utilizadas y la autoría. También incluirá las fuentes técnicas consultadas y las referencias de los recursos externos que se incorporen.


### 17. Entidad central
La entidad central será la dirección IPv4 analizada. Su ficha incluirá la dirección, la máscara o prefijo, el tipo de dirección, la dirección de red, el broadcast, el rango de hosts y el número de direcciones y hosts utilizables, cuando corresponda.

### 18. Páginas de listado y detalle
La página de rangos IPv4 funcionará como listado de rangos. La página de detalle de una IP mostrará la información concreta de una dirección. La calculadora permitirá obtener los datos que se presentarán en la ficha.

### 19. Elementos comunes
Todas las páginas compartirán el nombre o logotipo de IP Explorer, el menú principal, una estructura semántica coherente y un pie de página con enlaces complementarios.

### 20. Textos y fuentes
Los textos explicativos se redactarán para el proyecto. La información técnica se comprobará mediante fuentes fiables, como IANA, que coordina recursos de Internet, y los documentos RFC, que describen estándares y especificaciones técnicas. Se consultará especialmente el RFC 1918 para verificar los rangos de direcciones IPv4 privadas. También se anotarán las fuentes y las licencias de las imágenes utilizadas.

### 21. Imágenes
La infografía sobre la estructura de una dirección IPv4 se ha generado mediante inteligencia artificial y se encuentra en la carpeta images/infografia.png. Se utiliza como recurso educativo para explicar visualmente que una dirección IPv4 está formada por cuatro octetos de ocho bits. La imagen incluye un texto alternativo descriptivo para facilitar la accesibilidad. Si se incorporan nuevas imágenes, se utilizarán recursos propios, generados mediante IA o con licencias que permitan su uso, indicando su procedencia cuando corresponda.

### 22. Contenido estático y dinámico
Las explicaciones sobre IPv4 serán contenido estático. Los datos introducidos en la calculadora y sus resultados serán dinámicos. Los ejemplos y rangos podrán organizarse en JSON si resulta necesario.

### 23. Información visible
Se mantendrán visibles el nombre del proyecto, la navegación y los títulos de las páginas. La autoría y las fuentes se indicarán en la página «Acerca del proyecto» o en los apartados correspondientes.

### 24. Jerarquía de títulos

Página de inicio:
- H1: IP Explorer
  - H2: Explora una dirección IPv4
  - H2: Aprende sobre IPv4
    - H3: Tipos de direcciones
    - H3: Máscaras y subredes

Página de calculadora:
- H1: Calculadora IPv4
  - H2: Datos de entrada
  - H2: Resultados del cálculo
    - H3: Información de red
    - H3: Rango de hosts


## D. Menú de navegación

### 25. Menú principal definitivo

El menú principal tendrá cinco enlaces, en este orden:

1. **Inicio** — `index.html`: presenta el proyecto.
2. **Calculadora IPv4** — `pages/calculadora-ip.html`: permitirá analizar una dirección IPv4.
3. **Tipos de IPv4** — `pages/tipos-ip.html`: explica las categorías de direcciones.
4. **Subredes** — `pages/subredes.html`: explicará cómo se dividen las redes.
5. **Guía de uso** — `pages/guia.html`: explicará cómo utilizar la calculadora.

Las páginas complementarias serán Detalle de una IP, Rangos IPv4, Máscaras y prefijos, Preguntas frecuentes y Acerca del proyecto. Actualmente, el menú implementado contiene Inicio, Tipos de IPv4, Detalle de una IP y Rangos IPv4.

### 26. Criterio de ordenación

El menú comienza con Inicio, para presentar la web, y sitúa después la calculadora porque será la funcionalidad principal del proyecto. A continuación aparecen los contenidos formativos y la guía, que ayudarán a comprender y utilizar los resultados. El orden sigue el recorrido previsto del usuario: conocer la herramienta, utilizarla y aprender sobre redes.

### 27. Submenús y navegación secundaria

Inicialmente no habrá submenús, porque el proyecto es pequeño y se pretende mantener una navegación sencilla. Las páginas complementarias estarán enlazadas desde el menú o desde otras páginas relacionadas. Por ejemplo, la página de Rangos IPv4 podrá enlazarse desde Tipos de IPv4, y la ficha de detalle podrá relacionarse con la calculadora cuando esta esté implementada.

### 28. Identificación de la página actual

Cada página tendrá un título principal descriptivo y el enlace correspondiente del menú podrá identificarse mediante el atributo `aria-current="page"`. También se utilizará un estilo visual destacado para indicar la página activa. Así, el usuario podrá reconocer dónde se encuentra, tanto visualmente como mediante tecnologías de asistencia.

### 29. Regreso a la página de inicio

El usuario podrá volver a Inicio mediante el enlace correspondiente del menú. El nombre IP Explorer también enlazará con `index.html`, de modo que funcionará como una forma adicional de regresar a la portada desde las páginas internas.

### 30. Contenido del pie de página

El pie de página mostrará el nombre IP Explorer y su finalidad como proyecto educativo. Cuando se desarrollen las páginas complementarias, podrá incluir enlaces a Acerca del proyecto, las fuentes consultadas y la información de autoría. No se incluirán datos de contacto personales ni un canal RSS mientras no sean necesarios o estén implementados.

### 31. Comportamiento del menú en dispositivos móviles

En la primera versión, el menú podrá adaptarse mediante distribución flexible y salto de línea de los enlaces, evitando que se salgan de la pantalla. No se utilizará un menú hamburguesa hasta que se implemente su funcionamiento. El wireframe móvil representará la cabecera, el menú adaptado, el contenido principal y el pie de página. La versión de ordenador mostrará la navegación horizontal.

### 32. Navegación mediante teclado y enlace para saltar al contenido

Los enlaces del menú podrán recorrerse con la tecla Tab y activarse con Enter. Se mantendrá un indicador de foco visible para que el usuario sepa qué elemento está seleccionado. Se añadirá un enlace «Saltar al contenido» al principio de cada página, dirigido al elemento principal mediante un identificador, para evitar que los usuarios de teclado tengan que recorrer todos los enlaces de navegación en cada visita. Esta mejora deberá comprobarse en las páginas existentes.

### 33. Mapa del sitio (sitemap)

El mapa previsto tendrá esta estructura:

- **Inicio** (`index.html`)
  - Calculadora IPv4 (`pages/calculadora-ip.html`)
    - Detalle de una IP (`pages/detalle-ip.html`)
  - Tipos de IPv4 (`pages/tipos-ip.html`)
    - Rangos IPv4 (`pages/rangos-ip.html`)
  - Subredes (`pages/subredes.html`)
  - Máscaras y prefijos (`pages/mascaras.html`)
  - Guía de uso (`pages/guia.html`)
  - Preguntas frecuentes (`pages/preguntas-frecuentes.html`)
  - Acerca del proyecto (`pages/acerca-de.html`)

Esta estructura es una propuesta de organización. Los enlaces definitivos se ajustarán cuando se implementen las páginas pendientes.

### 34. Comprensión de las etiquetas del menú

He pedido a una persona que no tiene conocimientos avanzados de redes que lea las etiquetas del menú y me diga qué espera encontrar en cada sección. Su interpretación ha sido la siguiente:

Inicio: una presentación de la página web.

Calculadora IPv4: una herramienta para introducir una dirección IP y obtener información sobre ella.

Tipos de IPv4: explicaciones sobre las distintas clases de direcciones IP.

Subredes: información sobre cómo dividir una red en redes más pequeñas.

Guía de uso: instrucciones para aprender a utilizar la calculadora.

La persona ha entendido la finalidad general de las etiquetas. Sin embargo, ha señalado que términos como «IPv4» y «subredes» pueden resultar difíciles para alguien que empieza a estudiar informática. Por ello, mantendré los nombres técnicos, pero incluiré explicaciones sencillas dentro de cada página.

### 35. Número de clics para llegar a las páginas

Desde Inicio, las páginas enlazadas directamente requerirán un clic. En la estructura propuesta, las páginas complementarias también estarán accesibles desde el menú o desde enlaces contextuales, por lo que el objetivo será que ninguna página requiera más de tres clics desde la portada. Este criterio se comprobará al implementar todas las páginas y revisar la navegación real.


## E. Funcionalidades

### 36. Funcionalidades imprescindibles, deseables y opcionales (MoSCoW)

**Imprescindibles (Must have):**
- Introducir una dirección IPv4 y una máscara decimal o prefijo CIDR.
- Validar los datos introducidos.
- Calcular la dirección de red, el broadcast y el rango de hosts.
- Mostrar el número total de direcciones y los hosts utilizables.
- Presentar los resultados en una ficha clara.
- Consultar la tabla de rangos privados IPv4.

**Deseables (Should have):**
- Consultar explicaciones sobre los tipos de direcciones IPv4.
- Mostrar ejemplos de máscaras y prefijos.
- Explicar cómo interpretar los resultados.
- Consultar información sobre subredes.

**Opcionales (Could have):**
- Exportar los resultados en CSV.
- Guardar un historial de consultas.
- Importar o exportar datos estructurados mediante JSON o XML.
- Incorporar un canal RSS con novedades educativas.

Las funciones que no sean prioritarias se dejarán para futuras versiones si el tiempo disponible no permite implementarlas.

### 37. Descripción de las funcionalidades, datos y tecnologías

| Funcionalidad | Qué hace | Página | Datos necesarios | Tecnología |
|---|---|---|---|---|
| Calculadora IPv4 | Calcula los datos de una dirección y su red. | `pages/calculadora-ip.html` | Dirección IPv4 y máscara o prefijo. | HTML, CSS y JavaScript |
| Validación | Comprueba que los datos tengan un formato válido. | Calculadora IPv4 | Dirección, máscara o prefijo introducidos. | HTML y JavaScript |
| Ficha técnica | Presenta los resultados del cálculo. | `pages/detalle-ip.html` | IP, máscara, prefijo, red, broadcast y hosts. | HTML y JavaScript cuando se conecte a la calculadora |
| Consulta de tipos | Explica las categorías de direcciones. | `pages/tipos-ip.html` | Tipo y ejemplos de direcciones. | HTML y CSS |
| Tabla de rangos | Compara los rangos privados IPv4. | `pages/rangos-ip.html` | Rango, prefijo, máscara y uso. | HTML y CSS |
| Información de subredes | Explica la división de redes. | `pages/subredes.html` | Ejemplos de redes y prefijos. | HTML y CSS |
| Datos estructurados | Organiza ejemplos de direcciones. | Calculadora o página de datos | IP, prefijo, tipo, red y broadcast. | JSON y JavaScript |
| Exportación | Permite guardar resultados en CSV. | Calculadora IPv4 | Datos calculados. | JavaScript y CSV |
| Novedades | Publica actualizaciones educativas. | Futuro canal RSS | Título, fecha, enlace y descripción. | XML y RSS |

La tabla describe las funcionalidades previstas. La calculadora, la validación y la exportación todavía no están implementadas.

### 38. Formulario: campos y validaciones

El formulario será de tipo calculadora. Permitirá introducir los datos de una dirección IPv4 para calcular información de red.

| Campo | Etiqueta | Tipo | Obligatorio | Validación |
|---|---|---|---|---|
| Dirección IPv4 | Dirección IPv4 | `text` | Sí | Debe contener cuatro octetos numéricos entre 0 y 255. |
| Máscara o prefijo | Máscara de red o prefijo CIDR | `text` | Sí | Debe ser una máscara válida o un prefijo entre `/0` y `/32`. |
| Calcular | Calcular dirección | `submit` | — | Ejecuta la validación y el cálculo. |

Cada campo tendrá una etiqueta asociada mediante `label` e `id`. Los campos obligatorios se identificarán claramente. La validación se realizará antes de mostrar los resultados.

### 39. Mensajes de error y éxito

Si falta algún campo, se mostrará: «Completa la dirección IPv4 y la máscara o prefijo».

Si los datos tienen un formato incorrecto, se mostrará: «Introduce una dirección IPv4 y una máscara o prefijo válidos».

Si el cálculo finaliza correctamente, se mostrará: «Cálculo realizado correctamente».

Los mensajes deberán ser claros y visibles. Cuando se implemente el formulario, se comprobará que los errores no dependan únicamente del color.

### 40. Interacción con JavaScript

La interacción principal será una calculadora IPv4. El funcionamiento previsto será:

1. El usuario introduce una dirección IPv4.
2. Introduce la máscara decimal o el prefijo CIDR.
3. Pulsa el botón «Calcular».
4. JavaScript comprueba que ambos campos sean válidos.
5. Si hay errores, muestra un mensaje que indica cómo corregirlos.
6. Si los datos son correctos, calcula la dirección de red, el broadcast, el rango de hosts y el número de hosts utilizables.
7. La página presenta los resultados en una ficha organizada.

Esta funcionalidad está planificada, pero todavía debe implementarse y probarse.

### 41. Datos JSON

JSON podrá utilizarse para almacenar ejemplos de direcciones IPv4 y sus características. Cada registro contendrá la dirección, el prefijo, el tipo, la dirección de red y el broadcast.

Ejemplo de dos registros:

```json
[
  {
    "ip": "192.168.1.10",
    "prefijo": 24,
    "tipo": "privada",
    "red": "192.168.1.0",
    "broadcast": "192.168.1.255"
  },
  {
    "ip": "10.0.0.5",
    "prefijo": 8,
    "tipo": "privada",
    "red": "10.0.0.0",
    "broadcast": "10.255.255.255"
  }
]
```

Los datos servirán como ejemplos de referencia. La carga de información desde un archivo JSON se incorporará cuando se implemente esa funcionalidad.

### 42. Tabla accesible

La tabla de la página `pages/rangos-ip.html` representa una relación real entre los rangos privados IPv4 y sus características de direccionamiento.

Tendrá las columnas siguientes:

- **Rango de direcciones:** dirección inicial y final.
- **Prefijo CIDR:** longitud del prefijo de red.
- **Máscara:** máscara decimal equivalente.
- **Uso habitual:** descripción general del tipo de red.

Las filas corresponderán a los tres rangos privados definidos en RFC 1918: `10.0.0.0/8`, `172.16.0.0/12` y `192.168.0.0/16`.

La tabla incluirá un título o `caption`, una cabecera con `thead` y celdas de encabezado con `th` y el atributo `scope` correspondiente. Su objetivo es facilitar la comparación y la lectura mediante tecnologías de asistencia.

### 43. XML, XPath y XSLT

Se podrá utilizar XML para representar los rangos IPv4 mediante elementos con campos como `inicio`, `fin`, `prefijo`, `mascara` y `tipo`. Así se podrán organizar y consultar los datos de forma estructurada.

Ejemplos de consultas XPath, suponiendo que el documento utilice elementos `rango` y un elemento hijo `tipo`:

1. Obtener todos los rangos privados:

   ```xpath
   //rango[tipo='privada']
   ```

2. Obtener los rangos que utilizan el prefijo 24:

   ```xpath
   //rango[prefijo='24']
   ```

Estas consultas son ejemplos previstos y deberán adaptarse a la estructura XML definitiva. XSLT podría utilizarse en el futuro para transformar los datos XML en una presentación HTML, pero no forma parte de la implementación actual.

### 44. RSS o Atom

Se propone un canal RSS educativo para publicar novedades sobre el proyecto. Las tres primeras entradas previstas serían:

1. «Introducción a las direcciones IPv4»: explicación de los cuatro octetos y su representación.
2. «Diferencias entre máscaras y prefijos CIDR»: ejemplos de equivalencias.
3. «Cómo interpretar la dirección de red y el broadcast»: explicación mediante un ejemplo.

La frecuencia prevista sería mensual o cuando se publique una actualización importante. El canal es opcional y no está implementado actualmente, por lo que no se presentará como una funcionalidad disponible.

### 45. Multimedia y alternativas textuales

El proyecto incluye una infografía generada mediante inteligencia artificial que explica la estructura de una dirección IPv4. La imagen aporta información educativa y no es únicamente decorativa.

La imagen dispone de un texto alternativo que describe su contenido. Si en el futuro se incorporan vídeos, audios o diagramas, se ofrecerá una alternativa textual adecuada, como una transcripción o una explicación escrita de la información esencial.

### 46. Funcionalidades descartadas

Se descartan inicialmente las cuentas de usuario, el almacenamiento permanente de historiales personales y la consulta en tiempo real de información sobre cualquier dirección IP. Estas funciones aumentarían la complejidad y podrían exigir almacenamiento de datos, servicios externos o medidas adicionales de seguridad y privacidad.

También se aplazarán las exportaciones, el historial de consultas y el canal RSS si no queda tiempo suficiente para desarrollarlos y probarlos correctamente. La prioridad será disponer de una calculadora fiable y de contenidos educativos claros.

### 47. Historias de usuario de las funcionalidades imprescindibles

- **Introducir una dirección:** Como estudiante de redes, quiero introducir una dirección IPv4 para conocer sus características.
- **Introducir una máscara o prefijo:** Como estudiante de ASIR, quiero indicar la máscara o el prefijo CIDR para identificar la subred correspondiente.
- **Validar los datos:** Como usuario, quiero recibir un aviso cuando introduzca datos incorrectos para poder corregirlos.
- **Calcular la información de red:** Como estudiante, quiero obtener la dirección de red, el broadcast y el rango de hosts para comprobar mis ejercicios.
- **Mostrar el número de direcciones:** Como estudiante de redes, quiero conocer el número total de direcciones y los hosts utilizables para comprender la capacidad de una subred.
- **Consultar los resultados:** Como usuario, quiero ver los resultados en una ficha organizada para interpretar los datos sin confundirlos.
- **Consultar los rangos privados:** Como principiante, quiero consultar una tabla de rangos privados IPv4 para distinguir sus intervalos y máscaras.

### 48. Criterios de aceptación comprobables

**Criterio 1. Validación del formulario**

Cuando se implemente la calculadora, si el usuario introduce una dirección con un octeto superior a 255 o un prefijo fuera del intervalo de 0 a 32, el sistema deberá mostrar un mensaje de error y no realizará el cálculo.

**Criterio 2. Cálculo IPv4**

Al introducir `192.168.1.10` con el prefijo `/24`, la calculadora deberá mostrar la red `192.168.1.0`, el broadcast `192.168.1.255` y 254 hosts utilizables en una subred IPv4 convencional.

**Criterio 3. Tabla de rangos privados**

La tabla deberá mostrar los tres rangos privados de RFC 1918 con sus prefijos y máscaras correctos. También deberá tener un título descriptivo y cabeceras que permitan identificar el significado de cada columna.

Los criterios de aceptación se utilizarán para probar las funcionalidades cuando estén implementadas. No se considerarán superadas hasta realizar las comprobaciones correspondientes.

## F. Diseño visual y experiencia

### 49. Paleta de colores

IP Explorer utiliza una paleta de cinco colores suaves y naturales, pensada para transmitir claridad y facilitar la lectura de información técnica.

- **Fondo principal — `#F7F5EF`:** fondo claro de las páginas.
- **Texto principal — `#475569`:** texto de párrafos y explicaciones.
- **Verde oscuro — `#294B3A`:** títulos y elementos destacados.
- **Verde medio — `#315B40`:** enlaces y elementos interactivos.
- **Verde claro — `#DDE9DF`:** fondos de botones, tarjetas y elementos resaltados.

La paleta mantiene una apariencia coherente con la página de inicio y permite diferenciar los contenidos sin utilizar demasiados colores.

### 50. Tipografías y tamaños

Se utilizará una tipografía sans-serif para facilitar la lectura en pantallas de ordenador y móvil. En la versión actual se emplea la familia genérica `sans-serif`, sin cargar una fuente externa específica.

Los tamaños previstos son:

- **H1:** aproximadamente 36 px, para el título principal.
- **H2:** aproximadamente 28 px, para los apartados principales.
- **Texto normal:** 16 px, para los párrafos y explicaciones.
- **Menú:** entre 14 y 16 px, para mantener los enlaces legibles sin ocupar demasiado espacio.

Los tamaños podrán adaptarse a pantallas pequeñas para mantener una buena experiencia de lectura.

### 51. Contraste de colores

Se utilizará una herramienta de comprobación de contraste, como WebAIM Contrast Checker, disponible en https://webaim.org/resources/contrastchecker/.

El objetivo es conseguir una relación mínima de 4,5:1 para el texto normal y de 3:1 para el texto grande, siguiendo las recomendaciones WCAG de accesibilidad.

Se comprobarán especialmente las combinaciones del texto principal `#475569` y los títulos `#294B3A` sobre el fondo `#F7F5EF`, así como los enlaces y botones sobre sus respectivos fondos. Los resultados numéricos se anotarán después de realizar la comprobación con la herramienta.

### 52. Estilo visual y referencias

El diseño quiere transmitir claridad, orden, confianza y facilidad de aprendizaje. Se utilizarán fondos claros, tarjetas diferenciadas, títulos visibles y bloques de información organizados para que los datos de redes sean fáciles de localizar.

Se proponen tres referencias visuales:

- **MDN Web Docs — https://developer.mozilla.org/:** se toma como referencia la organización de la documentación técnica, los títulos jerárquicos y la navegación entre contenidos.
- **Cloudflare Learning Center — https://www.cloudflare.com/learning/:** sirve como referencia para explicar conceptos de redes mediante textos didácticos y contenidos organizados por temas.
- **W3Schools — https://www.w3schools.com/:** se toma como referencia la presentación sencilla de ejemplos técnicos y la estructura de contenidos para personas que están aprendiendo.

Estas webs se utilizan como inspiración para la organización y la claridad, sin copiar sus diseños ni sus contenidos.

### 53. Wireframes de móvil y ordenador

El proyecto dispone de un archivo de wireframes en `docs/wireframes.md`. En él se representan las distribuciones previstas para la página de inicio en dos tamaños de pantalla.

**Versión móvil:**
- Cabecera con el nombre IP Explorer.
- Menú adaptado al ancho disponible.
- Contenido principal con título, explicación e infografía.
- Tarjetas de acceso a las secciones, colocadas en una columna.
- Pie de página al final del contenido.

**Versión de ordenador:**
- Cabecera con el nombre y la descripción del proyecto.
- Menú horizontal.
- Contenido principal centrado y con una anchura máxima.
- Infografía y tarjetas organizadas para aprovechar el espacio disponible.
- Pie de página al final de la página.

Los wireframes sirven como guía de diseño. La adaptación real se comprobará en el navegador utilizando distintos anchos de pantalla.

### 54. Estados de botones y enlaces

Los enlaces y botones tendrán tres estados principales:

- **Normal:** mostrarán su texto con un contraste suficiente respecto al fondo.
- **Al pasar el ratón:** cambiarán de fondo o de color para indicar que son interactivos.
- **Con foco de teclado:** mostrarán un indicador visual claro al llegar a ellos mediante la tecla Tab.

El diseño actual utiliza cambios de color al pasar el ratón mediante clases de Tailwind CSS. Se comprobará que el foco del teclado sea visible y que todos los enlaces puedan utilizarse sin ratón.

### 55. Coherencia visual entre las diez páginas

Se mantendrá una identidad visual común mediante la misma paleta de colores, tipografía, estructura semántica, navegación y estilo de tarjetas. Las páginas compartirán cabecera y pie de página coherentes, y cada una tendrá un título principal descriptivo.

Actualmente se utiliza Tailwind CSS mediante su script de navegador y clases aplicadas directamente a los elementos HTML. Si el proyecto crece, se podrá incorporar una hoja de estilos común para centralizar los estilos compartidos y facilitar el mantenimiento. Las páginas pendientes seguirán estas mismas pautas para mantener una apariencia uniforme.


## G. Organización técnica y planificación

### 56. Árbol de carpetas definitivo

La estructura del proyecto se organizará por tipos de contenido para facilitar el mantenimiento y la localización de los archivos.

```text
ip-explorer/
├── index.html
├── pages/
│   ├── tipos-ip.html
│   ├── detalle-ip.html
│   ├── rangos-ip.html
│   ├── calculadora-ip.html
│   ├── subredes.html
│   ├── mascaras.html
│   ├── guia.html
│   ├── preguntas-frecuentes.html
│   └── acerca-de.html
├── images/
│   └── infografia.png
├── data/
│   └── direcciones.json
├── css/
│   └── styles.css
├── js/
│   └── calculadora.js
├── docs/
│   ├── memoria-proyecto.md
│   ├── wireframes.md
│   ├── auditoria-accesibilidad.md
│   └── informe-errores.md
├── evidencias/
│   └── ia/
│       ├── registro-ia.md
│       ├── IA-1.png
│       ├── IA-2.png
│       └── ... IA-10.png
└── README.md
```

Esta estructura representa la organización prevista. Las carpetas y los archivos de funcionalidades futuras, como `css/`, `js/` y `data/`, se crearán cuando sean necesarios. Actualmente se utiliza Tailwind CSS mediante un script incluido en las páginas HTML.

### 57. Convenciones de nombres y rutas

Los nombres de archivos y carpetas estarán en minúsculas, sin espacios ni caracteres especiales y con guiones para separar palabras, por ejemplo, `rangos-ip.html` o `memoria-proyecto.md`. Se utilizarán extensiones adecuadas al tipo de archivo y rutas relativas para enlazar páginas, imágenes y recursos.

Estas convenciones facilitan la lectura, reducen errores al escribir rutas y mejoran la organización del proyecto.

### 58. Calendario de desarrollo por quincenas

La planificación se organizará según las quincenas del curso y las tareas indicadas por el profesorado.

| Fase | Trabajo previsto |
|---|---|
| Quincena 1 | Definir el proyecto, investigar el tema y organizar la estructura inicial. |
| Quincena 2 | Crear las páginas HTML iniciales, la navegación y el contenido semántico. |
| Quincena 3 | Completar la memoria descriptiva, las evidencias de IA, la tabla accesible, la ficha técnica y los metadatos. |
| Quincena 4 y siguientes | Desarrollar las páginas pendientes y mejorar el diseño y la navegación. |
| Fases posteriores | Implementar la calculadora con JavaScript, validar los datos y comprobar los resultados. |
| Fase final | Revisar accesibilidad, validar el HTML y CSS, corregir errores, actualizar el README y preparar la entrega. |

Las fechas y tareas concretas de las siguientes quincenas se ajustarán al calendario oficial y a las instrucciones del profesor.

### 59. Riesgos y medidas para reducirlos

Los principales riesgos son la falta de tiempo, los errores en los cálculos de redes, los enlaces incorrectos y las dificultades para mantener un diseño coherente entre las páginas.

Para reducirlos, se priorizarán las funcionalidades esenciales, se comprobarán los cálculos con ejemplos conocidos y se revisarán los enlaces después de modificar la estructura. También se conservarán copias de seguridad y se dividirán las tareas grandes en pasos pequeños.

### 60. Copias de seguridad y control de versiones

Se conservará una copia del proyecto en el equipo y otra copia de seguridad en una ubicación independiente. Si se utiliza Git y GitHub, se guardarán los cambios mediante commits con mensajes descriptivos, por ejemplo, `Añade tabla de rangos IPv4` o `Corrige metadatos de la página de inicio`.

Antes de realizar cambios importantes se comprobará el estado de los archivos y se evitará sobrescribir documentación o evidencias válidas. El uso de GitHub se considerará realizado únicamente cuando el repositorio y los commits estén efectivamente creados.

### 61. Lista de pruebas de calidad

La calidad se comprobará mediante las siguientes pruebas:

1. Abrir todas las páginas HTML y comprobar que se muestran correctamente.
2. Revisar que los enlaces internos y las rutas de las imágenes funcionan.
3. Validar el HTML con el validador del W3C.
4. Comprobar que las páginas incluyen `lang`, `charset`, `viewport`, título y descripción.
5. Revisar que las tablas tienen un título y cabeceras comprensibles.
6. Comprobar que las imágenes informativas tienen texto alternativo.
7. Navegar mediante teclado y comprobar que el foco sea visible.
8. Medir el contraste de los colores con una herramienta específica.
9. Abrir las páginas en distintos anchos de pantalla para detectar desbordamientos.
10. Cuando se implemente la calculadora, probar direcciones y prefijos válidos e inválidos y contrastar los resultados con cálculos de referencia.

Las pruebas se marcarán como superadas solo después de ejecutarlas y registrar sus resultados.

### 62. Cuestiones legales y éticas

Las imágenes y los recursos externos deberán utilizarse respetando sus licencias y condiciones de uso. La infografía de la portada se ha generado mediante inteligencia artificial y se identificará como tal en la documentación.

Se citarán las fuentes técnicas consultadas, especialmente las utilizadas para verificar los rangos privados y los cálculos IPv4. Si se utiliza inteligencia artificial, sus aportaciones se revisarán y se comprobarán antes de incorporarlas al proyecto.

La calculadora no necesita recoger datos personales para realizar los cálculos previstos. Si en el futuro se incorpora un formulario que recopile información personal, se deberá informar de su finalidad y tratar los datos de acuerdo con la normativa de protección de datos aplicable.

### 63. Relación entre la rúbrica y los elementos del proyecto

| Criterio de evaluación | Elemento del proyecto | Cómo se comprobará |
|---|---|---|
| Memoria descriptiva | `docs/memoria-proyecto.md` | Revisando las respuestas A–H, la ficha técnica y la coherencia del documento. |
| Menú y funcionalidades | Navegación y memoria de requisitos | Comprobando las rutas, la claridad de las etiquetas y los criterios de aceptación. |
| Uso de IA | `evidencias/ia/` y `registro-ia.md` | Revisando las capturas, los prompts, las reflexiones y las verificaciones. |
| Implementación técnica | Tabla de rangos y ficha de detalle | Revisando la semántica HTML, los datos, los metadatos y la accesibilidad. |
| Organización | `README.md`, `docs/` y `evidencias/` | Comprobando que los archivos están organizados, documentados y actualizados. |

La tabla relaciona los criterios de evaluación indicados para la quincena con las partes del proyecto que aportan evidencias de su cumplimiento.


## H. Reflexión y autoevaluación

### 64. Aspectos poco claros y decisiones que validar

La parte que más me preocupa es la implementación de la calculadora IPv4, especialmente que los cálculos de la dirección de red, el broadcast y los hosts utilizables sean correctos. También quiero comprobar que la navegación sea accesible y que todas las páginas mantengan un diseño coherente. Una decisión que necesito validar con el profesor es si debo priorizar la calculadora funcional o ampliar primero los contenidos informativos previstos para las diez páginas.

### 65. Cambios si aumentara cien veces el contenido o el número de visitantes

Si IP Explorer tuviera cien veces más contenido, organizaría la información por categorías, incorporaría un buscador y utilizaría archivos JSON para gestionar los datos de forma estructurada. Si aumentara mucho el número de visitantes, mejoraría la optimización de las páginas, las imágenes y los recursos utilizados. También revisaría el menú para que siguiera siendo fácil encontrar cada sección sin añadir demasiados enlaces al primer nivel.

### 66. Funcionamiento de la página de inicio desde el punto de vista del navegador

1. El navegador abre `index.html` y lee el HTML para construir la estructura de la página.
2. Las etiquetas semánticas organizan la cabecera, el menú, el contenido principal y las secciones.
3. Tailwind CSS aplica los estilos visuales, como los colores, los márgenes, las tarjetas y la adaptación del contenido.
4. El navegador carga la infografía desde `images/infografia.png` y muestra el texto alternativo si la imagen no puede visualizarse o si lo necesita una tecnología de asistencia.
5. Los enlaces permiten navegar a las otras páginas del proyecto. Actualmente, la página de inicio no necesita JavaScript propio para mostrar su contenido.

### 67. Presentación del proyecto (elevator pitch)

Vídeo de presentación del proyecto IP Explorer (elevator pitch de 60 segundos).

[Ver vídeo del elevator pitch](../evidencias/elevator-pitch-ip-explorer.mp4)