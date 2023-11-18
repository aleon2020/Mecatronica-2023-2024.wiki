# 1. Conceptos vistos durante la clase (15-11-2023)

En este conjunto de cuatro sesiones impartidas por el profesor Juan Sebastian Cely Gutiérrez, se nos ha hecho una presentación sobre un proyecto de la vida real que él mismo ha realizado, en el cual ha utilizado conceptos y técnicas de Mecatrónica para llevarlo a cabo.

En esta página de la wiki se encuentra un resumen de lo visto durante esta primera sesión, cuyo contenido viene completo en las diapositivas 'Mecatrónica en un Proyecto Real (Sesión 2).pdf', dentro del directorio 'Sesión Especial 2 Mecatrónica' de este repositorio de Github.

# 2. Diseño mecánico

## 2.1 Material, geometría y forma

Se ha optado por un diseño de tipo modular, ya que se plantea poder añadir nuevos elementos en la estructura base. Es por eso que cada módulo está compuesto por un nuevo submodulo de un diseño fabricado por CNC.

El material elegido para este caso es PVC-U (Cloruro de Polivinilo), presentado en planchas de diferente grosor. Para el caso particular se eligieron planchas de 1 cm de grosor, lo que facilitó el diseño y la fabricación de las piezas. La unión entre los diferentes elementos es a través de tornillos de acero inoxidable DIN 912.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%202/Imagen%20Material,%20Geometr%C3%ADa%20y%20Forma.png?raw=true">
</p>

## 2.2 Elementos prefabricados

Para los estancos, donde va a ir alojada la mayor cantidad de electrónica del robot, se ha optado por dispositivos de la empresa BlueRobotics. Dichos elementos cuentan con todos los accesorios para poder interconectar elementos a través de los penetradores de sus tapas. La profundidad garantizada es de 150 metros.

Los accesorios ofrecidos para estos dispositivos varían desde las tapas, que pueden ser en acrílico o en aluminio. Los soportes toroidales garantizan que la estanqueidad y los penetradores pueden ser de varios tipos.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%202/Imagen%20Elementos%20Prefabricados.png?raw=true">
</p>

## 2.3 Diseño estructural

Es cierto que la fuerza para el desplazamiento la van a ejercer impulsores. La orientación de los impulsores puede contribuir en mayor o menor medida a otro tipo de desplazamientos debido a la cinemática del cuerpo sumergido.

Para ello se ha concebido la idea de poder reorientar los impulsores a conveniencia de la aplicación. Para tal fin se propone un punto de articulación que se encuentra fijo en función de 5 diferentes inclinaciones elegidas para los impulsores.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%202/Imagen%20Dise%C3%B1o%20Estructural.png?raw=true">
</p>

## 2.4 Fabricación

Para la fabricación del robot, se usaron equipos que el grupo posee, como impresoras 3D y una Fresadora CNC. El uso de estos equipos reduce los costes de fabricación del prototipo.

## 2.5 Ensamblaje

Teniendo todas las piezas, tanto las diseñadas como las adquiridas, se hace el ensamblaje de las mismas, obteniendo como tal la estructura base donde irán la electrónica y los actuadores.

# 3. Diseño electrónico

## 3.1 Ordenador a bordo

Se ha planteado el uso de un esquema en donde un ordenador central distribuye datos y recopila información desde los sensores.

Se ha usado a su vez una tarjeta de autopiloto, para la que se utilizó un sónar, cámaras, y un sensor de fugas y profundidad.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%202/Imagen%20Ordenador%20a%20Bordo.png?raw=true">
</p>

## 3.2 Autopiloto

Para este caso se requería una tarjeta que fuese capaz de gestionar las señales provenientes de la IMU y enviar información a los actuadores, o en su defecto una señal de control.

Se eligió el PixHawk debido a que cuenta con software capaz de realizar las tareas requeridas, además de tener las interfaces necesarias para poder conectar la mayor cantidad de dispositivos presentes en la arquitectura propuesta.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%202/Imagen%20Autopiloto.png?raw=true">
</p>

## 3.3 Sensor de fugas y profundidad

Para evitar tener fugas en los estancos, se ha elegido un sensor que tiene la capacidad de detectar las fugas desde 4 puntos diferentes. Dichas fugas se detectan generando continuidad en cada uno de los puntos de medición. La comunicación de la señal de fuga es enviada como un valor digital.

EL sensor de profundidad elegido corresponde al sensor Bar30 de la empresa BlueRobotics. Este sensor cuenta con la capacidad de medir hasta 300 metros de profundidad con una resolución de 2 milímetros La información que enviá lo hace a través del protocolo i2C.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%202/Imagen%20Sensor%20de%20Fugas%20y%20Profundidad.png?raw=true">
</p>

## 3.4 Sonar

Se opto por un sónar de barrido lateral, que usa tecnología CHIRP centrada a 700 KHz. Este se puede conectar usando RS232/RS485.

Puede medir en 360º hasta una distancia de 75 metros de longitud. La profundidad de trabajo supera los 750 metros.

EL voltaje de operación comprende desde los 12 hasta los 48 VDC.

El rango de resolución podría llegar a dar resultados de 7.5 mm.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%202/Imagen%20Sonar.png?raw=true">
</p>

## 3.5 Cámaras RGB

Se han elegido dos cámaras RGB para tener capacidad de visión desde el robot.

Para la parte frontal se ha elegido una cámara marca Genius con resolución 1080p.

Para la parte inferior se ha optado por una cámara web HP de resolución VGA (640x480).

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%202/Imagen%20C%C3%A1maras%20RGB.png?raw=true">
</p>

## 3.6 Thrusters

Los impulsores seleccionados son los T200 de la empresa BlueRobotics. Estos impulsores se encuentran caracterizados por el fabricante y permiten tener la relación entre una señal de PWM y el empuje que realizan. Está relación tendrá que estar programa en el sistema de control del robot.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%202/Imagen%20Thrusters.png?raw=true">
</p>

La relación del empuje y de la señal PWM es gestionada a nivel físico por la tarjeta del autopiloto, por lo que los impulsores reciben esta señal de control desde el autopiloto.

## 3.7 Estructura de Potencia

Esquema de conexiones de la estación en tierra del robot. Las dos líneas de potencia y una de datos. A la estación en tierra le llega una linea de 220 Voltios, ésta deriva la potencia a cada una de las fuentes de potencia, una de 12 y otra de 24 voltios, a su vez que da energía al router y a los dispositivos conectados para operar al robot.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%202/Imagen%20Estructura%20de%20Potencia.png?raw=true">
</p>

## 3.8 Pruebas del Prototipo

Prototipo de UDRobot en diferentes escenarios:

a) Con un gancho en la parte inferior
b) vista lateral en una prueba
c) vista lateral Con el propulsor en diferente orientación
d) vista detallada del brazo que agarra una pelota
e) una inmersión con un buzo
f) llevar una botella con un gancho
g) agarrar una planta
h) agarrar una pelota
i) agarrar una botella

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%202/Imagen%20Pruebas%20del%20Prototipo.png?raw=true">
</p>

## 3.9 Reconocimiento Autodesk

Autodesk hizo un reconocimiento por llevar a cabo todo el sistema CAE, el cual contempla diseño, simulación y fabricación asistida por ordenador.