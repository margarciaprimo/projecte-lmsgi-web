# Auditoría de accesibilidad — IP Explorer

## 1. Objetivo
Revisar la estructura y los elementos de la web para detectar posibles barreras de accesibilidad y proponer mejoras.

## 2. Comprobaciones

| Elemento | Comprobación | Estado |
|---|---|---|
| Idioma | Las páginas incluyen `lang="es"`. | Correcto |
| Codificación | Se utiliza UTF-8. | Correcto |
| Adaptación a pantallas | Se incluye la etiqueta viewport. | Correcto |
| Estructura HTML | Se utilizan elementos como `header`, `nav`, `main` y `footer`. | Correcto en las páginas revisadas |
| Navegación | Los enlaces permiten acceder a otras páginas. | Pendiente de comprobar todos los enlaces |
| Tablas | La tabla de rangos incluye `caption` y cabeceras con `scope="col"`. | Correcto |
| Datos técnicos | La ficha utiliza `dl`, `dt` y `dd`. | Correcto |
| Imágenes | Las imágenes informativas deben tener texto alternativo. | Pendiente de revisar |
| Contraste | Se debe comprobar el contraste de texto y fondo. | Pendiente de medir |
| Teclado | Se debe comprobar el acceso a enlaces y controles mediante teclado. | Pendiente de probar |
| Diseño adaptable | Se debe probar la web en móvil y ordenador. | Pendiente de probar |

## 3. Mejoras propuestas
- Comprobar el contraste de los colores con una herramienta específica.
- Revisar que todas las imágenes informativas tengan un atributo `alt` descriptivo.
- Verificar que todos los enlaces funcionen y tengan un texto comprensible.
- Probar la navegación con el teclado y comprobar que el foco sea visible.
- Revisar el diseño en pantallas pequeñas.

## 4. Conclusión
Las páginas revisadas incluyen elementos semánticos y metadatos básicos. Aun así, es necesario completar las pruebas de contraste, navegación con teclado, imágenes y adaptación a distintos dispositivos antes de dar por finalizada la auditoría.
