## Software de alto nivel
A partir de ahora, queda centrarse en el código de alto nivel. Es decir, las capas de abstracción que hay por encima de grbl.
De momento me planteo los siguientes sub-objetivos:
- Probar que la capa de abstracción de grbl para convertir ángulos, realmente calibre el robot al inicio y controle el robot en grados. (todavía no hay cinemática inversa).
- Aprender a usar MoveIt con robots ya existentes para comprender la estructura de este framework.
- Realizar un paquete de configuracion de prueba para un robot super simple hecho con urdf para aprender y comprobar que luego funciona bien.
- Realizar el paquete real con los modelos del robot real.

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