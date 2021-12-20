## Introducción
El diseño de un algoritmo capaz de coordinar y poner en funcionamiento las patas de la hormiga fue un proceso sencillo de abordar en la teoría pero dificil de implementar en la realidad.

## Calibración de los servomotores
Una parte fundamental para conseguir que nuestra hormiga se mueva correctamente es la calibración de los servos. El proceso de calibración consiste en mandarle a nuestro servo que se situe en la posición que nosotros deseamos definir como inicial, y una vez hecho esto, incorporarle el cabezal en la posición que nos interesa.

Nosotros hemos definido como ángulo inicial de nuestros servos 90º, ya que así al ser servos de 180º, nos podemos permitir girar el mismo numero de grados en ambos sentidos horario y antihorario. Sin embargo, en la realidad al comandarle a los servos el angulo de 90º, pudimos observar como las posiciones diferían entre ellas

