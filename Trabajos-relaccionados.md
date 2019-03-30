Existen una serie de proyectos anteriores a este mismo que guardan relación con los temas tratados:

## Herramientas
### GitStats
GitStats es un generador de estadísticas sobre repositorios git. Se dedica a estudiar el repositorio y generar estadísticas interesantes de su historial en formato HTML. [1](http://gitstats.sourceforge.net/)

Las estadísticas sobre las que genera las estadísticas son las siguientes:

* Estadísticas generales como el número total de archivos, de líneas de código, de commits o autores.
* Actividad como los commits por cada hora del día, por cada día, por cada semana, por cada hora de la semana, por cada mes del año, por cada mes y año y por cada año.
* Autores, con una lista con su nombre, su porcentaje de commit, las fechas de su primer y último commit y su edad, así como el autor del mes y el autor del año.
* Archivos y su cantidad por por fecha o las extensiones.
* Líneas de código por su fecha.

### Activiti-Api
Activiti-Api es un proyecto que se apoya en los datos que proporciona GitHub sobre un repositorio y muestra una serie de métricas basadas en sPACE: Software Project Assessment in the Course of Evolution, una tesis llevada a cabo por Jacek Ratzinger. [2](https://github.com/dba0010/Activiti-Api/blob/master/Activiti-api/Documentaci%C3%B3n/Monitor%20multiplataforma%20de%20la%20actividad%20de%20un%20proyecto.pdf)

Activiti-Api tiene como objetivo el obtener una cuantificación del trabajo realizado, a la vez que se busca tener una visión sobre el desarrollo, su evolución y estado actual de un proyecto.

Las métricas utilizadas se dividen en 4 grupos principales:
* Medición de equipo, que indican el número de personas trabajando en el proyecto, así como una aproximación al trabajo que han realizado, y entre las que se encuentran los cambios por cada autor, los issues por autor o el contador de autores.
* El proceso de orientación, que muestran el comportamiento de los miembros del proyecto con respecto a los issues. En este grupo se muestran el número total de issues, el número de issues cerrados o la media de días que se ha tardado en cerrar un issue, entre otros.
* Restricciones temporales, donde encontraremos las medidas que indican el tiempo invertido en cada una de las acciones para poder prever una evolución del proyecto. Entre estas tenemos, por ejemplo, la media de días por cambio, la fecha de la última modificación o los días entre el primer y el último commit, etc.
* Importancia del proyecto, que únicamente tiene el número de favoritos del proyecto.

De forma indirecta, puesto que son proyectos en los que se ha basado Activiti-Api, y por tanto, que influyen en el desarrollo de éste mismo, están los siguientes:

### StatCVS
StatCVS es un software de código abierto que utiliza JFreeChart para generar documentos HTML que contienen tablas y gráficos que describen el desarrollo de un repositorio CVS. [3](http://statcvs.sourceforge.net/)

Algunos ejemplos de esos gráficos son:
* Las líneas de código por cada autor.
* La actividad de cada autor.
* La cantidad de ficheros.
* La media de tamaño de cada fichero, etc.

### StatSVN
StatSVN es una aplicación de código abierto basada en StatCVS y que también utiliza JFreeChart para generar nuevamente documentos HTML con tablas y gráficos sobre el desarrollo de un repositorio Subversión. [4](http://statsvn.org/)

Los gráficos y tablas que genera son las mismas que StatCVS.

## Trabajos teóricos
### sPACE
sPACE o Software Project Assessment in the Course of Evolution es una tesis desarrollada por Jacek Ratzinger y que ha servido para obtener las definiciones de las métricas que utiliza Activiti-Api, que permiten obtener una visión general sobre la evolución de un proyecto, su calidad o el trabajo en equipo llevado a cabo. [5](https://www.inf.usi.ch/jazayeri/docs/Thesis_Jacek_Ratzinger.pdf)

sPACE es una tesis mucho más amplia, que también abarca el minado de datos, la refactorización, los defectos o la predicción de las acciones que se van a llevar a cabo en un proyecto software.