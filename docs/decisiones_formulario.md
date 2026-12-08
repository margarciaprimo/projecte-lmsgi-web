# Decisiones de diseño del formulario – IP Explorer

## 1. Correo electrónico

- Requisito: el correo debe ser obligatorio y tener un formato válido.
- Decisión: utilizar `type="email"` junto con `required`.
- Razón: el navegador comprueba automáticamente el formato del correo y evita que se deje el campo vacío. Además, en dispositivos móviles facilita la introducción de direcciones de correo.

## 2. Teléfono

- Requisito: introducir un teléfono con formato español (+34 666 777 888).
- Decisión: utilizar `type="tel"` junto con `pattern`.
- Razón: `type="tel"` identifica el campo como un número de teléfono y `pattern` permite establecer el formato exacto que debe cumplir.

## 3. Fecha de nacimiento

- Requisito: impedir fechas futuras y comprobar que la persona sea mayor de 18 años.
- Decisión: utilizar `type="date"` y establecer el atributo `max` mediante JavaScript.
- Razón: permite seleccionar una fecha mediante el calendario del navegador y limita las fechas disponibles según la edad mínima requerida.

## 4. Contraseña

- Requisito: la contraseña debe tener al menos 8 caracteres.
- Decisión: utilizar `type="password"`, `required` y `minlength="8"`.
- Razón: oculta los caracteres introducidos y permite comprobar que se cumple la longitud mínima.

## 5. Dirección IPv4

- Requisito: introducir una dirección IPv4 válida sobre la que aportar información.
- Decisión: utilizar `type="text"` junto con `pattern` e `inputmode="numeric"`.
- Razón: permite comprobar que la dirección tiene cuatro bloques numéricos y que cada uno se encuentra entre 0 y 255.

## 6. Archivo adjunto

- Requisito: permitir adjuntar información adicional sobre la dirección IPv4.
- Decisión: utilizar `type="file"` y `accept=".json,.csv"`.
- Razón: permite seleccionar archivos JSON o CSV desde el dispositivo del usuario.

## 7. Estructura y accesibilidad

- Decisión: utilizar etiquetas `label`, `fieldset`, `legend` y `aria-describedby`.
- Razón: ayudan a organizar los campos, identificar su finalidad y proporcionar información adicional a las personas que utilizan tecnologías de asistencia.

## 8. Validación del formulario

- Decisión: utilizar principalmente las validaciones nativas de HTML5.
- Razón: permiten detectar errores directamente en el navegador y mejorar la experiencia del usuario sin necesidad de desarrollar un sistema complejo de validación.

En una aplicación real, el servidor también tendría que validar los datos recibidos antes de procesarlos. Actualmente, IP Explorer no dispone de un backend conectado.