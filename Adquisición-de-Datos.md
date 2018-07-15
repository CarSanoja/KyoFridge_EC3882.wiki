# Adquisición de Señal Analógica: Micrófono Electret

![Schematic Electret](https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/wiki_image/Electret.png)
 
El Micrófono recibe la señal sonora a y esta es procesada. A continuación se explica cada segmento del esquemático.

* Electret y Rmic: Se calibró esta resistencia en particular para obtener una salida de 2.5V ante la ausencia de sonido en la entrada del micrófono. Este valor de voltaje es de interés ya que se encuentra en el medio del rango de voltaje de operación de los amplificadores operacionales a utilizar

* Buffer_A: Este buffer es necesario colocarlo para evitar inconvenientes con acoplamiento de impedancias con la etapa de filtro Pasa-Bajo a continuación.

* Filtro Pasa-Bajos: RLP y CLP fueron calculadas para obtener una frecuencia de corte de 1,5KHz. Se garantiza que con esta frecuencia se puede obtener una lectura adecuada. Esto implica que al momento de hacer el muestreo de la señal se debe trabajar al menos a 3KHz (Ley de Nyquist). Se utiliza el buffer_B para hacer este filtro activo. A continuación se puede apreciar una muestra del filtro pasabajos funcionando al aplaudir fuertemente cerca del electret.

![LOWPASS](https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/wiki_image/lowpassbeforeandafter.png)

La señal de arriba es la señal pura sin modificaciones, mientras que la de abajo es la señal filtrada.

* Atenuación de la Señal: con Rd1 y Rd2, se obtiene una atenuación de 0,66 para la señal recibida, esto garantiza que la señal nunca superará 3V hacia el Microcontrolador.

* Circuito de Protección:Con el Bufffer_C, RP y el Zener de 3V. Se manejó una precaución durante las pruebas en el laboratorio para evitar dañar el microcontrolador en caso de posibles errores de conexión. Esta etapa no es obligatoria.

Una vez conectada cada una de estas etapas se puede recibir la data en el microcontrolador exitosamente.

# Adquisición de Señal Analógica: Sensor de Temperatura LM34

![LM34](https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/wiki_image/LM34.png)

El sensor de temperatura LM34 cuenta con las siguientes características:
* Respuesta Lenta
* Salida: 100 mV/°C
* Salida Analógica

Por lo tanto, se trabajón con este sistema de adquisición, enfocándose en aprovechar la lenta respuesta del sensor y diseñando un filtro pasa-bajos adecuado que sea apto para este tipo de lectura, de modo que se pueda evitar cualquier tipo de ruido no deseado al momento de adquirir en el MCU.

* LM34: Se alimenta el LM34 con 5V

* Filtro Pasa-Bajos con Ganancia: Ahora, con la Resistencia de 15k y el condensador de 10nF se obtiene un filtro pasa-bajos de 1Hz, cabe recordar que en el microcontrolador se estará muestreando esta señala cada 4 segundos, por lo que una frecuencia de corte de filtro pasa-bajos es necesaria para evitar efectos de aliasing. 
Adicionalmente, se introduzco una ganancia en lugar de un seguidor de voltaje en el filtro pasa bajos para obtener una mejroa en resolución al momento de hacer la lectura de temperatura, con las resistencias de 34k y 10k se obtiene una ganancia aproximada de 4,4 V/V. Cabe acotar que este cambio será tomado en cuenta con detenimiento en el procesamiento de estas señales en el código correspondiente.

* Protección: Al igual que con el Electret, se trabajó con un circuito de protección con un Zener de 3V y una resistencia de 100 ohms.

# Adquisición de Señal Digital: Optoacoplador

![optooo](https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/wiki_image/OPTO.png)

Debido a la naturaleza de este sensor como sensor binario o digital, se opera con el transistor del optoacoplador como switch. Por ello, no se va a operar en la región de ganancia. Con la resistencias colocadas en los puertos correspondientes, se garantiza una operación binaria dependiendo de si el LED del optoacoplador puede generar corrientes en la base del transistor o no.

Se puede observar que se colocan dos compuertas NOT en cascada. Gracias a la primera compuerta NOT, el umbral de respuesta binaria del circuito mejora bastante, sin embargo arroja una polaridad inversa a la deseada, por lo tanto se aprovecha otro de los NOT disponibles en el dispositivo DIP y se obtiene un HIGH cada vez que se bloquea la vista del optoacoplador y un LOW siempre que esté despejado.