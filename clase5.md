# output

[los pines de salida en arduino](https://www.arduino.cc/en/Tutorial/DigitalPins).   

*Properties of Pins Configured as OUTPUT*

*Pins configured as OUTPUT with pinMode() are said to be in a low-impedance state. This means that they can provide a substantial amount of current to other circuits. Atmega pins can source (provide positive current) or sink (provide negative current) up to 40 mA (milliamps) of current to other devices/circuits. This is enough current to brightly light up an LED (don't forget the series resistor), or run many sensors, for example, but not enough current to run most relays, solenoids, or motors.*

*Short circuits on Arduino pins, or attempting to run high current devices from them, can damage or destroy the output transistors in the pin, or damage the entire Atmega chip. Often this will result in a "dead" pin in the microcontroller but the remaining chip will still function adequately. For this reason it is a good idea to connect OUTPUT pins to other devices with 470Ω or 1k resistors, unless maximum current draw from the pins is required for a particular application.*


### transistores

![alt text](https://www.sqlskills.com/blogs/paulselec/image.axd?picture=2010%2F1%2FSimpleTransistor.jpg "circuito con transistor")   

cómo los pines del arduino no están diseñados para entregar corriente (sino solo tensiones de 0V o 5V), cuando querramos manejar otros valores, 
 utilizaremos transistores en el modo conocido como "corte y saturación".  

[tutorial sobre como usar un transistor](https://learn.adafruit.com/adafruit-arduino-lesson-13-dc-motors/transistors)  	
[y un video que explica con detalle el funcionamiento del transistor en corte y saturación](https://www.youtube.com/watch?v=lkvGYqe4lns)  
[como calcular el transistor en corte/saturación según la carga](http://www.sqlskills.com/blogs/paulselec/post/arduino-figuring-out-transistors-and-associated-resistors.aspx)  

cualquier transistor NPN hace el truco. (2N3904, BC548, BC337, etc)	

[un tutorial del ITP con todas las variantes posibles. super completo](https://itp.nyu.edu/physcomp/labs/motors-and-transistors/using-a-transistor-to-control-high-current-loads-with-an-arduino/)  


### relés

si queremos manejar mas carga aún, o tensión de red, lo mas directo es usar un relé.
para eso ver este circuito:

![](http://www.prometec.net/wp-content/uploads/2014/10/Img_14_2-600x404.jpg)  

un [tutorial](http://www.prometec.net/reles/) super completo con toda la información.

anteriormente armaba el dispositivo pero ahora lo compro [ya armado](http://listado.mercadolibre.com.ar/arduino-rele). hay cantidad de configuraciones diferentes, de 1 rele, 4, 8 y hasta 16.

### mosfets

[los mosfets](https://es.wikipedia.org/wiki/Transistor_de_efecto_de_campo_metal-%C3%B3xido-semiconductor) son una especie de transistores muy particulares. solo ON/OFF y no consumen corriente en la base (que en realidad es un GATE).

[el IRF510 se banca mas de 5A](http://www.radiotechnika.hu/images/IRF510.pdf).  
[este "amplificador" usa mosfets](https://www.dled.com.ar/amplificador-rgb-144w-12vdc-3-canales) por lo que puedo conectar las entradas directamente a los pines de mi arduuno para controlar tira de led de 12 V.