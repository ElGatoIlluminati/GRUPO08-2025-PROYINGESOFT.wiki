## Evaluación desarrollo de pruebas diseñadas en hito 3

* En el hito se realizaron endpoints para el register y para el login, en donde se diseñaron casos de prueba para una validación tanto exitosa como errónea. Para el caso del registro se verifica que el nombre de usuario, correo y contraseña sean validos redireccionando a la página principal con el usuario iniciado sesión, en caso contrario, ya sea que alguno de los campos no se haya completado o no siga el formato se espera un mensaje de error. Para el caso del login se verifica que las credenciales sean válidas esperando una redirección a la página principal, en caso contrario, ya sea que el usuario no existe o las credenciales sean incorrectas se espera un mensaje de error.

* Los resultados de las pruebas fueron exitosos, ya que todas las validaciones funcionaron según lo esperado. El sistema manejó de buena manera los casos de error y éxito.

* Se demostró que la estructura del sistema es correcta para la gestión del flujo de autenticación, teniendo en cuenta los casos de prueba implementados, ya que para mejorar y optimizar la gestión del register y login se necesitan medidas de seguridad adicionales, como lo es el bloqueo de cuenta luego de 5 intentos.

---

## Modificaciones y _rationale_
### Modificaciones realizadas
* **Cambio 1**: Implementación de botón de envío directo
  * Se reemplazó el campo de entrada de correo por un botón de acción ("Enviar a mi correo") que envía automáticamente la información al correo asociado a la cuenta del usuario.


* **Cambio 2:** Creación y visualización de boletines para editores
  * Se implementó la funcionalidad para que los editores puedan crear boletines con campos de foto, documento y título, los cuales se visualizan en el apartado correspondiente según los permisos de cada usuario.

### Rationale
* **Cambio 1**:
  * Anteriormente, el campo de entrada manual permitía a usuarios malintencionados ingresar cualquier correo que cumpliese con el formato pedido, lo que podía derivar en fugas de información o envío de spam a direcciones no autorizadas. La solución actual cierra esta vulnerabilidad al hacer que el correo destino sea el propio del usuario.

* **Cambio 2:**
  * La solución implementada asegura que solo los editores puedan crear boletines, manteniendo el control del contenido. Se establecieron campos obligatorios para garantizar boletines bien estructurados y se organizó su visualización de forma clara para todos los usuarios.