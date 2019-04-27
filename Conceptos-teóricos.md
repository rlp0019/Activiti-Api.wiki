Existen una serie de conceptos que hay que conocer para poder entender todos los aspectos del proyecto:

### Integración continua
La integración continua es una práctica del desarrollo del software en la cual los desarrolladores de un proyecto juntan los cambios en un repositorio común, en este caso GitHub, tras lo cual se compilan las versiones, en caso de que exista más de una, y se realizan los distintos test para comprobar si existen errores en cada una de ellas, para poder generar reportes luego. [1](https://es.wikipedia.org/wiki/Integraci%C3%B3n_continua)

Los objetivos clave de la integración continua consisten en la posibilidad de detectar y solventar errores con gran rapidez, mejorar la calidad del software y código desarrollado y, en general, reducir el tiempo que se tarda en validar, publicar nuevas versiones o probar el código, debido a la automatización de todo el proceso. [2](https://aws.amazon.com/es/devops/continuous-integration/)

Nació como solución a la forma de trabajar que existía anteriormente, la cual consistía en que cada desarrollador trabajase en privado y únicamente se combinasen todas las partes al finalizar el proyecto, lo que tenía como resultado una gran cantidad de errores y problemas de incompatibilidad que producían un retardo considerable en las actualizaciones de las versiones para los clientes.  
Es por ello que a menudo la integración continua está asociada con las metodologías de programación extrema o desarrollo ágil.

En este proyecto se ha seguido una integración continua compuesta por:
* Compilación continua del código desarrollado y subido mediante un commit a GitHub.
* Pruebas continuas que se han compilado y ejecutado sobre cada cambio para comprobar el correcto funcionamiento del proyecto en cada commit.
* Calidad y mejora continua, refactorizando el código inicial para una mejor calidad (gracias a la ayuda de Codacy) y facilitar el desarrollo de futuras funciones, siempre manteniendo la funcionalidad del proyecto.

[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/Integración%20continua.png|alt=octocat]]

### Calidad del software y medidas de calidad
Todo proyecto tiene como objetivo desarrollar software de la mayor calidad, que cumpla con los requisitos y expectativas de los clientes a los que va dirigido, o que incluso llegue a superarlos. [3](https://es.wikipedia.org/wiki/Calidad_de_software)

La calidad del software se considera entonces como las características propias del software que se quieren controlar y asegurar, así como la aptitud del software para poder satisfacer las necesidades de los clientes.  
Para medir la calidad se utilizan las medidas o indicadores, constituidos como una métrica o un conjunto de éstas, que proporcionan una indicación cuantitativa acerca de la extensión, la cantidad, la capacidad u otras cualidades del software. [4](https://sites.google.com/site/portafoliocarlosmacallums/unidad-ii/medidasmetricaseindicadoresdecalidaddesoftware)

Para definir esas métricas, se ha de tener en cuenta que estén caracterizadas de forma efectiva y que se validen para probar su valor. Para definirlas, se ha de determinar un rango de valores significativo y que la métrica se adapte a ese valor. Además, hay que tener en cuenta un conjunto de factores:
* Debe ser relativamente fácil calcular la métrica y no debe exigir demasiado tiempo o esfuerzo.
* Las métricas deben ser intuitivas y guardar relación con el atributo que se está midiendo.
* También han de presentar resultados que no permitan la ambigüedad.
* El cálculo matemático de las métricas, en caso de que lo haya, no debe emplear medidas que den como consecuencia unidades extrañas.
* Las métricas deben ayudar a conseguir un producto final de alta calidad.

En el proyecto se ha tratado de mantener la funcionalidad inicial en todo momento, tratando de mejorar la facilidad de uso y el aspecto visual, así como incluyendo mejoras en la herramienta.

En cuanto a las métricas, en el proyecto se han incluido únicamente métricas de proceso, es decir, aquellas que nos permiten conocer el proceso realizado para la creación del proyecto, poder medirlo y obtener conclusiones para minimizar el tiempo de desarrollo o bien mejorar determinado aspecto del proceso técnico que de lugar a pérdidas de calidad del proyecto final.

Los valores umbrales para la obtención de conclusiones son el primer cuartil como valor mínimo y el tercer cuartil como el máximo. Dependiendo de las métricas, se utilizan distintas comparaciones:
* En aquellas cuyo mínimo sea el mejor valor, los resultados menores que el primer cuartil serán los mejores, mientras que los mayor que el tercer cuartil serán considerados los peores.
* En el caso de que el mejor valor sea el máximo, ocurrirá al contrario que en el caso anterior.
* Finalmente, si necesitamos que estén entre ambos valores, únicamente el rango entre el primer y tercer cuartil serán considerados buenos, y el resto de valores serán negativos.

### Pruebas de software
Las pruebas de software son una actividad del proceso de control de calidad. El objetivo de la realización de estas pruebas es proporcionar información objetiva sobre la calidad del producto o el encontrar posibles errores que existan en el código. [5](https://es.wikipedia.org/wiki/Pruebas_de_software)

Su clasificación depende del punto de vista, por lo que voy a exponer los puntos de vista de las pruebas utilizadas.
Desde el punto de vista de la posibilidad de ejecución de código, he utilizado:
* Dinámicas, si ejecutan el código desarrollado.

Atendiendo al tipo de ejecución nos encontramos con otros dos tipos que he utilizado indistintamente:
* Manuales, si dependen del factor humano para poder ejecutarlas.
* Automáticas, si se pueden realizar sin que una persona se encargue de ejecutarlas.

Finalmente, dependiendo de lo que comprueben, tenemos las pruebas funcionales con test como los unitarios, de componentes, de integración, etc. y las no funcionales, con test como los de compatibilidad, de seguridad, de stress, etc.

### Refactorización
La refactorización es un proceso utilizado en la ingeniería del software, que consiste en modificar los elementos internos de la programación para asegurar una mejor mantenibilidad, reducir los defectos del código, aumentar la consistencia o presentar mayor claridad. Todo ello se realiza sin variar la funcionalidad externa del software. [6](https://es.wikipedia.org/wiki/Refactorizaci%C3%B3n)

A lo largo del desarrollo de este proyecto he intentado centrar las refactorizaciones en mejorar la mantenibilidad del código existente, en reducir los code smell, por ejemplo los métodos muy largos, en eliminar la duplicidad del código y tratar de reducir todo lo posible la complicidad del mismo.

### Métricas de evolución
En el punto Calidad del software y medidas de calidad, explico que son las métricas y para que se utilizan. En concreto, las métricas utilizadas en este proyecto han sido las métricas de evolución o métricas de medición del desarrollo de un proyecto.

Las métricas utilizadas se han obtenido de las métricas existentes en la tesis de Jacek Ratzinger, sPACE Software Project Assessment in the Course of Evolution, centrándonos en aquellas que podemos obtener del repositorio y que nos presentan información relevante sobre el desarrollo del mismo. [7](https://www.inf.usi.ch/jazayeri/docs/Thesis_Jacek_Ratzinger.pdf)

Las seleccionadas se dividen en varios grupos y en cada una de ellas voy a adjuntar la una tabla con la descripción de la métrica en formato ISO 9126:

#### Equipo de desarrollo:
Estas métricas permiten conocer qué personas trabajan en el desarrollo del proyecto, así como su grado de actividad en el mismo.

* **CambioPorAutor:** indica la cantidad de cambios que ha realizado cada uno de los autores.
  
[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/CambioPorAutor.png|alt=octocat]]
  
* **ContadorAutor:** indica el número total de autores en el proyecto normalizado sobre el total de cambios.
  
[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/ContadorAutor.png|alt=octocat]]

* **IssuesPorAutor:** indica el número de issues que ha creado cada autor.
  
[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/IssuesPorAutor.png|alt=octocat]]
  
#### Proceso de orientación:
Agrupa las métricas que muestran el camino seguido por el equipo de trabajo con respecto a los issues del proyecto. Presentan alguna variación con las definidas en la tesis, puesto que las tareas declaradas en GitHub no pueden clasificarse mediante prioridades.
  
* **ContadorTareas:** indica el número total de tareas normalizado sobre el total de cambios.
  
[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/ContadorTareas.png|alt=octocat]]
  
* **MediaDiasCierre:** indica la media de días en cerrar un issue.
  
[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/MediaDiasCierre.png|alt=octocat]]
  
* **NumeroCambiosSinMensaje:** indica el número de cambios del proyecto en los que no se ha escrito ningún mensaje que indique los cambios realizados.
  
[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/NumeroCambiosSinMensaje.png|alt=octocat]]
  
* **NumeroIssues:** indica el número total de issues creadas en el proyecto.
  
[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/NumeroIssues.png|alt=octocat]]
  
* **NumeroIssuesCerradas:** indica el número de issues creados que han sido cerradas.
  
[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/NumeroIssuesCerradas.png|alt=octocat]]
  
* **PorcentajeIssuesCerradas:** indica el porcentaje del total de issues que han sido cerradas.
  
[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/PorcentajeIssuesCerradas.png|alt=octocat]]

#### Restricciones temporales:
Diversas métricas que ayudarán a comprender el tiempo que se dedica a las acciones o cambios llevados a cabo, para poder calcular un coste si es necesario.

* **CommitPorDia:** indica el número de commits que se han realizado cada día de la semana.
  
[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/CommitPorDia.png|alt=octocat]]

* **CommitPorMes:** indica el número de commits que se han realizado cada mes.

[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/CommitPorMes.png|alt=octocat]]

* **ContadorCambiosPico:** indica el número de cambios realizados en el mes con mayor número de ellos, normalizado sobre el total de cambios.

[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/ContadorCambiosPico.png|alt=octocat]]

* **DiasPrimerUltimoCommit:** indica los días transcurridos entre el primer commit y el último.

[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/DiasPrimerUltimoCommit.png|alt=octocat]]

* **MediaDiasCambio:** indica el número de días de media que pasan entre cada cambio.

[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/MediaDiasCambio.png|alt=octocat]]

* **RatioActividadCambio:** indica el número total de cambios producidos entre el número de meses.

[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/RatioActividadCambio.png|alt=octocat]]

* **RelacionMesPico:** indica el mes en el que más cambios se han producido.

[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/RelacionMesPico.png|alt=octocat]]

* **UltimaModificacion:** indica la última fecha en que se realizó un commit.

[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/UltimaModificacion.png|alt=octocat]]

#### Relevancia del proyecto:
Es la última de las métricas utilizadas, plantea de forma superficial la importancia del proyecto, contando la cantidad de usuarios que han marcado el proyecto como favorito.

* **NumeroFavoritos o NumeroWatchers:** indica la cantidad de usuarios que han marcado como favorito determinado proyecto y por lo tanto, que están interesados en el mismo.

[[https://github.com/rlp0019/Activiti-Api/blob/master/memo/imagenes/metricas/NumeroFavoritos.png|alt=octocat]]