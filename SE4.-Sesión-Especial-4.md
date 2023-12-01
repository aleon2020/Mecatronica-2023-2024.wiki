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

## 2.5 Simulación numérica

Para determinados casos, el conocimiento del comportamiento dinámico a partir de simulación numérica permite hacer un análisis sin la suficiente carga computacional que requiere una simulación con componentes gráficos.

En este caso, se hace el análisis de diversos modelos propuestos para hacer el análisis dinámico del comportamiento del robot en el agua. Estos modelos permitían proponer esquemas de control que no son propiamente conocidos sin el modelo dinámico.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%204/Imagen%20Simulaci%C3%B3n%20Num%C3%A9rica.png?raw=true">
</p>

## 2.6 Interfaz web

Aunque el robot puede ser controlado desde la terminal, se ha diseñado una interfaz web que permite hacer una interacción gráfica con el robot. Esto es posible haciendo uso de un brigde de ROS para la conexión web.

## 2.7 Casos de uso

Para el de la web App se puede interactuar con el robot en diversos modos. Su estructura está dividida en cuatro paquetes básicos y un paquete especial de configuración.

Desde la página web se pueden hacer validaciones básicas de funcionamiento, como el accionamiento del comportamiento del robot.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%204/Imagen%20Casos%20de%20Uso%20(1).png?raw=true">
</p>

La interacción con la garra también es posible con el usuario.

El robot por sí solo no puede accionar la garra. El usuario tiene la potestad de abrir o cerrar la garra y de bajar o subir el brazo.

Para lograr este proceso, se determinó dejar el brazo como un agente independiente, el cual tiene una estructura de software diferente.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%204/Imagen%20Casos%20de%20Uso%20(2).png?raw=true">
</p>

# 3. Validaciones

## 3.1 Usando un gancho

Se hizo una aproximación del uso de un gancho para recoger la botella en la piscina del laboratorio. Para ello, la metodología utilizada contemplaba tres escenarios:

a) El robot desde una posición de estabilidad.

b) Se hace una aproximación usando un mando para controlar el robot, donde la realimentación al piloto es visual por cámaras a bordo.

c) Se pilota el robot de tal manera que se pueda hacer un recorrido con la botella como carga.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%204/Imagen%20Usando%20un%20Gancho%20(1).png?raw=true">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%204/Imagen%20Usando%20un%20Gancho%20(2).png?raw=true">
</p>

## 3.2 Agarrar objetos con la garra

Al hace uso de la garra, la geometría de los objetos a recoger es más amplia.

El experimento consistió en cuatro etapas:

1) El robot estabilizado.

2) Aproximación y captura del objeto con la garra usando realimentación visual con las cámaras a bordo para el piloto.

3) Elevación del robot a una profundidad prudente.

4) Liberación del objeto.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%204/Imagen%20Agarrar%20Objetos%20con%20la%20Garra.png?raw=true">
</p>

## 3.3 Agarrando una esfera

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%204/Imagen%20Agarrando%20una%20Esfera.png?raw=true">
</p>

## 3.4 Agarrando una botella

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%204/Imagen%20Agarrando%20una%20Botella.png?raw=true">
</p>

## 3.5 Agarrando una planta

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%204/Imagen%20Agarrando%20una%20Planta.png?raw=true">
</p>

## 3.6 Trabajos futuros

Dotarles de mejores y mayores capacidades de movilidad, por ejemplo, implementándole patas al robot. Este trabajo está inscrito en el proyecto LegSub PGC2018-095939-B-I00.

A partir del desarrollo de esta tesis se desarrollan dos grandes áreas, donde se pueden concentrar esfuerzos:

La primera consiste en mejorar los componentes técnicos que generaron conflictos y se detectaron en las pruebas de manipulación (electrónica de potencia, fuentes de alimentación, señales sensoriales y capacidad de cómputo).

La segunda consiste en el manejo del tipo de controladores para éstas aplicaciones que puedan realizar trayectorias óptimas (estabilidad, robustez Y tiempos de estabilización).

Teniendo mejores estrategias de control, se puede plantear la generación óptima de trayectorias a partir del uso eficiente basado en el modelo, teniendo en cuenta estados de orden superior.