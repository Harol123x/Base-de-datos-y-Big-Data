# Base-de-datos-y-Big-Data
# 📊 Solución de Inteligencia de Negocios y Big Data - Discoteca TAITA

Proyecto integral de ingeniería de datos, procesamiento distribuido y visualización analítica desarrollado para optimizar la gestión operativa, el control de inventario y la rentabilidad de la **Discoteca TAITA** (periodo analizado: enero – noviembre de 2026).

---

## 🏗️ Arquitectura y Flujo de Datos

La solución integra un entorno transaccional con procesamiento analítico y visualización interactiva:
1. **Base de Datos Transaccional (SQL Server):** Almacenamiento estructurado de ventas, compras, inventario, productos, categorías y desempeño del personal (`datos_discoteca_taita.sql`).
2. **Procesamiento Big Data (Apache Spark / PySpark en Google Colab):** Ingesta por lotes (*batch*), limpieza de datos nulos, normalización y generación de métricas agregadas (`TaitaCoolab.ipynb`).
3. **Inteligencia de Negocios (Microsoft Power BI):** Modelo dimensional en esquema estrella con indicadores clave de rendimiento (KPIs) y segmentación dinámica (`Dashboard Discoteca Taita.pbix`).

---

## 📁 Estructura del Repositorio

```text
Base-de-datos-y-Big-Data/
├── Dashboard Discoteca Taita.pbix   # Archivo fuente del modelo dimensional y dashboard en Power BI
├── TaitaCoolab.ipynb                # Notebook de procesamiento y análisis con PySpark / Pandas
├── datos_discoteca_taita.sql        # Script DDL/DML para creación y poblamiento de la BD en SQL Server
└── README.md                        # Documentación técnica, dependencias y guía de ejecución
```

---

## ⚙️ Requisitos y Dependencias

Para reproducir este proyecto en un entorno local o en la nube se requiere:
* **Motor de Base de Datos:** Microsoft SQL Server 2019 / 2022 y SQL Server Management Studio (SSMS).
* **Entorno Big Data / Python:** Google Colab o entorno local con Python 3.10+ y las librerías:
  * `pyspark` (v3.5+)
  * `pandas`
  * `sqlite3` / `pyodbc`
* **Herramienta BI:** Microsoft Power BI Desktop (versión 2024 o superior).

---

## 🚀 Instrucciones de Instalación y Ejecución

### 1. Despliegue de la Base de Datos (SQL Server)
1. Abrir **SQL Server Management Studio (SSMS)** y conectarse a la instancia local.
2. Abrir el archivo `datos_discoteca_taita.sql`.
3. Ejecutar el script completo (`F5`) para crear la base de datos, las tablas relacionales e insertar los registros operativos de enero a noviembre de 2026.

### 2. Ejecución del Procesamiento Big Data (Google Colab / PySpark)
1. Abrir el archivo `TaitaCoolab.ipynb` en **Google Colaboratory** (o Jupyter Notebook).
2. Cargar el archivo `datos_discoteca_taita.sql` en el entorno de trabajo cuando la celda de importación lo solicite.
3. Ejecutar todas las celdas secuencialmente (`Entorno de ejecución > Ejecutar todas`) para realizar la limpieza, transformación mediante RDDs/DataFrames y cálculo de métricas de rendimiento por empleado y producto.

### 3. Visualización del Dashboard (Power BI)
1. Abrir el archivo `Dashboard Discoteca Taita.pbix` con **Microsoft Power BI Desktop**.
2. Si se requiere actualizar el origen de datos, ir a **Transformar datos > Configuración de origen de datos** y apuntar a su instancia local de SQL Server.
3. Hacer clic en **Actualizar** para visualizar los KPIs interactivos, aplicar filtros por rango de fechas o categoría de bebida y explorar los rankings de ventas.

---

## 📈 Resultados Principales (Enero – Noviembre 2026)

* **Ventas Totales:** `S/ 345,76 mil`
* **Ganancia Neta:** `S/ 187,79 mil` (**Margen de rentabilidad:** `54,31%`)
* **Picos Operativos:** Mes de mayor facturación en **julio**, día pico los **sábados** y horario de mayor demanda a la **1:00 AM**.
* **Categorías Líderes:** *Tragos* (`47,67%`) y *Botellas* (`22,38%`), representando más del 70% de los ingresos totales.

---

## 👥 Equipo de Desarrollo

* **Arribasplata, Edinson**
* **Cardenas, Fabiana**
* **Caruajulca, Franco**
* **Jimenez, Marisbet**
* **Terrones, Lenin**

---
*Proyecto académico desarrollado para el curso de Base de Datos y Big Data — Ingeniería de Sistemas (2026).*
