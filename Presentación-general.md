**Guante electrónico traductor del lenguaje de señas**

**Abstract**
This project involves the implementation of an electronic glove, which will be able to detect, analyze and translate the movements of the fingers, to finally send via wifi to a mobile device such translation.

**Objetivos**

Objetivo general

* Análisis, diseño e implementación de un guante electrónico con el cual se pueda traducir los movimientos del lenguaje de señas para facilitar la comunicación con las personas privadas físicamente de la facultad del hablar.

Objetivos específicos
* Implementación de los protocolos de comunicación UART e I2C.
* Análisis de sensores de flexión y acelerómetros.
* Programar la respuesta necesaria para cada señal emitida por el sensor según su posición.
* Implementar un código, en el cual se guardará cada movimiento y su correspondiente significado.
* Configuración de un sistema convertidor de señales análogas a digitales.
* Implementación en pantalla la traducción de cada señal.


**Resumen**
Este proyecto consiste en la implementación de un guante electrónico, el cual será capaz de detectar, analizar y traducir los movimientos de los dedos, para finalmente enviar a través de wifi a un dispositivo móvil dicha traducción.   


**Introducción**

La comunicación con las personas que presentan problemas del habla siempre se ha visto dificultado, esto debido a que la lengua de señas es compleja y no todas las personas lo entienden, por lo cual se busca crear un dispositivo que sea capaz de traducir este lenguaje y así poder mejorar la comunicación con ellas.

**Descripción del problema**

El proyecto consiste en la creación de un sistema, el cual sea capaz de mejorar la comunicación con las personas que tienen discapacidad para comunicarse verbalmente. Para esto se busca crear un dispositivo que
sea capaz de identificar el lenguaje de señas y que después reproduzca las palabras en un dispositivo móvil.

**Especificaciones y requerimientos del sistema**

*  Se requiere implementar un guante electrónico con las siguiente características:


   1. Capaz de captar el movimiento de los dedos y de las manos.
   2. Capaz de identificar los caracteres o palabras básicas mediante la decodificación.
   3. Se comunique con un dispositivo móvil a través de wifi. 
   4. Operar en un rango de temperatura entre 0 y 37 grados celsius. 
   5. Capaz de emitir la traducción a un dispositivo externo asequible para el usuario. 
   6. El sistema contará con dos estados, los cuales son: encendido y apagado (ON − OFF).
   7. Durante el estado apagado se espera que el dispositivo no tenga ningún consumo de energía.
   8. En el estado ON se espera que el dispositivo reciba y emita las señales necesarias para conseguir una     correcta traducción.
   9. El dispositivo se diseñará con el fin de que sea adaptado a la mano de un adulto. 

*  Funcionamiento:

   1. El dispositivo se prenderá desde la aplicación móvil. 
   2. A demás tendrá un pulsador en el guante para desde allí poder indicarle el momento de iniciar y terminar la transacción. 
   3. Los datos serán mostrados en una pantalla.

*  Diagramas de bloques:
![Caja negra](https://writelatex.s3.amazonaws.com/kcrpkqcgkqdd/uploads/1946/6932017/1.png)

Para la comunicación entre el dispositivo y el guante tendremos un módulo wi-fi ESP8266, el cuál es el siguiente:
![ESP8266](http://rubensm.com/wp-content/uploads/2015/01/esp8266.jpg)

Diagrama estructural del sistema
![Whisbone](https://raw.githubusercontent.com/joseduquem/TLS---20162/master/Whisbone%20LM32.png)

Diagrama de funcionamiento. 
![Diagrama funcional](https://writelatex.s3.amazonaws.com/kcrpkqcgkqdd/uploads/1114/6880890/1.png)


**Módulos externos**

![Diagrama funcional UART](https://raw.githubusercontent.com/joseduquem/TLS---20162/master/Diagramas%20Funcionales/Diagrama%20funcional%20UART.jpg)

Diagrama estructural del sistema
![Whisbone](https://raw.githubusercontent.com/joseduquem/TLS---20162/master/Whisbone%20LM32.png)

![Timer](https://raw.githubusercontent.com/joseduquem/TLS---20162/master/Diagramas%20Funcionales/TIMER.jpeg)

**Secciones HW/SW**

**Cronograma**

![Tareas](http://www.fotoefectos.com/images/201609/18/fotoefectos.com__final_2166123281629_.jpg?act=37)


