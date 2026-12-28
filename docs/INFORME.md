# Informe técnico — SQL con SQLite y Pandas: base de datos de Fórmula 1

| Campo | Detalle |
|---|---|
| Autor | Luis Alberto Castillo Sanabria |
| Programa | Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia |
| Módulo | Módulo 3 · Introducción a Big Data y bases de datos relacionales |
| Unidad | Unidad 1 · Introducción a Big Data y bases relacionales |
| Periodo | 2023 |
| Repositorio | https://github.com/LCastillo9806/mlds-m3u1-sql-sqlite-pandas |

## 1. Resumen

Primera unidad del módulo de Big Data: modelo relacional y SQL. Se explora una base de datos SQLite de Fórmula 1 (pilotos, circuitos, carreras, resultados) con comandos `PRAGMA` y se responden ocho preguntas de negocio con consultas SQL cuyos resultados se manejan como DataFrames de Pandas.

## 2. Objetivos

- Conectar Python con SQLite e inspeccionar el esquema con `PRAGMA`.
- Escribir consultas con filtros, `JOIN`, `GROUP BY`, `ORDER BY` y subconsultas.
- Integrar resultados SQL con Pandas para análisis posterior.

## 3. Metodología

El trabajo se desarrolló en notebooks de Jupyter ejecutados en Google Colab, siguiendo el flujo de la figura. Cada notebook combina explicación conceptual, código y salidas (tablas y gráficas), de modo que el análisis es reproducible.

![Figura 1](../figuras/00_flujo.png)

*Figura 1. Flujo de trabajo de la unidad (diagrama elaborado para este informe).*

Herramientas principales: `pandas`, `numpy`.

## 4. Desarrollo y resultados

### 4.1 Taller 1 — SQLite y Pandas

**Tipo:** Tarea · **Notebook:** [`01_taller1_sqlite_pandas_formula1.ipynb`](../notebooks/01_taller1_sqlite_pandas_formula1.ipynb)

Circuitos del hemisferio sur, pilotos por nacionalidad, conductores por nacionalidad, ciudades con carreras por país, carreras por año, puntos por nacionalidad, puntos por año y piloto, y piloto con más puntos por carrera.

**Resultados:**

- Ejemplo de salida: en 2009 Jenson Button obtuvo la máxima puntuación (10 puntos) en 6 de las primeras 7 carreras.

## 5. Conclusiones

1. Las preguntas de negocio se traducen naturalmente a `JOIN` + `GROUP BY` sobre un esquema normalizado.
2. Combinar SQL (filtrar y agregar en la base) con Pandas (análisis y presentación) es un patrón eficiente.

## 6. Datos

| Conjunto | Fuente |
|---|---|
| Base de datos SQLite de Fórmula 1 | Descargada desde el Drive del curso dentro del notebook. |

## 7. Créditos

- **Autor:** Luis Alberto Castillo Sanabria ([@LCastillo9806](https://github.com/LCastillo9806)).
- **Programa:** Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia, cohorte 2023.
- Los enunciados, plantillas y textos guía de los talleres son material del equipo docente del diplomado; los créditos originales se conservan al final de cada notebook. Las soluciones, análisis y conclusiones son del autor.
