# Proyectos de análisis de datos y Machine Learning

Colección de notebooks de Python orientados al análisis exploratorio de datos, visualización, análisis estadístico y modelos de Machine Learning.

Los ejemplos cubren datos meteorológicos, medallas olímpicas, diamantes, ventas, clientes, terremotos, datos de perros y optimización de modelos predictivos.

## Contenido

| Notebook | Temas principales |
|---|---|
| [Analisis de Datos Meteorologicos.ipynb](./Analisis%20de%20Datos%20Meteorologicos.ipynb) | Pandas, NumPy, carga de datos CSV y manipulación de variables meteorológicas |
| [Analisis de variables.ipynb](./Analisis%20de%20variables.ipynb) | Análisis de medallas olímpicas y estudio de variables |
| [Analisis Exploratorio con Seaborn.ipynb](./Analisis%20Exploratorio%20con%20Seaborn.ipynb) | Exploración del dataset `diamonds`, estadística descriptiva y visualización con Seaborn |
| [Análisis Predictivo para una Tienda Minorista.ipynb](./An%C3%A1lisis%20Predictivo%20para%20una%20Tienda%20Minorista.ipynb) | Preparación de datos, escalado, regresión lineal, logística, árboles y Random Forest |
| [Análisis y Clasificación de Clientes.ipynb](./An%C3%A1lisis%20y%20Clasificaci%C3%B3n%20de%20Clientes.ipynb) | Segmentación de clientes, normalización, PCA, K-Means y clustering jerárquico |
| [Analizar una Base de Datos de Perros .ipynb](./Analizar%20una%20Base%20de%20Datos%20de%20Perros%20.ipynb) | Obtención de datos mediante HTTP y análisis con Pandas y Seaborn |
| [Anlaizador de ventas.ipynb](./Anlaizador%20de%20ventas.ipynb) | Integración y análisis de archivos de ventas |
| [Consulta de temperaturas por Cuidad y MEs.ipynb](./Consulta%20de%20temperaturas%20por%20Cuidad%20y%20MEs.ipynb) | Consulta interactiva de temperaturas por ciudad y mes |
| [Dashboard de Terremotos a Nivel Mundial (solución).ipynb](./Dashboard%20de%20Terremotos%20a%20Nivel%20Mundial%20(soluci%C3%B3n).ipynb) | Dashboard interactivo con Dash y visualizaciones Plotly |
| [Gestión Segura de Datos de Clientes .ipynb](./Gestión%20Segura%20de%20Datos%20de%20Clientes%20.ipynb) | Gestión y análisis de datos de clientes con técnicas de muestreo |
| [Modelos de Machine Learning .ipynb](./Modelos%20de%20Machine%20Learning%20.ipynb) | Preprocesamiento, selección de características, pipelines y optimización de modelos |

## Tecnologías

- Python 3
- Jupyter Notebook
- Pandas y NumPy
- Matplotlib y Seaborn
- Scikit-learn
- Plotly y Dash
- SciPy
- Requests

## Requisitos

Se recomienda utilizar un entorno virtual:

```bash
python -m venv .venv
```

Activación en Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Instalación de las dependencias principales:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn scipy requests plotly dash
```

Para iniciar Jupyter:

```bash
jupyter notebook
```

## Uso

1. Clona o descarga este repositorio.
2. Crea y activa un entorno virtual.
3. Instala las dependencias.
4. Abre Jupyter Notebook.
5. Ejecuta los notebooks en orden, desde la primera celda.

## Notas sobre los datos

Algunos notebooks hacen referencia a rutas locales de archivos CSV o a archivos que no están incluidos en este repositorio. Antes de ejecutar esos notebooks, debes:

- Descargar o ubicar los datasets correspondientes.
- Actualizar las variables de ruta en las celdas `read_csv`.
- Ajustar las rutas absolutas de Windows por rutas relativas a tu entorno cuando sea necesario.

Los notebooks que usan el dataset `diamonds` pueden descargarlo automáticamente mediante Seaborn.
