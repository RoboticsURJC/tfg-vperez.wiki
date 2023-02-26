## Un cambio de rumbo
Después de haber dedicado una gran cantidad de horas al planificador Ackermann y no lograr los resultados esperados. He decidido cambiar el rumbo de mi proyecto de fin de grado. He decidido hacer algo más enfocado a la electrónica y los automatismos. Creo que es más importante saber rectificar y desarrollarme en algo que realmente me llena. "El tiempo dedicado no es tiempo perdido, si algo he aprendido". Y del planificador he aprendido bastante. 
## La nueva idea: Un brazo manipulador
Como mencionaba, la nueva idea pretende ser algo más tangible. Quiero enfocar mi proyecto al desarrollo "from scratch"(desde cero) de un brazo robótico simple, barato e integrable con ROS 2 Move It. Un componente hardware y los módulos softwares necesarios para poder manejar objetos en el ecosistema ROS. Además quería darle un enfoque educativo al puro estilo "for dummies", realizando incluso un manual para que cualquiera pueda desarrollar un robot real e implementarlo en ROS y no morir en el intento.
## ¿Qué debe aportar este proyecto?
Debe aportar una solución sencilla, barata y abierta para todo aquel que quiera introducir manipulación a sus proyectos de ROS en el ámbito educativo. Una herramienta barata pero funcional para enseñar Move It en las universidades y centros de enseñanza. Además de una guía para todo aquel que se atreva a diseñar su propio brazo robótico y quiera saber que pasos seguir para poderlo manejar desde el ecosistema ROS.

## Anatomía del manipulador
El manipulador tiene que poder situar su "end-effector" (terminación del brazo) en cualquier punto dentro de su espacio de trabajo (zonas las cuales puede alcanzar el end-effector en función de la geometría del robot). Para realizar esto bastaría con un robot con 3 grados de libertad. Pero con 3 DOF no podemos garantizar con que orientación llegamos al punto XYZ. 
Los robot industriales suelen tener 5 o 6 DOF para poder rotar objetos y tener mejor maniobrabilidad. 
En nuestro caso queremos un robot educativo y este debe de ser lo más sencillo de utilizar posible. Además debe de ser lo más asequible posible. Menos DOF implica menos motores, rodamientos, menos peso y por tanto motores más pequeños y baratos.
Es por esto que he decidido realizar un robot con 3 DOF.
### Actuadores
Estos son, los motores que moverán los joints (articulaciones) del robot. En este tipo de robots se suelen usar servos. Pero no servos convencionales de electronica básica, sino motores paso a paso grandes con realimentación. Para este proyecto he decidido usar motores Nema 17 sin realimentación ya que no necesitamos un alto grado de exactitud. Aún así estos motores al ir por pasos son muy precisos y si no forzamos con demasiada carga al robot no deberíamos perder ningún paso y el robot debería ser muy preciso.
Los motores Nema se pueden clasificar en función de su escala y de su par dentro de cada escala.
Nema 8, Nema 14, Nema 17, Nema 23, Nema 34 etc. Y dentro de cada escala tener más o menos par en función de lo largo que sea el motor.
Como iba diciendo, se usarán Nema 17 puesto que son de una escala ideal para el robot que se piensa construir. Como curiosidad, este es el tamaño de motor paso a paso usado en las impresoras 3D de uso personal.
Estos motores tienen una resolución de 1.8º, aún así puede ser insuficiente para tareas muy finas. Es por esto que se precisará de un conjunto reductor que dote de más resolución a cada joint y de un par mayor. Más adelante se evaluarán las distintas formas de trasformar la potencia del motor para obtener más par y menos velocidad.
### Electrónica
Al usar motores paso a paso, necesitamos de una electrónica un poco más compleja que genere las señales que mueven estos motores. El nombre que se le da a estos módulos es "driver paso a paso". Se requiere un driver por cada motor utilizado. En nuestro caso serían 3. Estos drivers son componentes hardware con una serie de entradas digitales por las cuales un microcontrolador indica el sentido y el número de pasos que se quiere mover dicho motor. Existen placas (open hardware también) que permiten montar los drivers directamente junto con el microcontrolador, todo en la misma placa. Además incorporan entradas para finales de carrera y otro tipo de sensores/actuadores. Son conocidos como "CNC shields" o "Stepper shields" ya que son usadas para controlar los ejes de las máquinas CNC. Para nuestra aplicación nos vienen perfecto. Estas placas suelen tener comunicación con el PC mediante USB puerto serie.
En cuanto a la alimentación del conjunto, se debe de elegir una fuente de alimentación en función del voltaje que admite la cnc-shield y del voltaje que se desea aplicar a los motores. Generalmente estos motores suelen alimentarse entre 12 y 24v y tienen un consumo elevado (Hasta 2 amperios por motor). Es por esto que se requiere usar fuentes de alimentación potentes. Por ejemplo, para nuestra aplicación sería ideal una fuente de alimentación de 24v que pueda dar de forma continua 7A, 6 entre los 3 motores y un pequeño margen. Se considera que la parte lógica (microcontrolador) apenas consume nada ya que suele recibir la alimentación por el puerto USB del ordenador.

### Software del microcontrolador
Para controlar los actuadores se pretende hacer uso de un controlador para CNC de código abierto, como por ejemplo GRBL. Se deberá adaptar para poder cumplir con la geometría del robot. Están pensados para controlar máquinas de joints de desplazamiento lineal. Haciendo uso de esto, podemos comandarle órdenes de movimiento usando el código G o G-CODE en inglés, y el controlador GRBL orquestaría los actuadores. Las órdenes de GRBL se pueden introducir en una tarjeta SD o ,lo que se desea implementar, vía comunicación serial.

### Geometría
La geometría del manipulador es la distribución de los joints y movimientos posibles que definen el comportamiento en el espacio de trabajo.
En este caso, se desea un robot basado en dos paralelepípedos que mantiene el end-effector siempre paralelo al suelo. Aquí se puede ver una animación generada por Juan Gonzalez-Gómez (Obijuan) del modelo alámbrico de un robot de este estilo. (Comúnmente usado en robots de paletizado industrial).  
Aquí se ven 2 DOF. El tercero sería la rotación de la base del robot.

**![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-05.gif)**  
Fuente: [Estructuras mecánicas II](https://github.com/myTeachingURJC/Mecatronica/wiki/S3:-Estructuras-mec%C3%A1nicas-(II))  

Esta geometría es muy interesante para nuestro propósito, ya que permite mantener los motores (trozos de hierro bastante pesados) en la base del robot, lo que libera de mucha carga en el brazo e inercias que jugarían en contra de la fuerza que aplican los motores. Por esto se utilizan en paletizado, se consigue mucha velocidad con ellos y tienen bastante fuerza ya que no tienen que cargar con partes pesadas del propio robot.

### Sensores
Los robots manipuladores convencionales, no suelen incorporar apenas sensores. Están pensados como máquinas para realizar tareas repetitivas en entornos controlados. Últimamente, se están poniendo de moda los co-bots, robots colaborativos. Estos incorporan sensores para sentir colisiones y la intervención humana. En nuestro caso, partimos de harware low-cost, pero alguno de los drivers paso a paso del mercado, tienen la capacidad de detectar colisiones por medio de la monitorización de la corriente demandada por el motor. En nuestro caso, vamos a usar unos drivers económicos con esta función para darle un toque perceptivo al brazo. Aún así, esto es la base de un manipulador. Si se desea se le podría añadir cámaras, sensores de tacto, sensores para analizar el color de una pieza, inductivos para conocer si son metálicos etc. Recordemos que al fin y al cabo el microcontrolador usado está basado en un ESP32 y tiene compatibilidad completa con el IDE de Arduino.

## Eligiendo componentes hardware
En esta sección se investigará para evaluar el coste-beneficio de los componentes que constituirán el manipulador. Se propondrán una serie de componentes y se establecerá cuales de ellos en conjunto cumplen de la forma más eficiente todos los compromisos.

### Motores
En función de la geometría establecida surgen una serie de compromisos. Resolución, payload (carga útil que puede mover en el end-effector), precio, velocidad, complejidad del mecanismo/montaje.

Como hemos dicho anteriormente, se pretende usar motores paso a paso del tipo Nema 17. Estos motores tienen una resolución de 1.8º, es decir que tienen 200 pasos por vuelta. Esto es si en la configuración del driver se establece como "paso completo"(El rotor del motor permanece en un polo Norte o en un polo Sur en cada estado de reposo). Pero el driver utilizado puede funcionar con "microstepping", esto es, utilizar una corriente diferente en las bobinas Norte y Sur, pudiendo establecer el rotor en una posición intermedia entre ambos estados aumentando mucho la resolución y reduciendo el ruido. Pero perdemos un poco de par y si exigimos demasiado al motor podemos perder algún paso (en estos sistemas de bucle abierto es un problema). 

El manipulador necesita de 2 DOF con el mismo tipo de motor. (Los grados de libertad que no corresponden con la rotación de la base). Estos tienen que mover angularmente el paralelepípedo en una diferencia angular pequeña, por lo que se va a usar una parte pequeña del rango del motor y por tanto vamos a perder resolución. Es por eso que se busca un motor con algún tipo de reductora.

Pero... ¿Qué tan potentes deben de ser los motores?
Como ya sabemos, dentro de los motores nema 17 existen modelos con mayor y menor torque. Estos, son más largos cuánto mayor torque pueden dar y además consumen más. Una buena de obtener el conjunto "motor + reducción" es conseguir estimar el torque que se va a necesitar para la aplicación.  
Para ello, vamos a calcular el torque que se necesitará en cada joint para poder mantener el payload en su sitio en la configuración del robot que más torque requiere:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/4673498701df7cb8b19ea4d99e3b419ff8b11f34/img/DinamicModel.jpeg)
El robot que vamos a hacer se comporta como un robot RR (Rotación-Rotación).
L1 y L2 son los largos de cada link. T1 y T2 son los torques en las articulaciones que se estarían aplicando. M1 y M2 son las masas de cada link respectivamente. Payload es la carga útil que se quiere levantar usando el brazo. G es la gravedad de la Tierra, o la de Marte, si se desea usar allí ;).

Ahora,  podemos ir dando valores a las variables y obtener T1 y T2. Para realizar pruebas y automatizar el proceso he generado el siguiente [script](https://github.com/RoboticsURJC/tfg-vperez/blob/0df492e856238fe31698c7653cfd02a9db71d993/src/manipulator_design/MaxTorque.py).  
Aquí tenemos los resultados de los torques si: L1=L2=15cm, M1=M2=300g, Payload=300g.

Ahora debemos ver que opciones de motor nema 17 existen y como de grande debe ser la reductora para lograr ese torque.  

Los Nema 17 suelen tener entre 0.2 y 0.7 N.m (los típicos 0.5).  Por lo que si suponemos que usamos uno típico, necesitaríamos mínimo, una reductora de 1:3.4 .  

¿Cuál es la mejor manera de hacer una reductora?
Consideramos como mejor, aquella que cumpla lo que queremos por un precio que nos permitimos.  
Compromisos:
- Poco "backlash".
- Poco compleja.
- Solución robusta. Ya que el peso del brazo caerá sobre los dos grados de libertad.
- Precio menor a 30€ por DOF.
- Resolución de al menos 0.5º por paso completo.

**Opción 1:**   
Hacer uso de una reductora comercial. Utilizan engranajes planetarios en serie para conseguir el ratio deseado.
![](https://github.com/RoboticsURJC/tfg-vperez/blob/b97474c522ea3bc7d8306e0939de73dc9c39c3d0/img/Motor%20precio.png)  

Pros:  
- Cero complejidad.  
- Tiene un eje de 8MM (bastante ancho) con rodamientos, que supone un buen soporte para el link.  
- Tiene la reducción que queramos en un tamaño muy compacto.  
Contras:  
- Tiene "backlash". Dependerá del número de etapas y el ratio. Cuanto mayor es, más engranajes en serie lleva y más holgura tendrá. El fabricante te suele especificar este valor. En torno a 2º de juego en un motor económico de ratio 1:5 (26€). Menos de 1º en motores de 40€.  
- Suelen ser caros si se busca un poco de precisión.    
Precio estimado por DOF:  
26-40€  
 
**Opción 2:**  
Usar poleas GT2. Se imprimen poleas GT2 que formarán parte del chásis del robot y se unen entre sí con correas (las típicas de una impresora 3D).  

Pros:  
- Zero backlash  
- Permite usar cualquier motor nema 17 que entregue el torque necesario.
- Es económico ya que la polea se imprime en 3D y solo habría que comprar la polea que se acopla al motor (debe ser de metal) y la correa. (Unos 3€ en total.)
Contras:  
- Usar más de un conjunto de poleas es aparatoso e ineficiente.
- Aumenta la complejidad del conjunto.
- El motor tendrá que funcionar a velocidades más lentas -> Más consumo -> Más calor en el motor.
Precio estimado por DOF:  
(Motor: 17€ + Correa: 1.5€ + Polea motor: 1.5€ + Rodamientos: 4€) = 24€  

Decisión:
Se ha decidido la segunda opción. Esto se ha hecho así por el tema del backlash. En este tipo de robots que tienen que moverse en un rango de grados muy pequeño, una holgura de tantos grados supone una incertidumbre muy grande en la posición del end-effector, reduciendo mucho su exactitud.  
Además no es tan fácil para cualquiera acceder a estos motores, ya que son más difíciles de encontrar. 
Para conseguir las características dinámicas anteriores, se pretende usar motores nema 17 de 0.64 N.m y una reducción de poleas GT2 de 20T-80T (1:4).

Algunos motores incluyen los cables necesarios que van desde el driver, hasta el motor. Si no, se deberían comprar. Valen en torno a 4€. Pero para este tipo de robot se necesitan los más cortos posibles ( menor de 25cm), que son baratos.  
### Electrónica 

#### Lógica
La lógica del manipulador queda a cargo del shield que nosotros deseemos. Hay dos opciones comúnmente usadas: 
- Shield super barato basado en Arduino Uno (clon).  

![](https://github.com/RoboticsURJC/tfg-vperez/blob/8526460937cd91df923312be848f9c7f3be5f14f/img/CNCShield.png)  
 
- Shield MKS un poco más costoso basado en ESP con wifi y demás florituras. La wiki de [Maker Base DLC32](https://github.com/makerbase-mks/MKS-DLC32)     
  

![](https://github.com/RoboticsURJC/tfg-vperez/blob/8526460937cd91df923312be848f9c7f3be5f14f/img/MKS.png)   

Ambas son open-hardware y el precio es menor a 18€. Existen otras opciones pero para el propósito estas son las más adecuadas. (Número de ejes, salidas, firmware etc.)   
Ambas dan una buena solución al problema. Lo que dependerá realmente será de los drivers. Aún así la MKS tiene una MCU de 32bits vs los 8bits del Arduino, por lo que en la teoría tiene mayor capacidad de cómputo y resolución. En la práctica no se aprecia tanto. Usaremos la segunda opción de momento. Si se desea recortar el precio al máximo se puede usar la primera.  

#### Drivers paso a paso
La parte importante de la electrónica. Lo que se encarga de oscilar las señales de potencia que se envían a cada motor.   
Un driver de baja calidad añade vibración al motor, ruido y se calienta demasiado. Un driver bueno es más costoso pero más preciso.  
Como vamos a usar motores de pequeño tamaño, no vamos a necesitar de un driver tan grande como un TB6600. Además el shield nos permite conectar unos drivers que siguen un estándar de pines y se suelen montar en este tipo de placas.  
Los más famosos son:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/0cb46c4e2b560a1cb2508e2c3df7f1a962bd3090/img/drievrs.png)  
Los precios, correspondientemente son: 1€, 2€, 2.8€, 2.8€, 3.4€  
Precios por los 3 que se necesitan: 3€, 6€, 8.4€, 8.4€, 10.2€  
Aquí se puede elegir lo más barato: A4988 pero es un driver ruidoso y no muy preciso. Pero cumple su cometido.  
En sí se diferencian por la corriente que soportan y por las tecnologías que le añaden más control sobre el motor (sensor de temperatura del driver, comunicación UART, control de consumo para calcular límites de los joints...)  
En este proyecto se busca optimizar el robot para que sea funcional y barato. Por ello he comprado ambos drivers, A4988 y el más completo, TMC2209. 3€ vs 10€. Se probarán ambos para comparar en la práctica si merece la pena pagar 7 euros más. Todo suma y si queremos que sea asequible para todo el mundo debemos recortar al máximo.

#### Alimentación

Como hemos dicho anteriormente, es necesario alimentar al manipulador con al menos 12-24v. Aquí hay tantas opciones como marcas. Una mala fuente puede echar a perder toda la electrónica y añadir ruido eléctrico al sistema haciendo que los motores hagan más ruido molesto de lo normal.  

La alimentación de estos motores es un tema peliagudo, por eso voy a tratar de explicar de la mejor manera que pueda los conceptos básicos de su alimentación.  

Estos motores, funcionan con imanes y bobinas. Polarizando estas de una forma concreta, se consigue el movimiento.  
El fabricante los denota con una intensidad (1.3, 1.5, 1.7, 2 A). Esta es la intensidad máxima que puede circular por la bobina sin que esta se dañe.  Además, el fabricante nos da la resistencia de la misma por lo que podemos calcular el voltaje necesario y la potencia consumida en el motor.  
La bobina suele ser de 1.5 ohm, entonces por la ley de ohm, tendrá una tensión nominal de 3v para un motor de 2A.  
¿Esto quiere decir que deba ser alimentado a 3v?  
NO!. Esto está calculado para una bobina estacionaria y el motor parado en una posición, continuamente excitando dicha bobina. En una aplicación normal el motor se mueve y por tanto la intensidad cambiará. El voltaje dependerá de la velocidad del motor. Al ir más rápido necesitará mayor voltaje para conseguir dicha intensidad rápido y no perder torque en el motor. El truco aquí se encuentra en el driver. Estos drivers están pensados para limitar la **potencia** que se le entrega al motor para evitar que se queme. Por lo que se pueden alimentar a voltajes entre 12 y 24v, que si están bien configurados le entrega al motor solamente la potencia configurada. Si no tuviese esta limitación el driver, a 12v circularía una corriente enorme por la bobina que la dañaría al instante.  
Además, como dato a tener en cuenta, se suele tomar como corriente del motor para hacer los cálculos, el 80% de la máxima. Esto se hace para mantener el motor lejos del máximo y hacer que se sobrecaliente menos. (Sobre todo en aplicaciones como estas, que requiere tener el motor bloqueado cuando no se mueve el brazo para evitar que se caiga).

Entonces, ¿Qué fuente hace falta?  
Pues dependerá de la potencia consumida por los 3 DOF, de la consumida en la placa y la disipada por ineficiencias en el driver. Además de un margen del 30% de seguridad. 
Un motor nema 17 de 2A, limitado a 1.6A y con una resistencia de fase de 2 ohm consume 5.12W (I*I*R) estando parado. Es complejo cuanto consumirá estando en movimiento. Esto se calculará en la práctica para conocer el consumo real. 
Mi impresora 3D usa una fuente de 24v 350W. Alimenta 4 motores Nema 17 medianos, una cama caliente y el hot-end. Según internet: "Las camas calientes 20x20 suelen tener un consumo de unos 90-100W aproximadamente". En el caso del hot-end: "su potencia suele ser de entre 30W y 50W, siendo los de 40W lo más comunes". Además, "Por ejemplo, normalmente puede esperar que la cama alcance hasta 260 vatios mientras se calienta".

Es decir cuando la impresora se esta calentando: 310W de consumo. Mientras que funciona, el consumo de los elementos calientes bajan hasta los 140W. 
Por lo que aproximadamente utilizaría 170W para los motores, dejando 40W de margen a la fuente.
En el caso de este proyecto se hará uso de una fuente de 24v 150W que tengo por casa. Ya comprobaremos si es suficiente o no. Veremos si está dando siempre su máximo (nada recomendable) o va sobrada para esta aplicación. Como referencia, realicé una CNC que usa este tipo de motores y se usó una fuente 120w de PC con buenos resultados. 

### Resto de componentes 
El resto de componentes son rodamientos, tornillos, tuercas, plástico de impresión 3D, alguna correa dentada, etc. Según se diseñe y se avance con el proyecto se irán demandando más componentes.  

## Diseño alámbrico del manipulador
Ya se ha mostrado anteriormente el movimiento del sistema que utiliza un brazo con esta geometría tan particular. No solo existe una única forma. Es un concepto que se puede adaptar a la aplicación que queramos, diferentes tamaños de cada parte del brazo, giro angular máximo ...  
Por esto, tenemos que conocer el tamaño que le queremos dar al conjunto, o al menos, conocer su forma a escala. (Ya se aumentará en función de las necesidades).  
Para hacer pruebas, es muy útil el software de CAD [FreeCad](https://www.freecad.org/). Nos permite en el apartado de "Boceto" crear un diseño y aprovechar los grados de libertad para mover el sistema y ver como se comporta. Todo esto sin tener que hacer ninguna pieza todavía.  

Para entender el concepto, me he basado en el tutorial de Mecatrónica de Obijuan: [Estructuras mecánicas II](https://github.com/myTeachingURJC/Mecatronica/wiki/S3:-Estructuras-mec%C3%A1nicas-(II))  
Así queda un modelo hecho a mano alzada de esta geometría:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/ff7fe2902e5e6497efaae83aafd65ff1739a0070/img/AprendiendoModeloAlambrico.gif)  
Se pueden ver ambos grados de libertad en la base del robot.  
Ahora que tenemos algo con lo que jugar, podemos llevar al robot a las singularidades (estado en el que las condiciones matemáticas que describen el comportamiento de un robot se vuelven indeterminadas o infinitas) y descubrir los límites del robot. Además jugar con el largo de cada segmento para variar su comportamiento. 
Se puede ver que al robot le cuesta acercar el end-effector debido a una singularidad. Aún así, es bastante solvente.

### Optimizando el diseño alámbrico
Ahora nos vamos a centrar en conseguir un diseño alámbrico que sea capaz de tener la menor cantidad de singularidades y la mayor maniobrabilidad. Para eso toca jugar con los largos de cada paralelepípedo para lograr ajustarlo.
Aquí tenemos el diseño parametrizado. Tenemos las variables que se encuentran abajo a la izquierda.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/c4397f5601f6e68bc4048b672f2aac290583c6a1/img/ParalelepipedoRestricciones.png)  
Tras probar un buen rato he llegado a la conclusión que lo que marca la diferencia es tener el antebrazo igual prácticamente al brazo y tener un ancho de paralelepípedo. Esto último lo hace más aparatoso y feo, pero mucho mas solvente y además al tener más palanca evita que se atasquen los puntos de rotación.
Con una herramienta montada quedaría tal que así (de aquí al final del proyecto puede variar el modelo alámbrico en caso de mejoras):  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/8fae0b57fcaf6a14e7b1cf9cbcb77d5b56b45f8e/img/Robot%20limitsText.png)
Se puede obtener el archivo del modelo alámbrico desde [aquí](https://github.com/RoboticsURJC/tfg-vperez/raw/main/src/manipulator_design/ManipuladorAl%C3%A1mbrico.FCStd)  

## Comenzando con el boceto 3D
Ahora, hay que definir como será la mecánica exacta de nuestro manipulador. Respetando, claro está, el modelo alámbrico. En esta geometría prácticamente todos los joints son pasivos a excepción de los dos brazos que giran individualmente y constituyen ambos grados de libertad.  
He realizado el siguiente boceto a mano con el fin de ubicar en el espacio los diferentes segmentos que constituyen la cadena cinemática.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/fe71ca00efbc4ea4f8cf7718cb72ffb50779e784/img/bocetoManipulador.jpeg)  
Hacer un boceto es muy útil antes de empezar a diseñar. Sirve para organizar las ideas y situar cada pieza en su posición sin que choquen entre ellas. Esto no es un diseño minucioso de lo que será el brazo.  
## Comenzando con las pruebas en 3D
Ahora, se recomienda empezar a diseñar lo que será un prototipo. Consiste en plasmar lo del boceto en objetos reales 3D y ver como se comporta. Debe ser simple, pero representar las características generales que se pretenden conseguir. Es útil para probar los límites reales de las articulaciones, encontrar puntos flacos, saber de antemano las zonas que necesitarán de más grosor de material (conocer como de endeble es), tolerancias etc. Pero la más importante es saber si es funcional y viable, antes de invertir tiempo y dinero en construir el real.  
Para ello, me he basado en el diseño alámbrico que hemos realizado antes, y lo he escalado hasta un punto que me resulte rápido de imprimir y barato.  
Después he seguido el boceto 3D dibujado a mano, y he escogido un ancho de pieza acorde con el tamaño. Para simplificar más la construcción, he usado el propio hilo de PLA como eje de las articulaciones, por lo que los agujeros de los ejes tienen 2mm de diámetro.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/3865b27d14ae0e92997f076bbdb231d2f1a0cc5e/img/manipulador_prototipo.png)

### Imprimiendo el modelo
Para imprimir el modelo, dispuse todas las piezas en la misma tirada de impresión. Como son muy pequeñas apenas tardó 2h y ya tenía todas listas para montar. Usé PLA amarillo para los ejes de las piezas y fundí los extremos con un mechero y el dedo, para evitar que se salgan los "pasadores". Para mi sorpresa, quedó muy resistente y giraba sin resistencia ya que el hilo de PLA es liso.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/3865b27d14ae0e92997f076bbdb231d2f1a0cc5e/img/prototipo_foto2.JPEG)  
Ahora solo quedaba probar el movimiento usando los dos grados de libertad de esta parte del brazo.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/3865b27d14ae0e92997f076bbdb231d2f1a0cc5e/img/manipulador_prototipo.gif)  
  

El funcionamiento es más que correcto. Este modelo a escala me va a venir muy bien a la hora de diseñar el real. Por ejemplo, tuve que añadir dos arandelas finas en el eje del codo, ya que los salientes de los ejes de las articulaciones rozaban entre sí y bloqueaban el movimiento. En el modelo real ya se que debería diseñarlo con un espaciador. Además puedo ver que cuanto más finos son los segmentos del brazo más puedo cerrarlo sin que colisione con sí mismo. En el diseño real intentaré hacerlos finos pero sin sacrificar rigidez. Aún así se perderá un poco de recorrido. Por lo demás, creo que está bastante bien. Siento que tengo que tener cuidado con las holguras de los ejes puesto que si tiene mucha, podría suponer un traqueteo en el brazo.  

## Esto está muy bien, pero... ¿Este tipo de robot será posible implementarlo en el framework Move It? 
Move It tiene un asistente de configuración. Este asistente es una intefaz gráfica que permite paso a paso configurar todos los aspectos del robot (límites, colisiones, colisiones con sí mismo, comportamientos de los joints, etc).  
Intenté probar a hacer uno muy simple, pero me encontré dos problemas. El primero, al añadir un fichero .urdf, el programa no responde (debe de ser un bug, ya he abierto la issue) y el segundo, que admite ficheros .urdf. Para un robot normal esto no debería ser un problema, ya que URDF tiene un esquema de tipo árbol para definir los joints. Esto significa que un hijo solo puede tener un padre. El problema viene cuando se quiere implementar en URDF un robot de cadena cinemática cerrada como el nuestro (pararelogramos). Por definición debe existir un hijo que dependa de dos links padre. Tras investigar por internet, la gente comentaba que no es una limitación de Move It, sino de URDF. Pero, ¿no nos vamos a rendir todavía no?  

### Tratando de solucionar el problema de cinemática cerrada 
Para implementar un robot nuevo en Move It, se necesita partir de un URDF que describa el robot. (Apartado visual, cinemática y máscaras de colisiones).
Pero en robots con paralelogramos, la cosa cambia y mucho, ya que **no están soportados** en move it por la limitación del URDF.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/2603f77fd3536e24c4b61347cfeb2b581e799515/img/closed-open_kinematics.jpg)

Entonces, me dispuse a entender las entrañas del funcionamiento de este tipo de robots para obtener un módulo de IK apto. Es entonces cuando empecé a simplificar el modelo alámbrico y darme cuenta de cosas. En un primer momento, yo tenía pensado crear un robot que sigue un modelo alámbrico concreto y dejar a Move It el trabajo de las cinemáticas. Nada más lejos de la realidad, porque mi idea se vio frustrada por esta limitación.  

#### Empezando con la cinemática directa.
Primero, quise hallar la cinemática directa para poder expresar un punto (x,y) en función de ambos grados de libertad (alpha, theta).  
Para ello, partí del modelo alámbrico simplificado. Simplificado, puesto que eliminé de los cálculos el segundo paralelogramo ya que deducí que su único propósito era mantener el end-effector paralelo al suelo y por tanto de momento podía obviarlo.  
El dibujo y la cinemática resulta así:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/d30819146e00c5303ae1ac3fa599998887f9cfe7/img/direct_kinematics.jpg)  
Aquí, empezó mi primera deducción. El ancho del paralelogramo 1 no afecta en nada en el comportamiento del end-effector.

#### Calculando la cinemática inversa.
Para realizarla, partí de la cinemática inversa y usé Matlab para expresar las ecuaciones en función de alpha y theta.  Para esto usé la symbolic toolbox. Esto también se puede realizar en python mediante sympy. El resultado que me arrojaba era muy largo puesto que se ve que evitaba el uso de raíces cuadradas en la solución y la "simplificación" no era lo que yo me esperaba. Por esto, lo realicé a mano. No se tarda tanto y queda más simplificado desde el punto de vista humano. 
Así queda la cinemática inversa:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/d30819146e00c5303ae1ac3fa599998887f9cfe7/img/invert_kinematics.jpg)

#### Entendiendo el paralelogramo como una cadena cinemática abierta
En este momento, me percaté de que el ángulo de la barra larga es siempre 180 grados menos que theta. Sumado a lo anterior: "ancho del paralelogramo 1 no afecta en nada en el comportamiento del end-effector". Me di cuenta que podía definir el comportamiento como una cadena cinemática abierta tradicional de un robot tipo RR. Esto es una gran ventaja puesto que este tipo de mecánica si la admite URDF y el IK simple que incorpora move it. Todavía queda solucionar el apartado visual, pero esto es un gran avance.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/3939602b1c305c039503790a77a01ec958a8eb1b/img/parallel-to-RR.jpg)  


En cuanto al asistente de configuración, solo queda esperar a que lo solucionen. Intenté reinstalar desde fuentes y desde el binario para Ubuntu 22.04 y ambos fallaban. Está disponible, en principio, para ROS2 Rolling y Galactic, pero Humble es la última versión estable. 

## Empezando con el URDF
Para visualizar el URDF, según lo voy creando, he usado [esta](https://mymodelrobot.appspot.com/) página.  
Así queda un modelo sencillo con el tercer DOF en la base.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/a25e6b36c4d8401216bcdd69f37e7d3bd686485a/img/RR-gif.gif)  

### ¿Como puedo diseñar un modelo y convertirlo a URDF a partir de un diseño CAD?  
Crear un robot a base de esferas, cilindros y cubos no es lo mejor cuando se quiere representar con fidelidad un modelo real. Por lo que me planteo la pregunta de si se puede hacer un diseño en FreeCad o similares y convertirlo a URDF.  
En principio sí. Además hay varias maneras. El formato URDF permite añadir mallas, como por ejemplo STL. Se puede incluir las mallas desde el propio fichero o se puede usar una herramienta que lo convierta directamente. Tras investigar, cada programa de diseño 3D suele tener un plugin creado por la comunidad para exportar a este formato. FreeCAD tiene uno pero está desatendido desde hace mucho tiempo. Es por esto que he elegido usar [Phobos](https://github.com/dfki-ric/phobos). Es más moderno y es para Blender. No hace falta diseñar en Blender, podemos diseñar en FreeCAD e incluirlos en el Blender.  El flujo de trabajo sería: Diseñar pieza en FreeCAD, exportar como .glTF, importar el .glTF en Blender y configurarlo con Phobos. Posteriormente este plugin generaría el URDF.  

### Comenzando el diseño del robot real
Una vez tenemos la base de lo que queremos, debemos de construir a partir de ahí. El diseño real debe de ser simple y eficaz. Al menos el primer robot que hagamos. Con la práctica y la experiencia se harán más compactos, eficientes y duraderos.  
Para empezar a diseñar, vamos a necesitar de un boceto o guía de la que partir. Algo de lo que tirar. Una buena idea es, una vez nos vayan llegando los componentes, situarlos en la mesa y tratarlos de colocar de tal manera que todo cuadre en la realidad. Esto nos ayuda a tener una idea espacial de los componentes.  Por ejemplo, para hacer el diseño de la base rotatoria del robot, coloqué de la siguiente manera los motores. En mi opinión era una manera de colocar el peso lo más abajo posible y usar el mínimo de piezas. No es la manera más compacta del mundo, pero es funcional.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/99db48e6884fbfec2d985e29c23fe87bfc8e19ba/img/bocetoRealBase.jpg)  

Además se deben tener las siguientes consideraciones a la hora de usar una reducción con correas:  
- La correa tiene que estar muy tensa. Es importante que esté muy tensa para evitar que se deslice y pierda la tracción. Hay que tener en cuenta que los dientes son pequeños.  Esto implica que tiene que existir un mecanismo que permita tensarla.
- Las correas se compran en función del perímetro. Debemos diseñarlo de tal manera que exista una correa con una medida típica que nos valga.  
- Si la reducción es muy grande, la correa traccionará sobre menor superficie en la polea pequeña lo que hará que se pueda deslizar. Por esto, se tiene que considerar el uso de algún rodamiento que ajuste la trayectoria de la tangente para proporcionar más agarre a la polea pequeña.
- Al requerir de tensión, la polea pasiva debe de tener un eje con rodamiento, en caso contrario el rozamiento será muy grande y evitará el movimiento correcto del sistema.  

Aquí se muestra la solución que he ideado para solucionar algunos de los problemas mencionados (posteriormente se pondrán rodamientos en la polea grande):  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/99db48e6884fbfec2d985e29c23fe87bfc8e19ba/img/correaTensionExplicacion.jpg)  

Propongo el uso de unos carriles de unos 10mm que permita desplazar la posición del motor en función de la tensión que se le quiera dar a la correa.  
Propongo el uso de dos rodamientos de brida contrapuestos para desviar la correa y otorgar mayor superficie de agarre a la polea pequeña. Este tipo de rodamientos son usados en impresoras 3D en el extremo de la correa que no tiene el motor.  
En cuanto al punto de "Las correas se compran en función del perímetro", he realizado la siguiente medición:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/75c43f1e34130852fd4b314033c3afdba43792e3/img/largocorrea.png)  
A mano, he dibujado el contorno de la correa. Esto me hace una idea del largo adecuado. Por ejemplo, he considerado que el largo correcto sería 250mm. No es muy común encontrar correas de esta medida. Suelen ser o de 200mm o de 280mm. Buscando por Aliexpress se encuentran facilmente correas de 252mm, que nos vienen perfecto. En este proyecto se están usando correas de 6mm de ancho. También existen de 10mm, cuidado.  

Ahora, hay que idear una manera de unir ambas piezas(las piezas a las que atornillamos los motores). Para esto, he usado una plancha gruesa y pretendo unirlo todo mediante tornillos largos pasantes o varillas roscadas.  Además esta base se utiliza para unir el motor que girará la base respecto al suelo.  Esta parte es crítica puesto que tiene que hacer una unión del conjunto bastante firme. Se plantea usar nervios o piezas extra en caso de que la unión sea demasiado débil.  
Así quedaría una primera ejecución de la idea. Se cambiarán cosas según vayan surgiendo los problemas.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/71dda769787f0240b6ab688e648be48ef7318925/img/xyz_explanations_.jpg)  

Ahora, me he puesto a pensar como sería la base que conectaría esto con el suelo. Funcionalmente consta de una polea unida a la parte del robot que irá anclado al suelo. Pero me surgió la pregunta de dónde colocar la placa base. 
![](https://github.com/RoboticsURJC/tfg-vperez/blob/fb29b451fe50a8f08a62f21d2f2d5d3e97358eda/img/dilema_Placa_abajo.png)  
 
Llegué a la conclusión de que la placa base puede ir en los siguientes sitios:  
- Montado en la parte que rota del robot (Junto con el resto de componentes).  
No creo que sea lo mejor puesto que aumenta el peso en la parte alta y hace que el cable de conexión al PC esté moviéndose constantemente según gira el robot. Puede dañar el conector o desenchufarse solo.
- Montado en la parte fija del robot (La unión brazo-suelo).  
Iría debajo de la correa en un soporte para ella. El cable de datos no se giraría, pero los de los motores sí. No creo que sea un problema ya que son lo suficientemente largos para realizar una vuelta y este tipo de cables son más finos por lo que no habría problema a la hora de redirigirlos por donde queramos para evitar que se pillen con el mecanismo.  
- Montado en una carcasa separado del resto del brazo (Junto a la fuente de alimentación por ejemplo).  
Es la opción más sencilla, pero quizás no la más ideal. Lo ideal es que el brazo tenga toda la electrónica a excepción de la alimentación (Es una petaca muy grande). Además que la alimentación puede venir de batería o de la luz, y puede necesitar o no de una fuente de alimentación. En cambio la placa siempre es necesaria.  

Es por esto que he elegido la opción del medio. Creo que aunque le sume altura al robot, interesa tener todo junto en una misma unidad. He realizado un diseño sencillo en el que se puede ver como quedaría la placa en la situación propuesta:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/fb29b451fe50a8f08a62f21d2f2d5d3e97358eda/img/Placa_abajo_concept.png)  

En este [3D preview](https://3dviewer.net/#model=https://github.com/RoboticsURJC/tfg-vperez/blob/main/src/manipulator_design/preview_22_2_23.stl) podemos ver el avance del diseño hasta ahora.
 
### Solucionando el problema con el asistente de Move It  
Hace una semana, describí el problema con el asistente. Básicamente el programa no pasaba de la primera fase (carga del URDF). Abrí una [issue](https://github.com/ros-planning/moveit2/issues/1944) y como veía que no me respondían, escribí a **henningkayser@picknik.ai**. Este es un colaborador importante del proyecto Move it. Encontré su correo en su perfil de Github. Desconozco si lo vio ya que no me respondió, pero al día de escribirle, empezaron a responderme personas a la issue. Al final, un chico ha dado con el problema y me ha comentado que están trabajando en él. Pero para hacerlo funcionar me ha indicado que el URDF tiene que estar dentro de un paquete de ROS2. Hecho esto, ya he conseguido que no me falle el asistente (al menos en la primera fase). Como están trabajando en ello, al final de este proyecto probablemente tengamos el problema parcheado.  

### Empezando con el controlador del manipulador  
Se ha decidido usar [grbl](https://github.com/gnea/grbl) para el control del hardware. La razón es sencilla, grbl es un firmware pensado para dispositivos estilo Arduino, ESP y similares para el control de máquinas CNC con motores paso a paso. Es una solución existente potente y confiable. Además al estar disponible para múltiples placas permite realizar el robot con variedad de placas distintas y abstrae completamente del hardware a las capas superiores (SW que corre en el PC). De tal manera que si algún día se decide cambiar la placa, si esta es compatible con grbl, no habrá que realizar ningún cambio en el sistema. El firmware grbl trabaja bajo el estándar G-CODE. Se trata de el lenguaje más usado en control numérico. Se compone de una serie de instrucciones G que se envían/leen en el firmware del controlador y contienen la información necesaria para definir los movimientos de la máquina.  
Por ejemplo, aquí se muestran los distintos códigos G que soporta grbl 1.1 (la versión actual):  
```
List of Supported G-Codes in Grbl v1.1:
  - Non-Modal Commands: G4, G10L2, G10L20, G28, G30, G28.1, G30.1, G53, G92, G92.1
  - Motion Modes: G0, G1, G2, G3, G38.2, G38.3, G38.4, G38.5, G80
  - Feed Rate Modes: G93, G94
  - Unit Modes: G20, G21
  - Distance Modes: G90, G91
  - Arc IJK Distance Modes: G91.1
  - Plane Select Modes: G17, G18, G19
  - Tool Length Offset Modes: G43.1, G49
  - Cutter Compensation Modes: G40
  - Coordinate System Modes: G54, G55, G56, G57, G58, G59
  - Control Modes: G61
  - Program Flow: M0, M1, M2, M30*
  - Coolant Control: M7*, M8, M9
  - Spindle Control: M3, M4, M5
  - Valid Non-Command Words: F, I, J, K, L, N, P, R, S, T, X, Y, Z
```
Para nuestro proyecto solo usaremos algunos.  
La cuestión aquí es que grbl y similares, están pensados para control de máquinas CNC lineales. Por tanto está enfocado en actuadores lineales y no angulares por lo que hay que realizar una serie de configuraciones para que se comporte como queremos y poder aprovechar el potencial de este firmware para nuestro robot.  

En grbl existe una configuración de la máquina en la que se guardan todos los avances, límites, velocidades, aceleraciones... Esta configuración se guarda en la memoria EEPROM (aunque se apague la máquina, la configuración permanece).  
Para configurar grbl he usado [Universal Gcode Sender](https://github.com/winder/Universal-G-Code-Sender) . Existen muchos programas para mandar G-CODES a grbl, pero este es fácil de usar y muy completo.  

Para ver la configuración actual:  
- Seleccionar el puerto y velocidad (115200 baudios) y dar al botón de conectar. Esto establece la conexión PC-PLACA.  
- Escribir en la caja de texto de abajo, que se llama command, el texto ```$$``` y le damos a enter.  

Debería salir algo así:
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/7993b96b56442f920aa751fa84e930b711952d76/img/grbl_$$.png)

  
Estos son los parámetros de la configuración. Para modificarlos, escribimos ```$número=valor```. Donde número es el número de la variable a modificar y valor el número (generalmente entero) que queremos que se establezca. Si lo hemos introducido bien, la placa nos debe de escribir un "ok".  

De momento queremos poder usar el motor paso a paso angularmente, por tanto nos debemos de centrar en las variables:  
 
- ($100, $101, $102) Pasos por milímetro: Cuántos pasos debe girar el motor para avanzar un mm (en nuestro caso será una medida angular).
- ($110, $111, $112) Feed Rate: Velocidad máxima en unidad/min.
- ($120, $121, $122) Aceleración: Aceleración máxima.
Para ciertas opciones relativas al movimiento, se hace distinción entre los distintos ejes X,Y,Z. En nuestro caso Motor1, Motor2, Motor3. De momento para hacer las pruebas usaremos solo el motor conectado a la clavija X.  

### Conversión y configuración de unidades



### Entendiendo el protocolo con el PC
Me he basado en el hilo [Details about communication with Grbl 1.1](https://github.com/gnea/grbl/issues/822). 
Y en esta página que habla de la [interfaz](https://github.com/gnea/grbl/blob/master/doc/markdown/interface.md) de comunicación.  

Grbl establece una conexión serial full-duplex (se pueden enviar datos en ambas direcciones simultáneamente) con el PC. La comunicación se hace línea a línea, siendo el ```'\n'``` el delimitador. Existen estos tipos de comandos: bloques G-CODE, comandos del sistema y comandos de control "real-time" (pueden ser mandados en cualquier momento).  Los "real-time" suelen ser respondidos cada 25ms. Aún así recomiendan pedir la posición solo 5 veces por segundo.  
Si el comando es correcto, grbl te responde con un ```"ok"```.  

Con UniversalGcodeSender no tenemos la salida de todo lo que nos envía la placa. Como vamos a realizar ingeniería inversa e investigación, necesitamos de un programa tipo monitor serial, para tener una comunicación serial pura. Me he descargado esta [aplicación](https://apps.microsoft.com/store/detail/serial-debug-assistant/9NBLGGH43HDM?hl=es-es&gl=es) . Considero que tiene toda la configuración necesaria y es sencilla de usar. En ubuntu podemos usar _Cutecom_: sudo apt install cutecom   
Como antes, para hablar con la placa debemos de tener esta configuración (el puerto usado dependerá de cual se le asigne a la placa):  
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/a9dc5d59a8104b78ace600877884e53c831248c8/img/SerialDebugAssistant_setup.png)  

Ahora, vamos a conectarnos a la placa MKS-DLC32 que es la usada en este proyecto:  
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/0daefd67d8c70db630b5c90bf064e041304d121b/img/SerialDebugAssistant_start_information.png)  
  
Podemos ver los límites, pines usados y demás configuraciones. Cabe destacar que al ser el modelo basado en el ESP-32, viene con WIFI y este está activado. Puede ser curioso hacer pruebas con esto. Si veo las redes WIFI, ahí aparece **MKS-DLC**.  

Lo que nos interesa de momento es poder enviarle que se mueva un motor las vueltas que queramos y obtener un "feedback" de por dónde va el motor en este momento. Lo primero se realiza mediante comandos de G-CODE y lo segundo mediante el comando "real-time" ```?```.  
Este es el formato de salida del comando para obtener el estado de la máquina:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/9647534084f5d00d9162385e2bf7428c57703e79/img/SerialDebugAssistant_get_state_usage.png)  

### Programando un script que se comunique con grbl
Primero de todo, realicé un programa sencillo en python que, haciendo uso de la librería "Serial", mandase el carácter '?' para obtener los datos de posición. El script en cuestión se puede descargar desde .....TODO.
El objetivo es aprender a mandar bytes por serial y a procesar la salida del comando '?' para extraer sus campos. Con la experimentación, descubrí que el mensaje no siempre era igual. A veces podía ser de la siguientes formas:  
```
<Idle|MPos:83.276,-57.876,0.000|FS:0,20|Pn:Z|WCO:0.000,-65.000,0.000>okok
<Run|MPos:83.272,-57.872,0.000|FS:100,0|Pn:Z|Ov:100,100,100>ok
<Run|MPos:83.260,-57.864,0.000|FS:100,0|Pn:Z>ok
```
Siempre contiene los 3 primeros campos y en ocasiones contiene:  
* Pn: Estado del pin. Indica que pin ha sido "triggeado".  
   * X o Y o Z    Finales de carrera de cada eje
   * P    Cuando se usa un accesorio para calibrar la CNC
   * D o H o R o S    Los pines de puerta, pausa, reinicio suave y inicio de ciclo, respectivamente
   * Se pueden activar varios a la vez. Por ejemplo, Pn:XPH  (Final de carrera X, punta de prueba y pausa)
- WCO: Work coordinates object
- Ov: "Override Values" (TODO)  
  
Para ejecutar el script, he necesitado hacer ```sudo chmod 777 /dev/ttyS0``` para poder abrir el puerto. Por defecto usa este puerto, en caso de que el sistema le asigne otro, tienes que cambiar el puerto en el código y dar permisos al puerto correspondiente. (En mi caso siempre está usando este).
![](https://github.com/RoboticsURJC/tfg-vperez/blob/c14f614ce9b92e84f71adad334caadadaa8bac21/img/testReceiveState.png)  

### Programando un script para mover el motor  
Ahora, vamos a hacer uso de código G para mover el motor tantos grados como queramos. Además vamos a ir obteniendo la posición del motor a 5Hz para ver el proceso.  
El script hace uso de la instrucción ```"G21G91X" + str(angle/360.0) + "F8"```. Siendo G21 indicar que la unidad es mm (en nuestro caso otra pero calculada en función de esto), G91 para movimientos relativos, X es el eje a mover, cuánto moverlo en vueltas y el feed-rate (8 vueltas por min). 

Como vemos parece que funciona bien:  
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/29623765017c6f1cbb0ced46da3dd972a29c9990/img/motorTest_1.gif)  
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/29053957d8f7a69c7009ab20334897b838dec00f/img/motorTest_relativeproblem.png)  
  
Analizamos con el script anterior el estado de la máquina. Vemos que está en 0.5 vueltas = 180º. Todo bien. Pero si ahora ejecutamos el script de movimiento, y le indicamos un ángulo, al ser relativo se le sumará al actual y no se quedará en la posición que queremos. En nuestro robot necesitaremos hacer uso de giros absolutos. Podríamos pensar que poner en vez de G91, G90 (coordenadas absolutas), arreglaría el problema. Pero no es así. Al realizar esto, el motor permanece girando sin cesar y la posición incrementa e incrementa... 

### Problema: Coordenadas absolutas, relativas y "work-objects".  

```MPos``` son las machine positions. Estas son las que obtenemos de "feedback". Inician a 0 cuando la placa se enciende.  
```WPos``` son las work positions.

Por defecto, solo se envían por serial las primeras. No envían ambas porque se puede inferir una de ellas mediante el WCO. Se puede elegir una u otra cambiando la máscara de ```$10```.
Según la wiki de Grbl para desarrolladores:  
```
  If WPos: is given, use MPos = WPos + WCO.
  If MPos: is given, use WPos = MPos - WCO.
```
```WCO``` es el offset del sistema de coordenadas de trabajo. No suele cambiar, por lo que se envía de vez en cuando.

Yo utilizo G21(unidad mm) y G90(posicionamiento absoluto). ¿Quizás deba usar G01 (interpolación lineal, para moverme a ese punto en absolutas)? 
No es eso.  
¿Si le pongo X=1 me llevará al WCO + 1? Pues sí. Bazinga!
¿Interesaría usar WPos en vez de MPos? De momento creo que no. Si más adelante se necesita, se podrá cambiar.  
De momento, configurando WCO a cero puede valer. Para hacer esto, añado la instrucción ```G10L2X0Y0Z0```.  
Para configurar la MPos a cero en internet dicen de mandar: ```G92``` pero en grbl no me ha funcionado. De hecho devuelve un error.  
¿A qué se puede deber?  
Indagando en el internet buscando código de error, me encuentro que necesita XYZ valores.```G92X0Y0Z0``` probemos esto. No da error pero no pone la posición a cero. El cero solo se puede establecer al parecer reiniciando la placa o haciendo un homing. Tiene sentido por seguridad de la CNC pero en nuestro caso es un problema.  
Vamos a ponerlo a prueba:  

![](https://github.com/RoboticsURJC/tfg-vperez/blob/57ba1ae74158adda749407132eefe4cb55293850/img/motorTest_2.gif)  

Funciona, pero... Como vemos en algunos ángulos tiene errores de precisión. Esto es debido a la resolución que se está usando y en las conversiones de vueltas a radianes o a grados. De momento no es un gran problema. Más adelante veremos como solucionarlo.  Además un cierto delay en el feedback. Esto desconozco si es culpa mía o de los 5Hz de refresco. 

Edit: El problema del delay puede ser debido a que cada 200ms se llama a la función de obtener el feedback y solo la procesa en caso de recibir la trama de status. Normalmente la placa envía "ok" y a veces los lee y como ve que no es la trama que busca lo rechaza y no es hasta dentro de 200 ms que lo vuelve a intentar. Hay que cambiar esto para que si no es lo que busca, siga buscando y solo haya 200ms entre tramas status.

### Creando la clase Grbl
Para tener el código más ordenado y reutilizable, voy a crear una clase para abstraer de la comunicación y facilitar el uso de la misma.  
Esta clase se debe encargar de comunicarse con grbl y no debe de entender de ángulos ni de joints.  
Proporciona trasparencia de las comunicaciones a la capa superior.  

El código de esta api se puede descargar aquí: [link](https://github.com/RoboticsURJC/tfg-vperez/blob/26a896f8bf972a8d19c72297b3b382fb46add121/src/grblTests/grblAPI.py) 

Por el momento así queda la API de la clase Grbl:

```
Constructor: Acepta un parámetro opcional que indica el nombre del puerto serial. Por defecto es '/dev/ttyS0'   
  
start(): Se conecta con el puerto elegido e inicia el thread que se encarga de obtener el feedback. Retorna True si todo es correcto o False si algo falla.  
  
stop(): Finaliza el thread de feedback y cierra el puerto serie. No retorna nada.    
  
getXYZ(): Retorna una tupla (x, y, z) con las posiciones de cada eje.    
  
goToXYZ(x, y, z, feedrate): Manda la orden correspondiente para moverse linealmente a ese punto a la velocidad indicada. Es asíncrono.  
  
getStatus(): Retorna el estado actual de la máquina. Puede ser Idle, Run, Undefined etc. (Status de Grbl).    
  
```

Probando la API para grbl que he creado:  
  
[![Watch the video](https://github.com/RoboticsURJC/tfg-vperez/blob/cf5197e63286bf02b4297ffa6f48d9031c3a9e41/img/portada_videoApiConfig.png)](https://youtu.be/4sKaabq0Vrw)  
  
Como vemos, el "delay" ha desaparecido. Ahora solo se ve el "delay" en el motor pero es cosa de la trasmisión de video wifi que he usado para la grabación. En vivo están bastante bien sincronizados. El tiempo máximo es de 200ms ya que la frecuencia de actualización son 5Hz.  
Si nos fijamos bien en el vídeo, después de la primera ejecución, el sistema de coordenadas vuelve a cero por lo que perdemos las coordenadas absolutas. No se a que se puede deber. Ha pasado eso porque la placa se ha reiniciado sola. Puede ser porque la conexión no es muy estable al usar Windows + Máquina virtual. O quizás la fuente que estoy usando (un adaptador de 15v 1.66A de un aparato que tenia por casa) no es capaz de dar estabilidad. O quizás al ser un programa que abre y cierra el puerto constantemente, la placa se reinicia (con el Arduino Uno esto es normal, con un ESP no se). Se harán más pruebas al respecto.  

Ahora, interesaría añadir un fichero de configuración con las configuraciones Grbl. Puede ser cómodo tener una función que carga en la placa la configuración específica de manera automática, en vez de necesitar de un monitor serial y enviar la configuración a mano.  

Podría llamarse ```grblConfig.txt```. Y tener el formato típico de las opciones grbl, para poder leer línea a línea e ir cargando las opciones en el puerto serie. Después habría que comprobar si están bien escritas a partir de la salida que de el firmware: ok o error.  En caso de error, indicar el error. Acto seguido cerrar el puerto serie y retornar False para indicar que ha fallado.  

Para hacer pruebas, me he bajado la configuración actual en ```grblBackupConfig.txt```.  Y he modificado el grblConfig.txt para hacer pruebas. Aquí están los resultados:  
 
[![Watch the video](https://github.com/RoboticsURJC/tfg-vperez/blob/d2c7785c48a74294e99662d04f52197d93ccc67a/img/portada_videoApiConfig.png)]( https://youtu.be/bSUkzmF54-Y)  











  






