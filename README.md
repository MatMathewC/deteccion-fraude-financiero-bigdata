# Detección de Fraude Financiero con Big Data

Proyecto integrador de **Prácticas y Herramientas de Big Data** desarrollado por:

- **Mateo Sebastián Merchán Coronel**
- **Ricardo David Alvarado Gaona**

**Universidad Internacional del Ecuador (UIDE)**  
**Docente:** Ing. Diego Fernando Pinto Orellana  
**Entrega final:** GA-3.5 — Proyecto Fase III Final: Solución Big Data completa

---

## 1. Descripción

Este proyecto implementa una solución Big Data end-to-end para la **detección y priorización de transacciones potencialmente fraudulentas** utilizando el dataset sintético **PaySim**.

El flujo integra:

**Carga → validación → ETL distribuido → almacenamiento Parquet → Machine Learning con Spark MLlib → CrossValidator + ParamGrid → MLflow → evaluación → auditoría ética → visualización y apoyo a decisiones.**

La solución final debe interpretarse como **detección post-transaccional y priorización de alertas**, ya que utiliza variables derivadas de saldos posteriores a la operación.

---

## 2. Pregunta analítica

**¿En qué medida una solución Big Data basada en PySpark y Spark MLlib puede identificar y priorizar transacciones fraudulentas en PaySim manteniendo un alto Recall y un bajo número de falsas alertas?**

---

## 3. Dataset

Se utiliza **Synthetic Financial Datasets For Fraud Detection (PaySim)**.

Archivo:

`PS_20174392719_1491204439457_log.csv`

Características principales documentadas durante el proyecto:

- **6.362.620 transacciones**
- **11 variables originales**
- **8.213 fraudes**
- Tasa de fraude aproximada: **0,129 %**
- Los fraudes se concentran en `TRANSFER` y `CASH_OUT`

El dataset no se incluye directamente en el repositorio por su tamaño.

Fuente pública:

- Kaggle — Synthetic Financial Datasets For Fraud Detection / PaySim
- https://www.kaggle.com/datasets/ealaxi/paysim1

---

## 4. Arquitectura

```text
PaySim CSV
    ↓
PySpark
    ↓
RAW
    ↓
BRONZE
    ↓
SILVER
    ↓
GOLD
    ↓
Parquet + Snappy + partición por type
    ↓
Spark SQL / Preparación ML
    ↓
Pipeline MLlib
    ↓
CrossValidator + ParamGrid
    ↓
Random Forest
    ↓
MLflow
    ↓
Métricas / Alertas / Resultados
    ↓
Revisión humana
```

---

## 5. Pipeline ETL

Se implementó la arquitectura:

`Raw → Bronze → Silver → Gold`

Transformaciones principales:

1. Limpieza de duplicados y tratamiento de valores nulos.
2. Corrección de tipos, estandarización y creación de variables temporales.
3. Feature engineering de ratios financieros.
4. Transformación logarítmica y normalización.
5. Variables de dominio financiero y errores de balance.

El conjunto Gold mantiene las transacciones procesadas y amplía las variables originales mediante feature engineering.

El almacenamiento final utiliza:

- **Formato:** Parquet
- **Compresión:** Snappy
- **Particionamiento:** `type`

---

## 6. Machine Learning

Se comparan modelos de clasificación mediante Spark MLlib.

Modelos principales:

- Regresión Logística
- Random Forest

La selección y ajuste del Random Forest utiliza:

- `Pipeline`
- `ParamGridBuilder`
- `CrossValidator`
- 3 folds
- AUC-PR como métrica de selección

Configuraciones evaluadas en la grilla:

- `numTrees`: 30, 50
- `maxDepth`: 5, 7

El conjunto de prueba permanece separado del ajuste de hiperparámetros.

---

## 7. MLflow

El proyecto registra experimentos utilizando **MLflow**.

Se almacenan:

- Modelo
- Hiperparámetros
- Métricas
- Resultados del CrossValidator
- Tiempos de entrenamiento
- Evidencia de runs

La entrega cumple el requisito de registrar al menos **3 runs**.

---

## 8. Métricas

La evaluación utiliza métricas adecuadas para clasificación desbalanceada:

- Precision
- Recall
- F1-score
- AUC-PR
- AUC-ROC
- Matriz de confusión
- Falsos positivos
- Falsos negativos

La métrica principal de éxito definida para el proyecto es:

- **F1 ≥ 0,90**

Condición complementaria:

- **Recall ≥ 0,95**

Los resultados deben interpretarse dentro del contexto del simulador PaySim y no como garantía de rendimiento en una institución financiera real.

---

## 9. Gobierno y ética

La solución incluye una auditoría basada en:

- Dimensiones de calidad DAMA-DMBOK
- Ley Orgánica de Protección de Datos Personales de Ecuador
- Riesgos algorítmicos
- Sesgos por subgrupos operacionales
- Matriz de riesgos y mitigaciones

El análisis considera:

- Falsos positivos
- Falsos negativos
- Drift
- Representatividad del dataset
- Pseudonimización
- Minimización de datos
- Control humano sobre decisiones
- Limitaciones del uso de datos sintéticos

PaySim no contiene variables demográficas como edad, género o etnia; por tanto, el proyecto no afirma equidad demográfica.

---

## 10. Estructura del repositorio

```text
.
├── README.md
├── GA_3_5_Proyecto_Final_Fraude_Mateo_Ricardo.ipynb
├── requirements.txt
├── docs/
│   └── Informe_Integrado_Preliminar_Fases_I_II_III_Fraude.pdf
├── app/
│   └── # Aplicación Streamlit, si se mantiene en el repositorio
└── .gitignore
```

Los notebooks de fases anteriores pueden conservarse en una carpeta `notebooks_fases/` como evidencia histórica.

---

## 11. Cómo ejecutar el notebook

La ejecución recomendada es en **Google Colab**.

1. Descargar el dataset PaySim.
2. Guardar el archivo con el nombre:

```text
PS_20174392719_1491204439457_log.csv
```

3. Colocarlo en la raíz de Google Drive:

```text
Mi unidad/PS_20174392719_1491204439457_log.csv
```

4. Abrir:

```text
GA_3_5_Proyecto_Final_Fraude_Mateo_Ricardo.ipynb
```

5. En Colab seleccionar:

```text
Entorno de ejecución → Reiniciar sesión y ejecutar todo
```

6. El notebook genera los artefactos finales en:

```text
Mi unidad/GA_3_5_Fraude_Final/
```

---

## 12. Dependencias principales

- Python 3
- PySpark
- MLflow
- Pandas
- Matplotlib
- Apache Spark

Instalación:

```bash
pip install -r requirements.txt
```

---

## 13. Reproducibilidad

El notebook final integra en un único flujo:

`carga → ETL → almacenamiento → preparación → modelado → CrossValidator → MLflow → resultados → auditoría`

Para la entrega final debe conservarse una versión del notebook **ejecutada de principio a fin y sin errores visibles**.

---

## 14. Limitaciones

- PaySim es un simulador sintético.
- El modelo usa información posterior a la transacción.
- No existe validación externa con datos financieros reales.
- El puntaje generado no debe interpretarse automáticamente como una probabilidad bancaria real.
- El modelo no debe utilizarse como única base para bloquear cuentas o atribuir fraude a una persona.

---

## 15. Trabajo futuro

- Validar con datos reales anonimizados.
- Crear una versión preventiva usando únicamente variables disponibles antes de ejecutar la operación.
- Calibrar el puntaje de riesgo.
- Monitorear drift y cambios de prevalencia.
- Incorporar reentrenamiento controlado y seguimiento continuo con MLflow.
- Fortalecer autenticación, roles y auditoría en la interfaz de análisis.

---

## 16. Autores

**Mateo Sebastián Merchán Coronel**  
**Ricardo David Alvarado Gaona**

Universidad Internacional del Ecuador — 2026
