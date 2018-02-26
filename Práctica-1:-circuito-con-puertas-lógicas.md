## Circuito con puertas lógicas
Partimos de la siguiente tabla de verdad y función lógica simplificada:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica1/tablaverdad.png" width="180px">
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica1/funcion.png" width="180px"><br>
Con estos datos ya podemos representar nuestro circuito con puertas lógicas:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica1/circuito.png" width="400px"><br>
Para montar nuestro circuito real tenemos que utilizar tres circuitos integrados y seguir el esquema anterior:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica1/circuito2.png" width="720px"><br>
Por lo que finalmente tendríamos un circuito con un aspecto similar al siguiente:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica1/circuito5.png" width="480px"><br>
Puedes ver el vídeo de la realización de la práctica anterior:
([Video tutorial de Tecnología Interactiva](https://www.youtube.com/embed/pC2Hh9OAkI0))<br><br>
## Con IceZum Alhambra
La ventaja de usar una [FPGA](https://es.wikipedia.org/wiki/Field_Programmable_Gate_Array) como **IceZum Alhambra** es que no necesitamos hacer todo este montaje de chips y cableado, simplemente usamos el software [IceStudio](https://github.com/FPGAwars/icestudio) para diseñar nuestro circuito para luego descargarlo en la FPGA.<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica1/logoIceStudio.png"><br>
[Descargar](https://github.com/FPGAwars/icestudio/releases)<br>
[Como instalar IceStudio (video tutorial de Obijuan)](https://youtu.be/ELQLphztOjQ?t=2m)<br><br>
Si ya tenemos instalado IceStudio lo ejecutamos y ya podemos empezar a trabajar.
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica1/icestudio1.gif" width="440px"><br>
Ahora indicamos cuales serán nuestras entradas, los dos pulsadores de la placa (SW1 y SW2) y un tercero que conectamos al pin 13 (D13):<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica1/entradas.gif" width="440px"><br><br>
Nuestra salida será un led, en este ejemplo el 0:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica1/salida.gif" width="440px"><br><br>
Para poner las puertas lógicas navegamos por el menú Lógica --> Puerta. En este caso conectamos una puerta NOT a la entrada A y la salida de esta a una puerta AND que también va al la entrada B: <br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica1/AyB.gif" width="440px"><br><br>
Ahora añadimos otra puerta AND en donde conectamos A y C:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica1/AyC.gif" width="440px"><br><br>
Por último solo nos queda poner la puerta OR que une las salidas de las AND anteriores:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica1/OR.gif" width="440px"><br><br>
Descargamos nuestro circuito en la placa con el menú Herramientas -->Cargar: <br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica1/descarga.gif" width="440px"><br><br>
Ya podemos probar nuestro diseño en la FPGA y comprobar que se cumple la tabla de verdad del enunciado!!!

<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica1/icezum2.jpg"><br>