# Detección de Fraude Financiero con Big Data

## Información del proyecto

**Asignatura:** Prácticas y Herramientas de Big Data  
**Tema:** Detección de fraude financiero  
**Grupo:** 4  
**Integrantes:**
- Ricardo Alvarado
- Mateo Sebastián Merchán Coronel

## Descripción

Este repositorio contiene el primer análisis exploratorio del proyecto integrador de Big Data, enfocado en la detección de fraude financiero mediante el dataset **Synthetic Financial Datasets For Fraud Detection / PaySim1**.

El objetivo del proyecto es analizar un conjunto masivo de transacciones financieras para identificar patrones relacionados con operaciones fraudulentas. A partir de este análisis, se busca preparar la base para futuras fases de limpieza, transformación y modelado con herramientas de Big Data como Spark, PySpark y Spark MLlib.

## Dataset utilizado

**Nombre:** Synthetic Financial Datasets For Fraud Detection / PaySim1  
**Fuente:** Kaggle  
**URL:** https://www.kaggle.com/datasets/ealaxi/paysim1  
**Archivo:** `PS_20174392719_1491204439457_log.csv`  
**Formato:** CSV  
**Filas:** 6.362.620  
**Columnas:** 11  
**Variable objetivo:** `isFraud`

> Nota: El archivo CSV del dataset no se incluye en este repositorio debido a su tamaño. Para ejecutar el notebook, se debe descargar desde Kaggle y subirlo a Google Drive.

## Estructura del repositorio

```text
.
├── README.md
├── .gitignore
├── PHBD_TA_2_2_PROYECTO.ipynb
└── docs/
    └── PHBD_TA_2.1_PROYECTO.pdf