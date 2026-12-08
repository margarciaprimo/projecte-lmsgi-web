
# Caso de prueba: accesibilidad de la tabla de subredes IPv4

## 1. Objetivo
Comprobar que la tabla utiliza encabezados semánticos correctamente y que se puede acceder a su contenido mediante tecnologías de asistencia.

## 2. Preparación
- Abrir `tablas/tabla.html` en el navegador.
- Utilizar el teclado y no el ratón.
- Comprobar que la tabla tiene un título mediante `caption`.
- Verificar los encabezados de fila (`scope="row"`) y columna (`scope="col"`).

## 3. Pruebas

| Prueba | Resultado esperado |
|---|---|
| Identificar la tabla | El título describe la división de la red 192.168.1.0/24 en cuatro subredes /26. |
| Identificar una columna | El encabezado indica qué representa cada dirección IP. |
| Identificar una fila | El encabezado permite reconocer a qué subred pertenecen los datos. |
| Navegar con Tab | El foco pasa a los elementos interactivos de la página. Las celdas normales no reciben el foco mediante Tab. |

## 4. Resultado
La estructura semántica permite relacionar los datos con sus encabezados de fila y columna. La navegación con Tab no recorre individualmente las celdas, ya que no son elementos interactivos.

## 5. Conclusión
La tabla utiliza correctamente `caption`, `thead`, `tbody`, `scope="col"` y `scope="row"`. Para comprobar las relaciones entre encabezados y datos con un lector de pantalla, se deben utilizar sus funciones de navegación por tablas.

## 6. Validación W3C

Se ha validado el archivo tabla.html mediante W3C Nu HTML Checker.

- Errores: 0
- Avisos: 0
- Resultado: Validación correcta.


## 7. Prueba con el lector de pantalla

**Herramienta:** Narrador de Windows.

**Procedimiento:** Se ha activado el Narrador y se ha recorrido el contenido de la página utilizando las flechas del teclado.

**Resultado esperado:** El lector de pantalla debe identificar los datos y relacionarlos con sus encabezados de fila y columna.

**Resultado obtenido:** Correcto. El Narrador lee las direcciones IP e identifica las filas y las columnas correspondientes.

**Conclusión:** La estructura semántica de la tabla permite comprender la relación entre las subredes y sus direcciones IP mediante un lector de pantalla.
