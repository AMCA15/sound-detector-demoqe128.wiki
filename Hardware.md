# Contenido:
* [Circuitos de acondicionamiento para el canal de adquisición](#Circuitos-de-acondicionamiento-para-el-canal-de-adquisición)
* [Esquemáticos](#Esquemáticos)
* [Montaje](#Montaje) 
### Circuitos de acondicionamiento para el canal de adquisición

Para realizar una adquisición adecuada de la señal eléctrica, es necesario desarrollar un circuito que permita acondicionar la señal y convertirla a otro formato fácil de leer. Para nuestro caso donde deseamos leer una señal que proviene de un generador de funciones, utilizamos los siguientes segmentos de circuitos para nuestro canal de adquisición:

*  Regulador a 5 voltios
*  Buffer
*  Negador 
*  Protección

Para ambos circuitos (canal analógico/canal digital), se utilizo una protección para la alimentación de los buffers y negadores utilizados en dichos circuitos, para ello se decidió implementar un circuito regulador con el cual se va a estar alimentando a los circuitos con 5 voltios constantemente. Para realizar dicho circuito se implemento un regulador LM2940T-5, con un diodo 1N5819, 2 capacitores electrolíticos (100 μF y 10 μF), 1 capacitor de tantalum (100pF), una resistencia de 330 ohms y un led de verificación. La conexión del circuito se basa en la conexión a una fuente mayor a 5V en el terminal de la línea de voltaje junto con diodo y el capacitor de 10μF, en el terminal de común se conecta a tierra, y la salida del voltaje regulado se colocan los otros dos capacitores y la resistencia de 330 ohms en serie con el led, con el fin de verificar el funcionamiento del regulador. Por ultimo esta misma salida debe ir a la alimentación de los siguientes integrados a mencionar en los próximos circuitos.

Para el circuito de buffer para los canales analógicos, se utilizo el integrado LM324N el cual consta de 4 OPAM, en el cual utilizaremos solo 2 para la creación de los buffers que se encargaran del acople de impedancias de la señal proveniente del generador y la obtenida por el microcontrolador. De la misma manera el circuito negador funcionara de la misma manera que el buffer pero para este caso se utilizó el integrado HDY4LS04P, es importante resaltar que para ambos circuitos se utilizaron capacitores en las alimentaciones para eliminar el ruido. 

Por último a la salida de ambos circuitos se utilizaron protecciones para en caso de que se este utilizando una señal con alto voltaje este no queme el microcontrolador. Para ello se utilizaron un divisor de voltaje con resistencias de 15K ohms y 22K ohms y ademas se puede colocar otra resistencia de 200 ohms con un diodo zener BZX55C10. En nuestro caso al conocer la señal de entrada siempre, se decidio eliminar la parte con la resistencia y el zener, debido a que esta puede influir en la señal final que entra en el microcontrolador, haciendola distinta a la del generador de funciones.

### Esquemáticos
![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/CircuitoRegulador.jpg)
_Circuito Regulador_

![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/Circuito_Adquisicion_Analogico.jpg)
_Circuito Adquisición Analógico_

![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/Circuito_amplificadorElectret.jpg)
_Circuito Amplificador Electret_

###  Montaje 

![](https://github.com/AMCA15/sound-detector-demoqe128/blob/develop/Images/MontajeFinal.jpg)