# Detector de sonido

![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/sound_level_meter.jpg)

## Introducción al proyecto:
El proceso de investigación en el sistema embebido DEMOQE128, está enfocado principalmente a ofrecer un conjunto de conocimientos en cuanto al manejo de la placa de desarrollo, con el fin de poder implementar cualquier tipo de aplicación orientada a resolver un problema específico de ingeniería, y de esta manera contar con un equipo liviano, de menos tamaño, bajo consumo de potencia y una alta velocidad de procesamiento en cuanto a la ejecución de tareas.

Se pretende que los estudiantes del programa de Ingeniería Electrónica de la Universidad Simón Bolívar cuenten con una alternativa innovadora en el desarrollo de sus proyectos, basadas particularmente en el sistema embebido DEMOQE128, aprovechando así el gran aporte que actualmente ofrece el acelerado desarrollo de los sistemas embebido.

El presente proyecto consiste en el desarrollo de un dispositivo de medición electrónico que permita la visualización y el control en los parámetros de medida de señales eléctricas en tiempo real, a través de una aplicación gráfica implementada sobre el sistema embebido. Para ello, es necesario que el proyecto cumpla las siguientes especificaciones técnicas:

*  El osciloscopio debe poseer al menos 2 canales analógicos.
*  La conversión analógica digital debe hacerse a 12 bits de resolución.
*  La adquisición debe hacerse con un ancho de banda de 1000Hz para cada canal.
*  Protocolo de comunicaciones para la transmisión de datos desde el microcontrolador a la PC.

Para completar los requerimientos es necesario el diseño y prueba del hardware (Canal de adquisición de datos). El desarrollo de las especificaciones técnicas se realizan a través del firmware (programa que corre en el microcontrolador para controlar los componentes), que nos permite configurar el número de canales a utilizar, el ancho de banda a partir del muestreo, y del protocolo de comunicaciones a partir de la trama construida para enviar a través del protocolo RS-232. Por último es necesario utilizar un lenguaje de alto nivel (MATLAB), en el desarrollo de una aplicación gráfica para el sistema embebido, la cual despliegue en la pantalla del dispositivo una amigable GUI (interfaz gráfica que corre sobre la PC), para el control de los diferentes parámetros de medida del dispositivo y la visualización de las señales eléctricas de entrada.

Finalmente se verifico el correcto funcionamiento del prototipo final, utilizando un dispositivo electrónico de laboratorio, denominado generador de formas de ondas.


## Contenido:
* [Firmware](https://github.com/AMCA15/sound-detector-demoqe128/wiki/Firmware)
* [Hardware](https://github.com/AMCA15/sound-detector-demoqe128/wiki/Hardware)
* [Interfaz Gráfica del detector de sonido](https://github.com/AMCA15/sound-detector-demoqe128/wiki/Interfaz-Gr%C3%A1fica-del-detector-de-sonido)

## Ejecución del proyecto:

En la siguiente imagen se muestra el montaje final de nuestro circuito de protección, donde se puede observar en la parte superior el circuito para los canales analógicos, y en la parte inferior el circuito para los canales digitales. Ademas podemos observar que en la esquina superior izquierda se encuentra el circuito regulador a 5 voltios que alimenta los operacionales utilizados. 

![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/MontajeFinal.jpg)
_Montaje circuito de protección_

![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/Leds_DEMOQE.jpeg)
_Onda sinusoidal osciloscopio real_

En las siguientes imágenes podemos observar la comparación entre la señal vista en un osciloscopio digital vs la señal obtenida en nuestra interfaz gráfica. Se realizo la validación de nuestro proyecto para ondas de tipo sinusoidal, rectangular, triangular, todas estas a  100 Hz, y también se probo una onda TTL para los canales digitales. Con lo cual pudimos corroborar el correcto funcionamiento de nuestro proyecto.



![](images/EjecucionScope.jpg)
_Onda sinusoidal en interfaz gráfica_

![](images/Ondatriangular.jpg)
_Onda triangular osciloscopio real_

![](images/Ejecucion3Scope.jpg)
_Onda triangular en interfaz gráfica_

![](images/OndaCuadradaPrueba.jpg)
_Onda cuadrada osciloscopio real_

![](images/Ejecucion2Scope.jpg)
_Onda triangular en interfaz gráfica_

![](images/OndaTTLCanalDigital.jpg)
_Onda TTL osciloscopio real_

![](images/Ejecucion4DigitalScope.jpg)
_Onda TTL en interfaz gráfica_
