# Minería de Datos, Machine Learning y Análisis de Redes · Base de Datos III (UV, 2026)

Trabajos de **Base de Datos III** (Ingeniería Civil Informática, Universidad de Valparaíso, 2.º semestre 2026).
El curso fue desde estadística descriptiva y reglas de asociación hasta clasificación supervisada, clustering, análisis de redes sociales, modelos de difusión de influencia y redes neuronales de grafos (GNN), aplicados a datos de salud pública chilena y a redes sociales reales.

**Stack:** Python 3 · Jupyter / Google Colab · pandas · NumPy · scipy · scikit-learn · NetworkX · PyTorch · PyTorch Geometric · matplotlib · seaborn

| # | Proyecto | Datos | Técnicas | Resultado principal |
|---|---|---|---|---|
| 04 | **Centralidad, difusión de influencia y GNN** (proyecto final) | Red dirigida fb-messages (1.893 nodos) | 14 centralidades, LT e IC propios con Monte Carlo, GCN/GAT/GIN | El GAT supera en unos 13 puntos de F1 macro a un modelo sin grafo |
| 01 | Predicción de sospecha de depresión | Encuesta Nacional de Salud | Pipelines, validación cruzada estratificada, clases desbalanceadas | Gradient Boosting: ROC-AUC ≈ 0,76 y PR-AUC ≈ 0,30 en prueba |
| 02 | Clustering de perfiles de salud mental | Encuesta Nacional de Salud | K-means, jerárquico (Ward), DBSCAN | DBSCAN aisló un grupo con 41 % de sospecha de depresión (vs 12 % general) |
| 03 | Red social de Twitch en español | SNAP `musae_ES` (4.648 nodos) | Métricas de red, centralidad, asortatividad | Red de mundo pequeño con hubs |

---

## 04 · Proyecto final: ¿quién le escribe a quién? (fb-messages)

**Equipo:** Alonso Venegas, Pablo Medina, Cristóbal Soto y Fabián Cornejo.
**Pregunta guía:** qué estudiantes son centrales en una red de mensajes, quiénes difunden mejor la información y si la red permite predecir atributos de las personas.

**Datos.** [fb-messages](https://networkrepository.com/fb-messages.php) de Network Repository: mensajes privados entre estudiantes de la Universidad de California, Irvine, entre marzo y octubre de 2004 (Opsahl y Panzarasa, 2009). Red dirigida.

### 1. Depuración
- Se eliminaron 37 filas duplicadas.
- **Hallazgo:** había 1.899 autolazos, exactamente uno por usuario y siempre su primer registro. No eran mensajes sino la **fecha de ingreso** de cada usuario, así que se guardaron como atributo del nodo.
- Los mensajes entre el mismo par se agruparon en una arista con **peso = número de mensajes**.
- Resultado: grafo dirigido con pesos de **1.893 nodos, 20.292 aristas y unos 59.800 mensajes**.

### 2. Características de la red
- Densidad de 0,57 % y reciprocidad de 0,636: es una red de conversaciones.
- Componente fuertemente conexa de 1.294 nodos, camino medio 3,03 y diámetro 8: **mundo pequeño**.
- Asortatividad de −0,138: los usuarios muy activos le escriben a gente poco activa.

### 3. Centralidad (14 medidas)
Grado de entrada y salida, fuerza, cercanía (entrada, salida y armónica), intermediación (con y sin pesos), PageRank, Katz, HITS y núcleo k.
- PageRank trae 6 nodos que no aparecen en ninguna otra lista: premia recibir muchos mensajes de pocos contactos intensos.
- Centralización de Freeman baja en todas las medidas: **red descentralizada**.

### 4. Difusión de influencia (implementación propia)
- **Linear Threshold** con pesos de influencia por arista (proporción de mensajes que recibe v desde u) y umbral aleatorio por nodo.
- **Independent Cascade** con susceptibilidad por nodo y probabilidad por arista que crece con el número de mensajes.
- Monte Carlo: 300 corridas (LT) y 500 (IC) desde el top-10 de cada medida, contra 10 semillas al azar.

| Semillas (top-10) | LT: % de la red activada | IC: % de la red activada |
|---|---|---|
| Cercanía (salida) | 54,7 % | 6,7 % |
| Grado de salida | 52,2 % | 6,6 % |
| Hub (HITS) | 51,9 % | 6,4 % |
| Intermediación | 50,5 % | 6,3 % |
| PageRank | 43,3 % | 5,7 % |
| Grado de entrada | 41,5 % | 5,9 % |
| Autoridad (HITS) | 31,9 % | 4,9 % |
| 10 al azar | 5,1 % | 1,8 % |

**Conclusión: difunden más los que más escriben.** Las medidas "emisoras" superan a las "receptoras" en ambos modelos, y todas superan al azar.

### 5. Correlación de Spearman
Entre los 22 nodos que están en algún top-10 aparecen **dos familias** de medidas sin relación significativa entre sí: una emisora (salida, cercanía, hub) y una receptora (entrada, PageRank, autoridad). Es la misma separación que aparece en la difusión.

### 6. Clasificación de nodos con redes neuronales de grafos
- **Tarea:** predecir la cohorte de ingreso de cada estudiante (3 clases) con 12 características por nodo, **sin usar ninguna fecha**.
- **Selección de modelo:** 32 configuraciones de GCN, GAT, GIN y un MLP sin grafo como referencia, elegidas por F1 macro en validación.

| Modelo | F1 macro (validación) |
|---|---|
| **GAT** | **0,565** |
| GIN | 0,549 |
| GCN | 0,540 |
| MLP (sin grafo) | 0,477 |

- **En prueba:** GAT con accuracy 0,609 y F1 macro 0,596, frente a 0,472 y 0,467 del MLP. Con 5 semillas, 0,568 ± 0,012 contra 0,464 ± 0,008: **el grafo suma unos 13 puntos de F1**.
- La mayoría de los errores (128 de 148) fueron entre cohortes contiguas en el calendario.
- Los embeddings del GAT acercan a quienes se escriben (similitud coseno 0,647 contra 0,427 entre pares al azar).

**Limitaciones:** los parámetros de LT e IC fueron elegidos por el equipo, se supuso que la influencia va del emisor al receptor, la red es de 2004 y de una sola universidad, y la etiqueta de cohorte la construimos nosotros.

---

## 01 · Predicción de sospecha de depresión (Encuesta Nacional de Salud)

- **Datos:** 5.786 observaciones con clases muy desbalanceadas (12 % con sospecha), 22 variables que quedan en 94 columnas tras el one-hot.
- **Método:** partición 80/20 estratificada, pipeline con imputación, estandarización y one-hot, `StratifiedKFold` de 5 pliegues, y regresión logística, Random Forest y HistGradientBoosting con `class_weight="balanced"`. Métrica principal: **PR-AUC**, más adecuada que ROC-AUC cuando la clase positiva es rara.
- **Resultado:** ganó Gradient Boosting (PR-AUC en validación cruzada 0,299, recall 0,65). En prueba: ROC-AUC entre 0,755 y 0,766 y PR-AUC entre 0,286 y 0,309.
- **Lección:** la selección L1 y el PCA se ajustaron fuera de la validación cruzada, lo que produce *data leakage*. Lo correcto es meterlos dentro del pipeline para que se ajusten solo con los datos de entrenamiento de cada pliegue.

## 02 · Clustering de perfiles de salud mental (Encuesta Nacional de Salud)

**Equipo:** María José Baxmann, Joaquín Martínez, Damián Navarro y Cristóbal Soto.

| Método | Parámetros | Resultado |
|---|---|---|
| K-means | Codo + estadístico GAP | k = 4, silueta 0,14; un cluster de "estrés" con 30 % de sospecha de depresión |
| Jerárquico (Ward) | Dendrograma | k = 2, silueta 0,21 |
| DBSCAN | Gráfico de k-distancias | 4,1 % de outliers, y 41 % de ellos con sospecha de depresión |

Las siluetas bajas muestran que en datos de encuesta no hay grupos naturales muy marcados, pero DBSCAN aisló un grupo pequeño con una tasa de sospecha muy superior al promedio (41 % contra 12 %).

## 03 · Red social de Twitch en español

**Equipo:** Alonso Venegas, Pablo Medina y Cristóbal Soto.

- Red de amistades entre streamers (SNAP `musae_ES`): 4.648 nodos y 59.382 aristas.
- Camino medio 2,88, diámetro 9 y clustering 0,22: **red de mundo pequeño**, con cola larga de grado (máximo 1.022).
- El 1 % superior de los usuarios concentra el 43 % de la intermediación, y el top-10 de grado, intermediación y PageRank son todos *partners*.

---

## Cómo ejecutar

```bash
pip install -r requirements.txt
jupyter notebook
```

Los cuadernos (`.ipynb`) se agregarán en esta carpeta. Los de Twitch y fb-messages descargan los datos desde su fuente. Los microdatos de la Encuesta Nacional de Salud no se incluyen en el repositorio: se descargan desde el sitio del Ministerio de Salud de Chile.

## Referencias

- Rossi, R. A. y Ahmed, N. K. (2015). *The Network Data Repository with Interactive Graph Analytics and Visualization.* AAAI.
- Opsahl, T. y Panzarasa, P. (2009). Clustering in weighted networks. *Social Networks*, 31(2).
- Leskovec, J. y Krevl, A. *SNAP Datasets: Stanford Large Network Dataset Collection.*
- Rozemberczki, B., Allen, C. y Sarkar, R. (2021). Multi-scale attributed node embedding. *Journal of Complex Networks.*
- Kempe, D., Kleinberg, J. y Tardos, É. (2003). Maximizing the spread of influence through a social network. *KDD.*
- Kipf y Welling (2017), GCN · Veličković et al. (2018), GAT · Xu et al. (2019), GIN. *ICLR.*

---

*Trabajos académicos en equipo. Curso dictado por la profesora Ana Aguilera Faraco.*
