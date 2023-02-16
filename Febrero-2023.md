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

Pero... ¿Qué tan potentes deben de ser los motores? ¿Cuál es la mejor manera de hacer una reductora?
Como ya sabemos, dentro de los motores nema 17 existen modelos con mayor y menor torque. Estos, son más largos cuánto mayor torque pueden dar y además consumen más. Una buena de obtener el conjunto "motor + reducción" es conseguir estimar el torque que se va a necesitar para la aplicación.  
Para ello, vamos a calcular el torque que se necesitará en cada joint para poder mantener el payload en su sitio en la configuración del robot que más torque requiere:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/4673498701df7cb8b19ea4d99e3b419ff8b11f34/img/DinamicModel.jpeg)
El robot que vamos a hacer se comporta como un robot RR (Rotación-Rotación).
L1 y L2 son los largos de cada link. T1 y T2 son los torques en las articulaciones que se estarían aplicando. M1 y M2 son las masas de cada link respectivamente. Payload es la carga útil que se quiere levantar usando el brazo. G es la gravedad de la Tierra, o la de Marte, si se desea usar allí ;).

Ahora,  podemos ir dando valores a las variables y obtener T1 y T2. Para realizar pruebas y automatizar el proceso he generado el siguiente [script](https://github.com/RoboticsURJC/tfg-vperez/blob/0df492e856238fe31698c7653cfd02a9db71d993/src/manipulator_design/MaxTorque.py).  
Aquí tenemos los resultados de los torques si: L1=L2=15cm, M1=M2=300g, Payload=300g.

Ahora debemos ver que opciones de motor nema 17 existen y como de grande debe ser la reductora para lograr ese torque.  

Los Nema 17 suelen tener entre 0.2 y 0.7 N.m (los típicos 0.5).  Por lo que si suponemos que usamos uno típico, necesitaríamos una reductora de 1:



Tras investigar en internet y ver la ["competencia"](https://es.aliexpress.com/item/32953685916.html?spm=2114.12010615.8148356.3.9bdc57c8uX9QwN&gatewayAdapt=glo2esp), he descubierto que suelen estar equipados con una reductora de ratio 1:50. Lo que aumenta en 50 la resolución del motor. Esto sería 0.036º grados por paso.¡Sin usar microstepping!

Existen dos formas coherentes de realizar una reducción de este tipo de motores para este tipo de aplicación:
- Usar una serie de poleas GT2 hasta lograr la resolución deseada. O usar una bastante grande.
- Comprar el motor con una reductora planetaria incorporada.
Nótese que se ha descartado el uso de engranajes como forma de reducción debido a que es inevitable el "backlash" (holgura) en este tipo de sistemas DIY. Una holgura en un sistema que necesita de mucha resolución, es inadmisible. Para esta aplicación se evitará al máximo este problema.

Vamos a evaluar la primera opción: 
- Partimos que la polea que se acopla al motor es del tipo GT2 (como las impresoras 3D) de 20T. Siendo esta la nomenclatura utilizada para referirse al número de dientes de la polea. Por lo que para conseguir una reducción de 1:50 necesitaríamos una polea de 50 veces la primera o concatenar una serie de ellas. En el primer caso serían 1000 dientes! Podemos usar [esta página](https://avtehnik.github.io/gt2-gear-genaretor/) para hacernos a la idea de como de grande sería una polea respecto a la que ya conocemos de 20T. Como vemos es absurdamente grande. Si por ejemplo concatenamos 20 -> 60-20 -> 60-20 -> 60. Estaríamos consiguiendo una reducción de 3 * 3 * 3 = 1:27 y aún así necesitaríamos de otra más para llegar al ratio deseado.  
Aquí se puede ver la comparación de tamaños de una a otra. Se necesitarían 4 de las grandes.  

![](https://github.com/RoboticsURJC/tfg-vperez/blob/a73e4e78150461c4951505edceecafa35e0c3b9e/img/GT2%2020%20to%2060.png)

Se podría usar este método: zero backlash y cumple la especificación. El costo económico sería de unos 11 € el motor + 4 correas de unos 280mm (4 x 1€) + imprimir 3 poleas conjuntas de 60 y 20 dientes (3 x 0.7€) en PLA + al menos 6 rodamientos, 2 por polea (6 € en total) = aprox 23€ por actuador.

**Pros:** precio, zero backlash.
**Contras:** aumentar la complejidad y tamaño del robot innecesariamente.

Vamos a evaluar la segunda opción:
La segunda opción es la comercial. Comprar ya el conjunto hecho. Aquí no hay mucha ciencia que aplicar. El vendedor te dice el ratio y tu eliges. Como curiosidad no suele haber mucha diferencia entre distintos ratios dentro de un modelo, por lo que suele costar prácticamente lo mismo un ratio 1:3 que un ratio 1:120. En nuestro caso vamos a seguir apostando por el ratio 1:50. El precio aproximado, si se busca bien, es de aprox. 26 € (envío + motor + reductor).

**Pros** no es excesivamente caro, muy compacto, fácil de acoplar y montar para alguien que está aprendiendo, full-metal.
**Contras** usar engranajes planetarios y si la calidad es mala puede tener un ligero backlash.

En mi opinión, la segunda opción es mucho mejor a la larga y la diferencia en precio es ínfima. Para mí es un claro vencedor pese a lo que parecía en un principio.
Se puede buscar este tipo de motores en páginas chinas, estilo Aliexpress y encontrarse rondando los 30€. En Amazon y similares te venden el mismo producto más caro (unos 45€) pero con un servicio al cliente y tiempo de entrega muy bueno. En mi opinión, si hay tiempo, Aliexpress.  

![](https://github.com/RoboticsURJC/tfg-vperez/blob/b97474c522ea3bc7d8306e0939de73dc9c39c3d0/img/Motor%20precio.png)  

De este tipo se necesitarían al menos 2 idénticos. Para el grado de libertad de la rotación se podría usar una reducción diferente.

Además se le debe de añadir el precio de los cables que conectan los 3 motores con el shield. En nuestro caso, usamos motores bipolares por lo que utilizan 4 cables. Pero el conector del motor es de 6. 2 de ellos no se utilizan. En el shield elegido (más adelante se hablará de él) tiene un conector de 4 cables. El tipo de conector que encaja en el motor es: XH2.54 de 6 pines macho. El tipo de conector que encaja en la placa es: XH2.54 de 4 pines macho. Aún así dependiendo de la placa puede usar un conector hembra Du-Pont. Eso depende del shield.  
Los cables requeridos no tienen que ser muy largos, con 50cm puede valer. El precio de los 3 cables rondará los 4€.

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
Como hemos dicho anteriormente, es necesario alimentar al manipulador con al menos 12-24v y 6A. Para esto, debemos conseguir una fuente de alimentación que pueda dar esa potencia. Aquí hay tantas opciones como marcas. Una mala fuente puede echar a perder toda la electrónica y añadir ruido eléctrico al sistema haciendo que los motores hagan más ruido molesto de lo normal.  
Los motores elegidos, dicen consumir 1.3A (Suelen rondar los 1.7A) por lo que es poco. Juega a nuestra favor a la hora de elegir la fuente. En este caso, 
el mínimo sería de 3.9A. Pero lo correcto sería elegir una de 5A para dejar margen y evitar forzar una fuente de alimentación china.

Si suponemos que alimentamos el conjunto a 24v, necesitamos una fuente de 24v 120w de salida. Aún así no todos los motores se moverán a la par y el consumo real será menor. Pero estas fuentes, si son chinas no dan realmente lo que anuncian. Un poco más de potencia no hace mal. El motor tomará solo la que necesita y la fuente no estará al 100% continuamente. 
También será objeto de este proyecto, evaluar el consumo real en el prototipo para encontrar el harware idóneo para esta aplicación. En este caso se ha comprado una fuente de 150w (muy sobrado de potencia) ya que el precio era céntimos mayor a una de 120w y la puedo utilizar para otros proyectos que voy realizando. El costo ha sido de 15€ envío incluido.

Podemos encontrar una así por 15€ en páginas chinas. Si se puede invertir más en una de calidad, es recomendable hacerlo. Para motores alimentados a 12v se pueden usar viejas fuentes de PC que entregan 6A.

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

## Comenzando con el diseño CAD real
Tras probar el funcionamiento y encontrar las fortalezas/debilidades, me dispongo a tratar de diseñar, poco a poco, el modelo real en base a lo anterior.  
Para diseñarlo y hacer cambios rápidos, uso el software Fusion 360. NO es software libre pero existe una versión gratuita que me permite realizar todo esto sin limitaciones, además de verse visualmente mucho mejor. Aún así, el diseño final será realizado en FreeCAD puesto que el propósito es crear un proyecto con alma libre.  
Lo primero que he realizado es diseñar el motor en 3D en base a las medidas que la página me ha proporcionado. Cuando llegue el motor se medirá manualmente por si las moscas. Tras esto, he dispuesto ambos en la posición que quiero que tomen y les he diseñado un soporte para sujetarlos a la base.  
Los motores son bastante pesados y todo el peso de la estructura recae sobre ellos, por lo que es conveniente hacer un soporte así de robusto. Además considerando que trabajamos con plástico y no metal.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/30ddf7eb628a59b4d6c945741f8d83d9cd9cb6e4/img/soporte_real_modelo.png)  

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

 




