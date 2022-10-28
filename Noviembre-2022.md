# Geometría Ackermann
Recuso: https://github.com/RoboticsURJC/tfg-vperez/blob/974f296c118876ada308d24a28e05b89db4f90f7/images/ackerman.jpeg

El Principio de dirección de Ackerman define la geometría que se aplica a todos los vehículos (dos o cuatro ruedas motrices) para permitir que se genere el ángulo de giro correcto de los volantes al tomar una esquina o una curva.
![](https://github.com/RoboticsURJC/tfg-vperez/blob/974f296c118876ada308d24a28e05b89db4f90f7/images/ackerman.jpeg)
¿Cómo funciona?
Para el correcto funcionamiento de la dirección, cada rueda delantera tiene que tener un ángulo concreto de tal manera que las rectas perpendiculares a cada rueda se corten en un mismo punto C, que pasará a ser el centro de giro. Es importante que las ruedas delanteras no sean paralelas ya si ambas ruedas giraran en la misma cantidad, la rueda interior se deslizaría y disminuiría la efectividad de la dirección. 

# Simulación de un coche con dirección de Ackerman

Para simular el vehículo vamos a usar el famoso simulador [Gazebo](https://gazebosim.org/home). 