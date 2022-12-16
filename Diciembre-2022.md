# Buscando una manera de realizar trayectorias conforme al modelo Ackermann
Las trayectorias que puede realizar un vehículo con dirección de Ackermann están bastante restringidas y su cálculo es complejo. Esto es debido a que no es un sistema holonómico. Antes de probar o inventar métodos es interesante ver el estado del arte y ver como otros lo han solucionado, si así fuera.
Por ejemplo, haciendo uso de Google Schoolar conseguí acceso a los siguientes papers:

* [Design and implementation of autonomous parallel and vertical parking mobile vehicle](https://ieeexplore.ieee.org/abstract/document/8751778/?casa_token=QRtoUyBKj2kAAAAA:bkj2Yq5wsYl6C5uyHRJGbs3KNKAU-Pk-9CLhvuJ1YaqpzCQ9iRK0Xtc7sqgybNE9imxyBg-yDg)
* [Towards an Online RRT-based Path Planning Algorithm for Ackermann-steering Vehicles](https://ieeexplore.ieee.org/abstract/document/9561207/?casa_token=pbNQVC33X8gAAAAA:SHs1f-EdQx7E0yhUxFKWZEmXadxV2RFnvD-h_4j2VchRtUTPI8SJzzXrKg6jZ30068segmEG1Q)
* [Real time Ackerman steering angle control for self-driving car autonomous navigation](https://ieeexplore.ieee.org/abstract/document/8981710/?casa_token=vccUnmGpbg4AAAAA:7Vwavo0-Hr-kSe2ofQwYay44Ce3SqONALdDMRmFNBiG2T1HHIZSk4UyHlly_OdLF0rhq4wlI5g)
* [Automatic parking path optimization based on bezier curve fitting](https://ieeexplore.ieee.org/abstract/document/6308145/?casa_token=nzi3siGHp0UAAAAA:KH7lnWb1HzgqeZ3OW8yE1S40XapnuMy0hfO637lc11C28rWZMgUbB3Z3t0KtZkVFgMmvoXjCGA)
* [A local planner for Ackermann-driven vehicles in ROS SBPL](https://ieeexplore.ieee.org/abstract/document/7359518/)
* [Modelling Autonomous Parallel Parking Procedure for Car-like Robot Avrora Unior in Gazebo Simulator](https://alife-robotics.co.jp/members2020/icarob/data/html/data/OS/OS18/OS18-1.pdf)

Los papers que no he elegido como base de partida, han sido descartados por alguno de los siguientes motivos:
* Métodos matemáticos complejos que aplican en espacios sin obstáculos variados.
* Métodos no generales: Solo para un tipo de aparcamiento concreto en un entorno concreto y obstáculos de forma concreta.
* La mayoría de los métodos generan trayectorias si el aparcamiento se puede hacer de una vez, sin maniobrar demasiado.
* No hay una solución global y robusta. Muchas de ellas se basan en que adelante-atrás exista otro vehículo entre otras referencias visuales.

El que resultó ser más relevante para mi fue:
* [Towards an Online RRT-based Path Planning Algorithm for Ackermann-steering Vehicles](https://ieeexplore.ieee.org/abstract/document/9561207/?casa_token=pbNQVC33X8gAAAAA:SHs1f-EdQx7E0yhUxFKWZEmXadxV2RFnvD-h_4j2VchRtUTPI8SJzzXrKg6jZ30068segmEG1Q)


Este paper publicado en ieee y presentado en la ICRA de 2021, explica la creación teórica de un algoritmo de planificación de trayectorias para sistemas no holonómicos de tipo Ackermann usando el algoritmo de RRT (rapidly-exploring random tree).

# Nuevo método (Mi aportación al arte):
Usar RRT o A estrella para generar árboles con más control y maximizar la eficiencia de la trayectoria. (El método anterior hace curvas cuando podría ir de A a B en línea recta).
Se me ha ocurrido una posible forma de generar una curva para colocar un vehículo no holonómico en casi cualquier espacio, teniendo en cuenta las posibles configuraciones y colisiones.
Presentación del método:
Consiste en generar nodos partiendo del punto de origen. Los nodos contienen información de posición y orientación en el plano _(x,y, theta)_ y el ángulo de la dirección en ese momento.
El objetivo es expandir cada nodo según el espacio de configuraciones y utilizar un algoritmo de búsqueda con costes y eurística, como A* para encontrar la manera más eficiente y directa de encarar el aparcamiento. Además de eliminar los nodos que llevarían al vehículo a una posible colisión. El algoritmo finaliza cuando un nodo tiene una trayectoria posible para llegar al nodo final con la configuración necesaria (x,y,theta) que requiere la posición de la plaza de aparcamiento.
![](https://github.com/RoboticsURJC/tfg-vperez/blob/bf6fc729b1bbd5a687e7277117c778bc8ba8b294/img/NewMethod.jpeg)


