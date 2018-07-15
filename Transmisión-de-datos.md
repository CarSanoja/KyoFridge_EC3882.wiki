### Transmisión

En el Firmware del DEMOQE128, se especifica un forma ininterrumpida de operar bastante específica. Ya que se desea una frecuencia de muestreo en particular que coincida con las características eléctricas de las señales con las que estamos trabjaando. En esta oportunidad nos vamos a fijar en trabajar con la frecuencia de nyquist para muestrear las señales. Esto implica que para la señal del Electret, nos interesa muestrear la señal a 3Khz (cada 0,33ms). Para la señal de temperatura expandimos estoy medimos cada 4 segundos ya que no nos interesa trabajar con frecuencias altas con este sensor debido al comportamiento eléctrico y temporal del mismo.

¿Por qué no enviar todos los sensores siempre?. Debido a las limitaciones de tasa de transferencia de datos del dispositivo. Solo podemos operar a 115200 baudios por segundo como máximo. 

Para llevar a cabo este control de tiempo, se trabaja con el componente TimerInterrupt de CodeWarrior, en el cual se puede establecer la ejecución o trigger de una interrupción en el código principal cada X unidades de tiempo, y cuando se ejecute esa interrupción, se puede hacer una instrucción en particular.

En este caso, se desea que cada vez que se lleve a cabo la interrupción, se levante una bandera que sea procesada en el código principal del firmware para que se proceda a hacer el sampling de las señales analógicas y que se lleve a cabo el envío de los datos inmediatamente después.

Debido a la naturaleza de este proyecto y al hecho de que el sensor de temperatura no será necesario en todos los instantes, se trabaja con DOS tramas para enviar por puerto serial. Una trama de 3 Bytes que se envía casi siempre, y una trama de 5 Bytes que se envía cada 4 segundos. La trama de 5 Bytes contiene la información del sensor de temperatura.
Para hacer esto, cada vez que se ejecuta una interrupción se suma un contador que llega hasta 12000 (cuando este contador alcance este valor, habrán transcurrido 4 segundos).

En el siguiente diagrama de flujo se puede observar este procedimiento con mayor detalle:

![DIAGRAMAQUEFRAO](https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/wiki_image/BLOCKDIAGRAM%20(1).png)

Cabe destacar que ambos ciclos corren simultaneamente debido a la variedad de timers del microcontrolador

# Tipos de Datos y Comunicación Serial

Ahondándo en los requerimientos del proyecto y las tramas. Cada Sensor Analógico es procesado por el ADC del microcontrolador y transformado a un valor de 12 bits.

Es por ello la necesidad de usar 3 o 5 bytes para enviar 1 o 2 canales analógicos, respectivamente.

A continuación se explica la estructura de la trama de datos a ser enviada por el puerto serial del DEMOQE128:

## Trama de 3 Bytes

![F3 LUL](https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/wiki_image/F3.PNG)

Se observa que se cuenta con un HEADER o Encabezado que es el valor 0xF3. Este valor servirá en el equipo receptor para denotar que a partir de este valor vienen otros dos bytes y esa es la data relevante de dicho ciclo de envío. Este byte de sincronización es indispensable para la operación adecuada de la transmisión por el puerto serial.

Ahora, si el valor 0xF3 llegase a ocurrir dentro de la lectura del valor del ADC, esto representaría un problema. Es por ello que se "rompen" los 12 bits del ADC1 entre dos bytes según esta estructura mostrada. De esta forma, al fijar un 0 como el bit mas significativo de cada byte de datos, se garantiza que la data nunca tendrá el valor 0xF3.

Adicionalmente, se puede observar que los bits de los sensores digitales están aqui en la lectura del canal 1, para garantizar que siempre sean tomados en cuenta. Veamos que ocurre con la trama de 5 bytes.

## Trama de 5 Bytes

![f5 lal](https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/wiki_image/F5.PNG)

La estructura es similar a la trama de 3 bytes, solo que en este caso el encabezado es 0xF5 y se agregan dos bytes que son los que poseen la información correspondiente al sensor de temperatura. Recuerden que estos datos se envían sólo cada 4 segundos. 

De esta forma, desde cualquier software o equipo de recepción utilizado, se sabrá que:

Si se recibe 0xF3:
* Solo vienen dos bytes de data consiguientes a este byte
* Estos bytes contienen la información del sensor Electret y de los sensores digitales

Si se recibe 0xF5:
* Se reciben 4 bytes de data
* Los dos primeros bytes contienen la data del sensor electret y sensores digitalaes
* Los dos últimos bytes contienen la data del sensor de temperatura LM34.

Al trabajar de esta forma, se pudo observar que hubo muy pocas fallas en cuanto a desincronización. Sin embargo, en el código en python se implementó un failsafe en caso de que llegasen encabezados sueltos.

Para mayor información, ver el código de Firmware de la entrega final en este repositorio de Github del proyecto.