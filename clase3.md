# input

## Pines de entrada y salida:

los pines del arduino pueden ser "leidos" desde el código para determinar el estado de un sensor digital o pueden configurarse de manera tal que uno puede desde el código escribir en el pin un estado de voltage alto o bajo.  Cabe destacar que el modo de funcionamiento del pin puede ser modificado en cualquier momento en que sea necesario teniendo en cuenta las cuestiones eléctricas relativas a como ese pin esta involucrado en el circuito eléctrico.

para establecer el modo de funcionamiento se utiliza la función:
[pinMode](https://www.arduino.cc/en/Reference/PinMode)  

[circuitos de interfase en general](http://www.electronics-tutorials.ws/io/output-interfacing-circuits.html)   

en el caso de usar el pin como entrada tenemos que tener en cuenta que para que el pin funcione correctamente (que la lectura que hagamos sea correcta) permanezca SIEMPRE conectado a un punto del circuito conocido. es decir: nunca hay que dejar el pin desconectado o no conectado a nada.
para eso se utiliza el circuito de pullup (puesta en alto):

[pull up](https://www.arduino.cc/en/Tutorial/DigitalPins)  
[pull up con un pulsador](https://www.youtube.com/watch?v=3Ico1O2dMeo)

![circuito de pullup](http://www.labbookpages.co.uk/electronics/files/debounce/switchPullUp.png)  

el circuito de pull up evita que el pin quede en un estado "indeterminado".  

Arduino también tiene ya incorporadas resistencias de pullup internas:

[digital pins reference](http://www.arduino.cc/en/Tutorial/DigitalPins)  
[pull up interno](http://hifiduino.blogspot.com.ar/2009/04/atmega-io-pull-up-resistor.html)  
[pull up interno](http://forum.arduino.cc/index.php?topic=5313.0)  

recordar que la tensión se mide siempre en relación a un punto (generalmente la masa/gnd) y que la corriente solo es posible si el circuito es cerrado (que los electrónes puedan encontrar un recorrido entre la fuente y gnd)

[como medir corriente](http://unicrom.com/multimetro-medir-corriente-directa/)  
[como medir tensión/voltage](http://unicrom.com/multimetro-medir-resistencia-voltaje-en-cd/)  

para leer entonces el estado del pulsador usamos la función:
[digitalRead](https://www.arduino.cc/en/Reference/DigitalRead)  



[analogReference()](https://www.arduino.cc/en/Reference/AnalogReference).  
[wilheim reich y las corrientes bioenergéticas](https://en.wikipedia.org/wiki/Wilhelm_Reich).  

[modulo rele](http://www.nubbeo.com.ar/modulo-rele-5v-con-bornera-arduino-contactos-250v-10a-nubbeo-509145250xJM).  
