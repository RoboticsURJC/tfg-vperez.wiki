### Algoritmo de búsqueda, expansión y heurística
El algoritmo que se pretende utilizar es A-Estrella (capaz de encontrar el camino más corto y utiliza heurística).
Para implementar el algoritmo necesitamos expansión de nodos, costes (ya los tenemos) y una heurística coherente.
#### Expansión de nodos
Gran parte de la eficiencia reside en el uso de la expansión inicial realizada en el pre-cómputo realizado anteriormente. La función de expansión debe tomar de entrada un nodo (x,y,theta) y utilizar la información pre-computada de expansión (genérica) para expandir este nodo en diferentes hijos. La pre-computada es genérica y relativa. De tal manera que se puede extrapolar dado un x,y,theta determinado sin tener que re calcular toda la geometría de nuevo, usando un cambio de base (sistema de referencia relativo a sistema de referencia global).
#### Heurística
Existen diferentes tipos de heurística, como pueden ser distancia de Manhattan, distancia euclídea u otras creadas a conciencia para adaptarse a la geometría del problema.
De momento, empezaremos usando la distancia euclídea ya que comenzamos en un entorno sin obstáculos ni paredes y es factible ir en línea recta de un punto a un punto B.

### Pruebas: 


### Probemas:
Algo falla. No se comporta como debería según la lógica. Un vehículo largo debe de girar peor que uno corto y a penas se nota la diferencia.
Además a veces no consigue encontrar la solución al problema de búsqueda en un tiempo coherente. Desconozco si es un problema de planteamiento del algoritmo o un error en el código.
Además el número de hijos y la distancia de expansión no debería afectar a la trayectoria en gran medida, solo al tiempo de cómputo. En la práctica deforma la trayectoria y no debería. Por si no fuera poco, el algoritmo a veces arroja una lista de waypoints que no llevan al objetivo (error en programación a corregir).

### ¿Realmente un vehículo largo tiene un radio de giro mucho más grande que uno corto?
La verdad es que este es un punto que me asombra. Según mi algoritmo la diferencia es pequeña entre un vehículo de 3m y uno de 7m. ¿Pero esto es así de verdad o falla algo en la geometría definida?.

### ¿El ancho del coche afecta?
Según esta geometría definida no.




