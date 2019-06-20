# Contenido:
* [Código del Microcontrolador](https://github.com/AMCA15/sound-detector-demoqe128)
* [Funcionamiento del Microcontrolador](#Funcionamiento-del-Microcontrolador)
* [Protocolo de comunicación](#Protocolo-de-comunicación)

### Funcionamiento del Microcontrolador
![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/Funcionamiento_micro.jpg)
_Configuración Microcontrolador_

###  Protocolo de comunicación

Para la comunicación entre el microcontrolador y la PC, es necesario definir una trama de acuerdo a las necesidades del proyecto, la cual es la unidad de envió de datos para transportar la información y que permite en la recepción la extracción de dicha información de manera correcta y ordenada. Es por ello que se realizo la siguiente codificación, de acuerdo a las necesidades del proyecto, donde se requiere enviar la información sobre un sensor analógico (8 bits), y la información de dos sensores digitales (1 bit). 

![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/Trama_utilizada.jpg)

_Trama para la comunicación_

Como podemos observar en la imagen, para identificar el comienzo de la trama se eligió colocar en el byte 0 un bit en 1, con lo cual podemos identificar el comienzo y sincronizar a partir de este byte la transmisión de la información, y de los otros 6 bits restantes contendrán data del sensor analógico en los últimos 4 bits de este byte. Para el byte 1 se decidió colocar el primer bit en 0 de sincronización, y el tercero y cuarto tendrán la información correspondiente al sensor digital 2 y 1 respectivamente, así los ultimos 4 bits contendrán el resto de la información del sensor analógico.