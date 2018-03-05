## Circuito multiplexor
Un multiplexor es un circuito combinacional digital con varias entradas y una sola salida en el que podemos seleccionar que entrada envía sus datos hacia la salida, es como un relé, un conmutador accionado indirectamente, pero en este caso digital.<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica3/multi2.png" width="360px"><br>
En su forma más básica se compone de dos entradas de datos (A y B), una salida de datos y
una entrada de control (selector). Cuando la entrada de control se pone a 0 lógico, la señal
de datos A es conectada a la salida; cuando la entrada de control se pone a 1 lógico, la señal
de datos B es la que se conecta a la salida.<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica3/multi1.png" width="360px"><br>
En este ejemplo es un multiplexor 2:1, es decir, tiene dos entradas y un bit de control o selector.<br>
Con **icezum alhambra** podemos realizar este circuito de una manera muy sencilla ya que disponemos del multiplexor 2:1. Vamos a usar el pulsados SW1 y encederemos el led 0 seleccionando una entrada u otra a través del multiplexor:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica3/multi3.png" width="360px"><br>
Para poder usar más elementos de icestudio vamos a instalar las denominadas colecciones. Desde este [enlace](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/Video-5:-Colecciones-en-Icestudio) podéis ver que son y como se instalan. La colección que vamos a utilizar son las creadas por Obijuan: [Academia-Jedi-HW-6](https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica3/Academia-Jedi-HW-6.zip)<br>
Si instalamos y cargamos esta colección ya podemos ver un nuevo elemento de nuestro menú denominado **bombeo** que nos permite generar pulsos de bits a un ritmo constante:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica3/multi4.png" width="480px"><br>
Ya podemos sustituir en el circuito anterior nuestros bits de entrada en A y B por dos pulsos:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica3/multi5.png" width="480px"><br>
Al descargar el programa veremos como según pulsemos o no SW1 el led parpadeará a diferente frecuencia.El multiplexor conecta A o B que generan diferentes frecuencias de encendido y apagado:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica3/multi6.gif" width="360px"><br>
**Reto**
Ahora el reto es montar un multiplexor 4:1, en el que tenemos 4 entradas y dos bits de selección, de manera que tendría la siguiente tabla de verdad:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica3/multi7.png" width="180px">
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica3/multi8.png" width="280px"><br>
Para ello usaremos los dos pulsadores SW1 y SW2 y cada entrada llevará un pulso diferente:<br>
<img src="https://github.com/tecnoloxiajorge/IcezumAlhambra/blob/master/wiki/imagenes/practica3/multi9.png" width="360px"><br>
Pista: Usa dos multiplexores 2:1 y alguna puerta lógica para construir el multiplexor 4:1.