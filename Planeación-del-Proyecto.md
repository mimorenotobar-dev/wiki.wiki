# 📐 FASE 2: PLANEACIÓN DEL PROYECTO

---

## 📑 Índice de Contenidos
> Navega fácilmente por las secciones de esta página.

- [Alcance del Proyecto](#21-alcance-del-proyecto)
- [Cronograma Detallado](#22-cronograma-detallado)
- [Presupuesto](#23-presupuesto-del-proyecto)
- [Matriz de Riesgos](#24-matriz-de-riesgos)
- [Plan de Calidad](#25-plan-de-calidad)
- [Plan de Comunicación](#26-plan-de-comunicación)

---

## **2.1 Alcance del Proyecto**

### Actividades Incluidas
- Recolección, limpieza y consolidación de datos históricos.  
- Cálculo de indicadores estadísticos descriptivos.  
#### 📈 Análisis Temporal Diario – Ingreso de Vehículos y Toneladas

Se realizó un seguimiento diario de los vehículos que ingresaron al Relleno Sanitario La Pradera durante el mes de agosto de 2025, con el objetivo de analizar la estabilidad operativa y detectar posibles anomalías.

El siguiente gráfico (integrado en el dashboard) representa la evolución del número de viajes y el peso total depositado, diferenciando la operación de **EMVARIAS** frente al total general.

| **Métrica** | **Total General** | **EMVARIAS** |
|--------------|-------------------|---------------|
| Máximo diario | 422 viajes / 4.661,65 t | 252 viajes / 2.572,30 t |
| Promedio diario (incl. domingos) | 346 viajes / 3.583,59 t | 203 viajes / 2.019,82 t |
| Promedio diario (sin domingos) | 387 viajes / 4.029,46 t | 227 viajes / 2.280,02 t |
| Mínimo (sin domingos) | 326 viajes / 3.384,35 t | 195 viajes / 1.891,50 t |
| Total mensual | 10.714 viajes / 111.091,34 t | 6.282 viajes / 62.614,33 t |

Estos resultados se integran como fuente directa en el **dashboard híbrido**, permitiendo visualizar los patrones temporales y su relación con los indicadores de consistencia (errores de QR, prestadores y municipios).

#### 📊 Comparativo Histórico de Toneladas Dispuestas (2022–2025)

El análisis histórico permite visualizar la evolución del volumen total de residuos dispuestos en el **Relleno Sanitario La Pradera**, destacando el crecimiento interanual y las proyecciones estimadas para 2025.  
El objetivo es evaluar la estabilidad del sistema de recolección y disposición, así como la precisión de las estimaciones operativas frente a los valores reales.

| **Mes** | **2022 (t)** | **2023 (t)** | **2024 (t)** | **Estimado 2025 (t)** | **Real 2025 (t)** | **Crecimiento real (%)** | **Crecimiento estimado (%)** |
|----------|---------------|---------------|---------------|------------------------|--------------------|---------------------------|-------------------------------|
| Enero | 100.581,68 | 102.498,85 | 105.804,54 | 106.360,81 | 109.666,73 | **3,65%** | **3%** |
| Febrero | 92.580,41 | 93.128,40 | 98.115,29 | 96.067,83 | 101.789,57 | **3,74%** | **6%** |
| Marzo | 104.235,54 | 106.213,91 | 98.614,82 | 106.360,81 | 108.929,28 | **10,46%** | **2%** |
| Abril | 100.347,65 | 97.799,15 | 102.788,71 | 102.929,81 | 110.300,00 | **7,31%** | **7%** |
| Mayo | 103.337,13 | 108.341,15 | 109.662,16 | 106.360,81 | 116.545,48 | **6,28%** | **10%** |
| Junio | 102.010,35 | 102.294,89 | 103.337,15 | 102.929,81 | 106.674,71 | **3,23%** | **4%** |
| Julio | 103.561,85 | 102.446,10 | 109.216,46 | 106.360,81 | 114.481,64 | **4,82%** | **8%** |
| Agosto | 106.841,67 | 104.640,52 | 105.964,30 | 106.360,81 | 111.091,34 | **4,84%** | **4%** |
| **Promedio mensual** | 102.803 | 103.000 | 105.068 | 104.359 | 109.935 | — | — |

**Interpretación:**  
Se observa un **crecimiento sostenido del 4,6% en 2025** frente a 2024, superando la proyección estimada (3,9%).  
Los meses de **mayo y agosto** destacan por su mayor volumen de disposición, lo que refleja picos estacionales de operación.  
Esta información sirve como insumo para la planificación de recursos logísticos y la optimización de capacidad operativa del relleno.

> 💡 *El gráfico comparativo se integra en el Dashboard híbrido como una visualización de líneas múltiples que muestra la tendencia y las desviaciones entre proyecciones y resultados reales.*


- Diseño de visualizaciones interactivas.  
- Construcción del dashboard operativo y gerencial.  
- Documentación del proceso completo en la wiki.

### Exclusiones
- Modelos predictivos y sistemas transaccionales.  
- Integraciones con plataformas externas no validadas.  

### Restricciones
- Dependencia de calidad de datos.  
- Disponibilidad de licencias y recursos internos.

### Supuestos
- Entrega oportuna de datos por prestadores.  
- Participación activa de las áreas operativas.

---

## **2.2 Cronograma Detallado**

> 📊 ![Ver diagrama de Gantt](https://github.com/mimorenotobar-dev/wiki/raw/main/images/cronograma2.png)

---

## **2.3 Presupuesto del Proyecto**

![Presupuesto](https://github.com/mimorenotobar-dev/wiki/raw/main/images/presupuesto.png)

---

## **2.4 Matriz de Riesgos**

| Riesgo | Probabilidad | Impacto | Nivel | Plan de Mitigación | Responsable |
|--------|---------------|----------|-------|--------------------|-------------|
| Retraso en entrega de datos | Alta | Media | Alto | Programar entregas semanales | Coordinador |
| Inconsistencias | Media | Alta | Alto | Validación cruzada | Analista |
| Fallas técnicas | Media | Media | Medio | Backup y soporte | TI |
| Desvíos de cronograma | Baja | Media | Medio | Seguimiento semanal | Coordinador |

---

## **2.5 Plan de Calidad**

| Criterio | Indicador | Meta | Responsable | Verificación |
|-----------|------------|------|--------------|---------------|
| Integridad de datos | % válidos | ≥ 95% | Analista | Validación cruzada |
| Cumplimiento cronograma | % en tiempo | ≥ 90% | Coordinador | Reportes |
| Satisfacción usuario | Encuestas | ≥ 85% | Usuarios | Retroalimentación |

---

## **2.6 Plan de Comunicación**

![Plan de Comunicación](https://github.com/mimorenotobar-dev/wiki/raw/main/images/comunicacion.png)

---
