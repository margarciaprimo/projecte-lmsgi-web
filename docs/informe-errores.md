# Informe de corrección de errores — IP Explorer

## 1. Objetivo
Registrar los errores detectados durante el desarrollo y las comprobaciones realizadas para mejorar la calidad del proyecto.

## 2. Errores y mejoras identificados

| Elemento | Problema detectado | Solución aplicada o prevista |
|---|---|---|
| Diseño de páginas internas | Las primeras páginas no tenían un diseño visual uniforme con la portada. | Se ha aplicado Tailwind CSS a las páginas de rangos IPv4 y detalle de una IP. |
| Organización de los datos | La ficha técnica presentaba los datos en párrafos separados. | Se han organizado mediante `dl`, `dt` y `dd`. |
| Tabla de rangos | Era necesario presentar la información de forma clara y accesible. | Se ha creado una tabla con `caption`, cabeceras y `scope="col"`. |
| Navegación | Las páginas necesitan enlaces coherentes para moverse por el sitio. | Se ha incorporado una navegación común en las páginas revisadas. |
| Código HTML | Al copiar el código de la tabla se incluyeron accidentalmente marcas del bloque de código. | Se han eliminado y se ha comprobado que la página se muestra correctamente. |

## 3. Comprobaciones pendientes
- Revisar los enlaces de todas las páginas.
- Comprobar la adaptación a móviles.
- Medir el contraste de los colores.
- Verificar la navegación mediante teclado.
- Probar la futura calculadora con entradas válidas e inválidas.

## 4. Conclusión
Se han mejorado la presentación visual, la organización semántica de los datos y la tabla de rangos IPv4. Quedan pendientes las pruebas generales de accesibilidad y las funcionalidades que todavía no están implementadas.
