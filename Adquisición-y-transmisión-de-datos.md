### Adquisión
 El proceso de adquisión se realiza a través del ADC. El módulo ADC del microcontrolador Freescale MC9S08QE128 cuenta con 24 canales de conversión cada uno a 12bits de resolución. Para el presente proyecto se utilizaron dos canales (PTA0 y PTA1) para realizar la recepción de las señales provenientes de los sensores analógicos. Para los sensores digitales, se utilizan dos de los botones del microcontrolador. 

Para realizar la adquisición de señales analógicas provenientes del ADC se utilizó una maquina de estados donde se cumplen los sguientes pasos:
* Crear variables de almacenamiento:
`	// Estructura que crea un farmato para las variales que almacenaran datos de los
	// sensores `
	`typedef union{
		unsigned char u8[2];
		unsigned int u16;
	}VALOR;`
`	volatile VALOR iADC, aux1, iADC2, aux2;`
* Medición del ADC:
De forma general se utiliza una previsión ante posibles errores de lectura a través de un Do-While. Se lee el canal del ADC:
`
do{
error	= AD1_MeasureChan(TRUE, 0);
}while(error!=ERR_OK);`
Se guarda el valor en la variable iADC
`do{
   error = AD1_GetChanValue16(0, &iADC);
}while(error!=ERR_OK);`
La información de los sensores analógicos está contenida en 2 bytes. Una vez que el ADC convierte el valor medido, es necesario hacer un shift hacia la derecha cuatro veces, ya que la función “GetChanValue16” hace lo contrario al terminar la conversión, por lo que es necesario reacomodarlo. 
`iADC.u16 = iADC.u16 >> 4;
iADC.u16 = iADC.u16 & 0xFFF;`

Para realizar la adquisición de señales digitales, se analiza el puerto del boton para saber en que momento fue presionado, cambiar el estado y encender un led para comprobar su funcionamiento.
`if (SW1) {
LED1 = ON;
d1 = 0x5F;
} else {LED1 = OFF;d1 = 0x1F;}`

### Protocolo
Dado que el ADC se configura para recibir 12 bits y por el canal solo pueden ser enviadas 8 por paquete, se debe acondicionar la señal para que el receptor pueda entender la información.
El protocolo a utilizar consiste en un encabezado y un patron para identificar bits digitales y analógicos.
`Encabezado: F# donde # es el numero de bloques a ser enviados.`
![](https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/protocol.png)

El protocolo se implementó de la siguiente forma:
* Para poder enviar una trama por serial compuesta por 2 bytes y un encabezado se define una lista que contenga todos los datos almacenados en un solo lugar importamnte notar que se envia datos tipo caracter.
`unsigned char tADC[5] = {0xF5,0x60,0x00,0x00,0x00};`
`aux1.u16 = iADC.u16 >> 7; // Los ultimos 5 bits se aislan haciendo shift de 7 a la derecha
aux1.u16 = aux1.u16 & 0x1F; // Aqui estan los primeros 5 bits
iADC.u16 = iADC.u16 & 0x0EF; // Aqui estan los otros 7 bits
tADC[1] = tADC[1] | aux1.u16; // Se guardan los 5 bits
tADC[2] = tADC[2] | iADC.u16; //Se guardan los 7 bits `

Los bits ya codificados se guardan en la lista donde se simula el orden del protocolo.

### Transmisión de datos
Para realizar el envio de la trama, se recorre cada parte de la lista y se envían por separado tomando en consideración la tasa de muestreo y las interrupciones.
`if (i==0){
			do{
	  		error = AS1_SendChar(tADC[0]);
i=i+1;}while(error!=ERR_OK);}`

### Resultados

Para observar las señales enviadas a través del puerto serial se desarrollo un script en python para hacer la recepción serial del contenido. [Script Receptor Serial communication](https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/Serial_Communication_Oscilloscope.ipynb)
En la imagen se puede apreciar como son eviados los datos por serial y se recibe la trama en el orden deseado.
![CommunicationResult](https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/Serial_Communication_Result.png)
