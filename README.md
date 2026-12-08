# IP Explorer

## 1. Descripción

IP Explorer es un proyecto educativo de desarrollo web cuyo objetivo es facilitar el análisis de direcciones IPv4 y la comprensión de los conceptos básicos de direccionamiento y redes.

El proyecto incluye páginas informativas, una calculadora IPv4 y un formulario. La calculadora permite introducir una dirección IP y un prefijo CIDR para obtener información sobre la red, su máscara y el rango de hosts disponibles.

## 2. Objetivos

- Obtener información a partir de una dirección IPv4.
- Facilitar la comprensión de las direcciones, máscaras y subredes.
- Presentar los resultados de forma clara y organizada.
- Aplicar los conocimientos del ciclo formativo de ASIX.
- Utilizar HTML semántico y aplicar criterios de accesibilidad.
- Documentar el desarrollo y las pruebas realizadas.
- Crear una web adaptable a diferentes dispositivos.

## 3. Funcionalidades

### Calculadora IPv4

La calculadora permite introducir una dirección IPv4 y seleccionar un prefijo CIDR para obtener:

- Máscara de red.
- Prefijo CIDR.
- Dirección de red.
- Dirección de broadcast.
- Primera y última dirección de host.
- Número total de direcciones.
- Número de hosts utilizables.

También incluye validación de direcciones IPv4 para evitar introducir valores incorrectos.

### Páginas principales

El proyecto cuenta con once páginas HTML:

1. **Inicio:** presentación del proyecto e infografía sobre IPv4.
2. **Tipos de IP:** explicación de las direcciones privadas, públicas y loopback.
3. **Detalle de IP:** ficha técnica de ejemplo de una dirección IPv4 privada.
4. **Rangos IP:** tabla de los principales rangos privados IPv4.
5. **Máscaras y prefijos:** explicación de las máscaras de red y los prefijos CIDR.
6. **Subredes:** explicación de la división de redes y ejemplos prácticos.
7. **Calculadora IPv4:** herramienta para calcular información de una dirección y su red.
8. **Guía de uso:** instrucciones para utilizar la web y la calculadora.
9. **Preguntas frecuentes:** respuestas a dudas habituales sobre IPv4.
10. **Acerca del proyecto:** descripción, objetivos y tecnologías utilizadas.
11. **Formulario:** formulario para introducir y enviar información.

### Otros apartados

- **Galería:** colección de imágenes relacionadas con el direccionamiento IPv4 y las redes.
- **Tabla:** página independiente con información organizada en formato tabular.

## 4. Diseño y tecnologías utilizadas

- **HTML5:** estructura y contenido de las páginas.
- **Tailwind CSS:** diseño visual y adaptación a diferentes tamaños de pantalla.
- **JavaScript:** validación de entradas y cálculos de direcciones IPv4.
- **JSON y XML:** formatos previstos para la representación de datos estructurados.
- **CSV:** formato previsto para una posible exportación de resultados.
- **Markdown:** documentación del proyecto.
- **PNG:** imágenes, infografías y evidencias visuales.
- **MP4:** vídeo de presentación del proyecto.

### Identidad visual

La web utiliza una identidad visual común:

- Fondo en tono crema.
- Títulos en tonos verdes.
- Tarjetas blancas con bordes suaves.
- Navegación compartida entre las páginas.
- Diseño adaptable a diferentes tamaños de pantalla.

## 5. Estado actual

El proyecto cuenta con once páginas HTML principales, una calculadora IPv4 funcional y diferentes apartados complementarios.

Actualmente incluye:

- Página de inicio con una infografía sobre IPv4.
- Secciones informativas sobre tipos de direcciones, máscaras, prefijos y subredes.
- Calculadora IPv4 desarrollada con JavaScript.
- Validación de direcciones IPv4.
- Formulario con pruebas de validación.
- Galería de imágenes con diferentes tamaños.
- Tabla de información.
- Navegación entre las diferentes páginas.
- Diseño visual unificado y adaptable a dispositivos móviles.
- Wireframes para móvil y ordenador.
- Auditoría de accesibilidad.
- Casos de prueba y evidencias de validación.
- Memoria descriptiva e informes de desarrollo.
- Registro y evidencias del uso de inteligencia artificial.
- Vídeo de presentación del proyecto.
- Borrador inicial del formulario.
- Tabla de decisiones técnicas del formulario.

## 6. Estructura del proyecto

ip-explorer/
├── docs/
│   ├── auditoria-accesibilidad.md
│   ├── casos_de_prueba.md
│   ├── decisiones_formulario.md
│   ├── galeria_decisiones.md
│   ├── informe-errores.md
│   ├── licencias_recursos.md
│   ├── memoria-proyecto.md
│   ├── tabla_decisiones.md
│   ├── tabla_requisitos.md
│   └── wireframes.md
│
├── drafts/
│   ├── formulario_v1.html
│   ├── galeria_v1.html
│   └── tabla_v1.html
│
├── evidencias/
│   ├── ia/
│   │   ├── ia-1.png
│   │   ├── IA-2.png
│   │   ├── IA-4-Copilot.png
│   │   ├── IA-4-COPILOT.png
│   │   ├── IA-6.png
│   │   ├── IA-9.png
│   │   ├── interaccion_github_copilot.png
│   │   └── registro-ia.md
│   ├── [capturas de desarrollo y pruebas]
│   ├── pitch.mp4
│   └── licencias_verificadas.md
│
├── galeria/
│   ├── galeria.html
│   └── images/
│
├── images/
│   └── infografia.png
│
├── pages/
│   ├── acerca-de.html
│   ├── calculadora-ip.html
│   ├── detalle-ip.html
│   ├── formulario.html
│   ├── guia.html
│   ├── mascaras.html
│   ├── preguntas-frecuentes.html
│   ├── rangos-ip.html
│   ├── subredes.html
│   └── tipos-ip.html
│
├── tablas/
│   └── tabla.html
│
├── index.html
├── README.md


## 7. Documentación y evidencias

La carpeta `docs/` contiene la memoria descriptiva, los wireframes, la auditoría de accesibilidad, los casos de prueba y los documentos de decisiones y requisitos.

La carpeta `drafts/` conserva versiones iniciales de algunas páginas y documentos, utilizadas para documentar la evolución del proyecto.

La carpeta `evidencias/` contiene capturas de pantalla del desarrollo, pruebas de funcionamiento, validaciones y adaptación responsive.

La subcarpeta `evidencias/ia/` recoge capturas y documentación del uso de herramientas de inteligencia artificial durante el desarrollo.

El vídeo de presentación se encuentra en `evidencias/pitch.mp4`.

## 8. Publicación web

El proyecto está publicado mediante **GitHub Pages**, utilizando la rama `main` y la carpeta raíz del repositorio.

**Web pública:** [IP Explorer](https://margarciaprimo.github.io/projecte-lmsgi-web/)

**Repositorio:** [Projecte LMSGI Web](https://github.com/margarciaprimo/projecte-lmsgi-web)

## 9. Consideraciones técnicas del formulario

GitHub Pages es un servicio de alojamiento estático que permite publicar archivos HTML, CSS, JavaScript e imágenes, pero no ejecuta código de servidor como PHP ni dispone de un backend propio.

Por este motivo, el formulario se ha adaptado temporalmente cambiando el método de envío de `POST` a `GET`, para evitar errores al publicarlo en GitHub Pages.

En un entorno con servidor y backend, el procesamiento de los datos del formulario podría realizarse mediante una petición `POST`.