# Predicción del módulo de elasticidad del concreto mediante modelos clásicos de machine learning

**Autor:** Johan Díaz  |  **Revisor:** Ph.D. Lihki Rubio

**Fecha:** Julio, 2026

---

## Abstract

Este trabajo desarrolla y compara ocho modelos clásicos de *machine learning* (Ridge, KNN, SVR, Random Forest, Extra Trees, XGBoost, LightGBM y CatBoost) para predecir el módulo de elasticidad del concreto. El estudio utiliza un conjunto de 538 observaciones experimentales y dieciocho variables de composición de la mezcla.

El protocolo metodológico se fundamenta en un flujo de trabajo riguroso que abarca desde el análisis exploratorio de datos y la ingeniería de características basada en la validación cruzada para evitar la fuga de información— hasta la evaluación comparativa mediante pruebas estadísticas robustas (Friedman, Nemenyi y Diebold-Mariano). El estudio integra además técnicas de interpretabilidad, como SHAP e importancia por permutación, para analizar la estabilidad física de las variables predictoras y garantizar la coherencia del modelo frente a los principios de la ingeniería de materiales.