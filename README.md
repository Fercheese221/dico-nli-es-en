# DiCo-NLI (SemEval 2027 Task 2) — Pista 2 (español)

Análisis exploratorio y baseline de rasgos, evaluados con el **scorer oficial** de la tarea. Solo CPU.

## Estructura

```
dico-nli-es/
├── dico_nli_baseline.ipynb     # notebook principal
├── requirements.txt
├── README.md
├── evaluation_functions/       # scorer oficial (copiado sin modificar)
├── data/
│   ├── dico_nli_train_track2_reference.csv
│   ├── dico_nli_dev_track2_reference.csv
│   └── splits/val_pair_ids.csv     # partición de validación (se genera al ejecutar; reutilizar con el encoder)
└── results/                    # se crea y se llena al ejecutar el notebook
```

## Cómo correrlo

Requiere **Python 3.10 o superior** (lo exige el scorer oficial).

```bash
cd dico-nli-es
python -m venv .venv
# Windows:  .venv\Scripts\activate        macOS/Linux:  source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Abre `dico_nli_baseline.ipynb` y ejecuta *Run All* (unos 20 segundos). **Importante:** lanza Jupyter desde la
carpeta `dico-nli-es/`, porque el notebook usa rutas relativas (`data/`, `results/`, `evaluation_functions/`).

## Salidas (`results/`)

| Archivo | Contenido |
|---|---|
| `dev_predictions_baseline.csv` | Predicciones del mejor sistema en formato `instance_id,label` |
| `dev_scores_official/scores.json` y `scores.txt` | Salida del scorer oficial sobre ese archivo |
| `dev_scores_baseline.csv` | Weighted F1, SoftCons, HardCons, Macro F1 y Accuracy de todos los sistemas |
| `val_results_baseline.csv` | Resultados en la validación (base de la elección del sistema) |
| `val_errors_baseline.csv` | Errores en validación, para guiar mejoras |
| `dev_errors_baseline.csv`, `dev_pair_errors_baseline.csv` | Errores en el dev, **solo para describirlos en el reporte**, no para tomar decisiones |

## Protocolo

- Los rasgos usan solo `text1` y `text2`; `reverse_pair_id`, el sufijo del `instance_id` y el número de
  instancias por `pair_id` no se usan como rasgo.
- Del train se aparta una validación (≈14 %, agrupada por `pair_id` y estratificada por etiqueta). Los
  hiperparámetros, el modelo y la simetrización se eligen solo con ella (criterio: mayor HardCons, desempate
  por Weighted F1). La misma partición debe usarse con el encoder.
- El dev oficial es el test final: no interviene en ninguna decisión. Se evalúa una sola vez, con el sistema
  elegido y reentrenado con todo el train.
- Del dev solo se usa el texto, para descartar del train los pares completos que lo repiten.
- Las cifras salen directamente de `evaluation_functions/` (el notebook incluye pruebas de cordura sobre
  predicciones artificiales).
