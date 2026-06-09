# Cálculo de entrega de pedidos — Optimización de rutas de última milla

Optimización de rutas de entrega para la empresa ficticia **LogiExpress**: a partir de pedidos reales con coordenadas geográficas, se construyen rutas que respetan la capacidad máxima de carga de un vehículo y minimizan la distancia recorrida.

Proyecto desarrollado para la asignatura **Electiva Técnica II – Ciencia de Datos (S7D)**, Tecnología en Desarrollo de Software.

---

## Autores

- **Brayan David Roldán Vargas**
- **Manuel Fernando Vaca**

---

##  Descripción del problema

LogiExpress debe organizar la entrega de pedidos desde un **depósito central** hacia varios clientes de una misma ciudad, considerando:

- La **ubicación geográfica** (latitud/longitud) de cada pedido.
- Un **peso** asociado a cada pedido.
- Una **capacidad máxima de 100 kg** por vehículo.

Es una versión simplificada del problema de ruteo de vehículos con capacidad limitada (**CVRP**). El objetivo no es solo ejecutar un algoritmo, sino construir el flujo completo de ciencia de datos: búsqueda y preparación del dataset, cálculo de distancias, análisis de complejidad y construcción de rutas con heurísticas.

---

##  Dataset

| | |
|---|---|
| **Nombre** | Amazon Delivery Dataset |
| **Fuente** | Kaggle |
| **Enlace** | https://www.kaggle.com/datasets/sujalsuthar/amazon-delivery-dataset |
| **Tipo** | Entregas reales de última milla (India) |

El dataset trae, por cada entrega, la coordenada de la **tienda de origen** y la del **punto de entrega del cliente**, además de categoría del producto, clima, tráfico y tiempo de entrega.

>  **Nota:** el dataset no incluye peso, cantidad de ítems ni nombre de ciudad. Estas columnas se **derivan**: el peso y los ítems se estiman de forma reproducible (semilla fija) y la ciudad/estado se asignan por la metrópoli más cercana a cada punto de entrega.

### Mapeo de variables

| Variable del problema | Origen en el dataset |
|---|---|
| `Pedido_ID` | `Order_ID` (directo) |
| `Latitud` / `Longitud` | `Drop_Latitude` / `Drop_Longitude` |
| `Peso_kg` | Estimado a partir de `Category` |
| `Ciudad` / `Estado` | Metrópoli más cercana a la entrega |
| `Cantidad_items` | Estimado |

El **depósito** se ubica en la mediana de las tiendas de origen de los pedidos seleccionados.

---

##  Metodología

1. **Preparación de datos** — limpieza de coordenadas nulas o inválidas, filtro al rango geográfico de la India y derivación de columnas.
2. **Matriz de distancias (Haversine)** — distancia entre depósito y pedidos considerando la curvatura de la Tierra.
3. **Análisis de complejidad** — fuerza bruta acotada (5 a 9 pedidos) para evidenciar el crecimiento factorial `O(n!)`.
4. **Agrupamiento por capacidad** — barrido por ángulo respecto al depósito + llenado hasta 100 kg por vehículo.
5. **Construcción y mejora de rutas** — orden con **vecino más cercano** y optimización local con **2-opt**.
6. **Visualización** — tablas, gráficas y mapa de rutas diferenciadas por color.

---

##  Resultados

Configuración: **30 pedidos** en Bangalore (Karnataka), capacidad **100 kg**, semilla **42**, depósito en `[12.937579, 77.614779]`.

### Resumen de rutas

| Vehículo | Pedidos | Peso (kg) | Vecino cercano (km) | 2-opt (km) | Mejora (km) |
|---|---|---|---|---|---|
| 1 | 16 | 98,63 | 307,77 | 305,95 | 1,81 |
| 2 | 13 | 95,32 | 55,24 | 49,88 | 5,36 |
| 3 | 1 | 8,83 | 25,35 | 25,35 | 0,00 |
| **Total** | **30** | **202,78** | **388,36** | **381,18** | **7,17** |

- Peso total **202,78 kg** → se requieren **3 vehículos**.
- La distancia total bajó de **388,36 km** a **381,18 km** con 2-opt (mejora ≈ 1,9 %).

### Crecimiento de la fuerza bruta

| N° pedidos | Permutaciones | Tiempo (s) |
|---|---|---|
| 5 | 120 | 0,006 |
| 6 | 720 | 0,042 |
| 7 | 5.040 | 0,319 |
| 8 | 40.320 | 3,642 |
| 9 | 362.880 | 32,052 |

De 8 a 9 pedidos el tiempo se multiplica casi por 9: con 30 pedidos la fuerza bruta sería inviable, lo que justifica el uso de heurísticas.

---

##  Cómo ejecutar

### Opción A — Google Colab (recomendado)

1. Abre `Optimizacion_Rutas_Amazon_Delivery.ipynb` en [Google Colab](https://colab.research.google.com/).
2. Ejecuta las celdas en orden. El notebook descarga el dataset automáticamente con `kagglehub`.
3. Para la entrega final, verifica que `numero_pedidos_a_cargar = 30`.

### Opción B — Local (Jupyter)

```bash
# Clonar el repositorio
git clone https://github.com/bedevsrol/Calculo-de-entrega-de-pedidos.git
cd Calculo-de-entrega-de-pedidos

# Instalar dependencias
pip install pandas numpy matplotlib folium kagglehub

# Abrir el notebook
jupyter notebook Optimizacion_Rutas_Amazon_Delivery.ipynb
```

Si no hay conexión a Kaggle, coloca el archivo `amazon_delivery.csv` en la carpeta del proyecto y el notebook lo detectará automáticamente.

### Parámetros principales

```python
capacidad_vehiculo_kg   = 100        # capacidad máxima por vehículo
numero_pedidos_a_cargar = 30         # pedidos a procesar
ciudad_objetivo         = "bangalore"  # ciudad de trabajo
semilla                 = 42         # reproducibilidad
```

---

##  Tecnologías

- **Python 3**
- **pandas** / **numpy** — manejo y limpieza de datos
- **matplotlib** — gráficas
- **folium** — mapas interactivos
- **kagglehub** — descarga del dataset

---

##  Limitaciones

- Haversine mide distancia en línea recta, no por calles reales.
- El peso y la cantidad de ítems son **estimados** (el dataset no los incluye).
- El agrupamiento por ángulo ignora la distancia: puede juntar puntos lejanos que apuntan en la misma dirección (por eso el vehículo 1 llega hasta Mysuru).
- Vecino más cercano y 2-opt encuentran óptimos **locales**, no la mejor ruta posible.
- No se modelan ventanas de tiempo, tráfico ni tamaño de flota.

Una mejora natural sería reemplazar el agrupamiento por ángulo por uno basado en **cercanía geográfica** (por ejemplo, k-means).

---

## Estructura del repositorio

```
Calculo-de-entrega-de-pedidos/
├── Optimizacion_Rutas_Amazon_Delivery.ipynb   # Notebook principal
├── amazon_delivery.csv                         # Dataset (o descarga automática)
├── matriz_distancias_haversine.csv             # Matriz de distancias generada
├── README.md
└── ...
```

---

##  Contexto académico

Trabajo de las semanas 14–16 de la asignatura **Electiva Técnica II – Ciencia de Datos**, articulando: preparación de datos desde Kaggle (semana 14), análisis de complejidad y fuerza bruta (semana 15) y heurísticas de optimización (semana 16).
