## Introducción
El diseño de un algoritmo capaz de coordinar y poner en funcionamiento las patas de la hormiga fue un proceso sencillo de abordar en la teoría pero dificil de implementar en la realidad.

## Calibración de los servomotores
Una parte fundamental para conseguir que nuestra hormiga se mueva correctamente es la calibración de los servos. El proceso de calibración consiste en mandarle a nuestro servo que se situe en la posición que nosotros deseamos definir como inicial, y una vez hecho esto, incorporarle el cabezal en la posición que nos interesa.

Nosotros hemos definido como ángulo inicial de nuestros servos 90º, ya que así al ser servos de 180º, nos podemos permitir girar el mismo número de grados en ambos sentidos horario y antihorario. Sin embargo, en la realidad al comandarle a los servos el angulo de 90º, pudimos observar como las posiciones diferían entre ellas:

* En los servos 1 y 3 correspondientes a las patas delanteras y traseras, tuvimos la suerte de que la posición de 90º se alcanzaba en ambos al comandarle 94º.
* En el servo 2 correspondiente a las patas pivote la posición de 90º se alcanzaba al mandarle 102º.

## Coordinación de las patas
Para que nuestra hormiga se mueva adecuadamente, las patas deben hacer movimientos precisos y coordinados. Esto se consigue moviendo las patas delanteras y traseras a la vez mientras que las patas pivote deben esperar a que finalice el movimiento de estas para pivotar hacia el otro lado.
Todo esto traducido en código se reduce a lo siguiente:
* La primera vez que se ejecuta el código, nos encontramos en la posición inicial, con lo que para llegar al ángulo máximo que queremos que se muevan las patas, debemos hacer un bucle desde el inicio hasta esa posición:
```
for (pos = 94; pos <= 124; pos++) {
    servo1.write(pos);
    servo3.write(pos);
    delay(10); // Wait for 15 millisecond(s)
}
```
Como podemos observar, giramos el servo 30º en sentido antihorario, este movimiento se vería reflejado solo en las patas que desplazan nuestro robot de la siguiente manera:
<center>
<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/servo1_angulos.png" alt="drawing" width="700"/>
<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/flecha.jpg" alt="drawing" width="700"/>
<img src="https://github.com/Juancams/Mecatronica-Proyecto/blob/main/images/servo2.png" alt="drawing" width="700"/>
</center>
