### Sensores:

# Temperatura:
El sensor de temperatura se tomo como un sensor analógico. Lo primero que debe realizarse es normalizar los valores dado que la digitalización del valor analógico es codifica entre 0 y 4096. Luego, dicho valor de voltaje de voltaje es transformado a su equivalente en grados centígrados: \
<p align="center">
  Grados centígrados:  dato_recibido*(3/4096)*(100/4.59)
</p>
# Opto-Acoplador:
El sensor fue interpretado como un sensor digital que provee información sobe el estatus de la puerta de la nevera.\ 
* Si la señal recibida es 1, la puerta se encuentra abierta   
* Si la señal recibida es 0, la puerta se encuentra cerrada                               