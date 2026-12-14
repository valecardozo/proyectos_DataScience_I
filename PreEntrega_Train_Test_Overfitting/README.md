# Separación train/test y overfitting · Siniestros de tránsito en Montevideo (2022)

Ejercicio del curso **Data Science I – Coderhouse** · Valeria Cardozo

El objetivo es evaluar de forma honesta si un modelo de Machine Learning aprende patrones o si memoriza los datos. Se usa el dataset limpio del proyecto para predecir si una persona lesionada en un siniestro de tránsito tuvo una **lesión grave o fatal** (`grave_o_fatal`, clasificación binaria).

## Contenido

| Archivo | Descripción |
|---|---|
| `Cardozo_Valeria_Train_Test_Overfitting.ipynb` | Notebook con la división de datos, el entrenamiento, la evaluación en train y test y el análisis (ya ejecutado, con salidas). |
| `../data/siniestros2022_limpio.csv` | Dataset limpio generado en la entrega de limpieza. |

## División de los datos

- `train_test_split` con **80 % para entrenamiento y 20 % para prueba** (`test_size=0.2`): 6.238 y 1.560 filas.
- `random_state=42`, para que el resultado sea reproducible.
- `stratify=y`, para mantener la misma proporción de casos graves (12,5 %) en los dos conjuntos.
- El modelo se entrena **solo** con `X_train` e `y_train`; el conjunto de prueba se usa únicamente para evaluar.

**Características (X):** edad, hora, mes, sexo, rol, tipo de vehículo, uso de casco, tipo de siniestro y zona (las categóricas codificadas con One-Hot). Se excluyó `resultado`, porque de ahí sale el target.

## Resultados (`.score()` = exactitud)

| Modelo | Score entrenamiento | Score prueba | Diferencia |
|---|---|---|---|
| Árbol de decisión sin límite de profundidad | 0,996 | 0,793 | 0,203 |
| Árbol de decisión con `max_depth=4` | 0,876 | 0,869 | 0,007 |
| Referencia: predecir siempre "leve" | — | 0,875 | — |

## Conclusión

- El árbol sin límite tiene **overfitting**: es casi perfecto en entrenamiento y pierde 20 puntos en prueba, porque creció hasta más de 1.300 hojas y memorizó los casos. En prueba incluso queda por debajo de un modelo que predice siempre "leve".
- Al **simplificar el modelo** (`max_depth=4`) el sobreajuste desaparece (train y test casi iguales), pero el árbol casi no predice casos graves: su score es el mismo que el de la referencia. El problema pasa a ser que el modelo aprende poco sobre la clase que interesa.
- Como las clases están desbalanceadas, la exactitud sola engaña. El siguiente paso es evaluar con Recall y F1-Score y darle más peso a la clase grave al entrenar (`class_weight="balanced"`).

## Cómo ejecutarlo

```bash
pip install -r ../requirements.txt
jupyter notebook Cardozo_Valeria_Train_Test_Overfitting.ipynb
```
