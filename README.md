# 🍷 Análisis Multivariado y Calidad de Datos de Vinos (UCI)

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Vectorized-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0?style=for-the-badge)](https://seaborn.pydata.org/)
[![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black)](https://colab.research.google.com/)

> **Estudio integral de variables fisicoquímicas, diagnóstico de calidad de datos y detección automatizada de anomalías en los datasets de vinos tintos y blancos del *UCI Machine Learning Repository*.**

---

## 📌 Visión General del Proyecto

Este proyecto aborda el análisis exploratorio y de calidad de datos sobre muestras de vino tinto (`red`) y vino blanco (`white`), unificadas en un dataset maestro con **11 propiedades fisicoquímicas**, **1 variable objetivo de calidad sensorial** (`quality`) y la etiqueta de **tipo de vino** (`wine_type`).

* 🧪 **Variables Químicas:** Monitoreo de acidez fija, acidez volátil, ácido cítrico, azúcar residual, cloruros, dióxido de azufre libre y total, densidad, pH, sulfatos y alcohol.
* 🎯 **Calidad Sensorial:** Evaluación de la puntuación `quality` otorgada por expertos y comparación de su comportamiento entre tintos y blancos.
* 🛡️ **Diagnóstico de Calidad:** Verificación de valores nulos, conteo de registros duplicados, identificación de valores atípicos (*outliers* vía desviación estándar y método vectorizado del Rango Intercuartílico **IQR**) y visualización comparativa.

---

## 🗂️ Estructura y Dimensiones de los Datasets

| Dataset | Filas | Columnas | Identificador añadido | Estado de Nulos | Registros Duplicados |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 🔴 **Vinos Tintos (`winequality-red.csv`)** | `1.599` | `13` (`14` con `ID`) | `wine_type = "red"` / `ID` (1–1599) | `0` nulos | `240` filas |
| ⚪ **Vinos Blancos (`winequality-white.csv`)** | `4.898` | `13` (`14` con `ID`) | `wine_type = "white"` / `ID` (1–4898) | `0` nulos | `937` filas |
| 🧬 **Dataset Unificado (`df_completo`)** | `6.497` | `13` | `wine_type` (`red` / `white`) | `0` nulos | `1.177` filas |

### Tipos de Datos y Columnas
* **Numéricas (`12` columnas):** 11 variables continuas en formato `float64` (`fixed acidity`, `volatile acidity`, `citric acid`, `residual sugar`, `chlorides`, `free sulfur dioxide`, `total sulfur dioxide`, `density`, `pH`, `sulphates`, `alcohol`) y 1 puntuación discreta en `int64` (`quality`).
* **Categórica (`1` columna principal):** `wine_type` (`object` / categoría con valores `"red"` y `"white"`).
* **Fechas:** No existen columnas temporales ni de fecha en el dataset.

---

## 📈 Resumen Estadístico Comparativo por Tipo de Vino

A continuación se muestran las métricas clave obtenidas mediante agrupación por `wine_type` (`mean`, `median`, `std`, `min`, `max`):

| Variable | Tipo de Vino | Media | Mediana | Desv. Estándar | Mínimo | Máximo |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Alcohol (%)** | 🔴 `red` | `10.42` | `10.20` | `1.07` | `8.40` | `14.90` |
| **Alcohol (%)** | ⚪ `white` | `10.51` | `10.40` | `1.23` | `8.00` | `14.20` |
| **pH** | 🔴 `red` | `3.31` | `3.31` | `0.15` | `2.74` | `4.01` |
| **pH** | ⚪ `white` | `3.19` | `3.18` | `0.15` | `2.72` | `3.82` |
| **Azúcar Residual** | 🔴 `red` | `2.54` | `2.20` | `1.41` | `0.90` | `15.50` |
| **Azúcar Residual** | ⚪ `white` | `6.39` | `5.20` | `5.07` | `0.60` | `65.80` |
| **Calidad (`quality`)** | 🔴 `red` | `5.64` | `6.00` | `0.81` | `3` | `8` |
| **Calidad (`quality`)** | ⚪ `white` | `5.88` | `6.00` | `0.89` | `3` | `9` |

### 🔥 Extremos Destacados en Alcohol
* **Máximo en vinos tintos:** `14.9%` (registro con `quality = 5`), seguido de varios tintos en `14.0%` (llegando a `quality = 8`).
* **Máximo en vinos blancos:** `14.20%` (registro con `quality = 7`), seguido de `14.05%` y muestras en `14.00%` (hasta `quality = 8`).
* **Mínimos registrados:** `8.4%` en tintos y `8.0%` en blancos.

---

## 🧹 Auditoría de Calidad y Decisiones de Limpieza

1. **Valores Ausentes (Nulos):**
   * Se comprobaron **0 valores nulos** en ambos datasets (`1.599` y `4.898` registros completos). No se requirió imputación ni eliminación de filas por vacíos.
2. **Registros Duplicados (`1.177` en total: `240` tintos y `937` blancos):**
   * Al no existir un identificador original de botella o lote, se contemplan dos criterios documentados:
     * **Eliminar duplicados (`drop_duplicates()`):** Deja **5.320 registros únicos**, evitando sesgos estadísticos y *data leakage* en modelado predictivo.
     * **Conservar duplicados:** Mantiene el criterio original del repositorio UCI al asumir evaluaciones sensoriales independientes o lotes con mediciones coincidentes.
3. **Detección de Valores Atípicos (*Outliers*):**
   * **Regla de $\pm 3\sigma$ (desviación estándar):** Se identificaron **192** ocurrencias atípicas en vinos tintos y **475** en vinos blancos sobre columnas numéricas.
   * **Método IQR vectorizado:** Aplicado sobre `residual sugar`, `total sulfur dioxide`, `pH` y `volatile acidity` ($Q_1 - 1.5 \cdot \text{IQR}$ y $Q_3 + 1.5 \cdot \text{IQR}$) para etiquetar registros como `"Normal"` o `"Atípico / Potencial Error"` y contrastarlos en gráficos de caja (*boxplots*).

---

## 📊 Visualizaciones Incluidas en el Notebook

* **Tablas estilizadas con gradiente de color:** Comparativa visual de tintos (`Reds`), blancos (`YlGn`) y dataset unificado (`Blues` y `coolwarm`).
* **Boxplot de `pH` por tipo de vino:** Segmentación por estado de anomalía (`#38bdf8` normal vs. `#f43f5e` atípico/potencial error).
* **Conteo de duplicados por tipo de vino:** Gráfico de barras comparativo entre registros únicos y duplicados exactos.

---

## 🚀 Cómo Ejecutar el Notebook

1. Clona este repositorio y abre el notebook en **Google Colab** o **Jupyter**.
2. Asegúrate de tener instaladas las librerías principales:
   ```bash
   pip install pandas numpy matplotlib seaborn
