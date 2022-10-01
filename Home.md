Fuentes:
https://www.researchgate.net/publication/263435790_An_Intelligent_Auto_Parking_System_for_Vehicles

https://www.mdpi.com/2032-6653/12/4/200/pdf

https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8071146

https://mdpi-res.com/d_attachment/applsci/applsci-10-09100/article_deploy/applsci-10-09100.pdf?version=1608369025

y varias más.


Pinta mal. Es complicado -> muchísimos cálculos complejos. Pero hay bastantes papers con algunos ejemplos. Dan algunos modelos para escenarios concretos. Hacer uno super generalista es muy muy dificil. Suele ser aparcamiento en bateria y paralelo suponiendo que estás en el carril derecho avanzando hacia adelante y detectas hueco a la derecha. Luego lo complicado: en función del espacio, un montón de ecuaciones que modelen la trayectoria y (lo mas complejo), el espacio que ocupa el vehículo según se mueve y las colisiones.

Yo haría: crearme mapa local del entorno a partir del lidar. (rejilla de ocupación clásica). Encontrar una manera de modelar la dinámica del coche en función de unos parametros. Usar fuerza bruta, prueba y error(dentro de un sistema de simulación de colisiones dentro del coche calculado justo antes de aparcar) hasta dar con una solución que no colisione y ejecutarla. 

Lo complicado es las matemáticas de la trayectoria y ocupación. Hacerlo generalista es muy complejo. 

