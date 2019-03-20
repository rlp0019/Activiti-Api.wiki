Los aspectos a destacar que han surgido a lo largo de la realización del proyecto son bastante variados:

### Valoración y mantenimiento de Activiti-Api
En primer lugar, se ha realizado una valoración de los diferentes aspectos de la aplicación Activiti-Api, puesto que se tomó la decisión de continuar el proyecto en vez de iniciar uno nuevo, decidiendo aquellos componentes que se iban a conservar y tratando de refactorizar el código que utilizan para permitir un mejor mantenimiento del mismo.

En cuanto a los elementos que he decidido mantener están: 
* Todas las métricas, así como sus valores, cadena, conjunto, entero, fecha y largo.
* Todo el motor que permite identificar cada una de las métricas.
* Y finalmente, el lector, que es el encargado, a través de varias interfaces, de obtener los datos del repositorio GitHub.

### Integración continua.
Otros de los puntos a destacar en el proyecto es la automatización de los procesos necesarios para su desarrollo. Gracias a la inclusión de Ant y su correcta configuración, el proyecto puede compilar los archivos, obtener la distribución en formato .jar y realizar los test propuestos.

También he incluido la librería Jacoco y la integración con Codacy, para poder obtener un reporte que muestre la cantidad de código que se está probando en los test y aquel que aún queda por probar, para tratar de obtener una cobertura lo más cercana posible al total del código y evitar así posibles incidencias.