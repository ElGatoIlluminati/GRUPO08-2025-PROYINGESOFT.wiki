# Requerimientos del cliente
A continuación se encontrarán las funcionalidades que como grupo decidimos que serán implementadas a futuro, esto en respuesta a los requerimientos hechos por el cliente.

## Integración con fuentes de datos científicas: 
El sistema debe conectarse a bases de datos científicas, publicaciones académicas, y fuentes confiables de información agrícola (por ejemplo, FAO, revistas científicas, boletines meteorológicos, etc.). HU6

Esta funcionalidad tal como se encuentra explicado en la Historia de Usuario (HU006). Se buscará que el sistema logre conectarse a al menos una fuente científica confiable mediante el uso de API logrando satisfacer la exigencia del cliente. Posteriormente será necesario definir la frecuencia de actualización que tendrá.



## Roles y permisos:
Definir roles de usuario (administrador, editor, lector) con diferentes niveles de acceso. HU7

Esta funcionalidad **ya tiene avance en código**, anteriormente por defecto se podía ingresar como lector, sin la necesidad de iniciar sesión, actualmente se puede registrar un usuario para quedar guardado en la base de datos como lector o editor. Si se ingresa como lector, se pueden descargar los boletines, mientras que si se registra o ingresa como editor, se incluye la funcion de editar los boletines.

Más adelante se deberán perfeccionar ciertas funcionalidades, además debemos implementar el rol del administrador, que no se nos ocurrió bien la funcionalidad distinta que podría tener respecto del editor.



## Plantillas personalizables: 

Ofrecer plantillas predefinidas para boletines web, con opciones de personalización (colores, logotipos, estructura). HU8