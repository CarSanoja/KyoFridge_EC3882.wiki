### Actuador

Cuando la señal de habilitación es activada y procesada a través del micrófono, se activa la cámara. Una vez es recibida la señal, se toma una foto al interior de la nevera, se procesa, y se refleja el contenido de la misma en la interfaz.\
Las herramientas utilizadas para el análisis fueron: OpenCV y TensorFlow.
* OpenCV: OpenCV (Open Source Computer Vision Library) is an open source computer vision and machine learning software library. OpenCV was built to provide a common infrastructure for computer vision applications and to accelerate the use of machine perception in the commercial products. 
* TensorFlow: TensorFlow is an open source software library for numerical computation using data-flow graphs. 

Para la detección y clasificación del ojeto se utilizó una técnica que involucra redes neuronales convolucionales. Las redes neuronales convolucionales consisten en múltiples capas de filtros convolucionales de una o mas dimensiones. Despues de cada capa, por lo general se añade una funcion para realizar un mapeo causal no-lineal.

Como redes de clasificacion, al principio se encuentra la fase de extracción de características, compuesta de neuronas convolucionales y de reducción de muestreo. Al final de la red se encuentran neuronas de perceptron sencillas para realizar la clasificación final sobre las características extraídas. La fase de extracción de características se asemeja al proceso estimulante en las células de la corteza visual. Esta fase se compone de capas alternas de neuronas convolucionales y neuronas de reducción de muestreo. Según progresan los datos a lo largo de esta fase, se disminuye su dimensionalidad, siendo las neuronas en capas lejanas mucho menos sensibles a perturbaciones en los datos de entrada, pero al mismo tiempo siendo estas activadas por características cada vez más complejas.

Estructura:

<p align="center">
  <img width="100" height="100" src="https://github.com/CarSanoja/KyoFridge_EC3882/blob/master/src/wiki_image/NN.png">
</p>
