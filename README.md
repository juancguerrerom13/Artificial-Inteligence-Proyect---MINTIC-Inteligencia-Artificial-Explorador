# 🛍️ E-commerce Sentiment Analysis | Análisis de Sentimientos en Reseñas de E-commerce

*[English](#english) | [Español](#español)*

---

<a name="english"></a>
## 🇬🇧 English Version

### Artificial Intelligence project for sentiment analysis applied to e-commerce product reviews, using Machine Learning and Deep Learning techniques with Neural Networks.

## 📋 Project Description

This project implements a sentiment analysis model that classifies e-commerce customer reviews into three categories: **Negative**, **Neutral**, and **Positive**. The model uses a deep Neural Network built with TensorFlow/Keras to process text and predict the sentiment expressed in product reviews.

The dataset used contains women's clothing reviews from an e-commerce site, including ratings from 1 to 5 stars and comments written by customers.

## 🎯 Objectives

- Implement a multi-class sentiment classification model
- Process and clean text data for NLP analysis
- Train a Neural Network for text classification
- Evaluate model performance with standard metrics
- Visualize and analyze model results

## 🗂️ Dataset Structure

The **Women's E-Commerce Clothing Reviews** dataset includes the following features:

- **Review Text**: Customer review text
- **Rating**: Rating from 1 to 5
- **Sentiment**: Target variable (0=Negative, 1=Neutral, 2=Positive)
- Additional information about product and customer

### Sentiment Classification

- **Negative (0)**: Ratings 1-2 stars
- **Neutral (1)**: Rating 3 stars
- **Positive (2)**: Ratings 4-5 stars

## 🚀 Technologies Used

### Main Libraries

- **Python 3.x**: Main programming language
- **TensorFlow/Keras**: Deep Learning framework for model construction
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical operations
- **Scikit-learn**: Machine Learning tools (data splitting, metrics)
- **Matplotlib & Seaborn**: Data visualization
- **WordCloud**: Word cloud generation
- **KaggleHub**: Dataset download from Kaggle

## 📊 Methodology

### 1. Data Acquisition and Loading

```python
# Download dataset from Kaggle
import kagglehub
path = kagglehub.dataset_download("nicapotato/womens-ecommerce-clothing-reviews")
```

### 2. Data Exploration and Analysis

- Null values and duplicates analysis
- Descriptive statistics of the dataset
- Visualization of sentiment and rating distribution
- Analysis of review length by sentiment
- Generation of most frequent word cloud

### 3. Cleaning and Preprocessing

- Removal of null values in review field
- Duplicate removal
- Conversion to lowercase
- Removal of special characters and numbers
- Whitespace normalization
- Text tokenization
- Sequence padding (max length: 100 words)

### 4. Model Construction

**Neural Network Architecture:**

```
- Embedding Layer (5000 words, dimension 128)
- GlobalAveragePooling1D
- Dense (64 neurons, ReLU)
- Dropout (0.5)
- Dense (32 neurons, ReLU)
- Dropout (0.3)
- Dense (3 neurons, Softmax) - Output layer
```

**Training Parameters:**
- Optimizer: Adam
- Loss function: Sparse Categorical Crossentropy
- Metrics: Accuracy
- Epochs: 10
- Batch size: 32
- Validation: 20% of training data

### 5. Model Evaluation

The model is evaluated using:

- **Accuracy**: Overall model precision
- **Classification Report**: Precision, Recall, F1-Score per class
- **Confusion Matrix**: Confusion matrix visualized with heatmap
- **Training Curves**: Accuracy and Loss in training vs validation

## 📈 Results and Visualizations

The project includes multiple visualizations:

1. **Sentiment Distribution**: Bar chart showing proportion of each category
2. **Rating Distribution**: Histogram of 1-5 star ratings
3. **Review Length by Sentiment**: Comparative boxplot
4. **Word Cloud**: Visualization of most frequent terms
5. **Confusion Matrix**: Model performance evaluation
6. **Learning Curves**: Evolution of accuracy and loss during training

## 💻 Installation and Usage

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

### Installation

1. Clone or download the repository

2. Install dependencies:

```bash
pip install -r requirements.txt
```

### Execution

1. Open the `Proyecto.ipynb` file in Jupyter Notebook or JupyterLab

2. Execute cells sequentially

3. The trained model will be saved as `sentiment_analysis_model.h5`

### Prediction with New Reviews

```python
# Example of model usage for prediction
def predict_sentiment(text):
    cleaned = clean_text(text)
    sequence = tokenizer.texts_to_sequences([cleaned])
    padded = pad_sequences(sequence, maxlen=MAX_LENGTH)
    prediction = model.predict(padded)
    sentiment = np.argmax(prediction)
    confidence = np.max(prediction)
    return sentiment, confidence

# Test prediction
predict_sentiment("This product is amazing! I love it!")
# Result: Positive
```

## 📁 Project Structure

```
MINTIC-Inteligencia-Artificial/
│
├── Proyecto.ipynb                    # Main notebook with all code
├── README.md                         # Project documentation
├── requirements.txt                  # Project dependencies
├── sentiment_analysis_model.h5       # Saved trained model
├── Womens_Clothing_Reviews.csv      # Reviews dataset
├── data/                            # Directory for additional data
└── models/                          # Directory for additional models
```

## 🔍 Model Key Features

- **Vocabulary**: 5,000 most frequent words
- **Sequence length**: 100 words
- **Embedding dimension**: 128
- **Regularization**: Dropout to prevent overfitting
- **Data split**: 80% training, 20% testing

## 📊 Evaluation Metrics

The model is evaluated with the following metrics:

- **Accuracy**: Percentage of correct predictions
- **Precision**: Proportion of correct positive predictions
- **Recall**: Proportion of positive cases correctly identified
- **F1-Score**: Harmonic mean between precision and recall

## 🎓 Practical Applications

This model can be used for:

- Automatic product review analysis
- Real-time customer satisfaction monitoring
- Identification of improvement areas in products/services
- Prioritization of responses to dissatisfied customers
- Trend analysis in user opinions

## 🔮 Future Improvements

Possible project extensions:

- Implement more advanced models (BERT, GPT, transformers)
- Add specific aspect analysis (price, quality, shipping)
- Incorporate emoji and colloquial expression processing
- Develop a REST API for the model
- Create a web interface for real-time predictions
- Expand to other languages and domains

## 📝 Technical Notes

- The model uses **Embedding** to represent words as dense vectors
- **GlobalAveragePooling1D** reduces dimensionality by averaging sequences
- **Dropout** layers help prevent overfitting
- **Softmax** activation function in output enables multi-class classification

## 🤝 Contributions

This project was developed as part of the MINTIC - Artificial Intelligence program.

## 📄 License

This project is open source and available for educational purposes.

## 📧 Contact

For questions or suggestions about the project, please contact through the repository.

---

<a name="español"></a>
## 🇪🇸 Versión en Español

### Proyecto de Inteligencia Artificial para análisis de sentimientos aplicado a reseñas de productos de e-commerce, utilizando técnicas de Machine Learning y Deep Learning con Redes Neuronales.

## 📋 Descripción del Proyecto

Este proyecto implementa un modelo de análisis de sentimientos que clasifica reseñas de clientes de e-commerce en tres categorías: **Negativo**, **Neutral** y **Positivo**. El modelo utiliza una Red Neuronal profunda construida con TensorFlow/Keras para procesar texto y predecir el sentimiento expresado en las reseñas de productos.

El dataset utilizado contiene reseñas de ropa femenina de un sitio de e-commerce, incluyendo calificaciones de 1 a 5 estrellas y comentarios escritos por los clientes.

## 🎯 Objetivos

- Implementar un modelo de clasificación de sentimientos multiclase
- Procesar y limpiar datos de texto para análisis de NLP
- Entrenar una Red Neuronal para clasificación de texto
- Evaluar el desempeño del modelo con métricas estándar
- Visualizar y analizar los resultados del modelo

## 🗂️ Estructura del Dataset

El dataset **Women's E-Commerce Clothing Reviews** incluye las siguientes características:

- **Review Text**: Texto de la reseña del cliente
- **Rating**: Calificación del 1 al 5
- **Sentiment**: Variable objetivo (0=Negativo, 1=Neutral, 2=Positivo)
- Información adicional sobre el producto y el cliente

### Clasificación de Sentimientos

- **Negativo (0)**: Ratings 1-2 estrellas
- **Neutral (1)**: Rating 3 estrellas
- **Positivo (2)**: Ratings 4-5 estrellas

## 🚀 Tecnologías Utilizadas

### Librerías Principales

- **Python 3.x**: Lenguaje de programación principal
- **TensorFlow/Keras**: Framework de Deep Learning para construcción del modelo
- **Pandas**: Manipulación y análisis de datos
- **NumPy**: Operaciones numéricas
- **Scikit-learn**: Herramientas de Machine Learning (división de datos, métricas)
- **Matplotlib & Seaborn**: Visualización de datos
- **WordCloud**: Generación de nubes de palabras
- **KaggleHub**: Descarga de datasets desde Kaggle

## 📊 Metodología

### 1. Obtención y Carga de Datos

```python
# Descarga del dataset desde Kaggle
import kagglehub
path = kagglehub.dataset_download("nicapotato/womens-ecommerce-clothing-reviews")
```

### 2. Exploración y Análisis de Datos

- Análisis de valores nulos y duplicados
- Estadísticas descriptivas del dataset
- Visualización de la distribución de sentimientos y ratings
- Análisis de longitud de reseñas por sentimiento
- Generación de nube de palabras más frecuentes

### 3. Limpieza y Preprocesamiento

- Eliminación de valores nulos en el campo de reseñas
- Remoción de duplicados
- Conversión a minúsculas
- Eliminación de caracteres especiales y números
- Normalización de espacios en blanco
- Tokenización del texto
- Padding de secuencias (longitud máxima: 100 palabras)

### 4. Construcción del Modelo

**Arquitectura de la Red Neuronal:**

```
- Capa Embedding (5000 palabras, dimensión 128)
- GlobalAveragePooling1D
- Dense (64 neuronas, ReLU)
- Dropout (0.5)
- Dense (32 neuronas, ReLU)
- Dropout (0.3)
- Dense (3 neuronas, Softmax) - Capa de salida
```

**Parámetros de Entrenamiento:**
- Optimizador: Adam
- Función de pérdida: Sparse Categorical Crossentropy
- Métricas: Accuracy
- Épocas: 10
- Batch size: 32
- Validación: 20% de los datos de entrenamiento

### 5. Evaluación del Modelo

El modelo es evaluado utilizando:

- **Accuracy**: Precisión general del modelo
- **Classification Report**: Precision, Recall, F1-Score por clase
- **Confusion Matrix**: Matriz de confusión visualizada con heatmap
- **Curvas de Entrenamiento**: Accuracy y Loss en entrenamiento vs validación

## 📈 Resultados y Visualizaciones

El proyecto incluye múltiples visualizaciones:

1. **Distribución de Sentimientos**: Gráfico de barras mostrando la proporción de cada categoría
2. **Distribución de Ratings**: Histograma de calificaciones de 1-5 estrellas
3. **Longitud de Reseñas por Sentimiento**: Boxplot comparativo
4. **Nube de Palabras**: Visualización de términos más frecuentes
5. **Matriz de Confusión**: Evaluación del desempeño del modelo
6. **Curvas de Aprendizaje**: Evolución de accuracy y loss durante el entrenamiento

## 💻 Instalación y Uso

### Requisitos Previos

- Python 3.8 o superior
- pip (gestor de paquetes de Python)

### Instalación

1. Clonar o descargar el repositorio

2. Instalar las dependencias:

```bash
pip install -r requirements.txt
```

### Ejecución

1. Abrir el archivo `Proyecto.ipynb` en Jupyter Notebook o JupyterLab

2. Ejecutar las celdas secuencialmente

3. El modelo entrenado se guardará como `sentiment_analysis_model.h5`

### Predicción con Nuevas Reseñas

```python
# Ejemplo de uso del modelo para predicción
def predict_sentiment(text):
    cleaned = clean_text(text)
    sequence = tokenizer.texts_to_sequences([cleaned])
    padded = pad_sequences(sequence, maxlen=MAX_LENGTH)
    prediction = model.predict(padded)
    sentiment = np.argmax(prediction)
    confidence = np.max(prediction)
    return sentiment, confidence

# Probar predicción
predict_sentiment("This product is amazing! I love it!")
# Resultado: Positivo
```

## 📁 Estructura del Proyecto

```
MINTIC-Inteligencia-Artificial/
│
├── Proyecto.ipynb                    # Notebook principal con todo el código
├── README.md                         # Documentación del proyecto
├── requirements.txt                  # Dependencias del proyecto
├── sentiment_analysis_model.h5       # Modelo entrenado guardado
├── Womens_Clothing_Reviews.csv      # Dataset de reseñas
├── data/                            # Directorio para datos adicionales
└── models/                          # Directorio para modelos adicionales
```

## 🔍 Características Clave del Modelo

- **Vocabulario**: 5,000 palabras más frecuentes
- **Longitud de secuencia**: 100 palabras
- **Dimensión de embedding**: 128
- **Regularización**: Dropout para prevenir overfitting
- **División de datos**: 80% entrenamiento, 20% prueba

## 📊 Métricas de Evaluación

El modelo se evalúa con las siguientes métricas:

- **Accuracy**: Porcentaje de predicciones correctas
- **Precision**: Proporción de predicciones positivas correctas
- **Recall**: Proporción de casos positivos identificados correctamente
- **F1-Score**: Media armónica entre precision y recall

## 🎓 Aplicaciones Prácticas

Este modelo puede ser utilizado para:

- Análisis automático de reseñas de productos
- Monitoreo de satisfacción del cliente en tiempo real
- Identificación de áreas de mejora en productos/servicios
- Priorización de respuestas a clientes insatisfechos
- Análisis de tendencias en opiniones de usuarios

## 🔮 Mejoras Futuras

Posibles extensiones del proyecto:

- Implementar modelos más avanzados (BERT, GPT, transformers)
- Agregar análisis de aspectos específicos (precio, calidad, envío)
- Incorporar procesamiento de emojis y expresiones coloquiales
- Desarrollar una API REST para el modelo
- Crear una interfaz web para predicciones en tiempo real
- Expandir a otros idiomas y dominios

## 📝 Notas Técnicas

- El modelo utiliza **Embedding** para representar palabras como vectores densos
- **GlobalAveragePooling1D** reduce la dimensionalidad promediando las secuencias
- Las capas **Dropout** ayudan a prevenir el sobreajuste
- La función de activación **Softmax** en la salida permite clasificación multiclase

## 🤝 Contribuciones

Este proyecto fue desarrollado como parte del programa MINTIC - Inteligencia Artificial.

## 📄 Licencia

Este proyecto es de código abierto y está disponible para fines educativos.

## 📧 Contacto

Para preguntas o sugerencias sobre el proyecto, por favor contactar a través del repositorio.

---

**Desarrollado con** 💙 **usando Python y TensorFlow** | **Developed with** 💙 **using Python and TensorFlow**
