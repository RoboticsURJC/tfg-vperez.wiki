### Siguiendo con el modelo 3D
Ahora, estoy trabajando en el diseño del mecanismo de los brazos y me he encontrado con el siguiente problema:   

![](https://github.com/RoboticsURJC/tfg-vperez/blob/c9722619a9d5b4bdf94b471569f957d416c771b2/img/problemas_link1.png)
  


Como vemos, si queremos realizar el robot lo más compacto posible, tendremos problemas a la hora de situar las piezas. Para una posición dada puede no colisionar, pero al rotar o trasladarse, puede acabar chocando con algún tornillo o pieza. Esto es un problema recurrente al diseñar cosas en 3D. De hecho muchas se corrigen en el diseño CAD, pero otras solo te acabas dando cuenta a la hora de montarlo todo. Es importante utilizar las herramientas de rotar en el programa CAD para comprobar cada colisión y tener buena visión espacial. De todas formas, siempre hay que re-imprimir algo debido a esto.  
Por ejemplo, ahora tenemos un problema con el link 1 y el primer paralelogramo. Como vemos cuando el ángulo es muy cerrado o muy abierto, ambas piezas chocan debido a que son anchas. El grosor no podemos cambiarlo ya que perdería resistencia mecánica, por lo que tenemos que usar el ingenio.  
Para ello, dibujé en la pizarra a mano alzada el sistema que quiero diseñar y las trayectorias que trazará cada pieza. En este caso la pieza "conflictiva" era la que conecta el eje de giro con el primer paralelogramo (la corta y la fina de color gris). Como mucho y en un mundo ideal, puede rotar máximo 180º. Hasta la singularidad del robot RR. Pero en nuestro caso será menor, en torno a 135º o así. Me he basado en brazos industriales que utilizan este mecanismo y he llegado a la conclusión que siempre tienen esa forma de arco debido a que permiten acercar más los links paralelos sin colisionar. Si está bien diseñado, ambas piezas encajan como un puzzle, logrando un ángulo de giro grande.  
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/2a5dd3555885af00669f7b9cd44ab297e78a65f2/img/pizarra_brazo1.JPEG)  

Aquí se puede ver en 3D el modelo con la solución que he ideado para el primer brazo del robot: [link](https://3dviewer.net/#model=https://github.com/RoboticsURJC/tfg-vperez/blob/f0a2f7ce904251649193ccf547e575ba244a1a37/src/manipulator_design/preview_2_3_23.stl)  
  
### Añadiendo el segundo paralelogramo y el codo
El manipulador consta de 2 paralelogramos. Ya hemos diseñado el primero sin tener en cuenta el segundo. Por lo que puede dar complicaciones a la hora de situar el segundo. Como el segundo es fijo, espero que sea poco problemático.  
Ahora, basándonos en el modelo alámbrico, podemos realizar modificaciones y seguir diseñando links en base a esas medidas.  
Por ejemplo, cambiar el largo del codo afecta en la accesibilidad a lugares cercanos. Hay que buscar el equilibrio. Más adelante habrá que crear un espacio de trabajo en el cual pueda operar el manipulador sin colisionar con si mismo.  
  
[![Watch the video](https://github.com/RoboticsURJC/tfg-vperez/blob/5e90bc21e748a46e93417aad83821ff7def1cdfc/img/portada_video_codo.png)]( https://youtu.be/1JByvCxky5U)   

En el mecanismo del segundo link he tenido que realizar el "pliegue" en el segmento que se encarga de mantener el end-effector paralelo al suelo. He considerado que puedo conseguir un poco más de rango de movimiento ya que el tornillo que va a ir en el rodamiento colisionaría con ese segmento en un ángulo mayor. De esta manera conseguimos un poco más de espacio de trabajo sin modificar las constantes del diseño alámbrico.  
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/f98e3898987e5e39f180541f5c045077c6de1184/img/link2_curvatura.png)  
  
Para el segmento pasivo que va fijo a la base del robot tengo que idear su posición final. El problema es que queda demasiada distancia entre el codo y el segmento y no puedo introducirlo por la parte interior de la base ya que interfiere con la correa del motor. Tampoco puedo curvar la pieza ya que las piezas están diseñadas para ser impresas en plano para lograr su mayor resistencia y sin el uso de soportes. Además con esa filosofía se podrían fresar en máquinas CNC de 3 ejes y poder hacer el brazo en aluminio o similares sin necesitar maquinaria cara.   
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/f98e3898987e5e39f180541f5c045077c6de1184/img/problema_link_fijo.png)  
  
Así quedaría parcialmente solucionado:  
  

  
Digo parcialmente porque estéticamente no es lo mejor, pero estructuralmente y funcionalmente es ideal. Cuando hacemos un robot tenemos que buscar lo funcional antes que lo estético, aunque a ningún creador le gusta hacer cosas feas.  
  
Una vez realizado esto, quiero poner el foco de atención en el end-effector. De momento es una pieza pasiva sin más, pero la realidad es que es una de las más importantes del brazo. Aunque se puede cambiar fácilmente, se busca realizar una pieza con la capacidad de poder colocar distintos accesorios y estos se puedan intercambiar sin quitar muchos tornillos. Algo que sea cómodo y práctico.  
Para ello, hay que pensar las posibles funcionalidades. Por ejemplo, quiero poder acoplar una pinza o un electroimán. Y debe ser resistente como para poder añadir un sistema con un eje de rotación en caso de querer añadir un cuarto eje (necesita de más hardware).  
Creo que un electroimán puede ser bastante práctico y se puede hacer demostraciones ordenando piezas metálicas como tornillos, tuercas etc. Fáciles de manipular con un electroimán y muy difícil con una pinza.  

He diseñado esto:  
  
Utiliza una ranura en la que encaja el accesorio y un tornillo para fijarla en su sitio. Es fácil de imprimir y es bastante sólida. Solo hay que soltar un único tornillo. Además no hace mucho más grande la pieza lo que resulta un sistema compacto. En mi opinión es muy fiable.  
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/9df539208e2ba912b53588ef9cc955246df45961/img/gif_preview_end_effector.gif)  
  
El electroimán que quiero usar es el "P20-15". Es muy común. Su nombre indica que mide 20mm de diámetro y 15 de alto. Voy a usar la versión que tiene protección contra humedad (La bobina esta sumergida en resina) porque quiero poder usarlo en otros proyectos que tienen agua de por medio. El imán es muy pequeño pero promete hacer una fuerza de sujeción de 3kg, pero se quedará en 1kg o menos... Sigue siendo mucho más que nuestro payload máximo así que es perfecto.  Su precio ronda los 3€ la versión buena con la resina. No recomiendo usar la otra porque apenas ahorras 1€ y puede entrar polvo o similares con el tiempo.  
Para que se aprecie el tamaño respecto al end-effector:   
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/6439611314f05972c6687c5d8da46c0752bc8c2d/img/electroiman_como_lo_situo.png)
    
Ahora le hacemos el adaptador a nuestro sistema. Es sencillo, además el propio electroimán tiene un tornillo y una rosca en su interior que podemos aprovechar para conectar a nuestro robot.  
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/c07cf0a68b3f974f57f20388326ffc6f87bd762b/img/gif_electroiman.gif)  
  
He adaptado el electroimán así. Es de la forma más simple. Al principio cubrí todo el lateral del imán pero después lo eliminé porque las bobinas suelen generar calor y si lo cubría no iba a disipar correctamente. Según la hoja de especificaciones consume 2.5W. Casi toda esa potencia se va a disipar en forma de calor por lo que conviene dejarlo aireado.  

Ahora, quiero organizar la forma de hacer llegar los cables desde la base hasta el end-effector. En un futuro se puede querer añadir mecanismos que necesiten de muchos cables, cámaras o similares. Si no se organiza bien esto pueden acabar enredándose o siendo un obstáculo para el movimiento de los joints.  

Hay dos lugares por los que puedo bajar los cables, por el paralelogramo 1 o por el 2. El 1 es el que tiene el grado de libertad y el 2 es el que es pasivo. Me decanto más por el fijo puesto a que tiene menos movimiento y esto hará que los cables no se tensen ni se doblen en exceso.  
Pretendo hacer un sistema muy sencillo mediante bridas que mantenga los cables en su sitio.  
Se me ha ocurrido lo siguiente:  
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/b0677facfbb7b7e81c6d51c23647cdacaee3d50f/img/dise%C3%B1o_de_cables_link1link2.png)  
  
### Remodelando la base
  
La anterior base mostrada, es cuadrada y en mi opinión es demasiado pequeña para soportar el brazo. Además no es muy estética por lo que he decidido darle unos retoques. El concepto es el mismo pero ahora es circular. Esto hace que tenga más superficie de apoyo y más sitio para situar los tornillos que unirán el brazo con el suelo.  
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/989da5c70c4c9b0fcf11856e4f6ea48b5bc87af2/img/baseRedonda.png)
  
La base está constituida por 4 partes. La polea dentada que conecta con el motor, la plataforma superior, los espaciadores y la plataforma inferior. Todo hace uso de tornillos y tuercas embutidas para unir el conjunto como un sándwich.  
Los agujeros grandes que se encuentran encima de los tornillos inferiores son para poder introducir bien el tornillo y el destornillador a la hora de atornillar la base de robot al suelo. Permiten que se pueda desplazar el robot de sitio sin desmontar ninguna parte del robot.  
Más adelante se añadirá un pequeño ventilador para refrigerar los drivers azules.  
Así queda el modelo hasta la fecha: [link](https://3dviewer.net/#model=https://github.com/RoboticsURJC/tfg-vperez/blob/61e8b218f9a001c1de3878d4cc17ace54d9de8d1/src/manipulator_design/preview_9_3_23.stl)  
#### End-stops
Los end-stops son los finales de carrera que se utilizan para conocer el 0,0 de la máquina al encenderla. Es la manera de inicializar la posición. En este tipo de robots sin actuadores con feedback es imprescindible. Deben de situarse en alguna parte del robot que permitan girar un actuador hasta chocar con él. Preferiblemente, se deben colocar en el final de un recorrido pero no tiene porqué. Lo ideal para no tener que configurar cosas extras es ponerlo en el tope del movimiento de cada eje.  
Así los he situado:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/de108115b0e7f0833a054168c189e2faa92e60ae/img/endstopsGif.gif)   
En principio deberían valer para determinar el final de cada articulación. Como vemos en el paralelogramo 1 he colocado una pieza deslizante. Esta permite ajustar ligeramente el tope. En los otros 2 DOF no lo he puesto ya que son posiciones más fáciles de alcanzar por el brazo y en principio no necesito ajustar nada.  

### ¿Cómo puedo ventilar la placa?  
Los drivers de los motores se calientan mucho. Si se quiere utilizar el robot durante un largo rato sin ningún problema y queremos que los drivers duren mucho, necesitamos instalar un pequño ventilador que mueva el aire del disipador para poder enfriarlos un poco. He pensado usar un pequeño ventilador 3010. Es un ventilador 30x30 y 10mm de profundidad.   
![](https://github.com/RoboticsURJC/tfg-vperez/blob/dbb950980d0bb0605090d9258b206a09ebcbff50/img/dilema_ventilador.png)  
  
Quiero ponerlo tal que así por lo que tengo que diseñar el acople del ventilador. Necesita al menos tener 2 tornillos fijados para que no vibre.  

Al final me he decidido por usar un ventilador 4010. Lo mismo pero de 40mm. Tengo ambos ventiladores por casa y el pequeño suena demasiado para el aire que mueve(demasiado poco) por lo que voy a usar el otro más grande que hace menos ruido y mueve bastante aire. Con uno en principio debería mantener los drivers a una temperatura óptima.  
Así quedaría el acople. Voy a usar tuercas embutidas de manera vertical. Es otra manera de introducirlas en las piezas. El único inconveniente que le veo es que parte del ventilador se obstruye por la pieza. En el ventilador pequeño sería aún más grave. Aún así por el resto del hueco saldrá suficiente aire.  
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/928e4ba056206d07b5b46c403510ecb90f8352e0/img/gif_ventilador.gif)
  
### Jugando con el electroimán 
Como ya me ha llegado el electroimán, me he puesto a hacer pruebas con él. Primero lo conecté a una fuente de 12v y luego a una de 15v. Por último lo he conectado a una fuente de 24v (su voltaje nominal). Es pequeño, pero puede dar la talla. Usando los 24v se consigue que tenga una buena fuerza, la suficiente como para agarrar un metal y no soltarse aunque lo muevas de lado a lado. A voltajes más bajos si se suelta. Cuanto más grande es el metal y más contenido de hierro tenga más fuerza hará. Además he descubierto que este tipo de imanes no magnetizan el núcleo como tal sino que crean un campo magnético que lo atraviesa por lo que se consigue muchísimo más agarre cuando el metal toca tanto el núcleo como el exterior ya que se canaliza el campo magnético a través de él y el efecto es mucho más intenso. En cambio si solo toca el núcleo la fuerza de atracción es pequeña y si toca el exterior, es nula. Este efecto tiene toda la lógica sobre el papel pero nunca hubiese sabido de él sin haberlo probado. Los 3Kg de atracción si lo lograría con un trozo de hierro grueso que cubra todo el electroimán. Solo tocando el núcleo podemos conseguir apenas 400g, que es más que suficiente para una pieza de metal tan pequeña que solo toque el núcleo. Las grandes tocaran ambas partes metálicas. Por los 3 euros que cuesta es una forma muy económica de hacer una "pinza".  
  
### Añadiendo el electroimán al resto de la electrónica
Para poder controlar el imán a través de GRBL, hago uso de lo que sería la salida de potencia del "spindle". Esto es el motor/láser que se le puede conectar a la placa y utiliza PWM para regular su velocidad/potencia. El voltaje es el mismo que la alimentación de entrada. Esto lo podemos ver en la datasheet de la placa o midiendo con el multímetro. En este caso nos viene bien ya que podemos regular la intensidad del imán para poder elegir coger objetos de diferentes pesos. La potencia de salida es de máximo 20W, un poco corto para un motor de fresadora pero más que de sobra para cualquier accesorio que le pongamos.  
Para controlar la velocidad del motor, en nuestro caso el PWM de esa salida, necesitamos enviar el comando "S" seguido del número que indicaría la "velocidad". Es un número de 0 a 1000, siendo 0 el mínimo. Para que comience a hacer efecto necesitamos enviar el comando "M3" para habilitar esa salida y "M5" para deshabilitarla. Es muy sencillo de usar y funcionó a la primera.
  
Aquí dejo un vídeo de un programa simple que hace uso de la grbl Api que he creado.  

[![Watch the video](https://github.com/RoboticsURJC/tfg-vperez/blob/178e8c3ad4040ef8b76caf0f8d953b1bbea109f0/img/portada_video_electroiman.png)]( https://youtu.be/B82eMaUxq8o)  

### Empezando a imprimir el robot
Una vez está el primer prototipo, podemos ir imprimiendo piezas y ver como va quedando. No tiene porque salir bien a la primera. Esto sirve para ver los errores que se han podido cometer. En caso de que salga a la primera chapó.  
Primero recomiendo hacer una prueba de tolerancias. El diseño está pensado para que ciertas piezas encajen a presión. Las impresoras 3D debido a que funden material y están a una cierta temperatura tienden a expandirse las capas más de lo que debería y un agujero de 13mm puede medir 12.9 o 13.1 y ser fatal para nuestro robot ya que si es demasiado pequeño tendremos que hacer mucha fuerza y la pieza puede partirse, y si es muy grande tener holgura.  
Es por esto que he creado esta prueba muy simple de tolerancias para los rodamientos F696 que tienen 13mm exactos de diámetro y deben de encajar en las poleas y links del robot. 

![](https://github.com/RoboticsURJC/tfg-vperez/blob/ef8f8ba62d339bb3f4482703899f8db7d1bc291a/img/pruebaTolerancias.JPEG)
  
El rodamiento debe encajar a presión en esta pieza de test. Debe encajar haciendo fuerza y no salirse al darle la vuelta. Para sacarla golpeamos desde el otro orificio o usamos un destornillador plano para sacarlo.  
Si no entra o se queda flojo debemos jugar con el parámetro:
![image](https://user-images.githubusercontent.com/56694109/225116643-a1855cac-9c24-4d03-879d-6ee0c8f86e95.png)
Esto es en Ultimaker Cura pero está disponible en muchos laminadores. Cada color que se utilice de PLA, tendrá una expansión ligeramente distinta, incluso entre plásticos de la misma marca.  

### Las poleas
Lo primero que he impreso son las poleas. Son 3 poleas, 2 iguales y la de la base que es más grande. He usado relleno del 20%. Se puede usar más o menos pero cuanto menos uses, más frágil y cuanto más uses más gastas y más "warping" (curvatura de la pieza por temperatura) puedes tener.  En este valor parecen quedar rígidas y robustas. Cabe destacar que es recomendable usar una altura de capa muy fina, en mi caso 0.12mm para que los dientecitos salgan perfectos.  
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/64e3eeb74d6e7182318389a8c11214b14e8698d5/img/poleasImpresas.JPEG)  
  
También hay que asegurarse que los dientes han quedado bien. Para esto situamos la correa en el borde de la polea y comprobamos que asiente perfectamente y que no tenga huecos entre la correa y la pieza.  
  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/64e3eeb74d6e7182318389a8c11214b14e8698d5/img/pruebaPoleaDientes.JPEG)  

Como vemos han quedado espectacular por lo que recomiendo encarecidamente la página que usé para obtener el dibujo vectorial que extruí para crear la polea: [link](https://avtehnik.github.io/gt2-gear-genaretor/)   

### Otras piezas
He impreso esta pieza y me he dado cuenta de que he medido mal el tamaño de la tuerca, dándole 1mm de más. Como no quería tirar plástico, he realizado un adaptador para ver si podía salvarla y parece que ha quedado bien. En el diseño he puesto el tamaño correcto para que la siguiente vez que se imprima salga bien.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/048ae7ab6d0eb7a1a3e07cd3350e62c6fcf0b652/img/prefixM5.JPEG)   
![](https://github.com/RoboticsURJC/tfg-vperez/blob/048ae7ab6d0eb7a1a3e07cd3350e62c6fcf0b652/img/fixM5.JPEG)  
  
He impreso el espaciador de esta polea y ha quedado bastante bien. Esta pieza es muy simple no tiene mucho que contar, pero es clave para evitar que se salga la correa de la polea.  

### Problema diferencia de alturas en Z
// TODO
### Comenzando con la descripción del robot para el uso en moveIt, ROS y simuladores  
La descripción de los robots se suelen hacer en ficheros URDF o SDF. Tienen sus limitaciones con las cadenas cinemáticas cerradas pero nos vemos obligados a usarlos de momento en el ecosistema ROS. 

Un archivo xacro es una extensión de archivo utilizado en ROS, que permite generar archivos URDF de forma más eficiente y modular. Permite crear componentes reutilizables, es más legible que usar URDF puro y es más fácil de hacer cambios en él ya que está más ordenado y parametrizado.  
La sintaxis es parecida, por lo que no supone un gran problema para personas que ya saben usar URDF.  
La descripción de un link consta de los siguientes elementos (foto de internet):
![](https://github.com/RoboticsURJC/tfg-vperez/blob/09946c27b5a843130269398e6430cac5136f097c/img/linkParts.png)  

En cuanto al apartado visual, podemos hacer uso de figuras geométricas simples (cubo, esfera, cilindro) pero si el robot es complejo y queremos que el apartado visual esté logrado, tenemos que hacer uso de mallas. Al diseñar el robot en nuestro programa de diseño favorito, podremos exportarlo en Collada (.dae) o en (.stl) para tener una malla compatible con URDF. Recomiendo usar (.dae) porque incluye texturas/colores, en cambio (.stl) no. Si usamos (.stl) tendremos que darle color en el urdf a cada pieza lo que resulta engorroso.  

Primero, vamos a probar a exportar la base del robot. Luego exportaremos primer y segundo link. En vez de pieza a pieza es ir exportando los conjuntos de piezas que se muevan en el mismo bloque.  

Para hacer la prueba he realizado el siguiente fichero **_base.urdf.xacro_** :
```
<?xml version="1.0"?>
<robot name="g_arm">

  <!-- Definition of the base link -->
  <link name="base_link">
    <visual>
      <origin rpy="0 0 0" xyz="0 0 0" />
      <geometry>
        <mesh filename="package://g_arm_description/meshes/base.dae"/>
      </geometry>
  </visual>
  </link>

</robot>
``` 
Al cargar el fichero en el asistente de configuración de moveIt, sale así de pequeño. Pero podemos hacernos a la idea de que funciona.   
![](https://github.com/RoboticsURJC/tfg-vperez/blob/90bb096ec2cc4b10cf7253250cd7fa44254cedfa/img/SetupAssistantPrimerXacro.png)  

Quiero verlo en RViz para poder hacer zoom y verlo por todos lados. Para ello, he creado un launcher basado en el que utilizan en este [tutorial](https://docs.ros.org/en/humble/Tutorials/Intermediate/URDF/Building-a-Visual-Robot-Model-with-URDF-from-Scratch.html).  
Así se puede ver en RViz:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/0c05611326708f171de7656418c1b2731f1a4e1a/img/rvizBasePrimerIntento.gif)  
  
Se está publicando el estado del robot y su descripción en los correspondientes topics.

Consideraciones:    
He necesitado instalar los siguientes paquetes con: 
```
sudo apt install ros-humble-joint-state-publisher
sudo apt install ros-humble-joint-state-publisher-gui
```

### Nomenclatura Denavit–Hartenberg
Para definir los sistemas de referencia de cada articulación en brazos robóticos industriales, se usa esta nomenclatura.  Consiste en un algoritmo con pasos que hay que seguir para describir correctamente un manipulador.  
Me he basado en esta [web](https://www.ciencia-explicada.com/2013/02/parametrizacion-denavit-hartenberg-para.html) para seguir los pasos.  

#### Paso 1: Numerar los eslabones  
"Se llamará «0» a la «tierra», o base fija donde se ancla el robot. «1» el primer eslabón móvil, etc."  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/76c91765b37748e84ccae0c10f56fb5233ac80c6/img/DH_Links.png)   
  
#### Paso 2 y 3 y 4: Numerar las articulaciones y localizar el eje de cada articulación
"La «1» será el primer grado de libertad, y «n» el último."  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/76c91765b37748e84ccae0c10f56fb5233ac80c6/img/DH_Joints.png)  
  
#### Paso 5: Sistema de coordenadas cero.  
"Se sitúa el punto origen en cualquier punto a lo largo de Z0. La orientación de X0 e Y0 puede ser arbitraria, siempre que se respete evidentemente que XYZ sea un sistema dextrógiro"  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/66fbdf4507bf07e650ed32673ef3c702129f8fca/img/DH_Zero.png)  

#### Paso 6, 7 y 8: Resto de sistemas.
"Para el resto de sistemas i=1,…,N-1, colocar el punto origen en la intersección de Zi con la normal común a Zi y Zi+1. En caso de cortarse los dos ejes Z, colocarlo en ese punto de corte. En caso de ser paralelos, colocarlo en algún punto de la articulación i+1."  

"Cada Xi va en la dirección de la normal común a Zi−1 y Zi, en la dirección de Zi−1 hacia Zi."  

"Una vez situados los ejes Z y X, los Y tienen su direcciones determinadas por la restricción de formar un XYZ dextrógiro."   

#### Paso 9: Sistema del extremo del robot
"El n-ésimo sistema XYZ se coloca en el extremo del robot (herramienta), con su eje Z paralelo a Zn−1 y X e Y en cualquier dirección válida"  
En nuestro caso hacemos que el cuarto sistema de referencia sea el mismo que el sistema del extremo del robot. 
![](https://github.com/RoboticsURJC/tfg-vperez/blob/66fbdf4507bf07e650ed32673ef3c702129f8fca/img/DH_Sistemas.png)

#### Paso 10: Realizar la tabla DH  

Para esto necesitamos el tener la profundidad, hasta ahora teniamos dibujado los sistemas en 2D para visualizarlo más fácil. Usamos el programa CAD para sacar las distancias "d" y "a".  Se suele situar el centro de cada sistema en el centro de la pieza 3D. Pero si el sistema anterior es paralelo en z al nuevo, es irrelevante para el cálculo. 

- **Ángulos Theta:** Cada θi es el ángulo desde Xi−1 hasta Xi girando alrededor de Zi.  
- **Distancias d:** Cada  di es la distancia desde el sistema XYZ i-1 hasta la intersección de las normales común de  Zi−1 hacia Zi, a lo largo de  Zi−1.  
- **Distancias a:** Cada  ai es la longitud de dicha normal común.  
- **Ángulos Alfa:** Ángulo que hay que rotar Zi−1 para llegar a Zi, rotando alrededor de Xi.  

| Link  | Theta | d | a | Alpha |
|-------|-------|---|---|-------|
| 0->1 | $\theta_1$ | 130mm | 35mm | +90º|
| 1->2 | $\theta_2$ | 0mm | 170mm | 0º|
| 2->3 | $\theta_3$| 0mm | 170mm | 0º|
| 3->4 | $\theta_3$| 0mm| 0mm| 0ª|

### Consideraciones con el URDF
Es importante que el cero del archivo se sitúe donde se quiere que este el origen de ese link para que RVIZ coloque la TF ahí. Esto nos quitará muchos dolores de cabeza más adelante (estoy rehaciendo el URDF por esto). Esto es ir retirando los conjuntos de piezas de cada conjunto del robot e ir trasladándolos al (0,0) y exportarlo a (.dae).   
![](https://github.com/RoboticsURJC/tfg-vperez/blob/a52d7f7a3f00054851a68b636a1c3c7e46d8c73d/img/gif_ZeroPieza.gif)  
Los ficheros (.dae) rápido acaban pesando más de 100mb y esto hace que no se puedan subir al repositorio y que el robot entero pese 1GB!. Hay que optimizar esto.    
![](https://github.com/RoboticsURJC/tfg-vperez/blob/a52d7f7a3f00054851a68b636a1c3c7e46d8c73d/img/TeseladoX10.png)  
  
Aumentar este número hace disminuir el número de triángulos del modelo pero reduce el peso del fichero. Por ejemplo, cambiando la teselación de 1 a 10, reducimos en 10 el tamaño del archivo pero el modelo es prácticamente idéntico. Si bajamos más iremos perdiendo el detalle de las curvas.
Antes: 114MB -> Después: 12MB. El rviz ha pasado de 4fps a 15fps. Solo tengo dos piezas. No veo diferencia entre el modelo detallado y el optimizado. Por lo que aún se puede reducir más. Si lo veo conveniente más adelante lo reduciré.  

### Imprimiendo y montando el robot
![](https://github.com/RoboticsURJC/tfg-vperez/blob/9f552e948f363a3083757ee2b8ecd7feb3dfe2b9/img/TodasLasPiezas.JPEG)  
#### Probando a atornillar la placa a la base
![](https://github.com/RoboticsURJC/tfg-vperez/blob/182a919a79ec6fe6756bf1b6b4d3fcd5b30ede8c/img/MostrandoPlacaEnBase.gif)  
Queda bastante firme. Los agujeros concuerdan bien. He podido hacer que queden tan bien centrados debido a que las medidas de la pcb están publicadas en el repositorio de la placa.  
#### Así queda montada la biela del tercer joint
![](https://github.com/RoboticsURJC/tfg-vperez/blob/182a919a79ec6fe6756bf1b6b4d3fcd5b30ede8c/img/MostrandoLink2BielaEnBase.gif)
#### La base (parte de arriba)
El ventilador encaja a la perfección y queda mucho más robusto de lo esperado. Hay que tener un poco de maña para alinear bien las tuercas del ventilador pero acaba encajando bien. El tope queda robusto. Quizás con 3 o 4 tornillos se hubiese podido fijar la polea al círculo rojo, pero con 6 quedará aún más sólido.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/670f6606156842b9a3b006f0beb2a6cd82079cd2/img/MostrandoBase.gif)

#### End-Effector
He montado esta parte para comprobar si los rodamientos funcionan bien así. Y efectivamente van muy bien, el espaciador que hay en su interior ayuda a q no se fuerce el rodamiento lateralmente. He usado arandelas para separar las piezas móviles y he apretado bien los tornillos con tuercas auto blocantes. Hay que asegurarse que se aprietan bien sin llegar a bloquear el eje.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/7f3e4b3f9dc7dbc1ba6d20582c6cd5ffdf5146f9/img/MostrandoArticulacionEndEffector.gif)  

#### Probando la correa de 252mm
Quiero probar si el cálculo que hice mediante el uso del contorno de la curva de bezier que dibujé sirve para estimar el tamaño de la correa que debemos usar.  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/4007276cba368b34b16e8f7ddc74c3ac07f2dcbc/img/MostrandoCorreaYMotor252mm.gif)  
Como vemos queda en el centro (en el sitio donde hice el dibujo) por lo que es exacto al 100%. Se puede usar correas un poco más cortas o un poco más largas. Se mueve bien y con agarre gracias al rodamiento que redirige la correa.  
El único problema aquí es que un tornillo de 16mm es demasiado largo y toca el fondo del agujero roscado del motor antes de apretar del todo. Una idea es poner varias arandelas y otra forma es haciendo un espaciador en condiciones.
Así quedaría:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/b8db3992f95ce8c81026f4b49cc8e89762116b06/img/SolucionMotorTornilloCorto.png)  
Acompaña al motor en su movimiento, espacia lo suficiente como para usar tornillos más comunes y hace de arandela para repartir la presión del tornillo apretado sobre más superficie y no hundir el PLA.

#### Pesando el link 2  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/2b6908526cd97e237d97099f37371571864f08e4/img/PesoLink2.JPEG)  
No está mal. Con los tornillos que lo unen al link 1, está en 183g. (El objetivo era mantenerlo por debajo de 300g). Pero todavía queda la "tool" que le conectemos.

#### Probando la nueva pieza en L que fija el motor
![](https://github.com/RoboticsURJC/tfg-vperez/blob/97d9d443452f6bb1eb26ad8d5b33ee0fb57d0572/img/MecanismoTension.gif)  

#### Pendant
Un pendant es un control remoto que permite a un operador controlar un brazo robótico de forma manual. Generalmente, se trata de un dispositivo portátil con botones, interruptores y joysticks que permite al operador del robot controlar los movimientos y las acciones del brazo robótico de forma intuitiva. 
En nuestro caso vamos a hacer una aplicación que haga de pendant. Posteriormente, haciendo un "remapeo" de teclas se podría implementar con botones o similares.  
  
Para ello voy a hacer uso de Tkinter y pyhton para lograr una interfaz muy simple que utilice las librerías que he creado para comunicarse con el robot. Esta aplicación es muy útil para el usuario ya que permite controlar manualmente con delicadeza el robot y colocarlo en una determinada posición. Además, es muy útil para mi ya que puedo ir desarrollando el robot y probar que todo se mueve tal y como debe de una forma sencilla.  
  
La aplicación debe de ser simple, en este caso permite mover cada joint por separado y mover el end-effector en XYZ usando la cinemática inversa.  
Así queda la primera versión:  
![](https://github.com/RoboticsURJC/tfg-vperez/blob/8f1a9df29d8a336b1fdb04392038fcbe14cd5312/img/PendantFirstView.gif)  
Todavía queda añadirle el backend para que se comunique con el robot. Esto es solo el apartado visual de la app.

