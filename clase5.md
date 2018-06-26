# output

[los pines de salida en arduino](https://www.arduino.cc/en/Tutorial/DigitalPins).   

*Propiedades de los pines configurados como SALIDA*

*Los pines configurados como OUTPUT con pinMode () se dice que están en un estado de baja impedancia. Esto significa que pueden proporcionar una cantidad sustancial de corriente a otros circuitos. Los pines Atmega pueden proporcionar (corriente positiva) o tomar (corriente negativa) hasta 40 mA (miliamperios) de corriente a otros dispositivos / circuitos. Esta es suficiente corriente para iluminar brillantemente un LED (no olvidar la resistencia en serie), o ejecutar muchos sensores, por ejemplo, pero no es suficiente corriente para hacer funcionar la mayoría de los relés, solenoides o motores.*

*Los cortocircuitos en los pines Arduino, o el intento de encender dispositivos de alta corriente desde ellos, pueden dañar o destruir los transistores de salida en el pin, o dañar todo el chip Atmega. A menudo, esto dará como resultado un pin "muerto" en el microcontrolador, pero el chip restante seguirá funcionando adecuadamente. Por esta razón, es una buena idea conectar las clavijas OUTPUT a otros dispositivos con resistencias de 470Ω o 1k, a menos que se requiera el máximo consumo de corriente de las clavijas para una aplicación en particular.*


### transistores

![alt text](https://www.sqlskills.com/blogs/paulselec/image.axd?picture=2010%2F1%2FSimpleTransistor.jpg "circuito con transistor")   

cómo los pines del arduino no están diseñados para entregar corriente (sino solo tensiones de 0V o 5V), cuando querramos manejar otros valores, 
 utilizaremos transistores en el modo conocido como "corte y saturación".  

[tutorial sobre como usar un transistor](https://learn.adafruit.com/adafruit-arduino-lesson-13-dc-motors/transistors)  	

y un video que explica con detalle el funcionamiento del transistor en corte y saturación:

[![IMAGE ALT TEXT](http://img.youtube.com/vi/lkvGYqe4lns/0.jpg)](https://www.youtube.com/watch?v=lkvGYqe4lns "Transistores")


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

