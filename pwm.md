# PWM

[arduino y PWM](https://www.arduino.cc/en/Tutorial/PWM).  

[![IMAGE ALT TEXT](http://img.youtube.com/vi/GnlmVMHA_wQ/0.jpg)](https://www.youtube.com/watch?v=GnlmVMHA_wQ "PWM")

https://www.rinconingenieril.es/que-es-pwm-y-para-que-sirve/

la técnica pwm se utiliza en mil cosas diferentes y de maneras muy diferentes.
concretamente consiste en variar el tiempo que una señal permanece en "on/HIGH/1" sin modificar la frecuencia.

[modulación de ancho de pulso - pwm](https://learn.sparkfun.com/tutorials/pulse-width-modulation)  
[pwm en la página de afrotech](https://www.youtube.com/watch?v=YmPziPfaByw).  y a [collin](https://www.youtube.com/watch?v=Lf7JJAAZxEU) también lo banco

un dimer pwm con [555](http://www.circuitsgallery.com/2013/02/PWM-Led-Dimmer.html). y [aquí](http://pcbheaven.com/circuitpages/LED_PWM_Dimmer/) lo mismo pero controlando arrays de leds

## pwm en arduino

todas las versiones de arduino puede producir señales PWM por hardware. para eso se utiliza la función [analogWrite()](https:www.arduino.cc/en/Reference/AnalogWrite.html) en conjunto con los pines que están marcados como [PWM output](http://playground.arduino.cc/Learning/Pins.)   
[analogWrite() y los timers](http://playground.arduino.cc/Main/TimerPWMCheatsheet). prestar atención a esto cuando alguna otra función falle o no funcione como se espera.


una manera de hakear delay() es usar [delayMicroseconds()](https://www.arduino.cc/en/Reference/DelayMicroseconds) que no utiliza los timers para contar.

## hardware para generar PWM

durante mucho tiempo use los chips de la linea TLC de TI. por ejemplo el [tlc5940](http://www.ti.com/lit/ds/symlink/tlc5940.pdf). son útiles pero caros y delicados. de cualquier forma para conectar leds directamente son una buena opción por sus prestaciones. (10 bits de resolución por ejemplo)

en nubbeo tienen unos [drivers para servos](http://www.nubbeo.com.ar/controlador-servos-16-canales-i2c-pca9685-pwm-arduino-nubbeo-549560156xJM) que cumplen la misma función. con ese driver se pueden controlar hasta [16 servomotores](https://learn.adafruit.com/16-channel-pwm-servo-driver/overview).  


## software pwm usando hc595

la hoja de datos [del chip](http://www.ti.com/lit/ds/symlink/sn74hc595.pdf) y la librería que implementa el [shiftPWM](https://www.pjrc.com/teensy/td_libs_ShiftPWM.html).  

[analogWrite() y los timers](http://playground.arduino.cc/Main/TimerPWMCheatsheet)  
