# Limpieza y análisis exploratorio · Siniestros de tránsito en Montevideo (2022)

Pre-entrega del curso **Data Science I – Coderhouse** · Valeria Cardozo

Script de limpieza y análisis inicial con Pandas sobre la base de personas lesionadas en siniestros de tránsito de Montevideo. Es la base del proyecto integrador, que busca **predecir si una lesión será grave o fatal**.

## Contenido

| Archivo | Descripción |
|---|---|
| `Cardozo_Valeria_PreEntrega_Limpieza_EDA.ipynb` | Notebook con carga, diagnóstico, limpieza y agregaciones (ya ejecutado, con salidas). |
| `../data/siniestros2022.csv` | Dataset **original**, sin modificaciones (1,6 MB). Está en la carpeta `data` de la raíz del repositorio. |
| `../data/siniestros2022_limpio.csv` | Dataset limpio que genera este notebook. |
| `../requirements.txt` | Librerías necesarias. |

## Origen de los datos

- **Nombre:** Base anual de personas lesionadas en siniestros de tránsito, año 2022.
- **Publicado por:** Intendencia de Montevideo, con datos del SINATRÁN (UNASEV).
- **Fuente:** [Catálogo de Datos Abiertos de Uruguay](https://catalogodatos.gub.uy/dataset/base-anual-de-personas-lesionadas-en-siniestros-de-transito)
- **Licencia:** Licencia de Datos Abiertos del Gobierno de Uruguay.
- **Tamaño original:** 7.802 filas × 19 columnas. Cada fila es una persona lesionada; varias personas pueden pertenecer al mismo siniestro.

## Diagnóstico: problemas encontrados

1. **Nombres de columnas** con espacios al inicio y caracteres dañados (`' Usa cinturI�n'`, `' DI�a de la semana'`).
2. **Espacios sobrantes** en todos los textos, con relleno en `Zona` (`'URBANA    '`).
3. **Codificación dañada:** las tildes y la Ñ aparecen como `�` (`COLISION ENTRE VEHI�CULOS`, `SI�BADO`, `ORDO�EZ`).
4. **Nulos ocultos:** `.isnull().sum()` da 0, pero los faltantes están cargados como el texto `"SIN DATOS"` en 9 columnas.
5. **Tipos incorrectos:** `Fecha` y `Edad` se leen como texto.
6. **1 fila duplicada** exacta.
7. **Día de la semana inconsistente:** en el 80 % de las filas no coincide con la fecha (aparece corrido dos días).
8. **Categorías equivalentes:** `MOTO` y `MOTOCICLETA`.

## Decisiones de limpieza

| Columna / problema | Decisión | Por qué |
|---|---|---|
| Nombres de columnas | `strip()`, corrección de caracteres y `snake_case`. `Novedad` → `id_siniestro`. | Nombres limpios y consistentes. `Novedad` identifica al siniestro: todas sus filas comparten fecha, hora y ubicación. |
| Textos | `str.strip()` en todas las columnas de texto. | Sin esto, `'URBANA    '` y `'URBANA'` serían categorías distintas. |
| Codificación | Diccionario explícito de reemplazos. Categorías sin tilde (`SABADO`, `CAIDA`); en calles, `�` → `Ñ`. | El carácter original se perdió y no se puede recuperar automáticamente. Se usa la forma sin tilde porque es la del resto del dataset. |
| `"SIN DATOS"` | Reemplazado por `NaN`. | Para que pandas reconozca los faltantes. |
| `fecha` | Convertida a `datetime` (`%d/%m/%Y`). | Permite extraer mes y día, y ordenar en el tiempo. |
| `edad` | Convertida a número (`Int64`). | Era texto por los `"SIN DATOS"`. |
| `dia_semana` | **Recalculado a partir de la fecha.** Se elimina `fixed`. | Estaba corrido dos días en 6.232 filas. `fixed = 1` marcaba exactamente las filas correctas. |
| Duplicados | `drop_duplicates()` + `reset_index(drop=True)`. | 1 registro cargado dos veces: coinciden las 19 columnas. |
| `tipo_vehiculo` (1.077 nulos) | Imputación lógica con `PEATON`. `MOTOCICLETA` → `MOTO`. | Todos los nulos son peatones: no tienen vehículo propio. |
| `edad` (135 nulos, 1,7 %) | **Mediana según el rol.** Se agrega la columna `edad_imputada`. | La distribución tiene sesgo a la derecha, y la mediana es robusta. Conductores, pasajeros y peatones tienen edades distintas. |
| `zona` (97 nulos, 1,2 %) | **Moda** (`URBANA`). | Es categórica y el 82 % de los registros son urbanos. |
| `sexo` (3 nulos, 0,04 %) | **Eliminación** de las 3 filas + `reset_index`. | Son muy pocas e imputar el sexo de una persona no tiene fundamento. |
| `usa_casco` (45 % nulos) | Categoría explícita `NO REGISTRADO`. | Solo aplica a motos y bicicletas: imputarlo sería inventar datos. |
| `usa_cinturon` (95,6 % nulos) | Columna eliminada. | Casi sin información. |
| `departamento`, `localidad` | Columnas eliminadas. | Valor único o redundante. |
| `calle` | Se deja con nulos. | Texto libre que no se usa en el análisis. |

**Variables creadas:** `grave_o_fatal` (objetivo: 1 = herido grave o fallecido), `mes`, `franja_horaria`, `grupo_edad` y `edad_imputada`.

**Antes de calcular,** el notebook verifica con `assert` que no queden duplicados ni nulos (salvo en `calle`), que los tipos sean correctos y que edad y hora estén en rangos válidos.

**Resultado:** 7.798 filas × 20 columnas, 6.331 siniestros.

## Agregaciones de negocio (`groupby`)

1. **Gravedad por tipo de vehículo:** las motos concentran la mitad de los lesionados. Ciclomotores (19,4 %), peatones (18,2 %) y motos (15,0 %) superan el promedio de lesiones graves o fatales (12,5 %).
2. **Siniestros y lesionados por mes:** hay menos siniestros en enero y febrero, y el resto del año se mantiene estable.
3. **Gravedad por franja horaria y día:** la madrugada (0 a 5 h) tiene la mayor proporción de casos graves o fatales (21 %).
4. **Gravedad por rol y grupo de edad:** los peatones de 65 años o más son el grupo más afectado (25 %).
5. **Uso de casco en motos (complementaria):** la proporción de casos graves o fatales es de 19,3 % sin casco y de 12,5 % con casco. El dato de casco falta sobre todo en casos graves: es un faltante no aleatorio.

## Cómo ejecutarlo

**Local** (desde la raíz del repositorio):
```bash
pip install -r requirements.txt
cd PreEntrega_Limpieza_EDA
jupyter notebook Cardozo_Valeria_PreEntrega_Limpieza_EDA.ipynb
```

**Google Colab:** abrí el notebook desde GitHub (*Archivo → Abrir notebook → GitHub*) y, en la segunda celda, reemplazá las rutas por estas:
```python
RUTA_ORIGINAL = "https://raw.githubusercontent.com/valecardozo/proyectos_DataScience_I/main/data/siniestros2022.csv"
RUTA_LIMPIO = "siniestros2022_limpio.csv"
```
