# Pruebas de Carga con Apache JMeter

## Diseño del Plan de Pruebas
Para evaluar el rendimiento del sistema bajo diferentes condiciones de carga, se diseñaron tres escenarios de pruebas centrados en el endpoint de visualización de boletines. El tiempo de respuesta aceptable se definió en 1 segundo (1000 ms), considerando que esta operación implica consultas a la base de datos pero no procesos complejos de backend.

## Escenarios de prueba:
### Prueba 1: Carga moderada

* Usuarios concurrentes: 50

* Ramp-up: 30 segundos

* Loops: 1


### Prueba 2: Carga alta

* Usuarios concurrentes: 150

* Ramp-up: 30 segundos

* Loops: 1

Objetivo: Evaluar límites del sistema en condiciones de estrés

### Prueba 3: Sobrecarga

* Usuarios concurrentes: 300

* Ramp-up: 60 segundos

* Loops: 1

Objetivo: Identificar punto de quiebre del sistema

## Ejecución y Resultados (Prueba 2: 150 usuarios)
Se ejecutó la prueba 2 con 150 usuarios concurrentes intentando visualizar boletines en un período de 30 segundos. Los resultados obtenidos fueron:

# Gráfico de Tiempos de Respuesta (150 usuarios - 30s)
![image](https://github.com/user-attachments/assets/20509391-8fac-4f1a-89d9-5e1e1732ce32)

## Análisis del gráfico:

Tiempos de respuesta variables a lo largo de la prueba, con valores que oscilan entre 3 y 13 milisegundos en su mayoría.

No se observan aumentos constantes, pero sí una variabilidad marcada a lo largo del tiempo.

Se presentan picos ocasionales, aunque sin una tendencia lineal ascendente.
12% de las solicitudes superaron el umbral de 1 segundo

### Análisis de Resultados
Resultados obtenidos vs esperados:

El 88% de las solicitudes cumplieron con el tiempo de respuesta esperado (<1s)

### Razonamiento sobre el comportamiento:

Estrés bajo carga máxima: Al alcanzar los 150 usuarios concurrentes, se observaron:

Picos ocasionales por saturación del pool de conexiones

Posible cuello de botella en el servidor de aplicaciones

### Áreas de mejora detectadas:

Optimización de consultas SQL para visualización de boletines

Posible escalamiento horizontal del backend

La prueba demostró que el sistema puede manejar adecuadamente hasta aproximadamente 120 usuarios concurrentes para esta funcionalidad, manteniendo tiempos de respuesta bajo 1 segundo. Más allá de este punto, comienza a mostrar signos de estrés que afectan la experiencia del usuario.

