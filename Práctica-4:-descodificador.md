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
Si queremos trabajar con un [display de 7 segmentos](https://es.wikipedia.org/wiki/Visualizador_de_siete_segmentos) para que nos muestre los números del 0 al 9 siguiendo el estandar [BCD](https://es.wikipedia.org/wiki/Decimal_codificado_en_binario) tendremos que usar un decodificador de 4 a 7 bits:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica4/bcd.png" width="480px"><br>
En esta tabla de verdad podemos ver los led que tenemos que encender para mostrar en el display el dígito correspondiente.<br>
### Ejercicio 2
Diseña el circuito descodificador de 4 a 7 bits con **Icestudio** y comprueba su correcto funcionamiento.<br>
Puedes utilizar esta aplicación online para simplificar las tablas de verdad por el [método de Karnaugh](http://www.32x8.com/var4.html).<br>
Usaremos 4 pulsadores externos para simular las entradas que conectaremos a D13, D12, D11 y D10. Las salidas que irán al display de 7 segmentos serán de D0 a D6, tal y como podemos ver en la siguiente imagen:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica4/iceDesco.png" width="360px"><br><br>
## Parte 3
Las 6 últimas combinaciones de los 4 bits de entrada no las usamos ya que solo necesitamos representar 10 digitos (del 0 al 9):<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica4/hexa.png" width="360px"><br>
¿Qué podemos hacer para no desaprovechar estas combinaciones?. Para aprovecharlas se utiliza el  [sistema hexadecimal](https://es.wikipedia.org/wiki/Sistema_hexadecimal) que nombra con las letras a,b,c,d,e y f los valores correspondientes a los números 10,11,12,13,14 y 15, tal y como se puede ver en la siguiente tabla:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica4/hexa2.png" width="270px"><br>
Se puede operar con este sistema, y aunque para nosotros es complicado por la falta de costumbre, para los ordenadores y demás sistemas digitales es igual que con el sistema decimal, por lo que este sistema se usa mucho en electrónica digital.<br>
### Ejercicio 3
Modifica el circuito anterior para que pueda mostrarnos la a, b, c, d, e y f que usa el sistema hexadecimal.
