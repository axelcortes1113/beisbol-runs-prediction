# Predicción de Carreras (Runs) en Béisbol - MLB 2008

Modelo de regresión con **Random Forest** para predecir el número de carreras anotadas usando únicamente el número de bateos.

## Resultados finales
- R² en test: **0.804**
- RMSE: **37.12**
- MAE: **31.45**

## Archivos
- `beisbol.csv` → dataset original
- `beisbol_prediction.ipynb` → notebook completo con análisis, optimización y gráficas
- `best_rf_model.pkl` → modelo entrenado y optimizado listo para usar

## Uso rápido del modelo
```python
import joblib
modelo = joblib.load('best_rf_model.pkl')
print(modelo.predict([[5600]]))  # ejemplo: 5600 bateos → ~750 runs
