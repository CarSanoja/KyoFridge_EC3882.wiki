# Recepción

La recepción de los datos conlleva los siguientes pasos:\

* Detección de encabezado: El objetivo de contar con un protocolo de comunicación es proporcionar una forma de detectar de forma correcta el mensaje enviado. Por ello, el primer paso es encontrar el encabezado del mensaje.\
<p align="center">
  <img width="100" height="100" src="https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/wiki_image/encabezado.png">
</p>\
* Análisis de encabezado: Debido a que la información en el mensaje varía cada 4 segundos se debe determinar cual de ellos es el recibido. \
* Si el encabezado recibido es igual a "245", se estan recibiendo los dos canales completos.\
* Si el encabezado recibido es igual a "243", se esta recibiendo sólo el primer canal.\
<p align="center">
  <img width="200" height="100" src="https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/wiki_image/anal_enc.png">
</p>
* Decodificar los datos: En esta etapa se realiza la separación de los datos del canal recibido.
<p align="center">
  <img width="300" height="100" src="https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/wiki_image/deco_enc.png">
</p>
* Guardar los datos: finalmente, una vez los datos fueron separados del mensaje, se guardan en una lista para posteriores análisis y se retorna al paso 1.
<p align="center">
  <img width="400" height="100" src="https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/wiki_image/gua_enc.png">
</p>