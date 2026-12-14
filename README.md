# Proyectos · Data Science I – Coderhouse

**Valeria Cardozo**

Repositorio con las entregas del curso Data Science I de Coderhouse, desarrolladas en Python.

## Proyecto integrador

**Predicción de la gravedad de las lesiones en siniestros de tránsito en Montevideo.** El objetivo es predecir si una persona lesionada en un siniestro de tránsito sufrirá una lesión grave o fatal (clasificación binaria supervisada), como insumo para organismos de tránsito y salud.

- **Dataset:** Base anual de personas lesionadas en siniestros de tránsito, Montevideo 2022 (Intendencia de Montevideo, datos del SINATRÁN / UNASEV). 7.802 filas × 19 columnas.
- **Fuente:** [catalogodatos.gub.uy](https://catalogodatos.gub.uy/dataset/base-anual-de-personas-lesionadas-en-siniestros-de-transito) · Licencia de Datos Abiertos del Gobierno de Uruguay.

## Entregas

| Carpeta | Entrega | Contenido |
|---|---|---|
| [`PreEntrega_Limpieza_EDA`](PreEntrega_Limpieza_EDA/) | Limpieza y análisis exploratorio | Diagnóstico, limpieza con Pandas y agregaciones `groupby` |
| [`PreEntrega_Train_Test_Overfitting`](PreEntrega_Train_Test_Overfitting/) | Separación train/test y overfitting | `train_test_split` 80/20, score en train y test, diagnóstico de sobreajuste |

## Estructura

```
proyectos_DataScience_I/
├── data/                         # Datasets compartidos por todas las entregas
│   ├── siniestros2022.csv        # Original, sin modificaciones
│   └── siniestros2022_limpio.csv # Generado por PreEntrega_Limpieza_EDA
├── PreEntrega_Limpieza_EDA/      # Una carpeta por entrega, con su notebook y su README
├── PreEntrega_Train_Test_Overfitting/
├── requirements.txt
└── README.md
```

Para agregar una entrega nueva: crear una carpeta con su nombre, poner adentro el notebook (que lee los datos desde `../data/`) y sumar una fila a la tabla de entregas.

## Requisitos

```bash
pip install -r requirements.txt
```
