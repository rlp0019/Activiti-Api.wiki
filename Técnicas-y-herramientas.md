# Herramientas utilizadas

## Desarrollo Java

### Eclipse Java
Eclipse Java es un entorno de desarrollo integrado perteneciente a la plataforma de software Eclipse, soportada por la comunidad también llamada Eclipse. [1](https://es.wikipedia.org/wiki/Eclipse_(software))

Además del IDE también proporciona herramientas y complementos necesarios para el desarrollo del proyecto, tales como un cliente Git, editor de XML o las herramientas de desarrollo Java. [2](https://www.eclipse.org/downloads/packages/release/mars/r/eclipse-ide-java-developers)

Eclipse Java es el único IDE utilizado en la programación de cada uno de los issues existentes en el repositorio, que ha permitido a través de la integración con algunas herramientas programar el código de tanto el proyecto como los tests o la automatización realizada con Ant.


## Prácticas ágiles

### Apache Ant
Apache Ant es una librería de Java y una herramienta de línea de comandos que suministra una serie de tareas integradas que permiten compilar, ensamblar, probar y ejecutar aplicaciones Java. [3](https://ant.apache.org/)

Apache Ant se ha utilizado para automatizar varias partes del proceso y la integración continua llevada en él: compilación de código, compilación y ejecución de tests, envío del coverage a la herramienta Codacy, limpieza de archivos no necesarios, creación del javadoc o la generación de la distribución.

### Codacy
Codacy es una herramienta que permite la revisión automática de código que permite a los desarrolladores ubicar errores o código problemático para poder solventarlo. [4](https://xebialabs.com/technology/codacy/)

Codacy se utiliza como herramienta de análisis de código, detectando errores o defectos en el proyecto que empeorasen el código o pudiesen dar lugar a problemas y poder corregirlos en Eclipse.

### GitHub
GitHub es la plataforma de desarrollo colaborativo más grande del mundo, que permite alojar proyectos utilizando el sistema de control de versiones Git. [5](https://es.wikipedia.org/wiki/GitHub)

GitHub es la plataforma utilizada para llevar un seguimiento del desarrollo del TFG mediante metodología ágil. El repositorio existente contiene cada una de las actualizaciones realizadas sobre el proyecto, para dejar documentado todo su desarrollo.

### Hamcrest
Hamcrest es un framework que asiste a la creación de los test presentes en Junit, lo que permite más posibilidades y una mejor lectura. [6](https://en.wikipedia.org/wiki/Hamcrest)

Hamcrest se ha utilizado para mejorar el mantenimiento y lectura de los test del proyecto, debido a que permite realizar una mejor explicación de las tareas llevadas a cabo en cada uno y un mejor estructuramiento de los mismos.

### JaCoCo
JaCoCo o Java Code Coverage Tools es una herramienta que permite conocer que partes del código de un proyecto han sido ejecutadas durante las pruebas realizadas. [7](https://en.wikipedia.org/wiki/Java_code_coverage_tools)

JaCoCo es una herramienta utilizada en el TFG para medir la cantidad total del código creado que ha sido probado mediante los tests programados con JUnit y Hamcrest.

### JUnit
Junit es un conjunto de bibliotecas utilizadas para realizar pruebas unitarias de aplicaciones Java. [8](https://es.wikipedia.org/wiki/JUnit)

JUnit es la biblioteca utilizada para la implementación de todas las pruebas realizadas sobre el código del TFG que han permitido encontrar errores y corregirlos.

### Travis CI
Travis es un servicio de integración continua utilizado para realizar las build y los test de proyectos ubicados en GitHub. [9](https://en.wikipedia.org/wiki/Travis_CI)

Travis CI se ha utilizado para probar que las build sean correctas en el TFG, que puedan ser compiladas y por lo tanto que se puedan llevar a cabo el resto de acciones.

### ZenHub
ZenHub es una aplicación web de mantenimiento que permite tratar y distribuir los distintos issues que existen en un proyecto en GitHub en diferentes paneles, para indicar el grado de progresión que lleva. Permite también todas las opciones que se dan en GitHub, pero de una forma más ordenada apoyando la metodología ágil. [10](https://www.zenhub.com/)

ZenHub se utiliza como panel de control de los issues existentes en el repositorio GitHub del TFG, añadiendo estimaciones del tiempo necesario para cada uno.


## Documentación

### OpenOffice
Apache OpenOffice es una suite de oficina de código abierto, disponible en múltiples idiomas y para varias plataformas. Ofrece aplicaciones para el procesamiento de palabras, hojas de cálculo, presentaciones, etc. [11](https://www.openoffice.org/es/por-que/)

OpenOffice se utiliza como procesador de texto y software para la creación y presentación de la documentación del TFG, que se ha desarrollado a lo largo de la creación del proyecto.

### Zotero
Zotero es una herramienta que permite recolectar, organizar, citar, etc. las fuentes utilizadas en investigaciones o proyectos. [12](https://www.zotero.org/)

Zotero se ha utilizado para mantener organizadas todas las fuentes bibliográficas utilizadas en el desarrollo del TFG, tanto aquellas pertenecientes a libros con información sobre las métricas o refactorizaciones existentes en el proyecto, como las páginas web que he consultado para obtener información sobre distintos apartados.


# Las herramientas que se han tenido en cuenta:

### LaTeX
LaTeX es un sistema de composición de textos orientado a la creación de documentos escritos. Gracias a sus características y a las posibilidades que ofrece, es habitualmente usado en la creación de artículos y libros científicos. [13](https://es.wikipedia.org/wiki/LaTeX)

LaTeX ha sido valorado como opción frente a OpenOffice.

### GitStats
GitStats es un generador de estadísticas para repositorios Git. Revisa el repositorio y genera estadísticas de su historial en formato HTML. [14](http://gitstats.sourceforge.net/)

GitStats ha sido valorado como opción para realizar el TFG en vez de utilizar Activiti-Api.

### Vaadin
Vaadin es una plataforma que permite el desarrollo de aplicaciones web mediante el uso de componentes web y un framework para aplicaciones Java. Permite la implementación de HTML5 utilizando el lenguaje Java. [15](https://es.wikipedia.org/wiki/Vaadin)

Vaadin ha sido valorado como opción para realizar el TFG en formato web.