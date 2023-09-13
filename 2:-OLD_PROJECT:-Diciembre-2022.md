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


  
# Comenzando con el algoritmo de planificación de rutas Ackermann
## Expansión de nodos 
Como este algoritmo consiste en una secuencia de nodos alcanzables, necesitamos posicionar esos nodos según las restricciones del modelo en cuestión. En esta parte se requiere de la mayor precisión matemática para asegurar que los nodos hijo generados son posibles de alcanzar en el momento t+1.
![](https://github.com/RoboticsURJC/tfg-vperez/blob/a3d71b6a2d3fd0186ccd5f6d38e38004d6750fda/img/AckermanExplain.PNG)
Para ello nos basamos en el modelo geométrico del movimiento con dirección de Ackermann.
Los nodos hijos serán aquellos a una distancia R del nodo anterior (distancia pequeña a poder ser) y que cumplan la trayectoria para un ángulo de giro dado. En términos geométricos. La intersección entre la circunferencia de radio R y la circunferencia de la trayectoria para ese ángulo.
**¿Cómo hallar los puntos de intersección**
Nos apoyaremos en el modelo matemático de la circunferencia. En concreto en la ecuación general de la circunferencia.
Para realizar esto simbólicamente y parametrizado, usaremos la librería de Sympy que permite realizar ecuaciones simbólicas como se haría en Matlab. Esto nos permite definir las ecuaciones con los literales x e y y realizar diversas operaciones algebraicas.

Para expresar la circunferencia en forma matemática en un ordenador la más sencilla de desarrollar con esta librería sería:  

![](https://github.com/RoboticsURJC/tfg-vperez/blob/79f5068346a0d04d2c913759a9b84afc854d9291/img/CircleEc.png)  

Donde a es la coordenada x del centro y b es la coordenada y. r corresponde con el radio deseado.

Aquí está el primer círculo que he generado usando la librería simbólica:
![](https://github.com/RoboticsURJC/tfg-vperez/blob/3668811641aa02fa14b40617f99a6aca3520e482/img/FirstCircle.png)

Intersección de 2 circunferencias. La intersección de 2 circunferencias puede no existir, ser 2 puntos o ser infinitos puntos.
Por la naturaleza de nuestro problema, sí o sí será el segundo caso. 
Para hallar la intersección entre dos funciones debemos resolver el sistema de ecuaciones que forman las ecuaciones de ambas.
Si por ejemplo restamos la ec2 a la ec1, eliminamos los términos elevados al cuadrado y obtenemos la ecuación de la cuerda de circunferencia que pasa por ambos puntos.
![](https://github.com/RoboticsURJC/tfg-vperez/blob/e944ac9a4d3678aa423133fcf809a003405c3902/img/LineIntersection.png)

Ahora, como nos interesa obtener los dos puntos, debemos substituir la ecuación obtenida mediante la resta, en alguna de las dos ecuaciones de la circunferencia para obtener los puntos. Por ejemplo usaré la circunferencia 1.  

![](https://github.com/RoboticsURJC/tfg-vperez/blob/a6f32adf6fe7413d0a4f02434a6103e7ce18a25c/img/PointExtraction.png)

### Hallar los puntos de giro del vehículo
Los puntos de giro dependerán de la geometría del coche y el ángulo de dirección dado en ese instante. Para un mismo coche, y dado un determinado ángulo de dirección, se le corresponde un único punto de giro respecto el cual va a rotar todos los puntos del vehículo.
Se define como la intersección de la recta que contiene el eje trasero con la recta perpendicular de las ruedas delanteras (en nuestro caso, de la rueda ficticia).
Esto es sencillo calcular de forma simbólica con el mismo planteamiento anterior usando trigonometría.

### Sistemas de referencia
![](https://github.com/RoboticsURJC/tfg-vperez/blob/a3d71b6a2d3fd0186ccd5f6d38e38004d6750fda/img/ReferenceSystems.PNG)

### Problemas usando el sistema de referencia absoluto
Para calcular la posición de los siguientes nodos, dado una orientación y angulo de dirección, llegué a la conclusión de que no se puede realizar el cálculo en el sistema de referencia absoluto debido a que necesitaba saber la intersección de una recta que pasa por el eje trasero y una circunferencia en el frente del vehículo. El problema era definir una recta. Las rectas se caracterizan por una pendiente y la pendiente se considera infinita si la recta es vertical. Esto no tendría sentido en nuestra solución y podría dar problemas cuando el vehículo se encuentra mirando hacia la derecha/izquierda en el sistema de referencia global. Por ello, es necesario hacer los cálculos en el sistema relativo al coche y luego convertir los resultados a coordenadas absolutas.

### Primeros problemas con la eficiencia
Calcular todo esto de manera simbólica es costoso. Expandir una sola vez solo 5 hijos es lento (10 seg). Imaginemos que la solución de la trayectoria requiere 500 nodos... Es por ello que la mejora que se introduce es pre-calcular los hijos en un sistema relativo una sola vez y después en cada nodo rotarlo según convenga. Esto hace que esos 3 segundos se gasten al inicio. Después solo hace rotaciones de puntos que es algo muy ligero. De todas formas, se tratará de agilizar aún más el pre-computo de los hijos. 
El cómputo de llevar un coche de dimensiones normales de un punto a otro separados por 50m debería ser menor a 20 segundos. Vamos a intentar optimizar al máximo el algoritmo.

### Resultado de expandir el nodo 0,0:
![image](https://user-images.githubusercontent.com/56694109/210133814-6d6d3c92-a458-47f5-a100-3dee4ab6ba13.png)

### Sistema de costes
El algoritmo que se pretende desarrollar depende de una serie de costes. El coste se define como la distancia desde un nodo padre hasta el nodo hijo. Aunque todos los hijos se encuentran a la misma distancia euclídea del padre, la trayectoria real para llegar al hijo no es una línea, sino una curva.
El sistema de costes es ideal para premiar aquellas trayectorias que contengan avances en recto y no tantas ondulaciones. Este es el punto de mejora principal que se busca para mejorar el paper mencionado anteriormente. Obtener trayectorias más realistas.
Para empezar con una idea de los costes, vamos a suponer que el coste es la distancia recorrida de padre a hijo. Obviamente la menor es cuando la dirección está enderezada puesto que la trayectoria es recta.
Para eso debemos conocer el largo de ese arco de circunferencia.
Sabiendo el punto de inicio (0,0) ,el punto final (x,y) del hijo y el tamaño de la circunferencia se puede extraer el largo del arco.
Se busca conocer el ángulo que forman los dos puntos y eso es dividido por 360. Eso se multiplica por el diámetro total de la circunferencia y ya obtenemos el largo correcto.
Hagamos una prueba:  

![](https://github.com/RoboticsURJC/tfg-vperez/blob/ee52c5dda33a3ef09fa85a768f37d24339ce0f88/img/costs_v1.png)

#### Problema: Diferencia muy ligera en los costes usando el largo del arco de circunferencia como coste
Como vemos en la imagen anterior, el arco de circunferencia es ligeramente más grande según giramos más la dirección, pero es poco notable. El algoritmo de búsqueda puede tener problemas con estos costes tan similares. Por ello hay que "amplificarlos".
Para ello vamos a suponer que el coste ideal es coste de avanzar recto. En el ejemplo anterior es 5.0 . Si vemos las diferencias segun giramos a la izq/derecha: +0.0010, +0.00028, +0.0
Podemos multiplicar estos números por una constante para amplificarlo sin afectar a la lógica del algoritmo.
Así tenemos los costes si multiplicamos la diferencia por 4000:
![](https://github.com/RoboticsURJC/tfg-vperez/blob/acdc7ca122f4fa13bccf009f511288d48e8d0b2c/img/costs_v2.png)  

Ahora el coste es más evidente.

### Nodo hijo: orientacion
Ahora, toca determinar la orientación de cada nodo hijo. De momento, como estamos pre-computando los hijos, el estado (x,y, thetha) va a depender del estado del padre. Posteriormente se tienen que extrapolar a coordenadas absolutas. Recordemos que hacemos esto por un tema de eficiencia.
La orientación del hijo se puede extrapolar sabiendo la pendiente de la recta perpendicular a la recta que pasa por el centro de giro y por el hijo.
Se puede hallar la pendiente de una recta perpendicular a otra: pendiente_recta2 = -1/(pendiente_recta1).
Una recta tiene dos sentidos, y por tanto dos orientaciones en nuestro caso.
Para convertir la pendiente nueva a grados, se uso math.atan(). Atan nos devuelve un valor entre -pi y pi. Hay que tenerlo en cuenta a la hora de tomar el ángulo y sumarle pi si fuese necesario. Además siempre se le suma pi/2 para que el ángulo sea relativo al eje Y y no al eje X. Esto hace que posteriormente al usar este dato sea más fácil de relativizar al resto de nodos.
En esta foto se ve relativo al eje X. Posteriormente se realizó el cambio a relativo al eje Y.

![](https://github.com/RoboticsURJC/tfg-vperez/blob/0efec295eaed156ace143268ec28ff07c9344d8b/img/childAnglesComputed.png)
Se muestran en grados para que sea más sencillo de ver. Se imprimen en orden de giro de la dirección. Desde giro completo a la derecha hasta el giro completo hacia la izquierda.



