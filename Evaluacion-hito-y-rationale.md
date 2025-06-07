## Evaluación desarrollo de pruebas diseñadas en hito 3

* En el hito se realizaron endpoints para el register y para el login, en donde se diseñaron casos de prueba para una validación tanto exitosa como errónea. Para el caso del registro se verifica que el nombre de usuario, correo y contraseña sean validos redireccionando a la página principal con el usuario iniciado sesión, en caso contrario, ya sea que alguno de los campos no se haya completado o no siga el formato se espera un mensaje de error. Para el caso del login se verifica que las credenciales sean válidas esperando una redirección a la página principal, en caso contrario, ya sea que el usuario no existe o las credenciales sean incorrectas se espera un mensaje de error.

* Los resultados de las pruebas fueron exitosos, ya que todas las validaciones funcionaron según lo esperado. El sistema manejó de buena manera los casos de error y éxito.

* Se demostró que la estructura del sistema es correcta para la gestión del flujo de autenticación, teniendo en cuenta los casos de prueba implementados, ya que para mejorar y optimizar la gestión del register y login se necesitan medidas de seguridad adicionales, como lo es el bloqueo de cuenta luego de 5 intentos.

---

## Modificaciones y _rationale_
### Modificaciones realizadas
* **Cambio 1:** Menú de funciones
  * Se cambió la página principal (index) de forma que esta solo permita subir el archivo .dcm y visualizar solo la imagen junto a un menú de opciones a su derecha con la cual se puede seleccionar cuales funciones se quieren aplicar sobre el archivo adjuntado.

* **Cambio 2:** Creación de pestaña específica para la función de ver y buscar datos
  * Se separó la lógica e interfaz para visualizar y buscar los datos contenidos en el archivo DICOM en otra pestaña que contiene únicamente esta función.

* **Cambio 3:** Implementación de botón de envío directo
  * Se reemplazó el campo de entrada de correo por un botón de acción ("Enviar a mi correo") que envía automáticamente la información al correo asociado a la cuenta del usuario.

### Rationale
* **Cambio 1:** 
  * Este cambio se realizó para poder darle un mayor orden a las funciones creadas y por crear en un futuro, así, teniendo mayor comodidad al evitar poner todo en una misma pestaña y hacerlo más intuitivo para el cliente. Se consideró crear barra superior de navegación pero por simpleza se optó por un menú flotante al lado de la imagen y archivo seleccionado.

* **Cambio 2:**
  * Se creó una pestaña únicamente con la lógica de buscar información en la cabecera DICOM, cuyo objetivo fue dedicar esta función y sus características en un solo sector, así poder modificar y mejorar eventualmente sin estropear o confundir otras secciones del menú.

* **Cambio 3:**
  * Anteriormente, el campo de entrada manual permitía a usuarios malintencionados ingresar correos arbitrarios, lo que podía derivar en fugas de información o envío de spam a direcciones no autorizadas. La solución actual cierra esta vulnerabilidad al hacer que el correo destino sea inaccesible para manipulación externa.