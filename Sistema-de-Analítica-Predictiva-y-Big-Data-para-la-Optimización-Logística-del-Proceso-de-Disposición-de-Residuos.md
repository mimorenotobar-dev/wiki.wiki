
# Sistema de Analítica Predictiva y Big Data para la Optimización Logística del Proceso de Disposición de Residuos

**Autor:** Miguel Moreno Tobar  
**Organización:** Empresas Varias de Medellín (EMVARIAS E.S.P.)  
**Ubicación:** Relleno Sanitario La Pradera – Donmatías, Antioquia, Colombia
---

## 1. Acta de Constitución del Proyecto

**Inicio:** 1 junio 2025  
**Finalización:** 1 junio 2026  

**Patrocinador:** Proceso de Disposición Final – EMVARIAS  
**Director del Proyecto:** Profesional 3 – Sistemas de Información  

### Propósito
Implementar un sistema de analítica de datos y analítica predictiva para optimizar los tiempos logísticos del proceso de recolección, transporte y disposición final de residuos.

---

## 2. Justificación

La operación del relleno sanitario involucra múltiples variables operativas como vehículos, prestadores, toneladas transportadas y horarios de ingreso.

La analítica de datos permitirá:
- identificar patrones operativos
- detectar congestión
- predecir tiempos de operación

---

## 3. Objetivo General

Desarrollar una plataforma de analítica de datos y modelos predictivos que permita optimizar los tiempos operativos del proceso de disposición de residuos en el relleno sanitario.

---

## 4. Objetivos Específicos

- Consolidar datos históricos.
- Analizar indicadores operativos.
- Identificar patrones logísticos.
- Desarrollar modelos predictivos.
- Implementar dashboard analítico.

---

## 5. Alcance

### Incluye
- Preparación de datos
- Análisis estadístico
- Modelos predictivos
- Dashboard interactivo

### No Incluye
- Integración con sistemas empresariales
- Automatización en tiempo real

---

## 6. Cronograma

| Fase | Fecha |
|-----|------|
Inicio del proyecto | Marzo 2026 |
Planeación | Marzo 2026 |
Preparación de datos | Abril 2026 |
Análisis de datos | Abril 2026 |
Modelado predictivo | Mayo 2026 |
Dashboard | Mayo 2026 |
Entrega final | 1 junio 2026 |

---

## 7. Beneficios Esperados

- Optimización de tiempos operativos
- Mejor gestión logística
- Identificación de cuellos de botella
- Toma de decisiones basada en datos
- Mayor eficiencia operativa

---

## 8. Diseño de la Solución Analítica

## 8.1. Arquitectura Big Data

flowchart LR
A[Base de Datos MySQL en la nube] --> B[Extracción SQL / Python]
B --> C[Limpieza y procesamiento de datos]
C --> D[Modelo predictivo XGBoost]
D --> E[Dataset analítico]
E --> F[Dashboard Power BI]
```

## 8.2 Pipeline de Datos

```mermaid
flowchart LR
A[Extracción] --> B[Transformación]
B --> C[Data Lake]
C --> D[Data Warehouse]
D --> E[Modelos Predictivos]
E --> F[Visualización]
```

## 8.3 Modelo Predictivo (Python XGBoost)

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

## 8.4 Diseño del Dashboard

- Operación diaria
- Congestión por horario
- Predicción de tiempos
- Tendencias históricas
- Monitoreo en tiempo real
- Indicadores estratégicos
- Impacto ambiental

## 8.5 Optimización Logística

Simulación de horarios óptimos de ingreso y distribución de vehículos para reducir tiempos de espera.



--
## 9. Conclusión

El proyecto permitirá fortalecer las capacidades de analítica de datos dentro de EMVARIAS y mejorar la eficiencia operativa del relleno sanitario.


