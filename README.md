# 🧠 Burnout - Análisis de Regresión Logística para Clasificación

Este proyecto desarrolla un análisis estadístico y un modelo de clasificación mediante **Regresión Logística** para identificar y comprender qué factores (personales y profesionales) llevan al agotamiento laboral (**burnout**) en trabajadores del área de IT, enfocándose específicamente en desarrolladores de software.

> **👀 Ver el notebook ejecutado (con gráficos y salidas):**  
> [**Abrir proyecto en GitHub Gist**](https://gist.github.com/katiord/b88552ea26cf1f55ad605bbc13b396db)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/gist/katiord/b88552ea26cf1f55ad605bbc13b396db/burnout_m-todos_predictivos.ipynb)

## 👥 Integrantes del Grupo ("Los Pépticos")
- **Mauro Costilla**
- **Tomás Di Pietro**
- **Katia Ordoñez**
- **Sabrina López Arijón**

**Materia:** Métodos Predictivos  

---

## 📌 1. Planteamiento del Problema
El agotamiento laboral (**burnout**) en el sector tecnológico afecta tanto la salud de los desarrolladores como el desempeño de los equipos de trabajo.

**Objetivo:** Analizar qué factores personales y profesionales inciden en el burnout de los trabajadores de IT y construir un modelo de **Regresión Logística** capaz de clasificar los casos de manera precisa.

---

## 📊 2. El Dataset
Se utilizó el repositorio público de Kaggle: [`developer-burnout-prediction-dataset7000-samples`](https://www.kaggle.com/datasets/asifxzaman/developer-burnout-prediction-dataset7000-samples) (`asifxzaman/developer-burnout-prediction-dataset7000-samples`), descargado automáticamente mediante `kagglehub`.

### Variables del conjunto de datos:
- **Personales y hábitos:** `age`, `sleep_hours`, `caffeine_intake`, `exercise_hours`, `screen_time`, `stress_level`.
- **Profesionales y carga laboral:** `experience_years`, `daily_work_hours`, `bugs_per_day`, `commits_per_day`, `meetings_per_day`.
- **Variable objetivo:** `burnout_level` (categorías observadas: `Low`, `Medium`, `High`).

---

## 🛠️ 3. Exploración y Calidad de Datos
1. **Exploración de la identidad y el contexto:** Inspección inicial de la estructura del dataset, tipos de datos y distribución de variables personales y laborales.
2. **Tratamiento de valores faltantes:** Detección de valores nulos (`NaN`) presentes en las variables `daily_work_hours`, `caffeine_intake` y `experience_years`. Se aplicó una imputación utilizando la **mediana** para variables numéricas (para mitigar el impacto de valores atípicos) y la **moda** para variables categóricas si aplicara.
3. **Análisis visual y estadístico:** Exploración de relaciones entre variables mediante gráficos estáticos e interactivos de dispersión, diagramas de cajas para evaluar la distribución de horas de sueño frente al burnout, y matrices de correlación.

---

## 🧪 4. Selección y Entrenamiento del Modelo
- **Modelo principal:** **Regresión Logística para clasificación binaria** usando la librería `statsmodels` (definiendo el Burnout como positivo para niveles `Medium` y `High`, y negativo para `Low`).
- **Partición y validación:** División de datos estratificada con **80% de entrenamiento (Train)** y **20% de prueba (Test)** con un umbral clásico de clasificación de **0.5**.
- **Variables seleccionadas:** Tras el ajuste de máxima verosimilitud, las variables estadísticamente significativas (p-valor < 0.05) que explican el burnout son fundamentalmente el nivel de estrés (`stress_level`), horas de sueño (`sleep_hours`), horas diarias de trabajo (`daily_work_hours`) y el tiempo de pantalla (`screen_time`).

---

## 🛠️ Tecnologías y Librerías Utilizadas

- **`pandas`:** Importación, exploración y manipulación de los datos en tablas.
- **`numpy`:** Procesamiento y operaciones numéricas sobre matrices y vectores.
- **`kagglehub`:** Descarga automática del dataset original directamente desde Kaggle.
- **`statsmodels`:** Ajuste de los modelos estadísticos y de **Regresión Logística** (`sm` y `smf`).
- **`scikit-learn`:** Cálculo de la matriz de confusión y métricas de desempeño (`accuracy_score`, `precision_score`, `recall_score`).
- **`scipy`:** Pruebas y cálculos matemáticos/estadísticos (`stats`).
- **`matplotlib` y `seaborn`:** Generación de visualizaciones estadísticas y exploratorias.
- **`plotly`:** Generación de gráficos interactivos (`express`, `graph_objects` y `subplots`).

---

## 🚀 5. Cómo Ver y Ejecutar el Proyecto

### Opción A: Solo visualizar los resultados (sin ejecutar código)
Si querés recorrer el notebook completo con sus celdas, tablas y gráficos ya generados sin depender del visor web de GitHub, ingresá directamente al [GitHub Gist del proyecto](https://gist.github.com/katiord/b88552ea26cf1f55ad605bbc13b396db).

### Opción B: Ejecutar el proyecto en Google Colab (recomendada)
1. Abrí el notebook haciendo clic en el botón **Open in Colab** al inicio de este README (o desde [colab.research.google.com](https://colab.research.google.com/) > pestaña **GitHub** > pegando la URL del Gist).
2. Hacé clic en **Entorno de ejecución > Ejecutar todas** (o ejecutá las celdas en orden con `Shift + Enter`).
3. Al ejecutar la celda de descarga, `kagglehub` bajará automáticamente el dataset **developer-burnout-prediction-dataset7000-samples** desde Kaggle sin necesidad de subir archivos manualmente.
4. Para guardar una copia propia y editar el código, ve a **Archivo > Guardar una copia en Drive**.
