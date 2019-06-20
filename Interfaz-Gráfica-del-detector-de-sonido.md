# Contenido:
* [Código interfaz gráfica](https://github.com/AMCA15/sound-detector-demoqe128/tree/develop/GUI)
* [Diagrama de flujo interfaz gráfica PC](#Diagrama-de-flujo-interfaz-gráfica-pc)
* [Decodificación de la trama](#Decodificación-de-la-trama)
* [Callbacks](#Callbacks)
* [Ejecución de la GUI](#Ejecución-de-la-GUI)


### Diagrama de flujo interfaz gráfica PC

Para la interfaz gráfica se utilizo la siguiente metodología, para las funciones de recopilación de la data del puerto serial y demás funciones dentro de esta.  

![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/Diagrama_interfazPC.jpg)
_Diagrama de flujo GUI_

Podemos observar que una vez que incia el programa, primero se configura el puerto serial a utilizar, con la tasa de velocidad (igual en el microcontrolador), tambien se configuran los diferentes callbacks que actuan como condicionales para funciones como la modificación de amplitud y tiempo, la selección del canal que se desea visualizar, el tipo de acople (AC/DC), ademas que algunos de los mas importantes como lo son los callbacks para llenado de buffer y selección de data a graficar. Por último si la data es recibida, se selecciona el canal se decodifica y procesa el dato y por ultimo actualiza la función de graficación.

### Decodificación de la trama

La decodificación de la trama es un aspecto muy importante, debido a que si no es recibida la data en el orden correcto y si tampoco es decodificada en el orden correcto, podemos obtener lecturas erróneas o errores en la grafica bastantes notables. Para sincronizar la data que llega directamente del buffer, se utiliza el algoritmo mostrado a continuación.

![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/Diagrama_Sincronizacion.jpg)
_Diagrama de flujo sincronización_

luego de obtener la data sincronizada se procede a separar esta en cada byte, para luego extraer los canales digitales de los bytes 1 y 3 según la convención utilizada en el protocolo. Por último se realiza una mascara para extraer los 6 bits (high y low) para los canales 1 y 2, correspondiente a los bytes 0 y 1 para el canal 1 y 2 y 3 para el canal 2.


### Callbacks

Como mencionamos anteriormente, los callback son funciones que se activan a partir de condicionales que se pueden ejecutar en la interfaz gráfica a medida que sea requerido, los callbacks utilizados en la interfaz gráfica son:

*  readSerial
*  UIFigureRequest
*  TimeKnobValueChanged
*  CH1KnobValueChanged / CH2KnobValueChanged
*  CH1AnaButtonValueChanged / CH2AnaButtonValueChanged 
*  CH1DigButtonValueChanged / CH2DigButtonValueChanged

El callback mas importante puede ser el readSerial, el cual se genera el evento cuando el buffer se encuentra lleno, y este se encarga de leer la data del buffer y añadir los puntos a la grafica en la aplicación. 

El callback UIFigureRequest se encarga de detener el tiempo, cerrar el puerto serial y en resumen finalizar el proceso de lectura y graficación, con el fin de que cuando se cierre la aplicación sea todo ejecutado correctamente y en orden para que en la próxima ejecución todas las variables se encuentren ordenadas.

Por último los callbacks relacionados con ValueChanged son aquellos que se encargan de encender y apagar tanto los canales analógicos como los digitales, ademas de realizar las funciones de acomodar la escala tanto para el tiempo como para la amplitud.

### Ejecución de la GUI

Ejecución simulada para la GUI propuesta.

![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/OndaSinusoidal_FiltroOFF.JPG)
_Prueba de la Interfaz Gráfica_
