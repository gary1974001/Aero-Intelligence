# # AERO INTELLIGENCE

## Predicción de vida útil remanente de motores turbofán

Evaluación comparativa de modelos de aprendizaje automático
supervisado utilizando el conjunto de datos NASA C-MAPSS.

Proyecto académico que integra ciencia de datos, aprendizaje
automático, mantenimiento predictivo y visualización interactiva.

**Autores:** Ester Sepúlveda y Gary Huerta  
**Programa:** Magíster en Data Science  
**Asignatura:** Machine Learning II  
**Año:** 2026  
**Versión:** 1.0

---

## Informe interactivo online

[![Power BI](https://img.shields.io/badge/Power_BI-Ver_informe_interactivo-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://app.powerbi.com/view?r=eyJrIjoiZmVkNDQwYmEtZTc2OC00YmY5LThkNDMtYzc4MDVkYjg4MjVkIiwidCI6IjI2MTU4MDRjLTI4YmYtNDkwYy04YzFiLTAyNzhlMDM3NjZlYyJ9)

El informe se encuentra publicado en Microsoft Power BI Service
mediante la infraestructura de OperaIQ.

### Funcionalidades

- Acceso público sin autenticación.
- Nueve páginas interactivas.
- Comparación de modelos de aprendizaje supervisado.
- Exploración de 707 motores de prueba.
- Análisis de errores predictivos.
- Visualización tridimensional interactiva del motor.
- Fichas técnicas de sensores.
- Análisis de importancia de predictores.

Disponible desde computadores, tablets y teléfonos móviles
mediante un navegador compatible con WebGL.

No requiere instalar Power BI Desktop ni disponer de una
licencia para visualizar el informe público.

---

---

## 1. Objetivo

Desarrollar y evaluar comparativamente modelos de aprendizaje
automático supervisado para estimar la vida útil remanente
(remaining useful life, RUL) de motores turbofán.

El estudio busca comprender el comportamiento de diferentes
algoritmos bajo distintas condiciones operacionales y modos
de falla, analizando su capacidad predictiva, generalización
y posibles limitaciones.

---

## 2. Entregables del proyecto

| Entregable | Acceso |
|---|---|
| Paper académico | [Consultar documento PDF](paper/Ev%20Final%20ML%20II%20Ester%20Sepuelveda-Gary%20Huerta.pdf) |
| Notebook científico | [Consultar Jupyter Notebook](notebooks/Aero_Intelligence_MLII.ipynb) |
| Visualización interactiva | [Explorar carpeta Power BI](powerbi/) |
| Documentación de datos | [NASA C-MAPSS](data/README.md) |
| Dependencias computacionales | [requirements.txt](requirements.txt) |

---

## 3. Conjunto de datos

Se utiliza el conjunto de datos NASA C-MAPSS
(Commercial Modular Aero-Propulsion System Simulation),
que contiene trayectorias multivariadas de degradación
de motores turbofán simulados.

| Subconjunto | Motores de entrenamiento | Motores de prueba |
|---|---:|---:|
| FD001 | 100 | 100 |
| FD002 | 260 | 259 |
| FD003 | 100 | 100 |
| FD004 | 249 | 248 |
| **Total** | **709** | **707** |

El conjunto de datos comprende:

- 1.416 trayectorias de motores simulados.
- 265.256 registros operacionales.
- 21 sensores.
- 3 configuraciones operacionales.
- Identificador de motor y ciclo operacional.

**Fuente oficial:**

[NASA C-MAPSS Jet Engine Simulated Data](https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data)

---

## 4. Metodología

El desarrollo experimental comprende las siguientes etapas:

1. Caracterización y análisis exploratorio de datos.
2. Verificación de calidad e integridad.
3. Definición de la variable objetivo RUL.
4. Preparación y transformación de predictores.
5. Evaluación de cinco familias de modelos supervisados.
6. Validación cruzada agrupada por motor.
7. Selección mediante validación independiente.
8. Evaluación final sobre el conjunto de prueba oficial.
9. Análisis crítico de los errores predictivos.
10. Visualización interactiva mediante Power BI.

### Diseño experimental

- Dos escenarios de predictores.
- Cuatro tratamientos de sensores.
- Cuatro representaciones de la variable objetivo.
- 128 configuraciones experimentales iniciales.
- Cinco particiones de validación cruzada por subconjunto.
- Conjunto de prueba oficial reservado para la evaluación final.

---

## 5. Modelos supervisados

| Modelo | Tipo de aprendizaje |
|---|---|
| Regresión lineal múltiple | Modelo lineal |
| Árbol de regresión | Árbol de decisión |
| Random Forest | Ensamble de árboles |
| Gradient Boosting | Ensamble secuencial |
| XGBoost | Ensamble secuencial regularizado |

Los cinco modelos fueron comparados utilizando una
referencia estadística basada en la media de la variable
objetivo del conjunto de entrenamiento.

---

## 6. Resultados principales

### Desempeño predictivo global

| Indicador | Resultado |
|---|---:|
| Motores de prueba | 707 |
| Subconjuntos evaluados | 4 |
| RMSE de referencia | 66,41 ciclos |
| RMSE global | 33,44 ciclos |
| MAE global | 24,06 ciclos |
| R² global | 0,571 |
| Reducción del RMSE | 49,64 % |
| Sesgo medio global | +12,30 ciclos |
| Cobertura operacional de las observaciones evaluadas | 100 % |

### Modelos seleccionados y resultados de prueba

| Subconjunto | Modelo | RMSE | MAE | R² |
|---|---|---:|---:|---:|
| FD001 | XGBoost | 24,82 | 17,93 | 0,643 |
| FD002 | XGBoost | 28,35 | 20,89 | 0,722 |
| FD003 | Gradient Boosting | 39,54 | 28,86 | 0,088 |
| FD004 | Random Forest | 38,35 | 27,89 | 0,505 |
| **Global** | **Selección diferenciada** | **33,44** | **24,06** | **0,571** |

RMSE y MAE expresados en ciclos operacionales.

Los resultados muestran que diferentes familias de modelos
pueden presentar ventajas predictivas según las características
del subconjunto evaluado.

---

## 7. Análisis crítico

La disminución del error promedio no constituye por sí sola
una garantía de confiabilidad operacional.

El análisis de los errores identificó:

- 68,46 % de sobreestimaciones en el conjunto de prueba.
- Sesgo medio global positivo de 12,30 ciclos.
- 77,62 % de sobreestimaciones entre los motores con una
  vida útil remanente real de 0 a 25 ciclos.

El intervalo de 0 a 25 ciclos corresponde a un criterio
retrospectivo de análisis y no representa un umbral
operacional validado para motores reales.

Estos resultados permiten comprender las limitaciones
de los modelos y la importancia de considerar la dirección
de los errores, además de las métricas tradicionales
de regresión.

---

## 8. Arquitectura conceptual

El proyecto integra dos componentes tecnológicos principales:

### Motor analítico

Desarrollado mediante Python y Jupyter Notebook.

- Procesamiento de datos.
- Análisis exploratorio.
- Transformación de predictores.
- Entrenamiento de modelos.
- Evaluación predictiva.
- Generación de resultados.

### Plataforma de visualización

Desarrollada mediante Microsoft Power BI.

- Consulta interactiva de resultados.
- Comparación de modelos.
- Visualización de indicadores.
- Exploración de sensores.
- Representación tridimensional ilustrativa de un motor turbofán.
- Apoyo conceptual a la planificación del mantenimiento.

La propuesta mantiene una separación entre el desarrollo
científico de los modelos y la presentación de resultados.

---

## 9. Tecnologías utilizadas

| Componente | Tecnología |
|---|---|
| Lenguaje de programación | Python |
| Entorno científico | Jupyter Notebook |
| Procesamiento de datos | Pandas y NumPy |
| Aprendizaje automático | Scikit-learn y XGBoost |
| Visualización científica | Matplotlib y Seaborn |
| Inteligencia de negocios | Microsoft Power BI |
| Modelamiento de indicadores | DAX |
| Documentación académica | LaTeX y Overleaf |
| Control de versiones | GitHub |

---

## 10. Estructura del repositorio

```text
Aero-Intelligence/
│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── Aero_Intelligence_MLII.ipynb
│   └── README.md
│
├── powerbi/
│   ├── README.md
│   └── Informe interactivo Power BI
│
├── paper/
│   ├── README.md
│   └── Ev Final ML II Ester Sepuelveda-Gary Huerta.pdf
│
├── .gitignore
├── requirements.txt
└── README.md
```

Los archivos originales del conjunto de datos deben
obtenerse desde la fuente oficial indicada en la
documentación de datos.

---

## 11. Instalación y reproducción

### Paso 1. Clonar el repositorio

```bash
git clone https://github.com/gary1974001/Aero-Intelligence.git
cd Aero-Intelligence
```

También es posible descargar el repositorio mediante
la opción Download ZIP de GitHub.

### Paso 2. Preparar el entorno de Python

Se recomienda utilizar un entorno virtual independiente
y una versión de Python compatible con las dependencias
documentadas.

Instalar las dependencias:

```bash
python -m pip install -r requirements.txt
```

### Paso 3. Obtener los datos

Descargar el archivo CMAPSSData.zip desde la fuente
oficial de NASA.

Crear la siguiente estructura local:

```text
data/
└── raw/
    └── CMAPSSData.zip
```

Consultar las instrucciones disponibles en:

[Documentación del conjunto de datos](data/README.md)

### Paso 4. Ejecutar el notebook científico

Abrir el archivo:

```text
notebooks/Aero_Intelligence_MLII.ipynb
```

Utilizar Jupyter Notebook con el entorno de Python
previamente configurado.

Verificar las rutas de los datos y ejecutar las celdas
en orden secuencial.

El tiempo de ejecución dependerá de los recursos
computacionales disponibles.

### Paso 5. Consultar la visualización

Abrir el archivo correspondiente en Microsoft Power BI Desktop
desde la carpeta:

[Power BI](powerbi/)

---

## 12. Alcance académico

Aero Intelligence fue desarrollado como proyecto de evaluación
final de la asignatura Machine Learning II del programa
Magíster en Data Science.

Su finalidad principal es aplicar y comprender los
fundamentos del aprendizaje automático supervisado,
integrando formulación matemática, implementación
computacional, evaluación experimental y análisis crítico.

Los resultados corresponden a datos simulados y a una
evaluación experimental retrospectiva.

La solución no constituye un sistema certificado para la
toma autónoma de decisiones de mantenimiento aeronáutico.

---

## 13. Referencias y atribuciones

### Datos

National Aeronautics and Space Administration (NASA).

C-MAPSS Jet Engine Simulated Data.

### Referencia fundamental

Saxena, A., Goebel, K., Simon, D. y Eklund, N. (2008).

Damage Propagation Modeling for Aircraft Engine
Run-to-Failure Simulation.

International Conference on Prognostics and Health Management.

[https://doi.org/10.1109/PHM.2008.4711414](https://doi.org/10.1109/PHM.2008.4711414)

Las referencias bibliográficas completas se encuentran
en el paper académico.

Los recursos gráficos y modelos tridimensionales de terceros
deben conservar sus correspondientes atribuciones y
condiciones de licencia.

---

## 14. Declaración de uso de inteligencia artificial

Durante el desarrollo del proyecto se utilizaron herramientas
de inteligencia artificial generativa como apoyo al aprendizaje,
la revisión metodológica, la programación, la depuración de
código, la búsqueda bibliográfica y la preparación de la 
documentación académica.

Los resultados cuantitativos fueron obtenidos mediante
los procedimientos computacionales implementados en Python.

Los autores asumen la responsabilidad académica sobre la
metodología, la interpretación de los resultados y el
contenido final del proyecto.

---

## Autores

**Ester Sepúlveda**  
**Gary Huerta**

Magíster en Data Science  
Machine Learning II — 2026

---

**AERO INTELLIGENCE | Versión 1.0**

Proyecto académico de ciencia de datos y aprendizaje automático
aplicado al mantenimiento predictivo.
