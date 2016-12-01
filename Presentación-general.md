**Guante electrónico traductor del lenguaje de señas**

**Resumen**
Este documento pretendemos exponer metódicamente, y el análisis  general, de nuestro proyecto que consiste en la implementación de un guante electrónico que contará con sensores de flexión (resistivos), los cuales al doblarsen con el movimiento de los dedos tendrán diferentes valores de resistencia. Una vez que se tenga lo anterior, la señal se enviará a un dispositivo (ADS1115) que convertirá la señal, que es análoga a digital, todo ello por medio de un protocolo de comunicación I2C. Después de tener la señal digital, se emitirá a la Nexys4 y allí se codificará y posteriormente se comparará con los caracteres que pretendemos evidenciar (alfabeto); una vez hecho eso y se tenga un carácter (letra) viable se enviará a un dispositivo móvil o un computador por medio de wifi (ESP8266) a través de un bus de comunicación UART. 

De forma general, el dispositivo será capaz de detectar, analizar y traducir los movimientos de los dedos, para finalmente enviarlos a través de wifi a un dispositivo móvil dicha traducción. 

Para la implementación física del proyecto, se hará uso de una Nexys4, la cual llevará embebido el procesador LM32 y la descripción en hardware de algunos periféricos que ayudaran a realizar todas las funciones que se han especificado. Este tema se tratará más adelante.  

**Objetivos**

Objetivo general

* Análisis, diseño e implementación de un guante electrónico con el cual se pueda traducir los movimientos del lenguaje de señas a uno universal (alfabético) para facilitar la comunicación con las personas privadas físicamente de la facultad del habla.

Objetivos específicos
* Implementación de los protocolos de comunicación UART e I2C.
* Análisis de sensores de flexión, ADC y acelerómetros.
* Configuración de un sistema convertidor de señales análogas a digitales.
* Programar la respuesta necesaria para cada señal emitida por el sensor según su posición.
* Implementar una codificación, en la cual se comparará la señal con su correspondiente significado.
* Emitir por medio de un módulo wifi a un dipositivo de impresión los códigos generados.
* Implementación en pantalla la traducción de cada señal.





**Introducción**
La incomunicación es uno de los mayores problemas a los que se puede enfrentar una persona, sobre todo en el caso de los individuos que la sufren y son conscientes de ello.

Podemos encontrarnos personas que poseen dificultades en el lenguaje oral, debido a trastornos en su aparato fonoarticulatorio a consecuencia de:
* Sordera
* Afasia
* Autismo
* Discapacidad intelectual
* Parálisis cerebral infantil

La discapacidad auditiva y oral es realmente un gran problema para la persona que lo padece al momento de desarrollarse e integrarse con, y, a la sociedad, partiendo de problemas tan complejos como el hecho de que no existan, por lo menos en nuestro país, instituciones especializadas y asequibles para que los niños con tal discapacidad puedan recibir una óptima educación. 

Por consiguiente, la comunicación con las personas que presentan problemas de comunicación siempre se ha visto dificultado, esto debido a que el lenguaje de señas es complejo, o por lo menos la demanda no es tan alta como para generar programas que incentiven el estudio y aprendizaje de este, y no todas las personas lo entienden, por lo cual pretendemos crear un dispositivo que sea capaz de traducir este lenguaje y así poder mejorar la comunicación con muchas personas que padecen tal inconveniente de habla.

**Descripción del problema**

El proyecto consiste en la creación de un sistema (guante), el cual sea capaz de mejorar la comunicación con las personas que tienen discapacidad para comunicarse verbalmente. Para esto se busca crear un dispositivo que identifique el lenguaje de señas y que después reproduzca las palabras y letras en un dispositivo móvil.

![Prototipo](https://blog.arduino.cc/wp-content/uploads/2014/07/robot_hand_1.jpg)

**Especificaciones y requerimientos del sistema**
A grandes rasgos el dispositivo debe funcionar a partir de algún pulso mecánico y el usuario deberá entrelazar la comunicación entre el guante y el dispositivo móvil simplemente entrando a la aplicación (Simple Socket Tester), seleccionando la opción de server y colocar el puerto elegido para el módulo. Una vez en la aplicación y prendido el dispositivo, se empezará a recibir las señales (letras).


*  Se requiere implementar un guante electrónico con las siguiente características operativas:


   1. Capaz de captar el movimiento de los dedos y de la mano.
   2. Capaz de identificar los caracteres o palabras básicas mediante la decodificación.
   3. Se comunique con un dispositivo móvil a través de wifi. 
   4. Operar en un rango de temperatura entre 0 y 45 grados centígrados. 
   5. Capaz de emitir la traducción a un dispositivo externo asequible para el usuario. 
   6. El sistema contará con dos estados, los cuales son: encendido y apagado (ON − OFF).
   7. Durante el estado apagado se espera que el dispositivo no tenga ningún consumo de energía.
   8. En el estado ON se espera que el dispositivo reciba y emita las señales necesarias para conseguir una correcta traducción.
   9. El dispositivo se diseñará con el fin de que sea adaptado a la mano de un adulto. 

*  Funcionamiento:

   1. El dispositivo se prenderá al ser alimentado por una fuente de 5V.
   2. El envío de las señales (letras) empezará al realizar un movimiento inicial.
   3. Se realizará una codificación de las señales y posteriormente asignarles un valor (letra) definido.
   4. Habrá un límite o rango de tiempo durante en cual el dispositivo tomará, analizará y enviará la señal en la que se encuentren los sensores. En los otros instantes, por supuesto, no se emitirá nada; y si durante el tiempo de enviar hay un simbolo que al compararlo no corresponde con uno conocido, este no se enviará.  
   5. Se programará un algoritmo para comparar las señales de entrada (codificadas) con las previamente guardadas. 
   6. Los datos serán mostrados en una pantalla.

*  Diagramas de cajas:
![Caja negra](https://github.com/joseduquem/TLS---20162/blob/master/traductor.png)


Diagrama estructural del sistema
![Whisbone](https://github.com/joseduquem/TLS---20162/blob/master/whisbone.png)

Diagrama de funcionamiento. 
![Diagrama funcional](https://github.com/joseduquem/TLS---20162/blob/master/diagramadebloques.png)

**Periféricos**

Los periféricos que implementaremos con tal de que funcione correctamente nuestro proyecto, teniendo como procesador principal al lm32 son los siguientes:
  * ESP8266: Para este módulo de wifi es necesario implementar el protocolo UART para la transmisión de datos desde la Nexys4 hasta el dispositivo móvil. Como sus siglas en inglés lo indican, este es un sistema para transmisión y recepción de datos de forma serial y asíncrona. Los buses de transmisión tipo UART cuentan con 3 pistas fundamentales; una de transmisión, una de recepción y otra de tierra.
![PERIFÉRICO](http://rubensm.com/wp-content/uploads/2015/01/esp8266.jpg)

  * ADS1115: es un convertidor de análogo a digital con 16 bits de resolución ofrecidos en un paquete QFN-10 ultra-pequeño. Los datos se transfieren a través de una interfaz serie compatible con I2C. Se pueden seleccionar cuatro direcciones de esclavos I2C. Funciona desde una sola fuente de alimentación que varía de 2.0V a 5.5V. Dicho convetidor ofrece rangos de entrada desde tan sólo ± 256mV, permitiendo medir grandes y pequeñas señales con alta resolución. El ADS1115 también cuenta con un multiplexor de entrada (MUX) que proporciona dos entradas diferenciales o cuatro de un solo extremo. Funciona en modo de conversión continua o en un modo de disparo único que se apaga automáticamente después de una conversión y reduce considerablemente el consumo de corriente durante los períodos de inactividad.
![PERIFÉRICO](https://cdn-learn.adafruit.com/guides/images/000/000/145/medium800/ADC1115_LRG.jpg?1448301065)

 * HR9V Batería de alto rendimiento 9V 170 mAh. 

![Batería](http://www.duracelldirect.es/i/products/88752-alt1.jpg)

**Selescción  SW/HW**

  1. Elementos Hardware

      a. Módulo de comunicación I2C.

      b. Módulo de comunicación UART.

      c. Módulo TIMER.

  2. Elementos Software

      a. Recepción y procesamiento de las señales de los periféricos.

      b. Codificación de las señales recibidas.

      c. Comparación y generación de códigos universales (letras).

      d. Emisión del mensaje a un dispositivo externo. 

**Módulos externos**



Diagrama estructural del sistema
![Whisbone](https://github.com/joseduquem/TLS---20162/blob/master/whisbone.png)



*Timer: Este protocolo permite realizar modificaciones en el tiempo en el que opera el lm32,para esto el protocolo consta de seis registros lo cuales pueden ser modificados y leidos por el procesador,para poder modificer los registros se es necesario de una señal la cual indique la direccion del registro al cual se quiere ingresar.  
  

![Timer](https://raw.githubusercontent.com/joseduquem/TLS---20162/master/Diagramas%20Funcionales/TIMER.jpeg)
**Protocolos de comunicación**
* I2C: es un bus serie de datos desarrollado en 1982 por Philips Semiconductors (hoy NXP Semiconductors). Se utiliza principalmente internamente para la comunicación entre diferentes partes de un circuito, por ejemplo, entre un controlador y circuitos periféricos integrados.

 El protocolo Inter-Integrated Circuits funciona mediante el principio maestro - esclavo y dos líneas de señal. Se requiere conectar el bus de datos (SDA) y el bus de reloj (SCL) a una resistencia de pull - up, esto debido a que es indispensable obtener una buena lectura del nivel alto en ambos escenarios. El funcionamiento del protocolo se basa en el envío de bits de forma sincronizada con la señal de reloj, esta oscila entre los 10 KHz y los 100 KHz para propósitos generales.

 La secuencia que debe seguirse para la Lectura / Escritura de los datos es la siguiente:
 1. Enviar el bit de inicio: la señal de inicio de transmisión se da cuando el reloj mantiene un estado alto y el bus de datos, en un estado alto actual, cae a estado bajo.

 2. Envío de la dirección del esclavo: se envían 7 o 10 bits de direccionamiento, los cuales indican cual es el dispositivo esclavo. 

 3. Bit R/W: se envía un bit que indica si el dato es de lectura (R = 1) o escritura (W = 0).

 4. Bit ACK: Bit de reconocimiento de datos. Dependiendo si el Maestro transmite datos (Write) o  los recibe del esclavo (Read), este bit es enviado por uno u otro. Este bit será de 0 si el envío de datos ha sido correcto, y de 1 en caso contrario.

 5. Envío del dato: Generalmente se envían 8 bits en cada secuencia. Para palabras más largas, es necesario enviar 2 o más secuencias similares.

 6. Segundo bit de ACK.

 7. Envío del bit de parada: El bit de parada se indica , nuevamente, con la señal de reloj en estado alto de forma permanente. El bus de datos muestra un flanco de subida.

![I2C](http://www.best-microcontroller-projects.com/images/i2c-tutorial-typical-signals.png)

De esta forma, se tiene un tamaño predefinido por cada secuencia (según se necesite un direccionamiento de 7 o de 10 bits).



* UART: Transmisor-Receptor Asíncrono Universal, es el dispositivo que controla los puertos y dispositivos serie. Se encuentra integrado en la placa base o en la tarjeta adaptadora del dispositivo. UART se basa en una útil y simple interfaz de comunicación serie, es muy común, y sirve como base en muchos protocolos de comunicación. Su canal de comunicación es en una sola vía en el que un extremo recibe y el otro transmite, las unidades de datos básicos transferidos son bytes (8 bits). Cada byte viaja en el cable precedido por un bit de inicio (0) y un bit de paridad (1), este último opcional. Por lo tanto, cada byte (8 bits) esta representado por 10 a 12 bits en el cable, y los bytes son enviados uno tras otro. Cuando la entrada está disponible, esta a nivel lógico alto. La velocidad de transmisión más comunes son 9600, 19200, 38400, 113200, entre otras.   

![Diagrama funcional UART](https://raw.githubusercontent.com/joseduquem/TLS---20162/master/Diagramas%20Funcionales/Diagrama%20funcional%20UART.jpg)


**Costos de producción**

| Materiales| Costo          |
| ------------- |:-------------:| 
| Sensores de Flexión      | 144.450 | 
| ESP8266      | 13.000      |
| ADS1115 | 20.000     |
| Otros | 50.000 |
| Total | 227450 |
 

**Cronograma**

| Trabajo| semana |
| ------------- |:-------------:| 
| Presentación proyecto      | 3     |
| Implementación UART|  6   |
| Implementación Timer | 8|
| IMplementacion I2C|13 |
| caracterización sensores | 15|
| Entrega proyecto|17 |