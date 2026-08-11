# Regresión lineal con datos de diabetes

En este proyecto usé el conjunto de datos **Diabetes** de scikit-learn para entrenar una regresión lineal. El objetivo fue estimar una medida de progresión de la enfermedad un año después de la medición inicial.

## Archivos

- `1_regresion_lineal_diabetes.ipynb`: contiene el análisis, el modelo, las gráficas y las conclusiones.
- `requirements.txt`: contiene las dependencias del proyecto.

## Qué hice

1. Cargué los datos y revisé si había valores faltantes.
2. Exploré la distribución de `target` y sus correlaciones.
3. Separé 80 % de los datos para entrenamiento y 20 % para prueba.
4. Entrené una regresión lineal con las diez variables disponibles.
5. Evalué el modelo con MAE, RMSE y $R^2$.
6. Comparé valores reales y predicciones, revisé los residuos y analicé los coeficientes.

Las variables ya vienen centradas y escaladas en scikit-learn, así que no fue necesario volver a normalizarlas.

## Resultados

Usé `random_state=42` y dejé 89 observaciones para la prueba. Estos fueron los resultados:

| Métrica | Resultado |
| --- | ---: |
| MAE | 42.794 |
| RMSE | 53.853 |
| $R^2$ | 0.453 |

El modelo explicó aproximadamente 45.3 % de la variación del conjunto de prueba. Me parece una base útil para comparar otros modelos, aunque todavía hay predicciones con bastante error.

## Cómo ejecutarlo

Se necesita Python 3.10 o una versión posterior.

En Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab
```

En macOS o Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab
```

Después solo hay que abrir `1_regresion_lineal_diabetes.ipynb` y ejecutar todas las celdas. La división de datos se puede repetir porque usa `random_state=42`.

## Nota sobre los resultados

Los coeficientes muestran relaciones dentro de este conjunto de datos, pero no significan que una variable sea la causa directa de otra. Para seguir mejorando el análisis probaría Ridge, Lasso y validación cruzada.
