<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/banner/dis_3d.png" alt="drawing" width="1200"/>

## Introducción
El modelado 3D fue una de las partes más importantes de este proyecto, ya que sin ello no tendriamos ningún robot sobre el que hablar.

Como hemos comentado en el apartado Home, la idea de realizar una hormiga robótica surge de [How to Mechatronics - Arduino Ant Hexapod](https://howtomechatronics.com/projects/arduino-ant-hexapod-robot/), pero la idea de este proyecto era la reducción de la cantidad de servomotores utilizados y por tanto en el tamaño de este. Basandonos en el robot [Freenove Robot Ant Kit](https://github.com/Freenove/Freenove_Robot_Ant_Kit), el robot que hemos modelado ha sido el siguiente:

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/hormiga.png" alt="drawing" width="800"/>

</center>

[**FCStd**](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/3D_Models/freecad/robot.FCStd)

## Nuestras primeras patas
Para poder realizarlas, primero teniamos que escoger un cabezal. El cabezal que elegimos media en torno a los 50-55 mm por lo que realizamos un primer rectangulo en la que añadiriamos los agujeros para el cabezal.

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/figures/base_pata.png" alt="drawing" width="500" title="Hola"/>

</center>

[**svg**](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/figures/base_pata.svg)

Ahora, habria que extender las patas para que el robot no fuese tan pequeño, que sobresaliesen un poco por fuera. A parte de extenderlo, decidimos darle esa forma para que pareciesen mas unas patas de hormiga.

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/figures/base_pata2.png" alt="drawing" width="500"/>

</center>

[**svg**](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/figures/base_pata2.svg)

Por último, habría que importarlas a FreeCad donde usariamos la herramienta de extrusión para darle grosor y le añadiriamos a sus extremos unas patas mas largas, con lo que conseguiriamos que nuestro robot tuviese una altura de unos 6cm. Ademas, le añadiriamos una pequeña bolita al final para representar "el pie" de la pata y que no se resbalase con tanta facilidad.

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/patas.png" alt="drawing" width="500"/>

</center>

[**FCStd**](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/3D_Models/freecad/patas.FCStd)

## Patas Pivote
Una vez diseñadas las primeras patas, tendriamos que realizar las patas que se encuentran en medio del robot, las cuales utiliza para pivotar y poder usar solo una pata delantera y otra trasera para moverse.

Siguiendo el diseño anterior, utilizariamos el mismo cabezal y por tanto los mismos agujeros y medidas para empezar a diseñar las patas. 

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/figures/base_pata.png" alt="drawing" width="500"/>

</center>

[**svg**](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/figures/base_pata.svg)

Ahora, habrá que tener en cuenta la altura de las anteriores patas, que en este caso eran de 6cm, para que así la hormiga no esté descompensada en altura.

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/figures/base_pivote.png" alt="drawing" width="500"/>

</center>

[**svg**](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/figures/base_pivote.svg)

Una vez realizado el diseño 2D, lo pasaremos a FreeCad para utilizar la herramienta de extrusión y darle grosor a la pieza. Añadiremos "los pies" a la pata y esta vez tendrá un pelin mas de altura la pata ya que en estado de reposo no tienen que estar las 6 patas apoyadas.

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/patas_pivote.png" alt="drawing" width="500"/>

</center>

[**FCStd**](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/3D_Models/freecad/patas_pivote.FCStd)

## Bases, Top y Conectores Auxiliares
Por último, tendremos que diseñar las piezas donde se colocaran los servomotores, placa arduino y protoboard. Además, para que el robot no se nos desmonte y esten todas las piezas unidas, diseñaremos unos pequeños conectores auxiliares para unirlas.

Empezando por el Top, tendremos que darle una medida idonea para que entren tanto el arduino como la protoboard. Para este caso, la medida establecida ha sido de 162mm de largo y 60mm de ancho.

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/figures/top.png" alt="drawing" width="500"/>

</center>

[**svg**](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/figures/top.svg)

El resultado al usar la herramienta de extrusión de Freecad y darle grosor ha sido el siguiente:

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/top.png" alt="drawing" width="500"/>

</center>

[**FCStd**](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/3D_Models/freecad/top.FCStd)

Ahora, habría que diseñar dos bases en las que se tuviera en cuenta el hueco de los servos. Además, la medida total de estas dos bases y dejando una pequeña separación en medio para las patas pivote no podría superar los 160mm.

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/figures/base.png" alt="drawing" width="500"/>

</center>

[**svg**](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/figures/base.svg)

Además, al usar la función de extrusión en Freecad, hay que realizarle un pequeño agujero para el microservo que está tumbado y que será usado para las patas pivotes. El resultado será el siguiente:

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/base.png" alt="drawing" width="500"/>

</center>

[**FCStd**](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/3D_Models/freecad/base.FCStd)

Y ahora, crearemos los conectores auxiliares. Para ello usaremos directamente Freecad y le hacemos un orificio del grosor de tornillo que estamos usando, que en este caso es de 3mm. El resultado es el siguiente:

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/auxiliar.png" alt="drawing" width="150"/>

</center>

[**FCStd**](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/3D_Models/freecad/auxiliares.FCStd)

## Impresión 3D
Gracias a la universidad, hemos podido imprimir en las impresoras [Sigma D25](https://www.bcn3d.com/es/bcn3d-sigma-d25/), y también, gracias a la asociación [Robotech](https://twitter.com/robotech_urjc), hemos podido realizar algunas pruebas de impresión en las [Creality Ender 3](https://www.creality.com/es/goods-detail/ender-3-3d-printer).

Los primeros diseños que realizamos, que en este caso son los de las patas, tenian los siguientes parametros:
* Velocidad de 80mm/s
* Infill del 10%
* Altura de capa de 0.3

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/impresora_lenta.png" alt="drawing" width="300"/>

</center>

Gracias a estos parametros, podriamos realizar una impresión mucho mas rapida y poder detectar fallos de agujeros o tamaños mas rapido. Algunas de las pruebas que realizamos:

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/patas_fallidas.jpeg" alt="drawing" width="500"/>

</center>

Al final, los parametros de impresión que utilizamos para las piezas finales fueron los siguientes:
* Velocidad de 45mm/s
* Infill del 20%
* Altura de capa de 0.15

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/impresora_rapida.png" alt="drawing" width="400"/>

</center>

## Piezas
* 2 Patas: [stl](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/3D_Models/stl/Patas_Movimiento.stl)
* 1 Pata Pivote: [stl](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/3D_Models/stl/Patas_Apoyo.stl)
* 1 Base Delantera: [stl](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/3D_Models/stl/Base_Delantera.stl)
* 1 Base Trasera: [stl](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/3D_Models/stl/Base_Trasera.stl)
* 1 Top: [stl](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/3D_Models/stl/Top.stl)
* 8 Auxiliares: [stl](https://github.com/Juancams/Mecatronica-Proyecto/blob/main/3D_Models/stl/Auxiliar.stl)

<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/piezas.png" alt="drawing" width="500"/>

</center>

## Resultado Final
Los tiempos aproximados de impresión de cada una de las piezas, teniendo en cuenta los parametros descritos anteriormente y utilizando la Sigma D25 han sido los siguientes:
| Componente | Tiempo c/u | Unidades | Tiempo Total |
|----- |  :---:  |  :---:  |  :---:  |
| Patas | 1 hora 30 minutos | 2 | 3 horas |
| Pata Pivote | 1 hora | 1 | 1 hora |
| Base Delantera | 1 hora | 1 | 1 hora |
| Base Trasera | 1 hora | 1 | 1 hora |
| Top | 2 horaa 30 minutos| 1 | 2 horas 30 minutos|
| Auxiliares | 12 minutos | 8 | 1 hora 36 minutos |
| | | **TOTAL** | **10 horas** |

Por último, tras 10 horas aproximadas de impresión, los diseños finales de cada pieza son los siguientes:
<center>

<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/componentes.jpeg" alt="drawing" width="700"/>

</center>
