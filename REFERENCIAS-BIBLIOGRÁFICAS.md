Aquí se listan las fuentes de información que han aportado al proyecto:
- [Design and Implementation of a Robotic Arm using ROS and MoveIt!](https://ieeexplore.ieee.org/abstract/document/8261666/?casa_token=6fGlPrusKEUAAAAA:Zj6vnajB_nsm6tNI82q-XISIw1MlNFP25lM1S-IEZYXgExbvjY-9kxvFpExCqWp6gnf1dGzFdw)  
En este paper se cuenta brevemente a groso modo la experiencia de haber implementado un brazo DIY en el entorno de Move It. El autor realiza un brazo muy simple con servos normales y 3 DOF pero restringidos a 2 DOF, puesto que al usarlos todos en el mismo plano, no puede acceder a un punto 3D. Pero si acceder a un punto 2D con cualquier orientación.  
**¿Qué se aporta en mi proyecto respecto a este paper?**
El uso del espacio tri-dimensional. Se propone hacer con motores paso a paso, lo que elimina el traqueteo de los servos y le aporta mucha más robustez. Utilizará software libre y genérico para el control. Basándose en código G, haciendo del robot algo mucho más escalable y estandarizado.

- [La propia página de documentación de Move It!](https://moveit.picknik.ai/humble/index.html)  
Se encuentra muy bien documentado y con tutoriales. Pero solo aporta el software de alto nivel. Útil para aprender usando robots simulados profesionales.  
**¿Qué se aporta en mi proyecto respecto al software?**
Se implementa un nodo ROS que aplica en el apartado "Controllers" de la arquitectura Move It. Se encargará de subscribirse al topic de salida del Move It y convertir toda esa información en código G entendible para nuestro manipulador y trasmitirlo mediante el puerto serie del ordenador.

https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9961928

https://www.sciencedirect.com/science/article/pii/S2351978920318710/pdf?md5=1df5b8abc32f33fd510ffceb8822d0b5&pid=1-s2.0-S2351978920318710-main.pdf
https://www.sciencedirect.com/science/article/pii/S2351978920318722/pdf?md5=35f0a2dbea8b27fbb88cdfd8aaf405df&pid=1-s2.0-S2351978920318722-main.pdf

https://www.researchgate.net/publication/351412138_Diseno_de_un_brazo_robotico_con_propositos_educativos_Una_experiencia_formativa/link/609638c992851c490fc3a31c/download

https://www.repository.cam.ac.uk/bitstream/handle/1810/290756/Tlegenov%20et%20al%20-%20An%20Open-Source%203D%20Printed%20Underactuated%20Robotic%20Gripper.pdf?sequence=3

Robots de este estilo comerciales:
-  [DexArm](https://rotrics.com/products/dexarm) sobre los 800€ la versión del robot solo.
Construcción de plástico, 3 DOF + 1DOF en el END-EFFECTOR si pagas más por el accesorio. Pensado para usar múltiples accesorios en la punta "plug and play". No usa rodamientos en los joints pasivos. Usa nema 17 con reductora de correa. Tiene un payload alto: 500g según la web (habría que ver como se comporta con esos 500g).

- [DOBOT Magician](https://www.mybotshop.de/DOBOT-Magician-Basic-Robot-arm) 1.3k - 2k €.
Construcción metálica. Más calidad. Ejes metálicos de pasador. Tiene un payload alto: 500g según la web (si los debe cumplir). Usa Nema 17 con reductora planetaria.