Pruebas implementadas

Se diseñaron pruebas para los endpoints /login/ y /register/ utilizando unittest y requests, simulando peticiones HTTP hacia un servidor en ejecución local. Cada endpoint fue cubierto con dos casos de prueba, uno para comportamiento exitoso y otro para manejo de errores. Las pruebas permiten validar que el sistema procese correctamente tanto credenciales válidas como datos inválidos, redirigiendo adecuadamente al usuario o mostrando mensajes de error. A continuación, se describen los casos de prueba con sus respectivos inputs, salidas esperadas y contexto de ejecución.

### Endpoint: /login/
* Caso 1: Inicio de sesión válido

