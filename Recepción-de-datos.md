# Recepción

La recepción de los datos conlleva los siguientes pasos:\

*  **Detección de encabezado** El objetivo de contar con un protocolo de comunicación es proporcionar una forma de detectar de forma correcta el mensaje enviado. Por ello, el primer paso es encontrar el encabezado del mensaje.\
<p align="center">
  <img width="100" height="100" src="encabezado">
</p>
*   **Análisis de encabezado** Debido a que la información en el mensaje varía cada 4 segundos se debe determinar cual de ellos es el recibido. \
* Si el encabezado recibido es igual a "245", se estan recibiendo los dos canales completos.\
* Si el encabezado recibido es igual a "243", se esta recibiendo sólo el primer canal.\
<p align="center">
  <img width="100" height="100" src="encabezado">
</p>
*   **Decodificar los datos** 

