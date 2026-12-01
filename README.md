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
| 01 | [Pandas](01-pandas/) | Primeros pasos con Pandas | `lab-dw-pandas.ipynb` | pandas |
| 02 | [Limpieza y formato](02-limpieza-y-formato/) | Limpieza y formato de datos | `data_cleaning.py`, `lab-dw-data-cleaning-and-formatting.ipynb` | pandas |
| 03 | [Estructuración y combinación](03-estructuracion-y-combinacion/) | Estructurar y combinar tablas | `lab-dw-data-structuring-and-combining.ipynb` | pandas |
| 04 | [Agregación y filtrado](04-agregacion-y-filtrado/) | Agregación y filtrado | `lab-dw-aggregating.ipynb` | pandas |
| 05 | [EDA univariante](05-eda-univariante/) | Análisis exploratorio univariante | `eda-univariante.ipynb` | matplotlib, pandas, scipy, seaborn |
| 06 | [EDA bivariante](06-eda-bivariante/) | Análisis exploratorio bivariante | `eda-bivariante.ipynb` | matplotlib, numpy, pandas, scipy, seaborn |
| 07 | [Probabilidad](07-probabilidad/) | Introducción a la probabilidad | `lab-intro-probability.ipynb` | scipy |
| 08 | [Contraste de hipótesis](08-contraste-de-hipotesis/) | Contraste de hipótesis | `lab-hypothesis-testing.ipynb` | numpy, pandas, scipy |
| 09 | [Introducción a machine learning](09-introduccion-a-machine-learning/) | Primer modelo de machine learning | `lab-intro_to_ml.ipynb` | numpy, pandas, sklearn |
| 10 | [Feature engineering](10-feature-engineering/) | Ingeniería de variables | `lab-feature_eng.ipynb` | numpy, pandas, sklearn |
| 11 | [Ensemble](11-ensemble/) | Modelos de ensamblado | `lab-ensemble.ipynb` | numpy, pandas, sklearn |
| 12 | [Ajuste de hiperparámetros](12-ajuste-de-hiperparametros/) | Ajuste de hiperparámetros | `lab-hyper-tuning.ipynb` | numpy, pandas, sklearn |
| 13 | [Datos desbalanceados](13-datos-desbalanceados/) | Datos desbalanceados | `lab-imbalanced.ipynb` | matplotlib, numpy, pandas, sklearn |

## Estructura del repositorio

```text
laboratorios-de-ciencia-de-datos/
├── 01-pandas/
│   ├── lab-dw-pandas.ipynb
├── 02-limpieza-y-formato/
│   ├── data_cleaning.py
│   ├── lab-dw-data-cleaning-and-formatting.ipynb
├── 03-estructuracion-y-combinacion/
│   ├── lab-dw-data-structuring-and-combining.ipynb
├── 04-agregacion-y-filtrado/
│   ├── lab-dw-aggregating.ipynb
├── 05-eda-univariante/
│   ├── eda-univariante.ipynb
├── 06-eda-bivariante/
│   ├── eda-bivariante.ipynb
├── 07-probabilidad/
│   ├── lab-intro-probability.ipynb
├── 08-contraste-de-hipotesis/
│   ├── lab-hypothesis-testing.ipynb
├── 09-introduccion-a-machine-learning/
│   ├── lab-intro_to_ml.ipynb
├── 10-feature-engineering/
│   ├── lab-feature_eng.ipynb
├── 11-ensemble/
│   ├── lab-ensemble.ipynb
├── 12-ajuste-de-hiperparametros/
│   ├── lab-hyper-tuning.ipynb
├── 13-datos-desbalanceados/
│   ├── lab-imbalanced.ipynb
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

Son ejercicios del bootcamp de Data Analytics de Ironhack. Este repositorio reúne solo mi solución de cada laboratorio, agrupada por tema; los enunciados originales no se incluyen.

## Otros repositorios

- [Laboratorios de SQL](https://github.com/cdeniaca/laboratorios-de-sql)
- [Laboratorios de Python](https://github.com/cdeniaca/laboratorios-de-python)
- [Laboratorios de Ciencia de Datos](https://github.com/cdeniaca/laboratorios-de-ciencia-de-datos) (este repositorio)
- Proyectos propios: [DataPulse Spain](https://github.com/cdeniaca/datapulse-spain) y [FoodLoop](https://github.com/cdeniaca/foodloop)
