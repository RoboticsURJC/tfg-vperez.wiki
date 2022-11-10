# Geometría Ackermann
Recuso: https://github.com/RoboticsURJC/tfg-vperez/blob/974f296c118876ada308d24a28e05b89db4f90f7/images/ackerman.jpeg

El Principio de dirección de Ackerman define la geometría que se aplica a todos los vehículos (dos o cuatro ruedas motrices) para permitir que se genere el ángulo de giro correcto de los volantes al tomar una esquina o una curva.
![](https://github.com/RoboticsURJC/tfg-vperez/blob/974f296c118876ada308d24a28e05b89db4f90f7/images/ackerman.jpeg)
¿Cómo funciona?
Para el correcto funcionamiento de la dirección, cada rueda delantera tiene que tener un ángulo concreto de tal manera que las rectas perpendiculares a cada rueda se corten en un mismo punto C, que pasará a ser el centro de giro. Es importante que las ruedas delanteras no sean paralelas ya si ambas ruedas giraran en la misma cantidad, la rueda interior se deslizaría y disminuiría la efectividad de la dirección. 

# Simulación de un coche con dirección de Ackerman

Para simular el vehículo vamos a usar el simulador [Gazebo](https://gazebosim.org/home). 

## CitySim
Como primera toma de contacto, voy a tratar de hacer funcionar el mundo de [citySim](https://github.com/osrf/citysim).

Para usarlo:

Nos descargamos el repositorio de citySim

Dentro del directorio raíz del repositorio hacemos:
```
mkdir build
cd build
cmake ..
make install
```

Tras tratar de compilar el repositorio, falla con este error:
```
CMake Error at CMakeLists.txt:29 (find_package):
  Could not find a configuration file for package "gazebo" that is compatible
  with requested version "9".

  The following configuration files were considered but not accepted:

    /usr/lib/x86_64-linux-gnu/cmake/gazebo/gazebo-config.cmake, version: 11.10.2
    /lib/x86_64-linux-gnu/cmake/gazebo/gazebo-config.cmake, version: 11.10.2
```
Como vemos, citySim requiere de tener gazebo version 9 instalado. Parece no aceptar gazebo 11 (instalado).

Antes de instalar gazebo 9, he tratado de modificar la parte del _CMakeLists.txt_ en la cual se establece la versión requerida de Gazebo.
Cambiando _find_package(gazebo 9 REQUIRED)_ por _find_package(gazebo 11 REQUIRED)_

El resultado es:
```
/home/vidi/tfg/citysim/plugins/TrafficLightsGUIPlugin.cc: In member function ‘void gazebo::TrafficLightsGUIPlugin::OnKeyPress(ConstAnyPtr&)’:
/home/vidi/tfg/citysim/plugins/TrafficLightsGUIPlugin.cc:80:52: error: incomplete type ‘gazebo::common::Color’ used in nested name specifier
   80 |   auto red = std::make_pair(gazebo::common::Color::Red, "red");
```
No compila. Gazebo 11 no sigue la sintaxis debida. Para solucionar esto, hay que modificar el código de citysim.



Para actualizar el mundo de ejemplo, ejecutamos el generador del mundo:
```
cd worlds
erb simple_city.world.erb > simple_city.world
```

## Solo el [Toyota](https://github.com/osrf/car_demo) de CitySim
Como el fallo, en principio, lo da en el plugin del semáforo, voy a intentar hacer funcionar el paquete del coche sin más.
Este paquete es muy viejo (Se hizo para ubuntu 16.04 y Ros1 Kinetic). En principio la demo corre en un docker. El nvidia-docker que requiere, además está deprecated.
Hay que modificarlo:
- Necesito la descripción del modelo: Se encuentra en **/prius_description** (Además tiene los modelos de cada parte por separado)
- Necesito un plugin que sea capaz de leer de un topic un cierto formato de mensaje M que mueva en el mundo de gazebo cada joint: En principio, hay uno en **/car_demo/plugins** (Habrá que extraerlo de ahí y aprender a usarlo/modificarlo para gazebo11 y ros2).
- Necesito el formato de mensaje M: Este se encuentra en **/prius_msgs**.
- Necesito un launcher que lanze tanto el modelo del coche, como los plugins necesarios.

El reto aquí reside en conseguir hacer funcionar un paquete bastante antiguo, en Ubuntu 22.04 ROS2 Humble y gazebo11. (Todo actualizado).

Para crear el nuevo paquete, he usado esta [fuente](https://automaticaddison.com/organizing-files-and-folders-inside-a-ros-2-package/) y [fuente](https://automaticaddison.com/how-to-load-a-world-file-into-gazebo-ros-2/) para hacerme a la idea de cómo es un paquete bien estructurado en ROS2.

Creamos el paquete de ROS2 con:  

`
ros2 pkg create "car_sim2" --dependencies rclcpp"
`
Un gran reto es conseguir mover el coche en gazebo11 usando los topics de ROS2.
El plugin existente está hecho para ROS1 y es extenso. Además usa la API de gazebo9.

Para convertir un .urdf a .sdf
sudo gz sdf -p prius.urdf > prius.sdf

para que me lo admita gazebo:
models/nombres/

model.sdf
model.config
https://github.com/NovoG93/car_demo

