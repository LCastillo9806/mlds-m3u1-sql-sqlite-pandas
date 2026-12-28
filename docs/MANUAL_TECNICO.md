# Manual técnico — SQL con SQLite y Pandas: base de datos de Fórmula 1

Repositorio: https://github.com/LCastillo9806/mlds-m3u1-sql-sqlite-pandas · Módulo 3 · Introducción a Big Data y bases de datos relacionales · Unidad 1 · Introducción a Big Data y bases relacionales

## 1. Propósito

Este manual explica cómo instalar el entorno, obtener los datos y ejecutar los notebooks del repositorio, y documenta su estructura técnica y los problemas conocidos.

## 2. Estructura del repositorio

```text
mlds-m3u1-sql-sqlite-pandas/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_taller1_sqlite_pandas_formula1.ipynb
├── figuras/            # figuras extraídas de las salidas y diagramas
└── docs/
    ├── INFORME.md / INFORME.pdf
    └── MANUAL_TECNICO.md / MANUAL_TECNICO.pdf
```

## 3. Requisitos

- Python 3.10 o superior (los notebooks se ejecutaron originalmente en Google Colab con Python 3.10).
- Navegador web y cuenta de Google para ejecutar en Colab, o Jupyter Lab en local.

| Paquete | Uso |
|---|---|
| `pandas` | manipulación de datos tabulares |
| `numpy` | cómputo numérico con arreglos |
| `jupyter` | entorno de notebooks |

## 4. Ejecución en Google Colab (recomendada)

1. Abre el notebook con el botón *Abrir en Colab* (tabla siguiente).
2. Ejecuta las celdas en orden (`Entorno de ejecución → Ejecutar todas`).
3. Si una celda instala paquetes con `!pip install`, reinicia el entorno cuando Colab lo solicite.
4. Las celdas de envío al calificador del curso (`session`, `rlxcrypt`, UNCode) solo funcionaban con credenciales del curso: puedes omitirlas.

| Notebook | Colab |
|---|---|
| 01_taller1_sqlite_pandas_formula1.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u1-sql-sqlite-pandas/blob/main/notebooks/01_taller1_sqlite_pandas_formula1.ipynb) |

## 5. Ejecución local

```bash
git clone https://github.com/LCastillo9806/mlds-m3u1-sql-sqlite-pandas.git
cd mlds-m3u1-sql-sqlite-pandas
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Las celdas propias de Colab (`google.colab.drive.mount`, `files.upload`) deben reemplazarse por rutas locales al ejecutar fuera de Colab.

## 6. Datos

| Conjunto | Fuente |
|---|---|
| Base de datos SQLite de Fórmula 1 | Descargada desde el Drive del curso dentro del notebook. |

Los datos no se versionan en el repositorio: se descargan desde las celdas de cada notebook o deben ubicarse junto a él.

## 7. Descripción técnica de los notebooks

### `01_taller1_sqlite_pandas_formula1.ipynb`

Taller 1 — SQLite y Pandas — Circuitos del hemisferio sur, pilotos por nacionalidad, conductores por nacionalidad, ciudades con carreras por país, carreras por año, puntos por nacionalidad, puntos por año y piloto, y piloto con más puntos por carrera.

| Elemento | Valor |
|---|---|
| Celdas de código | 26 |
| Celdas de texto | 59 |
| Celdas ejecutadas | 26 |
| Figuras en las salidas | 0 |
| Librerías importadas | `IPython`, `numpy`, `pandas`, `platform`, `sqlite3` |
| Funciones definidas | `south_circuits`, `drivers_by_nation`, `number_drivers_nation`, `number_cities_country`, `number_races_year`, `points_year_nationality`, `points_year_driver`, `higher_driver_race1`, `higher_driver_race` |

## 8. Problemas conocidos y solución

La ejecución guardada de los notebooks no contiene celdas con error.

- `ModuleNotFoundError`: instala el paquete indicado con `pip install <paquete>` o revisa `requirements.txt`.
- `FileNotFoundError`: ejecuta primero la celda de descarga de datos o ajusta la ruta del archivo.
- Versiones: los notebooks se escribieron en 2023; si una API cambió (p. ej. parámetros obsoletos de scikit-learn o pandas), consulta el aviso `FutureWarning` y ajusta el argumento.
