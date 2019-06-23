# Detector de sonido

![](images/sound_level_meter.jpg)

## Introducción al proyecto:
El presente proyecto consiste en el desarrollo del prototipo de un dispositivo digital de captura de ondas sonoras (detector de sonido) para la implementación de un sonómetro con alarma para valores sobre un umbral establecido. Dicha aplicación esta implementado sobre una tarjeta de desarrollo DEMOQE128.

El detector de sonido se basa en un sensor analógico para la captura de las ondas sonoras (micrófono) de tipo “electret”, con el cual se puede alcanzar una respuesta en frecuencia de hasta 15 KHz, y una sensibilidad entre -50 dB y -70dB. Para el diseño del detector se basó en implementar un circuito el cual es activado por sonido y luego a través de la adquisición de dicho sonido se transmite de manera serial los datos hacia una PC a través del protocolo RS-232 con lo que se complementará con su procesamiento y visualización sobre la pantalla la cual cuenta el computador, la cual permitirá visualizar el comportamiento del circuito demostrando sus funciones. Además mediante la interfaz gráfica se puede fijar un valor de umbral para que cuando la señal de entrada supere este se active una alarma, que en nuestro caso sera un LED del DEMOQE128 que notifica al usuario que dicho valor predeterminado ha sido superado.
![](images/microfono-electret-ensamble.jpg)

_Micrófono Electret_

## Características principales

- **Orden del filtro:** 50
- **Frecuencia de muestreo:** 2,8 KHz
- **Comunicación bidireccional por puerto serial:**
  - Actualización de coeficientes del filtro dinámicamente
  - Habilitación/Deshabilitación de eventos mediante interfáz gráfica


## Contenido:
* [Firmware](https://github.com/AMCA15/sound-detector-demoqe128/wiki/Firmware)
* [Hardware](https://github.com/AMCA15/sound-detector-demoqe128/wiki/Hardware)
* [Interfaz Gráfica del detector de sonido](https://github.com/AMCA15/sound-detector-demoqe128/wiki/Interfaz-Gr%C3%A1fica-del-detector-de-sonido)

## Ejecución del proyecto:

En la siguiente imagen se muestra el montaje final de nuestro circuito de protección, donde se puede observar en la parte superior el circuito el canal analógico para la adquisición. Ademas podemos observar que en la esquina superior izquierda se encuentra el circuito regulador a 5 voltios que alimenta al operacional utilizado. 

![](images/MontajeFinal.jpg)
_Montaje circuito de protección_

A continuación se puede observar los led que indican al usuario si el filtro FIR se encuntra encendido o apagado, al igual que la alarma de umbral, donde para este caso el 3er led (De derecha a izquierda) parpadea cuando la alarma esta encendida. 

![](images/Leds_DEMOQE.jpeg)

_Leds de alarma en tarjeta de desarrollo DEMOQE128_



En las siguientes imágenes podemos observar la implementación de nuestra aplicación, para ello se decidió demostrar el funcionamiento del mismo mediante una entrada sinusoidal para poder observar el funcionamiento del filtro a la frecuencia de corte (700Hz), ademas de observar la activación de la alarma para cuando esta señal supera el umbral establecido por el usuario.

![](images/OndaSinusoidal_FiltroOFF.JPG)
_Onda sinusoidal en interfaz gráfica (600Hz)_

Se puede observar una onda sinusoidal de 600Hz sin atenuación, ya que se mantiene en la banda de paso del filtro pasa bajo.

![](images/OndaSinusoidal_FiltroOn.JPG)
_Onda sinusoidal en interfaz gráfica (720Hz)_

Para una frecuencia de 720Hz, la señal se encuentra en la banda de rechazo y se observa como esta se atenúa claramente en comparación a la onda observada de 600Hz, por lo tanto corroboramos el funcionamiento correcto del filtro para esta frecuencia fijada.