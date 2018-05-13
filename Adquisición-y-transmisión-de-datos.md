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
Dado que el ADc hace un corrimiento de 4 bits a la izquierda cuando lee, se corrige ese error haciendo un shift a la derecha por la misma cantidad.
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