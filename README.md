# Proyecto Final – Data Science I  
## Modelado Predictivo de Calorías Quemadas en Gimnasio

📊 **Curso:** Data Science I – Coderhouse  
👤 **Alumno:** Félix Eloy Lamas  
📁 **Dataset:** Gym Members Exercise Tracking  

---

## 📌 Descripción del Proyecto

Este proyecto corresponde a la **entrega final del primer módulo de Data Science**, donde se desarrolla un modelo de **Machine Learning** capaz de predecir la cantidad de **calorías quemadas** durante una sesión de entrenamiento en base a características físicas y de rutina del usuario.

El trabajo se basa en un **análisis exploratorio de datos (EDA)** realizado previamente, disponible en el siguiente repositorio:  
🔗 https://github.com/FelixLamas/Proyecto_EDA_Gym_Members  

A partir de dicho análisis, se continúa con la aplicación de técnicas de **selección de variables, entrenamiento de modelos y evaluación de desempeño**.


---

## 🎯 Objetivo

Entrenar un modelo de **regresión** que permita estimar la variable **`Calories_Burned`** utilizando información como:

- Duración de la sesión
- Porcentaje de grasa corporal
- Ingesta de agua
- Frecuencia de entrenamiento
- Nivel de experiencia

---

## 🧪 Metodología

El desarrollo del proyecto sigue los siguientes pasos:

### 1. Preprocesamiento de Datos
- Limpieza de nombres de columnas
- Codificación de variables categóricas (`Gender`, `Workout_Type`) mediante **Label Encoding**

### 2. Feature Selection
- Se utiliza **SelectKBest** con la función `f_regression`
- Selección de las **5 variables más relevantes** para reducir la dimensionalidad del dataset

### 3. Modelado
- Algoritmo utilizado: **Random Forest Regressor**
- División del dataset:
  - 80% entrenamiento
  - 20% validación

### 4. Evaluación del Modelo
Se calculan las siguientes métricas:
- **R² (Coeficiente de determinación)**
- **MAE (Error Absoluto Medio)**
- **RMSE (Raíz del Error Cuadrático Medio)**

Además, se incluye una visualización de **valores reales vs. valores predichos**.

---

## 📈 Resultados

- **R²:** 0.83  
- El modelo explica aproximadamente el **83% de la variabilidad** de las calorías quemadas.
- **Error promedio:** menor a 100 calorías

Estos resultados indican un **buen nivel de precisión** para un modelo inicial de regresión.

---

## 🧠 Conclusiones

- La **duración de la sesión** es el factor más influyente en la quema de calorías.
- El modelo funciona como una **calculadora predictiva** útil para aplicaciones de fitness.
- El margen de error es bajo y aceptable para escenarios reales.

---

## 📂 Estructura del Repositorio

