# Tabla de requisitos y validaciones – IP Explorer

## 1. Relación entre requisitos y atributos HTML5

| Requisito | Atributo HTML5 | Validación del cliente | Validación del servidor |
|---|---|---|---|
| Email obligatorio y con formato válido | `required` y `type="email"` | El navegador rechaza el campo vacío o un correo con formato incorrecto. | Comprobar que el campo no esté vacío y que tenga un formato válido. |
| Teléfono con formato español (+34 666 777 888) | `type="tel"` y `pattern` | El navegador rechaza los números que no coinciden con el patrón establecido. | Comprobar el formato mediante una expresión regular. |
| Fecha de nacimiento: no futura y mayor de 18 años | `type="date"` y `max` | El navegador impide seleccionar fechas que no cumplen la edad mínima. | Comparar la fecha recibida con la fecha actual y comprobar que la persona tiene más de 18 años. |
| Contraseña de mínimo 8 caracteres | `required` y `minlength="8"` | El navegador rechaza las contraseñas vacías o con menos de 8 caracteres. | Comprobar que la contraseña cumple la longitud mínima y almacenarla de forma segura mediante un hash. |

## 2. Observaciones

La validación del cliente se realiza directamente en el navegador mediante los atributos HTML5.

La validación del servidor debe volver a comprobar los datos recibidos, ya que las comprobaciones del navegador se pueden manipular o evitar.

Actualmente, IP Explorer no tiene conectado un backend, por lo que las validaciones del servidor se describen como parte de su posible implementación futura.