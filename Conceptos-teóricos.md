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