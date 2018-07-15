## Sensores:

Temperatura:\
El sensor de temperatura se tomo como un sensor analógico. Lo primero que debe realizarse es normalizar los valores dado que la digitalización del valor analógico es codifica entre 0 y 4096. Luego, dicho valor de voltaje de voltaje es transformado a su equivalente en grados centígrados: \

<p align="center">
  Grados centígrados:  dato_recibido*(3/4096)*(100/4.59)
</p>

Opto-Acoplador:\
El sensor fue interpretado como un sensor digital que provee información sobe el estatus de la puerta de la nevera.\ 
* Si la señal recibida es 1, la puerta se encuentra abierta   
* Si la señal recibida es 0, la puerta se encuentra cerrada                               

Botón:\
El botón del DemoQE es interpretado como un habilitador. Señala en que momento debe ser analizado el micrófono.

Electret:\
El electret es el segundo sensor analógico. A través de él se detecta una señal proveniente de un generador de sonido. El análisis del mismo consiste en dos etapas:
1. Normalización: al igual que el sensor de temperatura, necesita ser normalizado.
<p align="center">
  Dato_normalizado:  dato_recibido*(3/4096)
</p>
2. Para distinguir entre una señal constante (no sonido) y la señal de activación se utilizó un anális de amplitud a través de histrogramas.\
En estadística, un histograma es una representación gráfica de una variable en forma de barras, donde la superficie de cada barra es proporcional a la frecuencia de los valores representados. Por ello, cuando se esta recibiendo un valor constante teóricamente, la información estará centrada en un sólo rango de valores de frecuencia.\ 

<p align="center">
  <img width="800" height="400" src="https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/wiki_image/hist_one.png">

Por otro lado, si dichos valores se esparsen y la frecuencia de los valores deja de pertenecer sólo a un intervalo, se interpreta que se esta recibiendo la señal de activación.

<p align="center">
  <img width="800" height="400" src="https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/wiki_image/hist_two.png">
</p>