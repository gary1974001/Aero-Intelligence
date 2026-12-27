# AERO INTELLIGENCE

## Predicción de vida útil remanente de motores turbofán

Evaluación comparativa de modelos de aprendizaje
supervisado utilizando NASA C-MAPSS.

**Autores:** Ester Sepúlveda y Gary Huerta  
**Programa:** Magíster en Data Science  
**Asignatura:** Machine Learning II  
**Año:** 2026

## Objetivo

Desarrollar y evaluar comparativamente modelos de
aprendizaje automático supervisado para estimar la
vida útil remanente (RUL) de motores turbofán.

## Metodología

- Caracterización y análisis exploratorio.
- Preparación y transformación de datos.
- Evaluación de cinco familias de modelos.
- Validación cruzada agrupada por motor.
- Selección mediante validación independiente.
- Evaluación final sobre la prueba oficial.
- Análisis crítico de resultados.
- Visualización interactiva mediante Power BI.

## Resultados principales

| Indicador | Resultado |
|---|---:|
| Motores de prueba | 707 |
| Subconjuntos evaluados | 4 |
| RMSE global | 33,44 ciclos |
| MAE global | 24,06 ciclos |
| R² global | 0,571 |
| Reducción del RMSE | 49,64 % |
| Cobertura de prueba | 100 % |

## Modelos seleccionados

| Subconjunto | Modelo |
|---|---|
| FD001 | XGBoost |
| FD002 | XGBoost |
| FD003 | Gradient Boosting |
| FD004 | Random Forest |

## Tecnologías

- Python
- Jupyter Notebook
- Scikit-learn
- XGBoost
- Pandas y NumPy
- Microsoft Power BI
- DAX
- LaTeX y Overleaf

## Alcance académico

Este proyecto tiene como finalidad aplicar los
conocimientos adquiridos durante la asignatura
Machine Learning II.

Los resultados corresponden a datos simulados
y a una evaluación experimental retrospectiva.
No constituyen un sistema certificado para
la toma autónoma de decisiones de mantenimiento.
