# 1. Conceptos vistos durante la clase (13-11-2023)

En este conjunto de cuatro sesiones impartidas por el profesor Juan Sebastian Cely Gutiérrez, se nos ha hecho una presentación sobre un proyecto que él mismo ha realizado, en el cual ha utilizado conceptos y técnicas de Mecatrónica para llevarlo a cabo.

En esta página de la wiki se encuentra un resumen de lo visto durante esta primera sesión, cuyo contenido viene completo en las diapositivas 'Mecatrónica en un Proyecto Real (Sesión 1).pdf', dentro del directorio 'Sesión Especial 1' de este repositorio de Github.

# 2. Definiciones de Mecatrónica

Según D. M. Auslander, la Mecatrónica es la aplicación de la toma de decisiones complejas al funcionamiento de sistemas físicos.

Según el IEEE, es la integración de la ingeniería mecánica con la electrónica y el control de una computadora inteligente en el diseño y fabricación de productos y procesos industriales.

Según J.A. Rietdijk, es la combinación sinérgica de la ingeniería mecánica de precisión, control electrónico y los sistemas inteligentes en el diseño de productos y procesos de manufactura.

# 3. Descripción UDrone

## 3.1 Problema

Existen territorios en el planeta en los cuales las condiciones para el cultivo no son las ideales y su población pasa hambre, según datos del FAO.

Tener cultivos en el agua puede permitir usar superficies donde tradicionalmente no se cultiva.

Ya hay propuestas para hacer uso de productos extraídos de cultivos bajo el agua con calidades elevadas para el consumo humano.

A los buzos les cuesta trabajar a mucha profundidad, además que son tareas repetitivas y de riesgo.

## 3.2 Underwater Vehicle Manipulator System (UVMS)

La necesidad de tener una plataforma robótica móvil subacuatica con capacidades de manipulación.

Su definición no es exclusiva, por ejemplo, un ROV con un brazo es un UVMS.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20UVMS.png?raw=true">
</p>

## 3.3 Justificación

Todo está basado en la experiencia del grupo de investigación en lo referente a robots subacuáticos, donde se propuso un sistema robótico heterogéneo.

Problemas en La manipulación de pequeños objetos y desplazamientos cortos.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Justificaci%C3%B3n.png?raw=true">
</p>

## 3.4 Objetivos

* Diseño y construcción de un robot submarino y subactuado para tareas de manipulación y supervisión.

* Obtención del modelo dinámico de un robot submarino subactuado para el análisis de estabilidad y controlabilidad con su posterior validación.

* Diseño e implementación de estrategias de control de profundidad y orientación para un robot subactuado.

* Diseño e implementación de estrategias de control para lograr agarrar objetos bajo el agua.

* Implementar una estrategia de control y supervisión del robot a través de internet.

## 3.5 Metodología

Metodología en ingeniería: Se llevó a cabo el desarrollo experimental usando la metodología Top-Down. Dicha metodología es ampliamente usada en proyectos de desarrollo en los cuales, a medida que se van alcanzando metas de desarrollo, se van generando nuevos problemas a solucionar.

Metodología científica: Para este caso se tiene un planteamiento donde se plantea una hipótesis donde se plantea si el uso de un modelo más cercano al modelo real del robot se puede desarrollar utilizando técnicas de control con mejores prestaciones. Con ello se desarrollan experimentos para validar aproximaciones teóricas que permitirán validar dicha hipótesis.

# 4. Modelado

## 4.1 Nomenclatura

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Nomenclatura%20(1).png?raw=true">
</p>

Para el caso de un robot con forma de dron, se definen unos sistemas de referencia y unos valores de los estados asociados a posiciones y velocidades referentes a un sistema de referencia dado (cuerpo - inercia).

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Nomenclatura%20(2).png?raw=true">
</p>

## 4.2 Cinemática

Para describir la cinemática de este sólido se hace el uso de la nomenclatura SNAME. Las posiciones y orientaciones están basadas en el sistema de referencia inercial, mientras que las velocidades están basadas en el sistema de referencia del cuerpo.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Cinem%C3%A1tica%20(1).png?raw=true">
</p>

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Cinem%C3%A1tica%20(2).png?raw=true">
</p>

## 4.3 Cinemática de 6 grados de libertad

La combinación de los elementos de posición y velocidad permiten tener una expresión que relacione los 6 grados de libertad.

Las matrices son matrices cuadradas de ceros de orden 3.

La inversa de la matriz T tiene una singularidad en η cuando se cumple que:

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Cinem%C3%A1tica%206%20GDL%20(1).png?raw=true">
</p>

Al hacer uso de cuaterniones, la cinemática para 6 grados de libertad se tiene que reescribir.

Con esto se asegura que no se tengan singularidades, pero ahora la representación no queda de rango 6x6.

Una vez se tenga la representación en cuaterniones, se puede seguir con el desarrollo normal del modelo.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Cinem%C3%A1tica%206%20GDL%20(2).png?raw=true">
</p>

## 4.4 Dinámica

Para obtener los valores de las fuerzas se define la implicación de los valores de las velocidades longitudinales y las orientaciones respecto a los centros de masa.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Din%C3%A1mica%201%20(1).png?raw=true">
</p>

Se puede hacer una representación usando combinaciones de las velocidades del cuerpo.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Din%C3%A1mica%201%20(2).png?raw=true">
</p>

Para el caso de los pares también se puede generalizar de dicha manera.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Din%C3%A1mica%201%20(3).png?raw=true">
</p>

Se puede hacer la representación de fuerzas y pares en una forma canónica en la cual se agrupan valores de acuerdo a componentes de masa y de efecto Coriollis.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Din%C3%A1mica%202%20(1).png?raw=true">
</p>

La matriz de masas debe definirse positivamente.

La matriz de Coriollis estará en función de parámetros de la matriz de masas.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Din%C3%A1mica%202%20(2).png?raw=true">
</p>

## 4.5 Coeficientes hidrodinámicos

Existen varios efectos hidrodinámicos que afectan a los cuerpos rígidos sumergidos en el agua.

Para este caso se tratará el efecto de la masa añadida y el del coeficiente de fricción viscosa.

En una simulación CFD se pueden determinar parámetros de este tipo, sin embargo, están supeditados a la geometría del cuerpo.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Coeficientes%20Hidrodin%C3%A1micos%201.png?raw=true">
</p>

Los efectos hidrodinámicos pueden ser modelados a partir de los efectos de la masa añadida, los efectos de Coriollis añadidos y el coeficiente de fricción viscoso del fluido.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Coeficientes%20Hidrodin%C3%A1micos%202%20(1).png?raw=true">
</p>

La masa añadida es un componente de los efectos hidrodinámicos en los cuales el agua circundante al cuerpo ejerce un efecto análogo a como si se tuviera una masa de más en el desplazamiento.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Coeficientes%20Hidrodin%C3%A1micos%202%20(2).png?raw=true">
</p>

El coeficiente de fricción viscoso no genera linealidades al ser un valor que se encuentra en función del cuadrado de la velocidad (también puede ser modelado como la combinación lineal de 2 componentes de fricción).

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Coeficientes%20Hidrodin%C3%A1micos%202%20(3).png?raw=true">
</p>

## 4.6 Obtención de coeficientes y Free Decay

Para el proceso de obtención de coeficientes hidrodinámicos se hace una captura de datos con modelos a escala en dos tipos diferentes de experimentos y haciendo un ajuste a un modelo teórico aproximado, obteniendo así los coeficientes.

### 4.6.1 Muelle

Se elaboraron unos bancos de pruebas para la obtención de los coeficientes a partir de modelos a escala. Los bancos de pruebas estaban basados en experimentos de caída libre amortiguada. La posición del modelo a escala representaba una posición que era descrita por un modelo deseado, permitiendo hacer el proceso de identificación.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Free%20Decay%20Muelle.png?raw=true">
</p>

La respuesta a esta caída libre amortiguada respondía a una dinámica de segundo orden con un coeficiente no lineal. Esta identificación permitió la obtención de los coeficientes hidrodinámicos.

### 4.6.2 Péndulo

Otro experimento realizado para la obtención de los coeficientes es el uso de otro banco de prueba basado en la caída libre de un péndulo. Con esta experimentación, se obtenían los valores de los coeficientes hidrodinámicos.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Free%20Decay%20P%C3%A9ndulo.png?raw=true">
</p>

La experimentación tenía la captura de datos basada en comunicar los valores de los sensores, capturarlos y almacenarlos usando ROS, para finalmente procesarlos utilizando Matlab.

## 4.7 Efectos gravitatorios

Dentro de los efectos gravitatorios, el más llamativo es el del peso. Sin embargo, cuando el cuerpo está sumergido en un fluido, se genera otro efecto gravitatorio importante: la flotabilidad.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Efectos%20Gravitatorios%20(1).png?raw=true">
</p>

Una forma de generalizar estos efectos es a partir de la implicación que tienen en el punto de aplicación.

com = centro de masa

cob = centro de flotación

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Efectos%20Gravitatorios%20(2).png?raw=true">
</p>

## 4.8 Matriz de impulsores

Permite relacionar la ubicación de impulsores con el sistema de referencia del robot.

Relaciona los actuadores con parámetros geométricos del robot.

La matriz de ubicación de los impulsores se conoce con otros nombres como Control Mixer o Thruster Allocation matrix.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Matriz%20de%20Impulsores.png?raw=true">
</p>

## 4.9 Modelo matricial completo

Se puede concentrar la información del modelo en una expresión matricial que contenga todos sus componentes.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Modelo%20Matricial%20Completo%20(1).png?raw=true">
</p>

Si se desea, se puede expresar de tal manera que este en función del sistema de referencia inercial.

<p align="center">
  <img src="https://github.com/aleon2020/Mecatronica-2023-2024/blob/main/Sesi%C3%B3n%20Especial%201/Imagen%20Modelo%20Matricial%20Completo%20(2).png?raw=true">
</p>