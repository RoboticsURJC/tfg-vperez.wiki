Aquí se listan las fuentes de información que han aportado al proyecto:
- [Design and Implementation of a Robotic Arm using ROS and MoveIt!](https://ieeexplore.ieee.org/abstract/document/8261666/?casa_token=6fGlPrusKEUAAAAA:Zj6vnajB_nsm6tNI82q-XISIw1MlNFP25lM1S-IEZYXgExbvjY-9kxvFpExCqWp6gnf1dGzFdw)  
En este paper se cuenta brevemente a groso modo la experiencia de haber implementado un brazo DIY en el entorno de Move It. El autor realiza un brazo muy simple con servos normales y 3 DOF pero restringidos a 2 DOF, puesto que al usarlos todos en el mismo plano, no puede acceder a un punto 3D. Pero si acceder a un punto 2D con cualquier orientación.  
**¿Qué se aporta en mi proyecto respecto a este paper?**
El uso del espacio tri-dimensional. Se propone hacer con motores paso a paso, lo que elimina el traqueteo de los servos y le aporta mucha más robustez. Utilizará software libre y genérico para el control. Basándose en código G, haciendo del robot algo mucho más escalable y estandarizado.

- [La propia página de documentación de Move It!](https://moveit.picknik.ai/humble/index.html)  
Se encuentra muy bien documentado y con tutoriales. Pero solo aporta el software de alto nivel. Útil para aprender usando robots simulados profesionales.  
**¿Qué se aporta en mi proyecto respecto al software?**
Se implementa un nodo ROS que aplica en el apartado "Controllers" de la arquitectura Move It. Se encargará de subscribirse al topic de salida del Move It y convertir toda esa información en código G entendible para nuestro manipulador y trasmitirlo mediante el puerto serie del ordenador.
