# Buscando una manera de realizar trayectorias conforme al modelo Ackermann
Las trayectorias que puede realizar un vehículo con dirección de Ackermann están bastante restringidas y su cálculo es complejo. Esto es debido a que no es un sistema holonómico. Antes de probar o inventar métodos es interesante ver el estado del arte y ver como otros lo han solucionado, si así fuera.
Por ejemplo, haciendo uso de Google Schoolar conseguí acceso a los siguientes papers:




El que resultó ser más relevante para mi fue:


Este paper publicado en ieee y presentado en la ICRA de 2021, explica la creación teórica de un algoritmo de planificación de trayectorias para sistemas no holonómicos de tipo Ackermann. 


De ellos he extraído conceptos varios. 
* Métodos matemáticos complejos que aplican en espacios sin obstáculos complejos.
* Algunos métodos no son generales: Solo para un tipo de aparcamiento concreto en un entorno concreto y obstáculos de forma concreta.
* La mayoría de los métodos generan trayectorias si el aparcamiento se puede hacer de una vez, sin maniobrar demasiado.
* No hay una solución global y robusta. Muchas de ellas se basan en que adelante-atrás exista otro vehículo o demás referencias.


# Nuevo método (Mi aportación al arte):
Se me ha ocurrido una posible forma de generar una curva para colocar un vehículo no holonómico en casi cualquier espacio, teniendo en cuenta las posibles configuraciones y colisiones.
Presentación del método:
Consiste en generar nodos partiendo del punto de origen. Los nodos contienen información de posición y orientación en el plano _(x,y, theta)_ y el ángulo de la dirección en ese momento.
El objetivo es expandir cada nodo según el espacio de configuraciones y utilizar un algoritmo de búsqueda con costes y eurística, como A* para encontrar la manera más eficiente y directa de encarar el aparcamiento. Además de eliminar los nodos que llevarían al vehículo a una posible colisión. El algoritmo finaliza cuando un nodo tiene una trayectoria posible para llegar al nodo final con la configuración necesaria (x,y,theta) que requiere la posición de la plaza de aparcamiento.
![](https://github.com/RoboticsURJC/tfg-vperez/blob/bf6fc729b1bbd5a687e7277117c778bc8ba8b294/img/NewMethod.jpeg)
