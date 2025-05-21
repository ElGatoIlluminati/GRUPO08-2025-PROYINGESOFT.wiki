Pruebas implementadas

Se diseñaron pruebas para los endpoints /login/ y /register/ utilizando unittest y requests, simulando peticiones HTTP hacia un servidor en ejecución local. Cada endpoint fue cubierto con dos casos de prueba, uno para comportamiento exitoso y otro para manejo de errores. Las pruebas permiten validar que el sistema procese correctamente tanto credenciales válidas como datos inválidos, redirigiendo adecuadamente al usuario o mostrando mensajes de error. A continuación, se describen los casos de prueba con sus respectivos inputs, salidas esperadas y contexto de ejecución.

### Endpoint: /login/
* Caso 1: Inicio de sesión válido

| Elemento | Descripción | 
| ------------- | ------------- | 
| Inputs | username = "hola", pwd = "1234" | 
| Salida Esperada | Código HTTP 302 (redirección a página principal) | 
| Contexto de Ejecución | El usuario "hola" debe estar previamente creado con la contraseña "1234". El servidor debe estar corriendo en localhost:8000. |

* Caso 2: Inicio de sesión inválido (usuario no registrado)

| Elemento | Descripción | 
| ------------- | ------------- | 
| Inputs | username = "noexiste", pwd = "1234" | 
| Salida Esperada | Código HTTP 200, con mensaje de error en el HTML: "Nombre de usuario o contraseña incorrectos." | 
| Contexto de Ejecución | El usuario "noexiste" no debe existir en la base de datos. El servidor debe estar activo. |

### Endpoint: /register/
* Caso 1: Registro exitoso

| Elemento | Descripción | 
| ------------- | ------------- | 
| Inputs | username = "prueba4", email = "hola@gmail.com", password = "Clave1234", role = "editor" | 
| Salida Esperada | Código HTTP 302 (redirección tras el registro) o 200 si se renderiza una vista intermedia | 
| Contexto de Ejecución | El nombre de usuario debe ser único. El servidor debe estar activo y el endpoint /register/ debe aceptar solicitudes POST correctamente. |

* Caso 2: Registro con datos inválidos

| Elemento | Descripción | 
| ------------- | ------------- | 
| Inputs | username = "", email = 'correo@example.com', password = "Clave1234", role = "lector" | 
| Salida Esperada | Código HTTP 400, y mensajes de error como "Por favor ingresa un nombre de usuario." | 
| Contexto de Ejecución | Se simula el intento de registro con campos vacíos. El servidor debe tener validaciones implementadas. |





