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

Podemos observar que una vez que incia el programa, primero se configura el puerto serial a utilizar, con la tasa de velocidad (igual en el microcontrolador), también se configuran los diferentes callbacks que actuan como condicionales para funciones como la modificación de amplitud y tiempo de la onda de sonido captada, o para la modificación del umbral que se desea detectar, como las funciones de comparación de la señal de entrada con el umbral o la de parar la alarma si esta se encuentra activada. Por último si la data es recibida, el canal se decodifica y procesa el dato y por último actualiza la función de graficación.

### Decodificación de la trama

La decodificación de la trama es un aspecto muy importante para nuestra aplicación, debido a que si no es recibida la data en el orden correcto y si tampoco es decodificada en el orden correcto, podemos obtener lecturas erróneas o errores en la grafica bastantes notables que se puede traducir en una activación de la alarma sin que este verdaderamente haya superado el umbral establecido.

Para sincronizar la data que llega directamente del buffer de MATLAB, se utiliza el algoritmo mostrado a continuación.

![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/Diagrama_Sincronizacion.jpg)
_Diagrama de flujo sincronización_

luego de obtener la data sincronizada se procede a separar esta en cada byte, para luego extraer la información del micrófono realizando mascaras para extraer los 4 ultimos bits de cada byte (high y low) para posteriormente juntarlos en una variable. Para los sensores digitales se realiza de la misma manera, realizando en este caso una mascara con el byte 1 según la convención utilizada en el protocolo para cada sensor. 

### Callbacks y funciones

Como mencionamos anteriormente, los callback son funciones que se activan a partir de condicionales que se pueden ejecutar en la interfaz gráfica a medida que sea requerido, los callbacks utilizados en la interfaz gráfica son:

*  startupFcn
*  UIFigureCloseRequest
*  TimeKnobValueChanged
*  CH1KnobValueChanged 
*  CH1AnaButtonValueChanged  
*  MaxAmplitudeSliderValueChanged
*  Ch1AnaButton_2ValueChanged
*  Ch1AnaButton_3ValueChanged

Para nuestra aplicación, los callbacks mas importantes son  MaxAmplitudeSliderValueChanged que se encarga se seleccionar el valor del umbral para comparar con la señal de entrada, al igual que Ch1AnaButton_2ValueChanged y Ch1AnaButton_3ValueChanged, que son los callbacks de los botones de "Check threshold" y "Stop alarm" que sirven para activar dichas funciones.

El callback UIFigureCloseRequest se encarga de detener el tiempo, cerrar el puerto serial y en resumen finalizar el proceso de lectura y graficación, con el fin de que cuando se cierre la aplicación sea todo ejecutado correctamente y en orden para que en la próxima ejecución todas las variables se encuentren ordenadas. Por último los demas callbacks relacionados con ValueChanged son aquellos que se encargan de encender y apagar el canal analógico, ademas de realizar las funciones de acomodar la escala tanto para el tiempo como para la amplitud.

Ademas de los callbacks necesarios para hacer funcionar los diferentes elementos con los que interactua el usuario, es necesario realizar funciones que realicen otras funciones importantes relacionados en su mayoria con la recepción y formato de los datos recibidos y la relación de estos con la graficación. Las funciones utilizadas son:

*  readSerial
*  initSerial
*  initAnimatedLines
*  unpack

La funcion initSerial y readSerial se encangar de configurar el puerto serial con todas sus variables para que pueda ser usado correctamente, así como leer el puerto serial cada vez que se ha alcanzado el llenado del buffer. Por otro lado dentro de estas funciones que se realizan periodicamente cada vez que se alcanza el valor completo del buffer, es donde se realizan las funciones de escritura hacia el microcontrolador para encender o apagar la alarma.

Por último las funciones de initAnimatedLines y unpack, tienen la funcion del desentramado mencionado anteriormente y de inicializar la graficación de los datos luego de su correcto desempaquetado.

### Ejecución de la GUI

Ejecución de la GUI diseñada.

![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/OndaSinusoidal_FiltroOFF.JPG)
_Prueba de la Interfaz Gráfica_
