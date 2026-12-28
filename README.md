# SQL con SQLite y Pandas: base de datos de Fórmula 1

> **Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia**  
> Módulo 3 · Introducción a Big Data y bases de datos relacionales · Unidad 1 · Introducción a Big Data y bases relacionales

![Python](https://img.shields.io/badge/Python-informational?style=flat-square) ![pandas](https://img.shields.io/badge/pandas-informational?style=flat-square) ![numpy](https://img.shields.io/badge/numpy-informational?style=flat-square)

Primera unidad del módulo de Big Data: modelo relacional y SQL. Se explora una base de datos SQLite de Fórmula 1 (pilotos, circuitos, carreras, resultados) con comandos `PRAGMA` y se responden ocho preguntas de negocio con consultas SQL cuyos resultados se manejan como DataFrames de Pandas.

![Flujo de trabajo](figuras/00_flujo.png)

## Contenido

| # | Notebook | Tipo | Descripción | Colab |
|---|---|---|---|---|
| 1 | [`01_taller1_sqlite_pandas_formula1.ipynb`](notebooks/01_taller1_sqlite_pandas_formula1.ipynb) | Tarea | **Taller 1 — SQLite y Pandas.** Circuitos del hemisferio sur, pilotos por nacionalidad, conductores por nacionalidad, ciudades con carreras por país, carreras por año, puntos por nacionalidad, puntos por año y piloto, y piloto con más puntos por carrera. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u1-sql-sqlite-pandas/blob/main/notebooks/01_taller1_sqlite_pandas_formula1.ipynb) |

## Resultados destacados

- Ejemplo de salida: en 2009 Jenson Button obtuvo la máxima puntuación (10 puntos) en 6 de las primeras 7 carreras.

## Conclusiones

- Las preguntas de negocio se traducen naturalmente a `JOIN` + `GROUP BY` sobre un esquema normalizado.
- Combinar SQL (filtrar y agregar en la base) con Pandas (análisis y presentación) es un patrón eficiente.

## Documentación

| Documento | Markdown | PDF |
|---|---|---|
| Informe técnico (resultados, figuras y conclusiones) | [INFORME.md](docs/INFORME.md) | [INFORME.pdf](docs/INFORME.pdf) |
| Manual técnico (instalación, ejecución, datos, solución de problemas) | [MANUAL_TECNICO.md](docs/MANUAL_TECNICO.md) | [MANUAL_TECNICO.pdf](docs/MANUAL_TECNICO.pdf) |

## Ejecución rápida

**En Google Colab:** usa el botón *Abrir en Colab* de cada notebook en la tabla de contenido.

**En local:**

```bash
git clone https://github.com/LCastillo9806/mlds-m3u1-sql-sqlite-pandas.git
cd mlds-m3u1-sql-sqlite-pandas
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

## Datos

| Conjunto | Fuente |
|---|---|
| Base de datos SQLite de Fórmula 1 | Descargada desde el Drive del curso dentro del notebook. |

## Créditos

- **Autor:** Luis Alberto Castillo Sanabria ([@LCastillo9806](https://github.com/LCastillo9806)).
- **Programa:** Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia, cohorte 2023.
- Los enunciados, plantillas y textos guía de los talleres son material del equipo docente del diplomado; los créditos originales se conservan al final de cada notebook. Las soluciones, análisis y conclusiones son del autor.

## Parte del diplomado

Índice general: [diplomado-ml-datascience-unal](https://github.com/LCastillo9806/diplomado-ml-datascience-unal). Otros repositorios del mismo módulo:

- [mlds-m3u2-nosql-cassandra](https://github.com/LCastillo9806/mlds-m3u2-nosql-cassandra) — Bases de datos NoSQL columnares con Apache Cassandra (DataStax Astra)
- [mlds-m3u3-nosql-mongodb](https://github.com/LCastillo9806/mlds-m3u3-nosql-mongodb) — Bases de datos NoSQL documentales con MongoDB
- [mlds-m3u4-dask-procesamiento-distribuido](https://github.com/LCastillo9806/mlds-m3u4-dask-procesamiento-distribuido) — Procesamiento distribuido con Dask: arreglos, DataFrames y Machine Learning
- [mlds-m3u5-spark-databricks](https://github.com/LCastillo9806/mlds-m3u5-spark-databricks) — Apache Spark y Databricks: Spark SQL, RDD y Machine Learning
- [sistema-transporte-sql-sqlite](https://github.com/LCastillo9806/sistema-transporte-sql-sqlite) — Sistema de transporte basado en SQL: modelo relacional con triggers y vistas
