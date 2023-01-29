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
Además el número de hijos y la distancia de expansión no debería afectar a la trayectoria en gran medida, solo al tiempo de cómputo. En la práctica deforma la trayectoria y no debería. 

### Resolviendo el problema más grave: El giro no es realista más allá de 1 waypoint -> problema de geometría
En este dibujo se ilustra bien el problema.

Básicamente el problema reside en que para el cómputo de los nuevos waypoints vuelve a expandir todos sus ángulos de giro pero cuando el coche ya se encuentra en su punto de giro máximo no debería poder girar aún más la dirección. En el modelo actual existe un bug que si lo permite y hace esta trayectoria nada realista.
Posibles mitigaciones:
- En la expansión del nodo tener en cuenta el ángulo de giro anterior y no permitir rebasarlo. (Posible opción sencilla, además optimiza la búsqueda).
- Cambiar completamente la parte de expansión (poco viable de momento).
### ¿El ancho del coche afecta?
Según esta geometría definida no.

### Optimización comparación de waypoints
En el algoritmo A estrella se necesita saber si un nodo ha sido ya expandido. Hasta ahora se añadía el nodo sin más y después se comprobaba si estaba en la lista comprobando x y theha. Esto era muy costoso. Ahora se hace por medio de un ID. Cada nodo nuevo tiene un número que se identifica y se usa el built-in "in" para hacer al comprobación. Esto es mucho más eficiente. 

### Optimizando el cómputo de la geometría. 
Como he recalcado antes, la geometría es la parte más costosa de calcular. Tarda 14 segundos. Pero solo es necesario hacerlo 1 vez para cada configuración de coche. Para hacer la ejecución más rápida, he creado un fichero auxiliar que se genera automáticamente al cambiar la forma del coche y se utiliza para guardar la información de geometría entre ejecuciones.
