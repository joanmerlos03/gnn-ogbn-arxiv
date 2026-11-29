# An Introduction to Graph Neural Networks

[English](README.md) | **Español**

Comparación entre modelos clásicos de *machine learning* y **redes neuronales de grafos (GNN)** para la clasificación de nodos en [ogbn-arxiv](https://ogb.stanford.edu/docs/nodeprop/#ogbn-arxiv), una red de citas de unos 170 000 artículos de ciencias de la computación. Cada artículo se describe con un vector de 128 dimensiones y la tarea consiste en predecir a cuál de las 40 áreas temáticas pertenece.

## Planteamiento inductivo

En el benchmark oficial de OGB el problema es transductivo, por lo que el grafo completo está disponible durante el entrenamiento. Como las citas se acumulan con el tiempo, este proyecto sigue en su lugar un planteamiento **inductivo**, en el que cada fase solo ve los artículos publicados hasta ese momento.

| Fase        | Artículos evaluados | Grafo utilizado      |
|-------------|---------------------|----------------------|
| Train       | hasta 2017          | artículos hasta 2017 |
| Validación  | 2018                | artículos hasta 2018 |
| Test        | 2019–2020           | grafo completo       |

## Modelos

- **Sin grafo:** XGBoost y MLP, solo con las características propias de cada artículo.
- **Grafo incorporado manualmente:** XGBoost con la media de las características de los vecinos a 1 y 2 saltos, y una variante que añade medidas de centralidad (*degree*, *closeness* y *betweenness*).
- **Grafo aprendido:** GCN, GraphSAGE (con y sin muestreo de vecinos) y GAT.

## Cómo ejecutarlo

Abre `gnn-ogbn-arxiv-inductivo.ipynb` y ejecuta todas las celdas. Las dependencias se instalan en la primera celda y el conjunto de datos se descarga automáticamente. Se recomienda usar GPU.

## Autor

**Joan Merlos Cremades**
