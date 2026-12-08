
# Decisiones técnicas – Tabla de subredes IPv4

## 1. Objetivo

Crear una tabla semántica y accesible que represente la división de una red IPv4 192.168.1.0/24 en cuatro subredes con prefijo /26.

## 2. Decisiones sobre los encabezados

- Se utiliza `scope="col"` en los encabezados de columna para identificar la dirección de red, el primer host, el último host y el broadcast.
- Se utiliza `scope="row"` en la primera celda de cada fila para identificar cada subred.
- Se utiliza `caption` para proporcionar un título descriptivo a la tabla.

## 3. Estructura HTML

Se han utilizado los siguientes elementos:

- `table`: estructura principal de la tabla.
- `caption`: título y descripción del contenido.
- `thead`: grupo de encabezados.
- `tbody`: contenido de los datos.
- `th`: celdas que funcionan como encabezados.
- `td`: celdas que contienen los datos.

## 4. Motivo de las decisiones

He utilizado `scope="col"` y `scope="row"` para facilitar que los lectores de pantalla relacionen cada dato con su encabezado correspondiente.

De esta forma, una persona puede identificar a qué subred pertenece cada dirección IP y qué información representa cada columna.


## 5. Uso de inteligencia artificial

He utilizado GitHub Copilot, integrado en Visual Studio Code, como herramienta de apoyo durante el desarrollo de la práctica.

Copilot confirmó que el uso de caption, thead, tbody, scope="col" y scope="row" era correcto.

También recomendó mejorar el texto de caption para describir de forma más específica la red 192.168.1.0/24 y sus cuatro subredes /26.

He aceptado esta recomendación y he guardado una captura de la interacción en evidencias/ia/interaccion_github_copilot.png.
