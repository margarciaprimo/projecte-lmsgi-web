# Casos de prueba – IP Explorer

## 1. Objetivo

El objetivo es comprobar que el formulario de colaboración de IP Explorer valida correctamente los datos introducidos y permite continuar cuando se cumplen los requisitos establecidos.

## 2. Casos de prueba y evidencias

### Caso 1. Formulario válido

- Datos: todos los campos obligatorios contienen información correcta.
- Resultado esperado: aceptado. El navegador permite enviar el formulario.
- Evidencia: `caso_01_formulario_valido.png`
- Ubicación: `/evidencias/caso_01_formulario_valido.png`

### Caso 2. Email vacío

- Datos: se deja el campo de correo electrónico sin rellenar.
- Resultado esperado: rechazado. El navegador indica que el campo es obligatorio.
- Evidencia: `caso_02_email_vacio.png`
- Ubicación: `/evidencias/caso_02_email_vacio.png`

### Caso 3. Teléfono incorrecto

- Datos: se introduce `abc123` en el campo del teléfono.
- Resultado esperado: rechazado. El formato no coincide con el patrón español solicitado.
- Evidencia: `caso_03_telefono_incorrecto.png`
- Ubicación: `/evidencias/caso_03_telefono_incorrecto.png`

### Caso 4. Fecha futura

- Datos: se introduce una fecha posterior a la fecha actual.
- Resultado esperado: rechazado. No se permiten fechas futuras.
- Evidencia: `caso_04_fecha_futura.png`
- Ubicación: `/evidencias/caso_04_fecha_futura.png`

### Caso 5. Todos los campos mínimos

- Datos: se introducen datos válidos utilizando los valores mínimos permitidos, como una contraseña de 8 caracteres y una fecha que cumpla la edad mínima.
- Resultado esperado: aceptado. El navegador permite enviar el formulario.
- Evidencia: `caso_05_valores_minimos.png`
- Ubicación: `/evidencias/caso_05_valores_minimos.png`

## 3. Conclusión

Las pruebas permiten comprobar el comportamiento del formulario ante datos correctos e incorrectos. Las capturas guardadas en la carpeta de evidencias sirven como demostración de los resultados obtenidos.