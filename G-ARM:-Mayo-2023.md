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

### Otra terminología:
- _Planning Group_:

### Aprendiendo a crear el paquete MoveIt para un robot simple
Para realizar esto, voy a usar un robot simple que he encontrado en la [web](https://github.com/NPS-SRL/SPART/blob/master/URDF_models/SC_3DoF.urdf). He tenido que añadirle límites en los joints, para que el asistente lo pueda tomar y he añadido las máscaras de colisión para que pueda usarlas en el asistente más adelante. Además he modificado el tamaño de los links y de la base con el fin de poder ver todo el robot bien en el asistente y para que se asemeje más al mio.  

Así queda en el asistente:
![image](https://github.com/RoboticsURJC/tfg-vperez/assets/56694109/1ba0c380-5d34-44a3-9030-f68ee58c34c8)

#### Configurando por pasos:  
- _Self collisions_: 


- _Planning groups_: Nos permite definir nuestros grupos de articulaciones. El robot del tutorial tiene 3: uno del robot completo, otro del brazo y otro solo del actuador final. En este caso solo tenemos brazo.  
  1. Click en (Add Group) y le damos el nombre que queramos, en mi caso "arm"
  2. Seleccionamos un "_kinematic solver_" cualquiera (yo he elegido el primero). 
  3. Seleccionamos un "_group default planner_" cualquiera (yo he elegido el primero). 

Deberíamos obtener:  
![image](https://github.com/RoboticsURJC/tfg-vperez/assets/56694109/15e3f630-f63e-4dd4-bcf5-b72521305255)

- Bla
Existe un bug conocido pero sin resolver en el asistente de configuración de MoveIt 2, que no permite hacer zoom ni tocar ninguna tecla, o el programa finaliza con una excepción de la librería Qt. Más adelante tendremos que ver como solucionamos este problema, ya que mi robot real es muy pequeño y apenas se ve lo que estás configurando.  


