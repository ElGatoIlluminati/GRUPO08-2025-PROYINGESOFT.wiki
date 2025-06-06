## Concern 1: Desempeño

El cliente necesita que la aplicación web responda rápidamente cuando el usuario interactúa, como al cargar y mostrar la cabecera de los archivos DICOM, sin demoras visibles, sin importar cuántos usuarios estén conectados al mismo tiempo o la complejidad de las tareas.

Es importante que la interfaz de usuario sea ágil para ofrecer una buena experiencia, especialmente porque la aplicación viene de una versión de escritorio donde los usuarios probablemente estaban acostumbrados a respuestas casi instantáneas.

Si los usuarios experimentan tiempos de espera largos, sería necesario hacer ajustes. Estos cambios podrían incluir optimizar cómo el sistema gestiona las solicitudes y cómo muestra la información, asegurando que las acciones más importantes se realicen sin demoras.

### **Trade-off**

**Desempeño vs. Seguridad**: Aquí hay un compromiso entre mantener un buen nivel de seguridad y lograr un rendimiento rápido. Usar encriptación fuerte para proteger los datos puede hacer más lento el proceso de lectura de los archivos DICOM. Si no se gestiona bien, priorizar la seguridad podría afectar la velocidad de la aplicación, lo que puede ser frustrante para los usuarios. Sin embargo, descuidar la seguridad en favor de un mejor desempeño puede tener consecuencias serias, como problemas legales o violaciones de privacidad.

---

## Concern 2: Seguridad

Los archivos DICOM contienen información médica confidencial, por lo que la seguridad es una prioridad para el cliente. Es necesario garantizar la autenticidad, integridad y privacidad de estos datos.

Exponer datos sensibles en una aplicación web trae riesgos, por lo que se deben tomar decisiones que incluyan la encriptación de los datos, tanto mientras se transmiten como cuando están guardados. También es clave tener un sistema de autenticación robusto, control de acceso según el rol del usuario, y posiblemente algún sistema de auditoría para registrar las actividades. Usar tecnologías como HTTPS y cifrado es fundamental para proteger la información.

Si la aplicación no utiliza una conexión segura (HTTPS) o un sistema de autenticación confiable, podría ser vulnerable a ataques. Para solucionarlo, sería necesario encriptar los archivos DICOM y establecer un sistema de autenticación más fuerte, como la autenticación multifactor.

---