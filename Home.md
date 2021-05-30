# **Plan de trabajo y análisis de un comedero para animales domésticos, utilizando la metodología RUT.**


**Plan de trabajo:**
En el curso análisis de sistemas del séptimo semestre de ingeniería en sistemas del presente año 2021, de la Universidad Mariano Gálvez de Guatemala, sede Zacapa. Se nos solicitó un proyecto grupal o individual para el reforzamiento del curso y analizar un problema propuesto a criterio propio, la cual se estará elaborando un comedero automático para animales domésticos (gatos, perros), en donde se le programaran instrucciones de vaciar concentrado cada cierto tiempo, utilizando componentes electrónicos. 
Hemos elegido este proyecto investigando y recalcando información para facilitar la alimentación de nuestros animales domésticos, ya que por circunstancias personales e individuales olvidamos muchas cosas entre ellas la alimentación de las mascotas, y para darle solución presentaremos un sistema de alimentación automático que nos garantice que cada 6hrs se activara, se entregara en su etapa final. Este proyecto tiene un plazo de 2 semanas propuestas por el grupo de 2 integrantes para ser entregado al ingeniero que tiene a su cargo el curso antes mencionado.
## 1. Introducción.
Para el desarrollo del sistema automático de alimentación canino o felino se decidió implementar la metodología RUT (Rational Unified Process). Para el desarrollo de este debemos implementar dichas funcionalidades, para ello utilizamos componentes electrónicos:
* Jumper 20cm (macho-macho), (macho-hembra)
* Protoboart 170 puntos
* Modulo reloj tiempo real DS3231
* Arduino uno Rev.3 + Cable USB
* Micro servo DG90 1.60kg torque
* Transformador 9V - 0.6 Amp
* Compilador de Arduino: c++

Nos propusimos implementar el siguiente circuido digital utilizando Arduino implementando las funciones a través de c++.

**### 1.1. Propósitos:** 
El propósito del Plan de Desarrollo del Hardware es proporcionar la información necesaria para manejar y controlar los componentes electrónicos que se utilizaran en el proyecto. En él se describe el enfoque de desarrollo del Hardware.
Los componentes utilizados en el Hardware y su funcionalidad son:
•	Jumper 20cm (macho-macho): conecta el Arduino a la protoboard, y el Arduino al servo motor.
•	Jumper 20cm (macho-hembra): conecta del Arduino a el reloj DS3231, y del reloj al protoboard.
•	Protoboart 170 puntos: alimenta con 5V a ambos módulos.
•	Modulo reloj tiempo real DS3231: controla la hora en la cual el sistema se activara.
•	Arduino uno Rev.3 + Cable USB-AB: es una placa que tiene todos los elementos necesarios para conectar periféricos a las entradas y salidas de un microcontrolador. Es decir, es una placa impresa con los componentes necesarios para que funcione el microcontrolador y su comunicación con un ordenador a través de la comunicación serial.
•	Micro servo DG90 1.60kg torque: el servo motor es el que se encarga de mover la compuerta echa de cartón para que el concentrado sea depositado en el recipiente o comedero.
•	Transformador 9V - 0.6 Amp: alimenta de energía al Arduino y al circuito en sí.
•	Compilador de Arduino: se creará el conjunto de instrucciones mediante el lenguaje de programación c++.
**### 1.2. Alcances: **
El plan para el Hardware describe un plan para el manejo y control del sistema de dicho circuito. Queremos facilitarles a las personas que tienen mascotas en sus hogares, que puedan salir y no preocuparse por la alimentación de los animales pertenecientes a la familia, analizando el caso de qué a muchas personas se nos olvida la alimentación de nuestras mascotas por los que haceres diarios. Hemos llegado a la conclusión que tendremos los alcances esperados para este proyecto que pondremos en práctica.

### **1.3. Resumen:** 
Después de esta introducción, el plan de trabajo está organizado de la siguiente forma:
Vista general del proyecto, en esta sección se describen los propósitos y alcances y objetivos del proyecto, estableciendo las restricciones fechas de entregas y herramientas que se utilizaran en el proyecto.
Organización del proyecto, describe la organización planificada para el grupo de desarrolladores a cargo del funcionamiento del sistema.
Gestión del proceso, explica los costos y planificaciones estimadas, define las fases del proyecto y describimos el seguimiento del mismo.
Referencias, proporciona una vista del proceso de desarrollo de software, incluyendo métodos, herramientas y técnicas que serán utilizadas.

## ### **2. Vista General del Proyecto.**
### **2.1.	propósito, alcance y objetivos.**
Por la información extraídas durante la investigación para realizar nuestro proyecto para la definición y análisis de los procedimientos del hardware del comedero para animales domésticos (gatos y perros).
El proyecto debe proporcionar nuevas propuestas para la implementación de los componentes implicados en el circuito. 
### 2.2.	 Suposiciones y restricciones.
las suposiciones y restricciones del sistema, las dividimos según los requerimientos técnicos propuestos por el grupo del proyecto.
a)	Debe complementarse las implicaciones de los siguientes puntos críticos:
•	Facilitar el manejo a los usuarios del sistema.
•	Sistema seguro: garantizar el funcionamiento correcto para el circuito eléctrico.
b)	Términos legales, la automatización de la gestión interna del registro debe ajustarse a la legislación vigente y considerar la prevención de la nueva legislación.
c)	Información y atención a los usuarios.
Como es natural el listado de suposiciones y restricciones se incrementa durante el proceso del desarrollo del proyecto.

**### 2.3.	Entregables del proyecto.**
A continuación, se indican y describen cada uno de los artefactos que serán generados y utilizados por el proyecto y que constituyen los entregables. Esta lista constituye la configuración de RUP desde la perspectiva de artefactos, y que proponemos para este proyecto. Es preciso destacar que de acuerdo con la filosofía de RUP (y de todo proceso iterativo e incremental), todos los artefactos son objeto de modificaciones a lo largo del proceso de desarrollo, con lo cual, sólo al término del proceso podríamos tener una versión definitiva y completa de cada uno de ellos. Sin embargo, el resultado de cada iteración y los hitos del proyecto están enfocados a conseguir un cierto grado de completitud y estabilidad de los artefactos. Esto será indicado más adelante cuando se presenten los objetivos de cada iteración.
1)	**Plan de desarrollo del hardware.**
El plan de desarrollo del circuito eléctrico que funciona a través de un código fuente.
2)	**Diagrama de casos de uso.**
Es un modelo de las funciones del circuito, vistas desde la perspectiva de los actores externos (personas y mascota).

**3)	Modelo objetos.**
Es un modelo que describe la realización de cada caso de uso del negocio, estableciendo los actores internos, la información que en términos generales manipulan y los flujos de trabajo asociados al caso de uso del negocio.
**4)	Visión. **
Nuestro propósito es facilitarle la alimentación de mascotas, por ello buscamos simplificar esta actividad por medio de sistema o circuito electrónico manejado por un código fuente, queremos garantizar un hardware totalmente funcional para el usuario. 
**5)	Evaluación del plan de trabajo.**
Se estará entregando el circuito en su etapa final, durante el tiempo establecido durante el catedrático del curso de análisis de sistemas, séptimo semestre de ingeniería en sistemas.
## **3.	Organización del proyecto.**
### **3.1.	Participante del proyecto.**
En la participación del presente proyecto contamos con 2 personas involucradas, que tienen a su cargo y responsabilidad la funcionalidad y entrega al catedrático del curso quien solicito a los estudiantes varios proyectos, individuales o grupales.
En el presente documento sobre el análisis respectivo, se estará iniciando en las fechas propuestas en el mismo. Nos proponemos ideas y complicaciones que se puedan dar durante el proceso para ello proponemos soluciones.
Jefes del proyecto: Estudiantes de ingeniería en sistemas, con conocimientos sobre análisis, electrónica analógica, electrónica digital, conocimientos sobre La placa Arduino y conocimientos sobre programación.
Analistas: estudiantes de ingeniería en sistemas, con experiencia amplia y conocimientos de métodos UML y el proceso de desarrollo RUP.
Electrónico: estudiantes de ingeniería en sistemas, con conocimientos y manejo de componentes electrónicos (Arduino)
Programador: conocimientos amplios sobre el lenguaje de programación de c++.
Estas actividades se realizarán en conjunto entre las dos personas pertenecientes al grupo del proyecto.
### **3.2.	Roles y responsabilidades.**
A continuación, se describirán las funciones y responsabilidades de cada uno de los puestos en el equipo de desarrollo durante la fase inicio y elaboración del sistema, de acuerdo con los roles que desempeña en RUP.
## **4.	Gestión del proceso. **
**### 4.1.	 Estimación del proyecto.** 
Transformador 9V - 0.6 Amp: Q55.00
Costo de envió: Q30.00
La estimación del proyecto tiene un total de Q293.00
**### 4.2.	Plan del proyecto.** 
En esta sección presentaremos los calendarios y las organizaciones. 
### **4.3.	Plan de fases.**
El desarrollo del sistema se llevará a cabo de fases con un límite de tiempo establecido ya que contamos con dos semanas.
**### 5.	Referencias. **
•	Analizamos las características y requisitos de nuestro proyecto y tomamos los requerimientos del Método RUT.
•	Arduino es una placa que se utiliza para desarrollar ordenadores.
•	Como analista recomendaría ser preciso a la hora de desarrollar su plan de trabajo y ser totalmente claro con el usuario con los costos. 
•	https://controlautomaticoeducacion.com/arduino/servomotor/ 











 
