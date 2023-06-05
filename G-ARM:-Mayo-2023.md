## Software de alto nivel
A partir de ahora, queda centrarse en el código de alto nivel. Es decir, las capas de abstracción que hay por encima de grbl.
De momento me planteo los siguientes sub-objetivos:
- Probar que la capa de abstracción de grbl para convertir ángulos, realmente calibre el robot al inicio y controle el robot en grados. (todavía no hay cinemática inversa).
- Aprender a usar MoveIt con robots ya existentes para comprender la estructura de este framework.
- Realizar un paquete de configuracion de prueba para un robot super simple hecho con urdf para aprender y comprobar que luego funciona bien.
- Realizar el paquete real con los modelos del robot real.

## Probando que mi API robot funciona
He tenido que hacer cambios en los ángulos zero (posición angular definida cuando el robot está en su posición de calibrado). 
Por lo demás, ha funcionado bien. El proceso de calibración sigue siendo lento e impreciso. Se propone en un futuro modificar el firmware GRBL para realizar el calibrado a bajo nivel, lo que incrementaría notoriamente la precisión. A alto nivel hay demasiado retardo entre la señal y cuando se captura en el programa del ordenador.  

## Empezando con MoveIt!
Lo primero de todo es descargarse un paquete de un robot y hacer pruebas con el. Yo he optado por usar el del tutorial de MoveIt!.
Para obtenerlo solo hace falta seguir los [pasos](https://moveit.picknik.ai/humble/doc/tutorials/getting_started/getting_started.html). (Tarda casi 30 min en compilar, dependiendo del ordenador).  
El robot que voy a usar es un Franka Emika Panda.  
Lanzo la demo con:   
```ros2 launch moveit2_tutorials demo.launch.py rviz_config:=panda_moveit_config_demo_empty.rviz```  

![image](https://github.com/RoboticsURJC/tfg-vperez/assets/56694109/93083437-e9fa-4e11-8ba8-1747b7ccfbb1)

Voy a ir poniendo las curiosidades y preguntas que me han ido surgiendo, así como las respuestas que con las que he dado.

### ¿Qué es _"Motion Planning"_ en RViz?
Es el plugin de MoveIt! para RViz. Ofrece una serie de funcionalidades para poder controlar el robot con una interfaz gráfica sencilla. Además ofrece la posibilidad de usar distintos planificadores. Se tratan de planificadores generalistas, pero MoveIt se comunica con ellos de tal manera que sirven para resolver cinemáticas de robots.

Fuente: [moveit2 doc](https://moveit.picknik.ai/humble/doc/concepts/motion_planning.html)  

### ¿Qué es _"Move Group"_ en MoveIt?
Se trata del nodo ROS central de MoveIt. Todos los componentes del sistema se comunican con el. Recibe la información de los sensores, actuadores, configuraciones, descripciones del robot etc.  
Como resultado, publica en un topic un "Joint Trayectory Action" que será lo que nuestro controlador tiene que entender para poder controlar el robot.

Fuente: [moveit doc](https://moveit.picknik.ai/humble/doc/concepts/move_group.html)

### Aprendiendo a crear el paquete MoveIt para un robot simple
Para realizar esto, voy a usar un robot simple que he encontrado en la [web](https://github.com/NPS-SRL/SPART/blob/master/URDF_models/SC_3DoF.urdf). He tenido que añadirle límites en los joints, para que el asistente lo pueda tomar y he añadido las máscaras de colisión para que pueda usarlas en el asistente más adelante. Además he modificado el tamaño de los links y de la base con el fin de poder ver todo el robot bien en el asistente y para que se asemeje más al mio.  

Así queda en el asistente:
![image](https://github.com/RoboticsURJC/tfg-vperez/assets/56694109/1ba0c380-5d34-44a3-9030-f68ee58c34c8)

#### Configurando por pasos:  
Primero lanzo el asistente con:   
`ros2 launch moveit_setup_assistant setup_assistant.launch.py`  
Después le doy a crear un nuevo paquete y selecciono el .urdf o .xacro a utilizar. (Debe estar alojado en un directorio que sea un paquete de ROS, estar compilado y ser un workspace activo, de lo contrario el programa se cerrará solo y no sabrás porqué).

- _Self collisions_: En este apartado se configuran las colisiones del robot consigo mismo. Esto es importante para que el planificador no trace una ruta a través de ti mismo y acabes rompiendo el robot. Te permite hacer a mano o automáticamente la matrix de colisiones (que links pueden colisionar con otros). 
  1. La _sampling density_ y el porcentaje de colisiones los dejamos como están.
  2. Le damos a _generate collision matrix_ y se generará automáticamente.

- _Virtual joints_: Sirve para configurar una relación de links entre un link externo y la base del robot. Es útil para montarlo sobre una base móvil.
  1. Le ponemos el nombre que queramos.
  2. Elegimos como child el link de la base del robot y como parent ponemos el nombre del que será el link al que se conectará en un futuro.
  3. El joint será de tipo fixed.

- _Planning groups_: Nos permite definir nuestros grupos de articulaciones. El robot del tutorial tiene 3: uno del robot completo, otro del brazo y otro solo del actuador final. En este caso solo tenemos brazo.  
  1. Click en (Add Group) y le damos el nombre que queramos, en mi caso "arm"
  2. Seleccionamos un "_kinematic solver_" cualquiera (yo he elegido el primero). 
  3. Seleccionamos un "_group default planner_" cualquiera (yo he elegido el primero). 
  4. Pulsamos sobre __Add kinematic chain__ y seleccionamos como base link al link de la base y como tip link al end-effector. En nuestro caso debería añadirse todo el brazo.
  5. Luego añadimos todos los links y joints dando a editar sobre links y joints.
  Deberíamos obtener:  
  ![image](https://github.com/RoboticsURJC/tfg-vperez/assets/56694109/15e3f630-f63e-4dd4-bcf5-b72521305255)

- _Robot poses_ : Aquí se definen unas posiciones base que puede tener el robot: pinzas abiertas o cerradas, una posición de reposo, o una posición de home. Tendremos que definir las posiciones moviendo cada joint. Es sencillo.

- _End effector__: Aquí añadiremos el end-effector poniendo como parent link el propio link del end-effector y no ponemos grupo.
- _Passive links_: de momento vamos a pasar de esta configuración ya que no tenemos links pasivos.

A las demás opciones le damos que lo cree automáticamente y le damos a crear el paquete.   
Como vemos se ha creado en la ruta que le hemos dado:  

![image](https://github.com/RoboticsURJC/tfg-vperez/assets/56694109/1baf1ae2-5231-44c2-a4ed-3390ad52b0e6)  


Consideraciones:
- En el urdf hay que poner todos los números como Doubles y no como enteros ya que si no se quejan algunos planificadores.
- Si usas joints virtuales recuerda que necesitarán que exista ese parent, de lo contrario no funcionará.

Existe un bug conocido pero sin resolver en el asistente de configuración de MoveIt 2, que no permite hacer zoom ni tocar ninguna tecla, o el programa finaliza con una excepción de la librería Qt. Más adelante tendremos que ver como solucionamos este problema, ya que mi robot real es muy pequeño y apenas se ve lo que estás configurando.  

Si todo lo hemos hecho bien, que no sale a la primera nunca, podremos hacer uso de nuestro robot en moveit. Por ejemplo he probado a ponerle dos posiciones a mano y que resuelva la cinemática:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/4271aaae67802d3e3eb0301bc3acde21b4bd1d8c/img/firstRobotMoveit.gif)  

## G-Arm en ROS 2
Una vez que sabemos como crear un paquete de MoveIt, vamos a hacerlo con el robot real. Como ya expliqué anteriormente, hay que generar un URDF a partir de ficheros (.dae) para que el aspecto visual sea excelente.  
Primero vamos a generar el URDF de nuestro robot, considerando los sistemas de referencias similares al Denavit-Hartemberg calculado anteriormente.  Es fácil hacer los 3 grados de libertad sin hacer los paralelogramos. Así queda el URDF del robot por el momento:   
![](https://github.com/RoboticsURJC/tfg-vperez/blob/b39bf9308ab82a41eb7a9f398da728b1fd6a0e06/img/rviz_g_arm_simple.png)   
![](https://github.com/RoboticsURJC/tfg-vperez/blob/6a03f0b65c705d1de453d4baac30642484b5ba73/img/GIF_rviz_simple_garm.gif)  
  
### Colisiones
Algo muy importante para que se pueda implementar en MoveIt, es que el URDF tenga definido la máscara de colisión de cada link.  
Hay varias maneras de definir las máscaras de colisión, una de ellas es usando una malla de tipo STL. Son ligeras y no es muy complejo de calcular para el analizador de colisiones. Además es fácil de crear ya que solo hace falta exportarlo en formato STL lo que ya teníamos. Otra opción es englobar la pieza en una caja o un cilindro de unas dimensiones tales que toda la pieza quede contenida en él. Es un poco más laborioso pero es muy rápido de computar. Para un robot de 5 o 6 DOF es mucho mejor usar mallas ya que el propio robot puede colisionar con él mismo fácilmente. En nuestro caso al solo tener 3DOF y por su forma, no colisiona consigo mismo. Solo colisionaría con los elementos de la escena, por lo que creo que no habría gran diferencia en cuanto a funcionalidad pero si en cuanto a rendimiento. Es por esto que lo voy a hacer a partir de bloques y cilindros.  
Una vez definidas las máscaras de colisión quedaría así:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/8548c6b52d442a18308132a003ff78dc074b0918/img/GIF_rviz_simple_collisions.gif)  

### Creando los paralelogramos
Esta es la parte más compleja del URDF. Salvo el end-effector, el resto en el mundo digital es solo estético y para colisiones ya que las dinámicas se pueden conseguir con la primera cadena cinemática. En la vida real sirven para mantener el end-effector paralelo al suelo. Como ya conté en meses pasados, URDF NO soporta cadenas cinemáticas cerradas por lo que nos tenemos que apañar con joints mimicos y links invisibles.  

Aquí es usando un solo joint mimic (sabía de antemano gracias a DH que necesitaba 2):  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/8c38b0ee178bfb5d0546c4f2af2e7ab547bb9626/img/GIF_rviz_end_effector_mimic_bad_working.gif)  
Como vemos anula bien la rotación del primer link, pero no la del segundo.   
#### Solución:  
Se me ha ocurrido usar dos joints mimics, siendo uno intermedio con un link invisible. El funcionamiento es:  

``` 
base-> [joint1] -> motores -> [joint2] -> link1 -> [joint3] -> link2 -> [joint mimic inverso joint2] -> link_invisible -> [joint mimic inverso joint3] -> end_effector
```  
(Esto está desactualizado ya que se mejoró más adelante).  

Así es como he logrado que siempre sea paralelo al suelo, como ocurre con el robot real:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/8c38b0ee178bfb5d0546c4f2af2e7ab547bb9626/img/GIF_rviz_end_effector_mimic.gif)   

### Problema acople angular entre link1 y link2
Haciendo pruebas me di cuenta de que en el robot real el joint físico entre el link1 y el link2 (brazos del robot), en realidad es pasivo y no es el llamado joint3 como pensaba. Por lo que la dinámica no era la real. Había hecho un URDF con los 3 grados de libertad desacoplados. Pero la realidad es que el ángulo entre link1 y link2 es consecuencia de la acción de dos motores por lo que no se puede definir como yo lo estaba haciendo, y la rótula es un link pasivo.  
#### Solución:
Me costó dar con la solución pero gracias a que anteriormente había hecho que el end-effector fuese paralelo al suelo, di con ella. El comportamiento es similar, utilizar links y joints invisibles intermedios con el comportamiento "mimic". En mi caso la expresión que define el ángulo del codo es: (j3-j2).
En URDF usando el componente de joint "mimic" no puede moverse al son de dos padres. Por lo que hace falta hacer dos joints, uno intermedio y el real. Para realizar esta operación de resta, lo que hago es hacer un primer joint con un link invisible que copie el ángulo del joint 3 (multiplicador=1).   
```angulo joint_intermedio = angulo joint3 [link1->link_intermedio]```   
Después hago la resta, es decir un joint que este unido al anterior pero que haga un mimic del joint 2 con multiplicador negativo (multiplicador=-1).   
```angulo joint_nuevo = angulo joint_intermedio - angulo joint2 [link_intermedio->link_2]```    
Conclusión:  
Es costoso de hacer pero el resultado es fidedigno a la realidad, que es lo importante. Realizar todos los paralelogramos supondrá hacer joints intermedios mimicos por dosier, pero es viable.  
Aquí dejo una prueba del comportamiento correcto del nuevo modelo URDF:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/c6cb80a5539e3415a9dde81939468c9d3514b809/img/GIF_rviz_desacoupled.gif)  
### Añadiendo el resto de links y joints pasivos
Es una tarea muy tediosa pero gracias a este tipo de joints que añadieron a partir de ROS Groovy, se puede implementar.  
    
![](https://github.com/RoboticsURJC/tfg-vperez/blob/e616d40001e38e71196b8d926aa001bc0bb013cd/img/GIF_URDF_visual_complete.gif)  
### Colisiones para estos links "estéticos"
He llegado a la conclusión de que la mayor parte de las colisiones deberían ser lo más ajustadas al modelo. Los rectángulos no se adaptan lo suficientemente bien y no podemos hacer colisiones precisas del brazo con los límites de cada articulación (útil para evitar daños contra si mismo). 
Es por esto que voy a usar mallas STL. 
Para ello, abrimos los .dae en FreeCAD y lo re-exportamos como STL.
Es muy importante añadir: scale="0.001 0.001 0.001" en el apartado de la geometría de colisión para que la malla STL se escale a un 1% ya que por defecto, como STL no contiene una escala de medida en mm, hay que reducir el tamaño. Si no lo hacemos veremos una malla enorme en el Rviz.


