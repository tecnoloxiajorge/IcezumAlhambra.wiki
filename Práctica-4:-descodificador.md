## Circuito descodificador
Un decodificador o descodificador es un circuito combinacional que convierte un código binario de entrada de N bits de entrada a otra de M líneas de salida, tales que cada línea de salida será activada para una sola de las combinaciones posibles de entrada.
Por ejemplo un descodificador de 2 a 4 bits tendría la siguiente tabla de verdad:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica4/descoTabla.png" width="270px"><br>
Y por lo tanto el siguiente circuito con puertas lógicas:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica4/descoCircuit.png" width="360px"><br>
### Ejercicio 1
Diseña el circuito anterior con **Icestudio** y comprueba su funcionamiento.<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica4/desco2_4.png" width="270px"><br><br>
## Parte 2
Si queremos trabajar con un [display de 7 segmentos](https://es.wikipedia.org/wiki/Visualizador_de_siete_segmentos) para que nos muestre los números del 0 al 9 siguiendo el estandar BCD tendremos que usar un decodificador de 4 a 7 bits:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica4/bcd.png" width="480px"><br>