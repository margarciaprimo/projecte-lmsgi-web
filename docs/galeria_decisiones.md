# Decisiones técnicas – Galería IP Explorer

## 1. Objetivo

Crear una galería de imágenes relacionada con las redes informáticas y el direccionamiento IPv4, aplicando técnicas de diseño adaptable, accesibilidad y metadatos estructurados.

## 2. Organización de las imágenes

Se han utilizado tres imágenes relacionadas con el proyecto IP Explorer:

- Esquema general de una red informática.
- Representación de una dirección IPv4.
- División de una red IPv4 en subredes.

Las imágenes están almacenadas en la carpeta `galeria/images/`.

## 3. Imágenes adaptables

Para mejorar el rendimiento y adaptar las imágenes a diferentes tamaños de pantalla, se han generado tres versiones de cada imagen:

- 480 píxeles de ancho.
- 768 píxeles de ancho.
- 1920 píxeles de ancho.

Se ha utilizado Squoosh para redimensionar las imágenes.

En HTML se han utilizado los atributos `src`, `srcset` y `sizes`. De esta forma, el navegador puede seleccionar la versión más adecuada según el tamaño de pantalla y las características del dispositivo.

## 4. Accesibilidad

Se ha añadido un atributo `alt` descriptivo a cada imagen para facilitar su comprensión mediante lectores de pantalla y cuando las imágenes no se pueden visualizar.

También se ha utilizado la estructura semántica `figure` y `figcaption` para asociar cada imagen con su descripción.

## 5. Metadatos estructurados (JSON-LD)

Se ha incorporado un bloque JSON-LD dentro del elemento `head`, utilizando el vocabulario Schema.org.

Se han utilizado los siguientes tipos:

- `CollectionPage`: identifica la página como una galería.
- `ItemList`: organiza los elementos de la colección.
- `ImageObject`: describe cada una de las tres imágenes.

El código se ha comprobado mediante el validador de Schema.org, obteniendo 0 errores y 0 advertencias.

## 6. Herramientas utilizadas

- Visual Studio Code: edición del código HTML.
- Squoosh: redimensionamiento y optimización de imágenes.
- Chrome: visualización y comprobación de la galería.
- Schema.org Validator: validación de los metadatos estructurados.
- ChatGPT: generación de las imágenes utilizadas en la galería.

## 7. Pruebas realizadas

### 7.1. Comprobación de imágenes adaptables

Se ha utilizado Chrome DevTools, en la pestaña Network, para comprobar las imágenes cargadas en diferentes dispositivos.

- iPhone 12 (390 px): versiones de 768 px.
- iPad Pro 13 (1032 px): versiones de 1920 px.
- Escritorio: versiones de 768 px.

Todas las imágenes se han cargado correctamente con estado HTTP 200.

### 7.2. Comprobación de accesibilidad

Se han ocultado las imágenes mediante Chrome DevTools para comprobar que los pies de foto siguen visibles.

También se han comprobado los atributos `alt` mediante la consola del navegador, verificando que las tres imágenes contienen descripciones alternativas.

Las pruebas han sido satisfactorias.