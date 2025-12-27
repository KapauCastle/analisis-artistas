# 🎵 Análisis de Artistas en Spotify y YouTube

## 📋 Descripción del Proyecto

Este proyecto realiza un análisis exhaustivo de canciones utilizando datos combinados de **Spotify** y **YouTube**. El objetivo es explorar las características musicales de las canciones, su rendimiento en ambas plataformas, y descubrir patrones interesantes sobre artistas, álbumes y engagement del público.

El análisis incluye limpieza de datos, estadísticas descriptivas, visualizaciones y análisis específicos de canciones con alto rendimiento en YouTube pero baja proporción de likes.

## 🎯 Objetivos

- Limpiar y preparar el dataset para análisis
- Analizar estadísticas descriptivas de las métricas principales
- Identificar canciones top en YouTube (>500M visualizaciones)
- Analizar la relación entre likes y visualizaciones
- Explorar características musicales (energía, bailabilidad) de canciones con bajo engagement
- Identificar artistas destacados en el subconjunto analizado

## 📁 Estructura del Proyecto

```
analisis-artistas/
│
├── README.md                    # Documentación del proyecto
├── datasets/
│   └── Spotify_Youtube.csv      # Dataset principal con datos de ambas plataformas
└── ejercicios/
    ├── ejercicios.ipynb         # Notebook con todos los análisis y soluciones
 alternativas
```

## 📊 Dataset: Spotify_Youtube.csv

El dataset contiene información de canciones de ambas plataformas con **28 columnas**:

### Información General
- **Artist**: Nombre del artista o banda
- **Track**: Nombre de la canción
- **Album**: Nombre del álbum
- **Album_type**: Tipo de álbum (album, single, compilation)

### Características Musicales de Spotify (0-1)
- **Danceability**: Qué tan bailable es la canción
- **Energy**: Intensidad y actividad de la canción
- **Speechiness**: Cantidad de palabras habladas
- **Acousticness**: Probabilidad de ser acústica
- **Instrumentalness**: Presencia de voces (valores altos = menos voces)
- **Liveness**: Probabilidad de ser grabación en vivo
- **Valence**: Positividad musical (valores altos = más alegre)

### Otras Características Musicales
- **Key**: Tono musical (0=Do, 1=Do#, ..., 11=Si)
- **Loudness**: Volumen en decibelios (dB)
- **Tempo**: Velocidad en beats per minute (BPM)
- **Duration_ms**: Duración en milisegundos

### Métricas de YouTube
- **Views**: Número de visualizaciones
- **Likes**: Número de "me gusta"
- **Comments**: Número de comentarios
- **Channel**: Nombre del canal de YouTube
- **Licensed**: Contenido licenciado oficialmente (True/False)
- **official_video**: Video oficial del artista (True/False)

### Métricas de Streaming
- **Stream**: Reproducciones totales en plataformas de streaming

### URLs e Identificadores
- **Url_spotify**: URL de la canción en Spotify
- **Url_youtube**: URL de la canción en YouTube
- **Uri**: URI único de Spotify
- **Title**: Título en YouTube
- **Description**: Descripción del video

## 🔧 Requisitos

### Librerías Necesarias

```python
pandas
numpy
seaborn
matplotlib
```

### Instalación

```bash
pip install pandas numpy seaborn matplotlib
```

## 🚀 Cómo Ejecutar el Proyecto

1. **Clonar o descargar el repositorio**
2. **Asegurarse de tener el dataset** en `datasets/Spotify_Youtube.csv`
3. **Abrir el notebook** `ejercicios/ejercicios.ipynb` en Jupyter Notebook o VS Code
4. **Ejecutar las celdas secuencialmente** para reproducir el análisis completo

## 📝 Ejercicios Realizados

### Ejercicio 1: Limpieza de Datos 🧹

**Objetivo**: Preparar el dataset para análisis eliminando valores nulos y ajustando tipos de datos.

**Tareas realizadas**:
- Eliminación de columnas con >3% de valores nulos
- Imputación de valores nulos en columnas numéricas con la **mediana**
- Imputación de valores nulos en columnas categóricas con la **moda**
- Conversión de tipos de datos: `Key`, `Tempo`, `Views`, `Likes`, `Comments`, `Stream` → `int64`

**Resultado**: DataFrame limpio `data_cleaned` listo para análisis.

---

### Ejercicio 2: Análisis Descriptivo 📈

**Objetivo**: Calcular estadísticas descriptivas de las métricas principales.

**Tareas realizadas**:
- Cálculo de **media, mediana, desviación estándar, mínimo y máximo** para `Views`, `Likes`, `Comments` y `Stream`
- Filtrado de canciones con **>500 millones de visualizaciones** en YouTube

**Resultados**:
- DataFrame `descriptive_stats` con todas las estadísticas
- DataFrame `top_youtube_songs` con canciones más vistas

---

### Ejercicio 3: Creación de Métricas y Análisis por Grupo 🎯

**Objetivo**: Crear nuevas métricas y analizar por tipo de álbum.

**Tareas realizadas**:
- Creación de columna `Likes_to_Views`: proporción de likes respecto a visualizaciones
- Agrupación por `Album_type` calculando:
  - Promedio y mediana de `Energy` y `Danceability`
  - Total de `Views` y `Stream` por tipo de álbum

**Resultado**: DataFrame `album_analysis` con análisis agregado por tipo de álbum.

---

### Ejercicio 4: Identificación de Canciones con Baja Proporción de Likes 👎

**Objetivo**: Encontrar canciones populares pero con bajo engagement (likes).

**Tareas realizadas**:
- Filtrado de canciones con `Likes_to_Views < 0.01`
- Conteo de canciones por tipo de álbum en este subconjunto

**Resultados**:
- DataFrame `low_likes` con canciones de bajo engagement
- DataFrame `low_likes_summary` con distribución por tipo de álbum

---

### Ejercicio 5: Análisis de Tendencias 📊

**Objetivo**: Visualizar la relación entre energía y streams en canciones con bajo engagement.

**Tareas realizadas**:
- Creación de gráfico de líneas mostrando:
  - Eje X: `Energy`
  - Eje Y: Promedio de `Stream`
  - Diferenciado por `Album_type` con colores

**Resultado**: Visualización de tendencias de energía vs. reproducciones en Spotify.

---

### Ejercicio 6: Mapa de Calor de Danceability 🔥

**Objetivo**: Mostrar el promedio de bailabilidad por tipo de álbum.

**Tareas realizadas**:
- Cálculo del promedio de `Danceability` por `Album_type`
- Generación de heatmap con escala de colores

**Resultado**: Visualización que compara la bailabilidad entre tipos de álbumes.

---

### Ejercicio 7: Análisis de Artistas Top 🏆

**Objetivo**: Identificar los artistas más reproducidos en el subconjunto de bajo engagement.

**Tareas realizadas**:
- Identificación de los **3 artistas** con mayor total de `Stream`
- Generación de gráfico de barras comparativo

**Resultado**: 
- DataFrame con top 3 artistas ordenados
- Visualización de barras con los artistas destacados

## 🔍 Hallazgos Principales

Este análisis permite descubrir:

1. **Calidad de los datos**: Identificación y manejo de valores faltantes
2. **Canciones virales**: Las más vistas en YouTube (>500M visualizaciones)
3. **Paradoja del engagement**: Canciones muy vistas pero con pocos likes relativamente
4. **Características musicales**: Relación entre energía, bailabilidad y popularidad
5. **Artistas destacados**: Quiénes dominan incluso en el segmento de bajo engagement

## 📊 Visualizaciones Generadas

1. **Gráfico de líneas**: Relación Energy vs. Stream por tipo de álbum
2. **Heatmap**: Danceability promedio por tipo de álbum
3. **Gráfico de barras**: Top 3 artistas por streams

## 🤝 Contribuciones

Este proyecto fue desarrollado como parte de un curso de Python para análisis de datos.

## 📄 Licencia

Proyecto educativo - Uso libre para aprendizaje.

---

**Nota**: El dataset `Spotify_Youtube.csv` debe estar presente en la carpeta `datasets/` para ejecutar el análisis correctamente.