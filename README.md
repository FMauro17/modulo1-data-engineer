# Módulo 1 - Data Engineer

Notebooks desarrollados durante el Módulo 1 del curso de Data Engineering en EducacionIT.

---

## 1. Laboratorio Adicional - Introducción a Google Colab y PySpark

**Herramientas:** Google Colab, PySpark, requests, json

**Descripción:** Primer acercamiento al entorno de Google Colab y al framework Apache Spark. Se configuró el entorno de trabajo, se consumieron datos desde la API pública de RestCountries y se realizaron las primeras operaciones con PySpark: creación de DataFrames, limpieza de valores nulos, generación de columnas derivadas, manipulación de arrays, exploración de estructuras anidadas y definición de esquemas explícitos.

---

## 2. Ejercicio 2 - PySpark: Transformaciones y Estructuras de Datos

**Herramientas:** Google Colab, PySpark, requests

**Descripción:** Profundización en las transformaciones de PySpark utilizando datos reales de países de América obtenidos desde la API de RestCountries. Se trabajó con DataFrames de Spark aplicando transformaciones como withColumn, select, explode y struct para manipular y analizar los datos.

---

## 3. Etapa 1 - Web Scraping con BeautifulSoup

**Herramientas:** Google Colab, BeautifulSoup, requests, pandas

**Descripción:** Extracción automática de datos desde la página web de Whale Alert utilizando técnicas de web scraping. Se analizó la estructura HTML de la página, se identificó y extrajo la tabla de límites de transacciones cripto, y se transformaron los datos en un DataFrame de pandas con columnas crypto, known, unknown y timestamp.