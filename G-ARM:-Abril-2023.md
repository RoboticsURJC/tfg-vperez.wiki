### Montando la estructura rotativa
La estructura consta de 4 piezas. Los laterales, la base y el espaciador. Todo el conjunto fijado por varillas roscadas trasversales que hacen que quede a escuadra y sólido.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/0991ad29e7c6c53518a9df72e867bfd250dbc391/img/Chasis.gif)  
  

### Montando la base rotatoria
Lo siguiente que hice fue montar la base rotatoria para ver como quedaría. Después tuve que desmontarla para introducir la correa y la polea ya que una vez montado no se puede. Pero así es como quedaría:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/a1d95d3ecb5788027af338fd75e3b1248655b29b/img/BaseRotando.gif)  
  
Debe de rotar libremente pero no tener "backlash". 

### Motores y poleas
Lo siguiente fue montar la correa de abajo y los 3 motores en su sitio. El motor de abajo usa 3 arandelas para repartir la presión sobre más superficie pero no utiliza el sistema de los otros ejes ya que colisionaría con el final de carrera. Hace su función prácticamente igual de bien.  

### Probando el mecanismo RR "a mano"
Tras montarlo, quiero probar como se mueve y los límites físicos del brazo.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/832245745877c8b831b911045525367a8de4ac87/img/ProbandoAManoRR.gif)  

Se comporta como en el diseño alámbrico y como en el primer prototipo y parece sólido y nada flexible.  

### Primer eje móvil
El primer eje que monté fue la base rotatoria. Poco después tuve que desmontarla para poder montar el resto pero grabé un video de como se movía:  
 [Youtube Video](https://youtu.be/vpxIVVndxVY)  
Me sirvió para tantear el par de la articulación, intentando frenarla con la mano. Además de probar velocidades y aceleraciones.

### Probando el robot con los 3-DOF instalados
[Youtube Video](https://youtu.be/e8KNNEkAzV8)  
  
### Probando el robot levantando la carga máxima estimada (300g)
[Youtube Video](https://youtu.be/q6vEeio0BtU)  
  
El robot ha superado el objetivo de 300g de payload en su posición más extendida lo que me ha sorprendido. Los motores están funcionando por debajo de su corriente nominal por lo que apenas se calientan. Se podría aumentar todavía el par aumentando la potencia del motor hasta lo que indica el fabricante, pero por el momento es suficiente. La limitación está más en la estructura del robot que en la fuerza del mismo.
  
Además se puede ver como el robot es capaz de levantar más de 300g sin volcar, ya que tiene la mayoría de su peso en la base. Esto hace al robot más práctico ya que con unas patitas de goma puede usarse como un robot de escritorio y moverse fácilmente de una mesa de un estudiante a otra.  

### Posición de reposo 
La posición que debe tomar un brazo robótico una vez se apaga para evitar desplomarse se conoce como "posición de descanso" o "posición de reposo". Esta posición generalmente se encuentra en un punto donde el brazo está equilibrado y estable, lo que ayuda a prevenir que se caiga o se dañe debido a la gravedad o la falta de energía.  
  
Para que se vea la importancia de adaptar esta posición al cortar la energía al robot, he grabado el siguiente vídeo:  
  
[Youtube Video](https://youtu.be/OZmrKWzgRHo)  
  
Es importante diseñar el robot de tal manera que tenga una posición de reposo, y no tratar de encontrarla una vez construido. Es algo que hay que pensar antes de construirlo. En este caso se repliega hacia dentro y mantiene el centro de gravedad encima del eje de rotación o ligeramente desviado hacia dentro del robot. La propia retención de los imanes del motor paso a paso, multiplicada por la reducción de 5 de la polea, hace que se mantenga en esa posición de descanso incluso con cierta carga en el end-effector.

### Problema con el homing
El "homing" es el proceso de establecer las coordenadas de referencia para la máquina. En GRBL, el "homing" se refiere a un procedimiento automatizado que lleva la máquina a un punto de origen conocido, lo que permite una mayor precisión en los movimientos posteriores.  
En GRBL, el homing mueve el eje Z en Z+ (Z-, si así se configura) hasta chocar con el final de carrera. Posteriormente, mueve simultáneamente los ejes X e Y hasta sus respectivos finales de carrera.  
El problema de nuestro robot es que el homing por defecto de grbl es que está pensado para máquinas en el que el movimiento de un eje no afecta a los otros. En este caso, la rotación de la base es independiente pero los otros dos grados de libertad cambian sus ángulos en función del otro joint.  
En este vídeo se aprecia bien.  

Como se ve, existe una condición de carrera. Depende de en que posición arranque puede completarlo bien o no. Necesitamos un homing seguro que pueda llevar cada eje a su límite físico sin colisionar consigo mismo.  

#### Solución:
La solución que se me ha ocurrido, y puede que sea la única sin modificar el firmware de GRBL, es:  
- Llevar al joint 3 a su límite girando únicamente el joint 3.
- Llevar al joint 2 a su límite girando en el mismo sentido el joint 2 y el joint 3.
- Llevar al joint 1 a su límite girando únicamente el joint 1.
De esta manera, gracias al paso 2, ambos ejes giran a la vez conservando el ángulo del link 3 respecto al link 2.  
Así queda una demostración del "homing" custom para este robot:

El "homing" custom se realiza a nivel de abstracción "Robot", por encima de "GrblApi" (lo que habla con GRBL desde el pc).  
Hace uso de mensaje de "status" para conocer el estado de los pines X Y Z. Por eso la configuración que estoy creando para cargar en el firmware de la placa tiene desactivado el "homing" y solo poder usar el custom para evitar dañar el equipo.  

En este video se ve el resultado final:  
[Youtube Video](https://youtu.be/ubFAW46DZf8)  
Es un poco lento pero es lo mejor que se puede conseguir en esta capa del software.

### Probando la herramienta "Electroimán"
Para probar el funcionamiento de la salida pwm de la placa, voy a instalarle la herramienta que tiene un electroimán y a recorrer una serie de puntos con una ciertas velocidades de aproximación. Lo hago mediante Universal Gcode Sender directamente con código G. Esto lo puedo hacer ya que para una configuración de ángulos de las articulaciones solo existe un punto 3D. (3DOF).  Aquí hago uso de los comandos que activan y desactivan esta salida y su pwm.  
Aquí está el vídeo demostración moviendo un tornillo de un sitio a otro:  
[Youtube Video](https://youtu.be/9WUIJ_LhI3Y)  

### Problema: Flexión
Al estar haciendo las pruebas de precisión, me percaté de una cosa. Como las piezas son de plástico, el brazo tiene un "efecto muelle". Si le aplicas una fuerza se dobla, y al dejar de aplicársela, vuelve a su posición normal.  
En este vídeo muestro el efecto:  
[Youtube Video](https://youtu.be/vZheh9iE04E) 

Esto ya nos va a dar una cierta incertidumbre a la hora de situar la punta en un cierto punto. Dependiendo del peso que esté cargando y demás factores.  En el vídeo se aprecia que la flexión es de +-2mm a una distancia de 30cm de la base. Cuánto más alejado esté mayor será el error.  

#### ¿Qué he aprendido? ¿Cómo se podría mejorar?
He aprendido que aunque una unión sea robusta, las piezas que la componen sufren deformaciones. En el caso de usar metal, por ejemplo aluminio, este efecto sería mucho menor. Aún así, lo que se busca en este proyecto es mantener el precio bajo y, sobre todo, que cualquiera pueda hacerse su brazo si posee una impresora 3D.  
Se podría mejorar usando un rodamiento planar o incrementando la sección de la pieza. Es un poco más caro pero mejoraría mucho este efecto.  

#### Pruebas de repetitividad
Las pruebas de repetitividad constan de una serie de movimientos idénticos que llevan al robot a unas ciertas posiciones en las cuales se evalúa la desviación entre consecutivas repeticiones.  
Aquí podemos ver un vídeo de la prueba:  

He generado la siguiente tabla:  

| Iteración | Medición | 
| --------- | -------- | 
| 1         |    0     |

Varianza:
ErrorMedio:

#### Pruebas de consumo
Es muy importante realizar pruebas de consumo del robot que estemos construyendo, con el fin de conocer cuál debería ser la fuente de alimentación idónea. Además es útil para saber si puede ser montado o no en un robot móvil que utilice baterías y ,saber así, cuánto tiempo puede estar usándose y si la fuente del robot móvil es capaz de suministrar dicha potencia.  
Para ello, se necesita usar un multímetro en modo Amperímetro. Debe colocarse en serie para que la corriente circule a través del multímetro y marque así la corriente real que le llega al robot.  
Para ello, he realizado un vídeo con una demo de como se debe hacer y los resultados y conclusiones de este brazo robot:  
[Youtube Video](https://youtu.be/2MfBabEWZNo) 
En resumidas cuentas, el robot es muy eficiente. Hasta el punto de poderse alimentar con cualquier cargador de portátil o fuentes muy simples de diferentes aparatos que encontramos por casa. Su consumo en movimientos rápidos no llega a 20W por lo que puede ser alimentado por robots móviles o baterías.  
