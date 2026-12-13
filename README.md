# ¿Va a estar lleno el gimnasio? Clasificación, regresión y un sistema multiagente

Trabajo del curso de Inteligencia Artificial (UDP). Usa el dataset [Crowdedness at the Campus Gym](https://www.kaggle.com/datasets/nsrose7224/crowdedness-at-the-campus-gym) de Kaggle para responder dos preguntas a partir de la hora y el día de la semana:

- **Clasificación:** ¿el gimnasio va a estar lleno?
- **Regresión:** ¿cuántas personas va a haber?

## Cómo está resuelto

**Clasificación.** Se considera "lleno" cuando la cantidad de personas supera el percentil 75. Se comparan tres modelos: regresión logística, KNN y SVM. Cada uno se evalúa con accuracy, F1 y precision, y se elige el mejor con un puntaje ponderado (F1 50 %, accuracy 30 %, precision 20 %).

**Regresión.** Se comparan regresión lineal y KNN, medidos con RMSE y R².

**Sistema multiagente.** Al final se juntan un clasificador (SVC) y un regresor (SVR) en una sola ejecución, y con las dos respuestas se arma una conclusión. Por ejemplo: "El gimnasio no estará lleno. Se esperan aproximadamente N personas".

## Tecnologías

Python, pandas, scikit-learn, NumPy, kagglehub.

## Cómo usarlo

Todo está en el archivo `Algoritmos-ML-MAS`, separado por partes. Se pensó para correr en un notebook de Kaggle o Colab; el dataset se descarga con `kagglehub`.
