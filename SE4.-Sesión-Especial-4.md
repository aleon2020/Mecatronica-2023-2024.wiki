# 1. Conceptos vistos durante la clase (27-11-2023)

En este conjunto de cuatro sesiones impartidas por el profesor Juan Sebastian Cely Gutiérrez, se nos ha hecho una presentación sobre un proyecto de la vida real que él mismo ha realizado, en el cual ha utilizado conceptos y técnicas de Mecatrónica para llevarlo a cabo.

En esta página de la wiki se encuentra un resumen de lo visto durante esta cuarta y última sesión, cuyo contenido viene completo en las diapositivas 'Mecatrónica en un Proyecto Real (Sesión 4).pdf', dentro del directorio 'Sesión Especial 4' de este repositorio de Github.

# 2. Arquitectura software

## 2.1 Estructura interna

La estructura del software está basada en ROS1, por lo que se tuvo que crear un paquete en el que se encuentra el software del robot.

Algunos elementos como los sensores y la comunicación con el autopiloto tienen paquetes externos al realizado para el robot.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%204/Imagen%20Estructura%20Interna.png?raw=true">
</p>

## 2.2 Simulación en Gazebo y RViz

a) Simulación del robot con garra usando Gazebo.

b) Simulación del robot con un gancho usando Gazebo.

c) Visualización usando Rviz.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%204/Imagen%20Simulaci%C3%B3n%20en%20Gazebo%20y%20RViz.png?raw=true">
</p>

## 2.3 Conexión externa a ROS

Para conectarse a la red de ROS se usaron diferentes conexiones a través de “bridges”. Esto permitía tener una comunicación externa con elementos que no pertenecían de forma nativa al ecosistema ROS.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%204/Imagen%20Conexi%C3%B3n%20Externa%20a%20ROS.png?raw=true">
</p>

## 2.4 Operación del robot

La puesta en marcha del robot podía realizarse a través de la terminal, y usando los componentes de control de Simulink. Esto permitía controlar al agente desde un elemento externo de ROS.