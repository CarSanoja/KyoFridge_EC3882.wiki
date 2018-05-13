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
`
do{
error	= AD1_MeasureChan(TRUE, 0);
}while(error!=ERR_OK);
do{
   error = AD1_GetChanValue16(0, &iADC);
}while(error!=ERR_OK);
iADC.u16 = iADC.u16 >> 4;
iADC.u16 = iADC.u16 & 0xFFF;
`

### Protocolo