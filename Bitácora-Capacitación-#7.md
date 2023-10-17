Durante la semana anterior a la capacitación se presentaron conceptos relacionados al machine learning, conceptos como clustering, redes neuronales, classifiers y muchos mas, con el fin de entender como funcionan, para que pueden ser utilizadas, y cuales son sus pros y contras.

Debido a restricciones de tiempo la actividad se realizo la semana siguiente la cual consistió de la detección de patos por el Duckiebot mediante una red neuronal pre-entrenada, el desafío en si no fue particularmente desafiante ya que fue bastante guiado y muy similar a desafíos anteriores.

Consistió pasar la imagen a escala de grises y pasarla por el `cv2.CascadeClassifier` con el modelo. Obtuvimos resultados bastante buenos, esta detección era bastante mas consistente frente a cambios de iluminación y distintas orientaciones del pato.

<p float="left" align="center">
<img align="top" src="https://github.com/dariasc/bitacoras-duckietown/assets/20099588/ecfb49c2-9580-4274-b138-aa3057f361d8" width="40%">
<img align="top" src="https://github.com/dariasc/bitacoras-duckietown/assets/20099588/9db3cc46-bb59-4cb0-831f-cbf0257a338f" width="41%">
</p>

Aunque un negativo de este método es que ahora era mas común los falsos positivos como por ejemplo consistentemente detectaba los conos de Duckietown como patos, aunque probablemente es posible arreglar cambiando los parámetros de entrenamiento.

Creo que las clases en si no fueron estrictamente necesarias para completar el desafío sin embargo personalmente me gusta tener una noción aunque sea básica de las tecnologías que voy a usar.