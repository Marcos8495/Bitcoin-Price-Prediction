# **Previsión de Ventas de Bitcoin**

El cuaderno presenta un flujo completo de análisis y predicción del precio de Bitcoin utilizando técnicas de series temporales y modelos de aprendizaje profundo. El objetivo principal es construir un sistema capaz de entender el comportamiento histórico del precio y generar proyecciones futuras fundamentadas en métodos estadísticos y de inteligencia artificial.

El proceso comienza con la extracción de datos históricos diarios de Bitcoin desde Yahoo Finance mediante la librería yfinance. Posteriormente, se realiza la carga, limpieza y preparación de datos, conservando principalmente la fecha y el precio de cierre, además de verificar formatos y consistencia temporal.

En la fase de análisis exploratorio de datos (EDA) se estudian estadísticas descriptivas, distribución de precios, presencia de valores atípicos, tendencia general y patrones de autocorrelación. Se aplican técnicas de suavizado y gráficos de rezagos (lag plots) para evaluar dependencias temporales. También se realiza una descomposición de la serie temporal en tendencia, estacionalidad y residuo, lo que permite entender mejor la estructura subyacente del comportamiento del precio.

A continuación, se evalúa la estacionariedad de la serie mediante el test de Dickey-Fuller aumentado (ADF). Al detectarse no estacionariedad, se aplica diferenciación hasta lograr una serie adecuada para modelado estadístico.

El primer enfoque predictivo utiliza un modelo SARIMA, ajustado tras analizar los componentes autorregresivos, de diferenciación y de media móvil. Aunque el modelo logra capturar parte de la dinámica temporal, se concluye que su capacidad explicativa es limitada dada la alta volatilidad del activo.

Por ello, el cuaderno avanza hacia un enfoque más avanzado basado en Transformers de Deep Learning. Se escalan los datos, se crean secuencias de entrada-salida y se diseña una arquitectura neuronal para modelar dependencias a largo plazo. Finalmente, el modelo se entrena y se generan predicciones futuras a seis meses, mostrando cómo las redes neuronales pueden adaptarse mejor a patrones complejos y no lineales del mercado cripto.

En conjunto, el cuaderno ilustra una comparación práctica entre métodos estadísticos clásicos y modelos modernos de inteligencia artificial aplicados a finanzas.
