
# Sistema de Analítica Predictiva y Big Data para la Optimización Logística del Proceso de Disposición de Residuos

**Autor:** Miguel Moreno Tobar  
**Organización:** Empresas Varias de Medellín (EMVARIAS E.S.P.)  
**Ubicación:** Relleno Sanitario La Pradera – Donmatías, Antioquia, Colombia

---

## Arquitectura Big Data

```mermaid
flowchart LR
A[Fuentes de Datos] --> B[ETL]
B --> C[Data Lake]
C --> D[Data Warehouse]
D --> E[Machine Learning]
E --> F[Dashboards]
```

## Modelo Dimensional

Fact:
- FACT_DISPOSICION_RESIDUOS

Dimensiones:
- DIM_FECHA
- DIM_VEHICULO
- DIM_PRESTADOR
- DIM_TIEMPO

## Pipeline de Datos

```mermaid
flowchart LR
A[Extracción] --> B[Transformación]
B --> C[Data Lake]
C --> D[Data Warehouse]
D --> E[Modelos Predictivos]
E --> F[Visualización]
```

## Modelo Predictivo (Python XGBoost)

```python
import pandas as pd
from xgboost import XGBRegressor
from sklearn.model_selection import train_test_split

data = pd.read_csv("datos_operacion.csv")

X = data[['hora_ingreso','toneladas']]
y = data['tiempo_total']

X_train,X_test,y_train,y_test = train_test_split(X,y,test_size=0.2)

model = XGBRegressor()
model.fit(X_train,y_train)

pred = model.predict(X_test)
```

## Diseño del Dashboard

- Operación diaria
- Congestión por horario
- Predicción de tiempos
- Toneladas transportadas

## Optimización Logística

Simulación de horarios óptimos de ingreso y distribución de vehículos para reducir tiempos de espera.
