# Contenido:
* [Código del Microcontrolador](https://github.com/AMCA15/sound-detector-demoqe128)
* [Funcionamiento del Microcontrolador](#Funcionamiento-del-Microcontrolador)
* [Protocolo de comunicación](#Protocolo-de-comunicación)

### Funcionamiento del Microcontrolador
![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/Funcionamiento_micro.jpg)
_Configuración Microcontrolador_




###  Protocolo de comunicación

Para la comunicación entre el microcontrolador y la PC, es necesario definir una trama, la cual es la unidad de envió de datos para transportar la información y que permite en la recepción la extracción de dicha información de manera correcta y ordenada. Es por ello que se realizo la siguiente codificación. 

![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/Trama_utilizada.jpg)

_Trama para la comunicación_

Como podemos observar en la imagen, para identificar el comienzo de la trama se eligió colocar en el byte 0 dos bits en 0, con lo cual podemos identificar el comienzo y sincronizar a partir de este byte la transmisión de la información, los otros 6 bits restantes contendrán data del canal 1. Para el byte 1 se decidió colocar el primer bit en 1 de sincronización, y el segundo tendrá la información correspondiente al canal digital 1, así los demás 6 bits contendrán el resto de la información del canal 1. Para los bytes 2 y 3 se utilizo la misma convención, donde se coloca el primer bit en 1 para sincronización y los siguientes 6 bits contendrán la información del canal 2. Para el byte 3 el segundo bit representa la información del canal digital 2.