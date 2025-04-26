# Requerimientos del cliente
A continuación se encontrarán las funcionalidades que como grupo decidimos que serán implementadas a futuro, esto en respuesta a los requerimientos hechos por el cliente, se explicará como esperamos implementarlos.

## Integración con fuentes de datos científicas (HU006):
El sistema debe conectarse a bases de datos científicas, publicaciones académicas, y fuentes confiables de información agrícola (por ejemplo, FAO, revistas científicas, boletines meteorológicos, etc.).

Se buscará que el sistema logre conectarse a al menos una fuente científica confiable mediante el uso de API logrando satisfacer la exigencia del cliente. Posteriormente será necesario definir la frecuencia de actualización que tendrá.


## Roles y permisos (HU007):
Definir roles de usuario (administrador, editor, lector) con diferentes niveles de acceso.

Esta funcionalidad **ya tiene avance en código**, anteriormente por defecto se podía ingresar como lector, sin la necesidad de iniciar sesión, actualmente se puede registrar un usuario para quedar guardado en la base de datos como lector o editor. Si se ingresa como lector, se pueden descargar los boletines, mientras que si se registra o ingresa como editor, se incluye la funcion de editar los boletines.

Más adelante se deberán perfeccionar ciertas funcionalidades, además debemos implementar el rol del administrador, que no se nos ocurrió bien la funcionalidad distinta que podría tener respecto del editor.


## Plantillas personalizables (HU008):

Ofrecer plantillas predefinidas para boletines web, con opciones de personalización (colores, logotipos, estructura).

El editor es el que podrá crear boletines (esto aún no se encuentra implementado), pero luego será el mismo quién pueda dar uso a esta funcionalidad, al tener opciones de "base" para los boletines. Esto es más que nada estético y para brindar comodidad para el editor al momento de crear un boletín.


## Editor de contenido (HU009):

Incluir un editor visual (WYSIWYG) para que los usuarios puedan agregar, editar y formatear contenido fácilmente.

Inicialmente se tiene pensado incluir opciones básicas tales como el formato en negrita, cursiva, etc. Debe lograr ser incluso compatible con el uso de elementos gráficos, logrando quedar correctamente guardado para tener una buena previsualización en tiempo real.


## Exportación en diferentes formatos (HU010):
Permitir la exportación del boletín en formatos como PDF, HTML, o correo electrónico.

Debe existir una opción para descargar el boletín como PDF.

Debe generarse una versión HTML idéntica al boletín web.

El sistema debe permitir enviar el boletín por correo directamente desde la plataforma.

Por ahora tenemos un archivo de boletín de prueba, a futuro se buscará lograr que el boletín creado se logre subir y posteriormente ser generado y descargado tal como sale en la web. Adicional a esto, debemos hacer que la plataforma ofrezca la opción de enviar el boletín por correo.