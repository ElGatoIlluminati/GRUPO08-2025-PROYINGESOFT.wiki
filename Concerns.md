## Concern 1: Desempeño

El cliente necesita que la aplicación web responda rápidamente cuando el usuario interactúa, como al editar boletines, sin demoras visibles, sin importar cuántos usuarios estén conectados al mismo tiempo o la complejidad de las tareas.

Es importante que la interfaz de usuario sea ágil para ofrecer una buena experiencia. Si los usuarios experimentan tiempos de espera largos, sería necesario hacer ajustes. Estos cambios podrían incluir optimizar cómo el sistema gestiona la edición de boletines y como los muestra, asegurando que las acciones se realicen sin demoras.

### **Trade-off**

**Ventajas vs. Costo**: Para mantener un buen desempeño, actualmente se optó por una solución mínima y funcional para la edición de boletines, permitiendo modificar texto de forma básica, sin incorporar aún un editor visual completo. Esta decisión permitió avanzar rápidamente en la implementación y mantener la aplicación ligera. Sin embargo, al incorporar un editor visual más completo (como un WYSIWYG), existe lo siguiente:

Ventaja: Mayor facilidad de uso para los editores, permitiéndoles diseñar boletines con un mejor formato sin conocimientos técnicos.

Costo: Aumenta la carga de recursos, lo que podría afectar el tiempo de carga, especialmente en dispositivos más antiguos o conexiones lentas.

Por lo tanto, se deberá encontrar un equilibrio entre funcionalidad del editor visual y rendimiento general, evaluando cuidadosamente qué funcionalidades se activan por defecto y cuáles se podrían ofrecer como opciones avanzadas.

---

## Concern 2: Seguridad

Actualmente los usuarios pueden escoger libremente si quieren registrarse como lectores o editores, lo cual plantea ciertos riesgos para la integridad del sistema. Además, los boletines pueden contener información técnica o relevante para instituciones, por lo que el cliente ha manifestado que la seguridad es una prioridad crítica.

Es necesario asegurar que:

* Solo usuarios autorizados puedan editar boletines.

* No se pueda escalar privilegios (por ejemplo, que un lector o editor se convierta en administrador por medios no autorizados).

* Exista transparencia sobre quién creó o editó un boletín.

* Se proteja la integridad de los contenidos y el sistema en general.

Para enfrentar este problema, se considera incorporar roles más controlados, incluyendo un administrador que tenga acceso exclusivo a ciertas acciones clave: aprobar usuarios, eliminar cuentas, asignar roles, y modificar o borrar boletines.

### **Trade-off**

Dejar que los usuarios elijan su rol al registrarse facilita el uso de la página, pero también puede traer problemas de seguridad.

Ventaja: Simplifica el proceso de registro y pruebas, permitiendo a cualquier usuario experimentar con funcionalidades de editor o lector.

Desventaja: Compromete la seguridad, ya que cualquier usuario podría auto declararse editor y modificar boletines, incluso con fines maliciosos.

Introducir un sistema de validación manual por un administrador o una asignación posterior de roles, lo cual incrementa la seguridad pero añade complejidad y retrasa el acceso de los usuarios a ciertas funciones. También implica desarrollar una interfaz de administración adicional, lo que consume tiempo de desarrollo. Una solución intermedia podría ser:

* Mantener el rol de lector libre al registrarse.

* Que el rol de editor o superior (admin) solo pueda ser asignado desde un panel de administración, inicialmente accesible por un super usuario predefinido en la base de datos.

---

## Concern 3: Escalabilidad

La plataforma debe estar preparada para manejar un crecimiento en la cantidad de boletines almacenados (PDF e imágenes), además de los usuarios que se registran y concurren al usar la misma.

### **Trade-off**
**Escalabilidad vs Complejidad operativa**: Inicialmente se optó por una arquitectura monolítica simple, esto sería mediante el almacenamiento local de los archivos y base de datos básica en PostgreSQL, pero esto es solo para una etapa inicial del proyecto, dado que el volumen de datos será bajo, pero claramente una vez que crezca se saturará. Una solución para cuando escale el proyecto, sería realizar una migración de los archivos a una nube, escalando horizontalmente la base de datos.

**Ventaja**: Mayor disponibilidad y escalado automático ante demanda.

**Costo**: Mayor complejidad en despliegue y el monitoreo, costos asociados a lo que es el servicio cloud, dependencia de la disponibilidad de terceros (si un servicio contratado falla, los boletines no se podrán descargar).

Claramente sería recomendable realizar un escalado progresivo, es decir, que inicialmente podría manejarse tal como está de manera básica, pero posteriormente una vez que el almacenamiento local supere cierta capacidad y las consultas tarden más en dar respuestas, entonces se podría comenzar a escalar la arquitectura, realizar migraciones, etc. Por lo tanto inicialmente se podría dar uso a un servicio cloud de menor costo, y luego ir escalando más conforme a la necesidad. 
