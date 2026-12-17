# Clustering of archaeological data.

The archaeologists provided us with their manually developed classification of axes based on use and location. They asked us to evaluate the validity of this grouping and, if necessary, propose an alternative.

At this stage, it appears that their classification does not lend itself well to quantitative segmentation, so we are developing a new grouping using clustering methods (such as AGNES, DIANA, etc.).

## Кластеризация топоров

Анализ археологических находок по размерам и форме топоров.

- `data/raw` — исходные таблицы Excel.
- `notebooks/axes.ipynb` — обработка измерений, визуализация и кластеризация в Python.
- `R/R_axes.ipynb` — иерархическая кластеризация в R.
- `notebooks/persistence_axes.ipynb` — анализ персистентности.
- `data/Clusters` — отчёт и иллюстрации.

Запускайте каждый ноутбук из его каталога. Для обмена данными между Python и R используются `notebooks/axes_with_cat.csv` и `R/clustered_axes_measure.csv`.
