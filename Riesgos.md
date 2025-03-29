# Riesgos identificados de nuestro proyecto inicial

### **Seguridad y Gestión de Usuarios**

Riesgo: Falta de un sistema de registro de usuarios.

Objetivo afectado: Control de acceso y gestión de usuarios.

* Impacto: Alto → Debido a que no hay opción de registro, solo los usuarios preexistentes pueden acceder, lo que impide la creación de nuevos usuarios en la plataforma, por lo cual podría haber problemas con la administración de usuarios.
* Probabilidad: Alta → El problema es constante, debido a que la función de registro no está disponible.
* Medida de mitigación: Implementar un sistema de registro para tener control de acceso y permitir la incorporación de usuarios de manera segura.
* Estado del riesgo: Activo y no mitigado → No se ha abordado el problema y la plataforma sigue dependiendo de usuarios preexistentes.

### **Experiencia del Usuario**

Riesgo: La falta de funcionalidades esenciales puede afectar la percepción del usuario respecto al sistema y evitar su uso.

Objetivo afectado: Usabilidad y aceptación por parte de los usuarios.

* Impacto: Medio → Un sistema que no permite registrar nuevos usuarios y que tiene funcionalidades incompletas puede generar rechazo por parte de los usuarios.
* Probabilidad: Alta → Como es un problema no menor en la plataforma, los usuarios pueden optar por no utilizar la página y/o buscar alternativas.
* Medida de mitigación: Completar las funciones incompletas, como la edición de boletines, y añadir nuevas opciones, como la creación de boletines, para hacer la plataforma más eficiente y funcional.
* Estado del riesgo: Activo y no mitigado → Aún no se han implementado mejoras en la experiencia del usuario

### **Gestión de Proyecto**

Riesgo: Falta de tiempo suficiente para el desarrollo completo del software.

Objetivo afectado: Cronograma y calidad del proyecto.

* Impacto: Medio → La falta de tiempo puede impedir la implementación completa de todas las funcionalidades deseadas y la realización de pruebas exhaustivas.
* Probabilidad: Alta → La limitación de tiempo ha sido un desafío constante durante el desarrollo del proyecto.
* Medida de mitigación: Reducción de la Probabilidad → Priorizar las funcionalidades clave y ajustar el cronograma para asegurar que el equipo tenga suficiente tiempo para trabajar en el proyecto.
* Estado del riesgo: Activo y mitigado → Se ha reconocido el riesgo y se han tomado medidas para mitigar su impacto.

### **Orden de Riesgos**

Los riesgos se encuentran ordenados de la siguiente forma:

* Seguridad y Gestión de Usuarios (Falta de un sistema de registro de usuarios) → Riesgo crítico significativo.
  * Este problema tiene un alto impacto y una alta probabilidad de ocurrencia, debido a que impide la incorporación de nuevos usuarios, lo cual afecta directamente la administración del sistema.
* Experiencia del Usuario (La falta de funcionalidades esenciales puede afectar la percepción del usuario respecto al sistema y evitar su uso) → Riesgo significativo pero manejable.
  * Aunque el impacto es medio, tiene una alta probabilidad de que los usuarios decidan no utilizar la plataforma, esto lo convierte en un riesgo relevante que puede afectar la adopción del sistema.
* Gestión de Proyectos (Falta de tiempo suficiente para el desarrollo completo del software) → Riesgo de menor importancia pero que puede ocurrir.
  * Si bien la probabilidad es alta, su impacto es menor en comparación a los otros riesgos, ya que es mucho más manejable y puede gestionarse mediante ajustes en las prioridades del desarrollo.