# 1. Conceptos vistos durante la clase (20-11-2023)

En este conjunto de cuatro sesiones impartidas por el profesor Juan Sebastian Cely Gutiérrez, se nos ha hecho una presentación sobre un proyecto de la vida real que él mismo ha realizado, en el cual ha utilizado conceptos y técnicas de Mecatrónica para llevarlo a cabo.

En esta página de la wiki se encuentra un resumen de lo visto durante esta primera sesión, cuyo contenido viene completo en las diapositivas 'Mecatrónica en un Proyecto Real (Sesión 3).pdf', dentro del directorio 'Sesión Especial 3' de este repositorio de Github.

# 2. Sistema de manipulación

## 2.1 Problemas de la transferencia de potencia

A inicios del proyecto se propuso un brazo robótico para ser acoplado en la parte inferior del robot. Esto permitiría dotar al robot de capacidades de manipulación. Sin embargo, los motores para cada articulación tendrían que estar expuestos al agua y a profundidades de más de 5 metros durante periodos prolongados de tiempo.

Es por esta razón que la transferencia de potencia en este caso se debería de hacer mediante un sistema que sea estanco y no permita que el agua acceda a su interior.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Problemas%20de%20Transferencia%20de%20Potencia.png?raw=true">
</p>

## 2.2 Sistema propuesto

Se ha propuesto un sistema donde un motor eléctrico de desplazamiento lineal transfiera la potencia a un actuador hidráulico, donde el desplazamiento del fluido no comprensible se vea reflejado en un actuador hidráulico conectado al otro lado del conducto de aceite, donde dicho actuador está ejerciendo un movimiento a una carga previamente configurada.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Sistema%20Propuesto.png?raw=true">
</p>

## 2.3 Testbench y validación

Se propuso como plataforma de validación un esquema donde los cilindros están conectados por dos lineas hidráulicas.

Un motor de desplazamiento longitudinal transfiere el movimiento al cilindro de entrada, donde un sensor de longitud mide el desplazamiento del vástago del cilindro de salida, y que a su vez dicho motor contacta con una celda de carga para medir la fuerza.

El motor es gestionado por una tarjeta Arduino que envía señales a un driver propio del motor a pasos.

El valor de la fuerza ejercida por el cilindro de salida es medido por una celda de carga que se mide usando una tarjeta de adquisición de voltaje diferencial, que está conectada a una MyRio de Ni, la cual es visualizada en Labview.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Testbench%20y%20Validaci%C3%B3n.png?raw=true">
</p>

## 2.4 Identificación del sistema

El proceso de identificación se baso no solo en los desplazamientos de salida respecto a los de entrada, sino en la relación entre el desplazamiento en la entrada y la fuerza que se realiza en la salida.

El sistema identificado es un sistema de segundo orden con sobreimpulso que fue controlado con un controlador del tipo PD.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Identificaci%C3%B3n%20del%20Sistema.png?raw=true">
</p>

## 2.5 Resultado y análisis

Encontramos que los movimientos de los motores eléctricos podían desplazar el aceite en las lineas hidráulicas y así transferir la potencia mecánica al actuador distante.

Esto nos abrió la posibilidad de proponer esta metodología como una nueva forma de transferir potencia en mecanismos bajo el agua.

El poseer 2 grados de libertad más la garra era sobredimensionado, por lo que se tenía que reducir un grado para el sistema final.

Las burbujas en las lineas hidráulicas generan pérdidas de potencia ya que el aire en ellas es compresible, además que éstas tienen que garantizar un sellado hidráulico, y si es posible contar con acumuladores en cada línea.

## 2.6 Patente

En vista que se evidenció la utilidad del sistema propuesto para ser utilizado en condiciones subacuaticas, se propuso hacer una patente para así proteger la nueva creación.

Aunque el sistema conserva cierta similitud con los que suelen usar los sistemas de las grúas o de las máquinas de la construcción, la ventaja es que no se requiere un sistema que garantice la presión en la linea hidráulica.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Patente.png?raw=true">
</p>

## 2.7 Dimensionamiento

Las longitudes se eligieron de acuerdo a un dimensionamiento realizado en el software Geogebra. Con ello se realizaron varias pruebas respecto a los ángulos y longitudes requeridas.

Las diferentes configuraciones de longitudes permitían elegir unas longitudes que satisfacen lo deseado en términos de operatividad.

Este dimensionamiento solo permite elegir unas distancias y visualizar unos ángulos, pero en ningún momento es posible determinar fuerzas.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Dimensionamiento.png?raw=true">
</p>

## 2.8 Dinámica del mecanismo

Para realizar el diseño geométrico del brazo, se optó por hacer una simulación dinámica y así dimensionar los motores. Dicha simulación se realizo con el componente dinámico de Inventor Autodesk.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Din%C3%A1mica%20del%20Mecanismo.png?raw=true">
</p>

## 2.9 Selección de motores

La selección de motores estuvo basada en los valores más elevados del par que debería realizar cada una de las articulaciones en el modelo dinámico aproximado.

Para obtener los valores más elevados se puede realizar de varias formas, siendo la de movimientos en situaciones extremos la usada para este caso. No es válido contemplar sólo los valores estáticos.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Selecci%C3%B3n%20de%20Motores.png?raw=true">
</p>

## 2.10 Diseño mecánico

Para este caso el diseño propuesto estuvo restringido a los valores estimados en la simulación dinámica. Sin embargo, fue un proceso iterativo con minimas correcciones.

Los valores de la longitud de cada uno de los eslabones de la garra fueron pensados para que pudiera agarrar una esfera de 8 cm de diámetro, el cual es un valor que coincide con los estándares de la ergonomía.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Dise%C3%B1o%20Mec%C3%A1nico.png?raw=true">
</p>

## 2.11 Diseño electrónico

A continuación se muestra un esquema donde se visualiza qué componentes se encuentran dentro del cilindro de manipulación y cuáles se encuentran en el exterior del robot.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Dise%C3%B1o%20Electr%C3%B3nico.png?raw=true">
</p>

## 2.12 Fabricación y montaje

a) Vista superior del cilindro principal.

b) Vista inferior del cilindro principal.

c) Vista superior del cilindro de manipulación.

d) Vista lateral del cilindro de manipulación.

e) Brazo y garra antes de ser instalados en el robot.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Fabricaci%C3%B3n%20y%20Montaje.png?raw=true">
</p>

## 2.13 Validación

Se logro hacer la implementación en el robot. Esto requirió insertar en el tubo dedicado a la tecnología del brazo, toda la electrónica y los sistemas de transmisión de potencia.

El sistema permitía hacer los desplazamientos proyectados, lo que permitiría hacer la puesta en marcha de las pruebas en el tanque.

# 3. Sistema de control

## 3.1 Definición de pruebas

Como un esquema general se planteó hacer un controlador desacoplado, ya que cada uno de los subsistemas obtenidos lo permite.

Para el caso del control geométrico la implementación se hace solo en dos subsistemas.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Definici%C3%B3n%20de%20Pruebas.png?raw=true">
</p>

## 3.2 Metodología

Se plantearon dos metodologías para validar cada controlador: Una referente a la reacción frente a perturbación, y otra referente a la capacidad seguir una trayectoria en cada estado.

A su vez, cada metodología consistía en 3 pasos (inicio, ejecución y fin), cada uno con tiempos delimitados.

## 3.3 Acceleration Feedback Controller

El controlador por realimentación de la aceleración consiste en un controlador PD con una realimentación de aceleración y una compensación de la entrada.

Este controlador no es aplicable a modelos con efectos cruzados.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Acceleration%20Feedback%20Controller%20(1).png?raw=true">
</p>

Estas gráficas representan los resultados para lograr la estabilidad del Acceleration Feedback Controller, tanto en profundidad como en orientación:

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Acceleration%20Feedback%20Controller%20(2).png?raw=true">
</p>

Mientras que estas gráficas muestran los resultados para lograr un seguimiento correcto del Acceleration Feedback Controller, tanto en profundidad como en orientación:

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Acceleration%20Feedback%20Controller%20(3).png?raw=true">
</p>

## 3.4 Feedback Linearization Controller

Denominado como el control por realimentación de la linealización, también conocido en la robótica como el control de par calculado.

Teniendo el modelo en una forma canónicamente controlable, se desea llevar la derivada del estado de mayor orden a una dinámica deseada.

La convergencia del controlador se evalúa por el teorema de Barbalat.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Feedback%20Linearization%20Controller%20(1).png?raw=true">
</p>

Estas gráficas representan los resultados para lograr la estabilidad del Feedback Linearization Controller, tanto en profundidad como en orientación:

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Feedback%20Linearization%20Controller%20(2).png?raw=true">
</p>

Mientras que estas gráficas muestran los resultados para lograr un seguimiento correcto del Feedback Linearization Controller, tanto en profundidad como en orientación:

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Feedback%20Linearization%20Controller%20(3).png?raw=true">
</p>

## 3.5 Sliding Mode Control

Controlador ampliamente usado en sistemas no lineales.

Su funcionamiento se basa en llevar la dinámica del sistema a una representación geométrica conocida desde una superficie de deslizamiento.

El controlador tiene que cambiar su estructura de acuerdo a la fase en la que se encuentre.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Sliding%20Mode%20Control%20(1).png?raw=true">
</p>

Estas gráficas representan los resultados para lograr la estabilidad del Sliding Mode Control, tanto en profundidad como en orientación:

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Sliding%20Mode%20Control%20(2).png?raw=true">
</p>

Mientras que estas gráficas muestran los resultados para lograr un seguimiento correcto del Sliding Mode Control, tanto en profundidad como en orientación:

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Sliding%20Mode%20Control%20(3).png?raw=true">
</p>

## 3.6 Control geométrico

La formulación del control geométrico se basa en la proyección de un vector deseado de orientación al ser comparado con el vector actual del robot.

Esta comparación se puede hacer de forma directa.

Para hacer la transformación se usa el operador hat (^) y el operador vee (⋁), que son algunos de los operadores más usados en el álgebra geométrica.

La formulación del controlador está dada por la obtención de la proyección de la orientación del robot.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Control%20Geom%C3%A9trico%20(1).png?raw=true">
</p>

Con esto, se puede representar un esquema de controlador aproximado.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Control%20Geom%C3%A9trico%20(2).png?raw=true">
</p>

El esquema no necesita modelos desacoplados, generalmente sólo basta con unos parámetros del sistema.

Estas gráficas representan los resultados para lograr la estabilidad del control geométrico, tanto en profundidad como en orientación:

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Control%20Geom%C3%A9trico%20(3).png?raw=true">
</p>

Mientras que estas gráficas muestran los resultados para lograr un seguimiento correcto del control geométrico, tanto en profundidad como en orientación:

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Control%20Geom%C3%A9trico%20(4).png?raw=true">
</p>

## 3.7 Errores

En la primera tabla se pueden visualizar los errores generados por las pruebas de perturbación del sistema.

Esta prueba logra determinar la robustez respecto a otros controladores probados en los experimentos.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Errores%20(1).png?raw=true">
</p>

En la segunda tabla están visibles los resultados para el seguimiento de trayectorias. 

Los valores aquí visualizados permiten inferir que tan capaz es el robot, usando cada uno de los controles, de seguir unos valores para cada coordenada asignada al mismo.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%203/Imagen%20Errores%20(2).png?raw=true">
</p>