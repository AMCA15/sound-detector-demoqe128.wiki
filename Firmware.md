# Contenido:
* [Código del Microcontrolador](https://github.com/AMCA15/sound-detector-demoqe128)
* [Funcionamiento del Microcontrolador](#Funcionamiento-del-Microcontrolador)
* [Protocolo de comunicación](#Protocolo-de-comunicación)

### Funcionamiento del Microcontrolador

Para que el código del microcontrolador sea lo más eficiente posible, el programa principal se destina unicamente al filtrado, empaquetado y envío de los datos a la PC, mientras que las tareas secundarias como: obtener las muestras del ADC, activar o desactivar el filtro y la recepción de datos de la PC se realizan a partir de interrupciones 

- #### Programa Principal

![](images/programa_principal.png)

- #### Interrupciones

Todas las tareas secundarias se realizan a partir de interrupciones, esto permite que el programa principal únicamente se encargue de realizar el filtrado mejorando así el desempeño

A continuación se listan todas las interrupciones utilizadas:


1) **Al finalizar la conversión del ADC**

Esta interrupción ocurre cada vez que se termina una conversión del ADC

![](images/int_adc.png)

2) **Timer**

Esta interrupción ocurre cada 357µs para obtener la frecuencia de muestreo de 2,8 KHz

![](images/int_timer.png)

3) **Botón del filtro**

El botón para activación/desactivación del filtro también funciona a partir de interrupciones

![](images/int_button.png)

4) **Recepción de datos por el UART**

Los comandos recibidos son manejados igualmente por interrupciones

![](images/int_uart.png)

### Filtro
Se implementó un filtro digital en el microcontrolador con las siguientes características

- **Tipo de Filtro:** FIR
- **Orden del Filtro:** 50
- **Frecuencia de Muestreo:** 2,8 KHz

Para poder realizar un filtro de tan alto orden y poder subir la frecuencia de muestreo, fue necesario optimizar lo más posible el código.

Se implementó un *buffer* circular para los datos de entrada. Este se llenaba en un sentido cada vez que se obtenían datos nuevos pero se recorría en el sentido contrario para realizar el filtrado.

Llenado de *buffer* de entrada:
````c
void AD1_OnEnd(void) {
    if (fpos < ORDER - 1)
        fpos++;
    else
        fpos = 0;

    AD1_GetValue(&FilterIn[fpos]);
}
````
Filtrado:
````c
for (i = 0, FilterOut = 0, index = fpos; i < ORDER; i++, index--) {
    FilterOut += Coeff[i] * FilterIn[index];
    if (index == 0) {
        index = ORDER;
    }
}
````


###  Protocolo de comunicación

- #### Trama de envío

Para poder subir la frecuencia de muestreo a 2,8 KHz y seguir manteniendo una tasa de transferencia de 115200 bps, fue necesario utilizar una trama de 2 Bytes, para lograr esto se eliminó la ganancia del filtro digital producto del escalamiento de los coeficientes de este, reduciendo así la cantidad de bits necesarios para representar la señal filtrada.

![](images/Trama_utilizada.jpg)

_Trama para el envío de datos. Microcontrolador - PC_

Se utiliza el bit más significativo de cada Byte para marcar el sincronismo de la trama, los 4 bits menos significativos del Byte0 contiene la parte baja del canal analógico mientras que los 4 bits menos significativos del Byte1 la parte alta del canal analógico, los canales digitales se envían en los bits 5 y 6 del Byte1

- ### Trama de recepción

Para la recepción de datos desde la interfáz gráfica se utilizó un byte para definir dos campos de control: OpCode y OpData. El primero utilizado para indicar la operación y el último para indicar un dato que no supere los 4 bits de longitud.

Adicionalmente existe un campo que es opcional que tiene una longitud variable si se desea enviar más datos.

![](images/Trama_de_recepcion.jpg)
_Trama para la recepción de datos. Microcontrolador - PC_

En nuestro caso particular se utiliza para enviar los nuevos coeficientes del filtro para que de esta manera pueda ser actualizado de manera dinámica sin la necesidad de estar reprogramando el microcontrolador cada vez que se desee cambiar la respuesta del filtro.

![](images/Trama_de_recepcion_particular.jpg)
_Trama para la recepción de datos. Microcontrolador - PC. Coeficientes nuevos del filtro_


A continuación se presenta la tabla de comandos utilizados para en la trama de recepción


|     Descripción        | Opcode | OpData |
|------------------------|:------:|:------:|
| Activar evento         |  0001  |  0001  |
| Desactivar evento      |  0001  |  0000  |
| Envío de Coeficientes* |  0010  |  xxxx  |

x: Don´t Care

\* Se deben enviar seguidamente los N bytes correspondientes a los coeficientes del filtro