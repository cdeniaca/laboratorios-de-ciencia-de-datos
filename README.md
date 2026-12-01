# Laboratorios de Ciencia de Datos

Ejercicios de preparación de datos con Pandas, análisis exploratorio, estadística y machine learning.

## Contenido

- [Resumen de laboratorios](#resumen-de-laboratorios)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Cómo ejecutarlo](#cómo-ejecutarlo)
- [Origen y alcance](#origen-y-alcance)
- [Otros repositorios](#otros-repositorios)

## Resumen de laboratorios

| Nº | Laboratorio | Tema | Archivos | Librerías |
|---|---|---|---|---|
| 01 | [Pandas](01-pandas/) | Primeros pasos con Pandas | `ENUNCIADO.md`, `lab-dw-pandas.ipynb` | pandas |
| 02 | [Limpieza y formato](02-limpieza-y-formato/) | Limpieza y formato de datos | `ENUNCIADO.md`, `data_cleaning.py`, `lab-dw-data-cleaning-and-formatting.ipynb` | pandas |
| 03 | [Estructuración y combinación](03-estructuracion-y-combinacion/) | Estructurar y combinar tablas | `ENUNCIADO.md`, `lab-dw-data-structuring-and-combining.ipynb` | pandas |
| 04 | [Agregación y filtrado](04-agregacion-y-filtrado/) | Agregación y filtrado | `ENUNCIADO.md`, `lab-dw-aggregating.ipynb` | pandas |
| 05 | [EDA univariante](05-eda-univariante/) | Análisis exploratorio univariante | `ENUNCIADO.md`, `eda-univariante.ipynb` | matplotlib, pandas, scipy, seaborn |
| 06 | [EDA bivariante](06-eda-bivariante/) | Análisis exploratorio bivariante | `ENUNCIADO.md`, `eda-bivariante.ipynb` | matplotlib, numpy, pandas, scipy, seaborn |
| 07 | [Probabilidad](07-probabilidad/) | Introducción a la probabilidad | `ENUNCIADO.md`, `lab-intro-probability.ipynb` | scipy |
| 08 | [Contraste de hipótesis](08-contraste-de-hipotesis/) | Contraste de hipótesis | `ENUNCIADO.md`, `lab-hypothesis-testing.ipynb` | numpy, pandas, scipy |
| 09 | [Introducción a machine learning](09-introduccion-a-machine-learning/) | Primer modelo de machine learning | `ENUNCIADO.md`, `lab-intro_to_ml.ipynb` | numpy, pandas, sklearn |
| 10 | [Feature engineering](10-feature-engineering/) | Ingeniería de variables | `ENUNCIADO.md`, `lab-feature_eng.ipynb` | numpy, pandas, sklearn |
| 11 | [Ensemble](11-ensemble/) | Modelos de ensamblado | `ENUNCIADO.md`, `lab-ensemble.ipynb` | numpy, pandas, sklearn |
| 12 | [Ajuste de hiperparámetros](12-ajuste-de-hiperparametros/) | Ajuste de hiperparámetros | `ENUNCIADO.md`, `lab-hyper-tuning.ipynb` | numpy, pandas, sklearn |
| 13 | [Datos desbalanceados](13-datos-desbalanceados/) | Datos desbalanceados | `ENUNCIADO.md`, `lab-imbalanced.ipynb` | matplotlib, numpy, pandas, sklearn |
| 14 | [Limpieza de datos (proyecto en grupo)](14-limpieza-de-datos-en-grupo/) | Limpieza de datos de un dataset, trabajo en equipo (grupo 4) | `ENUNCIADO.md`, `Limpieza_de_Datos.ipynb` | matplotlib, numpy, pandas, scipy, seaborn |

## Estructura del repositorio

```text
laboratorios-de-ciencia-de-datos/
├── 01-pandas/
│   ├── ENUNCIADO.md
│   ├── lab-dw-pandas.ipynb
├── 02-limpieza-y-formato/
│   ├── ENUNCIADO.md
│   ├── data_cleaning.py
│   ├── lab-dw-data-cleaning-and-formatting.ipynb
├── 03-estructuracion-y-combinacion/
│   ├── ENUNCIADO.md
│   ├── lab-dw-data-structuring-and-combining.ipynb
├── 04-agregacion-y-filtrado/
│   ├── ENUNCIADO.md
│   ├── lab-dw-aggregating.ipynb
├── 05-eda-univariante/
│   ├── ENUNCIADO.md
│   ├── eda-univariante.ipynb
├── 06-eda-bivariante/
│   ├── ENUNCIADO.md
│   ├── eda-bivariante.ipynb
├── 07-probabilidad/
│   ├── ENUNCIADO.md
│   ├── lab-intro-probability.ipynb
├── 08-contraste-de-hipotesis/
│   ├── ENUNCIADO.md
│   ├── lab-hypothesis-testing.ipynb
├── 09-introduccion-a-machine-learning/
│   ├── ENUNCIADO.md
│   ├── lab-intro_to_ml.ipynb
├── 10-feature-engineering/
│   ├── ENUNCIADO.md
│   ├── lab-feature_eng.ipynb
├── 11-ensemble/
│   ├── ENUNCIADO.md
│   ├── lab-ensemble.ipynb
├── 12-ajuste-de-hiperparametros/
│   ├── ENUNCIADO.md
│   ├── lab-hyper-tuning.ipynb
├── 13-datos-desbalanceados/
│   ├── ENUNCIADO.md
│   ├── lab-imbalanced.ipynb
├── 14-limpieza-de-datos-en-grupo/
│   ├── ENUNCIADO.md
│   ├── Limpieza_de_Datos.ipynb
└── README.md
```

Cada carpeta corresponde a un laboratorio y está numerada por temas.

## Cómo ejecutarlo

1. Instala Python 3 y Jupyter.
2. Instala las librerías que usan los cuadernos:

```bash
pip install matplotlib numpy pandas scikit-learn scipy seaborn jupyter
```

3. Abre el cuaderno que quieras con `jupyter notebook`.

## Origen y alcance

Son ejercicios del bootcamp de Data Analytics de Ironhack. Este repositorio reúne solo mi solución de cada laboratorio, agrupada por tema; cada carpeta incluye también el enunciado original (`ENUNCIADO.md`, y `ENUNCIADO-extra.md` cuando hay versión ampliada), que es material de Ironhack.

## Otros repositorios

- [Laboratorios de SQL](https://github.com/cdeniaca/laboratorios-de-sql)
- [Laboratorios de Python](https://github.com/cdeniaca/laboratorios-de-python)
- [Laboratorios de Ciencia de Datos](https://github.com/cdeniaca/laboratorios-de-ciencia-de-datos) (este repositorio)
- Proyectos propios: [DataPulse Spain](https://github.com/cdeniaca/datapulse-spain) y [FoodLoop](https://github.com/cdeniaca/foodloop)
