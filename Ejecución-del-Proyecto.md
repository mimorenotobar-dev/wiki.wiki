# ⚙️ FASE 3: EJECUCIÓN DEL PROYECTO

---

## 📑 Índice de Contenidos
- [Actividades Ejecutadas](#31-descripción-de-la-ejecución-del-proyecto)
- [Matriz RACI](#32-matriz-raci)
- [Gestión de Calidad y Comunicación](#33-gestión-de-calidad-y-comunicación)

---

## **3.1 Descripción de la Ejecución del Proyecto**

Durante esta fase se desarrollaron los entregables planificados:
- Consolidación y limpieza de datos operativos.
- Cálculo de indicadores descriptivos.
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

#### 📍 Comparativo por Área de Prestación – Medellín (2022–2025)

Este análisis permite evaluar el comportamiento del flujo de residuos provenientes del **municipio de Medellín** hacia el Relleno Sanitario La Pradera, comparando las toneladas dispuestas en los últimos cuatro años y las estimaciones operativas para 2025.

| **Mes** | **2022 (t)** | **2023 (t)** | **2024 (t)** | **Estimado 2025 (t)** | **Real 2025 (t)** | **Crecimiento (%)** | **2025 vs Estimado (%)** |
|----------|---------------|---------------|---------------|------------------------|--------------------|----------------------|---------------------------|
| Enero | 55.001,66 | 56.070,75 | 58.041,23 | 60.151,51 | 61.336,64 | **6%** | **2%** |
| Febrero | 51.287,88 | 52.425,35 | 54.864,00 | 54.330,40 | 57.684,21 | **5%** | **6%** |
| Marzo | 58.036,93 | 58.872,06 | 55.424,60 | 60.151,51 | 61.632,11 | **11%** | **2%** |
| Abril | 55.657,05 | 53.938,01 | 57.543,59 | 58.211,14 | 62.117,43 | **8%** | **7%** |
| Mayo | 57.411,76 | 59.787,49 | 61.367,63 | 60.151,51 | 65.685,86 | **7%** | **9%** |
| Junio | 56.593,80 | 55.998,89 | 57.388,86 | 58.211,14 | 59.835,07 | **4%** | **3%** |
| Julio | 57.914,16 | 56.645,64 | 60.998,63 | 60.151,51 | 64.797,55 | **6%** | **8%** |
| Agosto | 58.906,24 | 57.643,19 | 59.509,13 | 60.151,51 | 62.614,33 | **5,2%** | **4%** |
| **Promedio mensual** | 56.856 | 56.924 | 58.714 | 59.020 | 61.963 | — | — |

**Interpretación:**
Durante 2025, se evidencia un **crecimiento promedio del 5% mensual** respecto a 2024, superando levemente las estimaciones planificadas.  
El mes de **marzo presenta el mayor incremento (11%)**, asociado a picos operativos post-festivos.  
Sin embargo, la reducción del total anual (−27,4%) se explica por la falta de datos en los meses de septiembre a diciembre.

> 💡 *El gráfico comparativo se integra en el dashboard como un gráfico combinado de barras y líneas, permitiendo visualizar simultáneamente el volumen de toneladas y la variación porcentual mensual.*

---

### 🔗 **Conexión con otras vistas del Dashboard**
| Nivel | Descripción |
|--------|--------------|
| **Global** | Total histórico de toneladas dispuestas (2022–2025). |
| **Municipal (este bloque)** | Análisis específico para Medellín. |
| **Operativo Diario** | Registro detallado por vehículo y día, con detección de anomalías por QR. |

---

✅ **Beneficio analítico:**
- Permite **contrastar comportamiento local vs global**.  
- Facilita la **detección de desviaciones territoriales** (p. ej., municipios con sobre o subregistro).  
- Aporta insumo para **revisión de rutas, convenios y asignación de capacidad operativa**.  

### ♻️ Capacidad por Vaso del Relleno Sanitario La Pradera

El relleno sanitario La Pradera cuenta con varios vasos de disposición, cada uno con diferente período de operación y capacidad. La siguiente tabla presenta el total histórico de toneladas dispuestas por vaso.

| **Vaso** | **Toneladas Dispuestas (t)** | **Porcentaje del Total (%)** |
|-----------|-------------------------------|-------------------------------|
| Carrilera | 733.956,70 | 3,83 |
| Música | 6.962.784,32 | 36,36 |
| Altair | 11.455.895,47 | 59,82 |
| Música 2 | 991.507,77 | 5,18 |
| **Total General** | **19.152.636,49** | **100,00** |

> 💡 *El Vaso Altair representa el principal frente operativo del relleno, con cerca del 60% del total de toneladas históricamente dispuestas.*

#### 🔍 Análisis complementario
- Se observa una **transición progresiva** de los vasos Carrilera → Música → Altair, reflejando la evolución de la infraestructura de disposición final.  
- El conocimiento de la **distribución por vaso** es esencial para proyectar la **vida útil restante** y estimar **nuevas celdas o ampliaciones**.  
- En el dashboard, este bloque se representa mediante un **gráfico de dona** con colores diferenciados por vaso.

#### 📊 Visualización en Dashboard
- **Tipo:** Gráfico de dona  
- **Títulos:** “Distribución de Toneladas por Vaso del Relleno”  
- **Colores:** Azul (Carrilera), Verde (Música), Naranja (Altair), Morado (Música 2)  
- **Indicadores:** Total histórico, vaso más cargado, porcentaje de participación

---

### 🔗 **Relación con otros indicadores**
| Sección | Relación |
|----------|-----------|
| **Indicadores Generales (2024–2025)** | Permite contrastar crecimiento mensual con capacidad física del relleno. |
| **Análisis Operativo Diario** | Identifica patrones de descarga y posibles sobreusos de un vaso específico. |
| **Planificación Estratégica** | Soporte para decisiones de ampliación y manejo ambiental. |


## 📈 Comparativo Global de Toneladas Dispuestas 2024–2025

| **Año** | **Toneladas Dispuestas (t)** | **Crecimiento (%)** |
|----------|-------------------------------|----------------------|
| 2024 | 465.137,67 | — |
| 2025 | 495.703,20 | **+6,57%** |

> 📊 *El relleno sanitario La Pradera presenta un crecimiento del 6,57% en toneladas dispuestas respecto al mismo periodo de 2024.*

### 🔍 Análisis
El aumento sostenido en la disposición refleja una tendencia ascendente en la generación de residuos. Este comportamiento refuerza la importancia de:
- Fortalecer la trazabilidad diaria y semanal.
- Evaluar la capacidad de los vasos activos (particularmente Altair).
- Implementar un sistema de alertas tempranas en el dashboard para monitorear incrementos fuera de tendencia.

### 🎨 Visualización en Dashboard
- **Tipo:** Barras comparativas o tarjetas KPI.
- **Colores:** Azul (2024), Verde (2025), Dorado (crecimiento).
- **Indicadores:** Toneladas históricas, variación porcentual y proyección anual.

---

- Desarrollo del dashboard en Power BI.
- Validación con usuarios finales.  

El proyecto se ejecutó en **iteraciones semanales**, permitiendo ajustar visualizaciones según la retroalimentación de los interesados.

---

## **3.2 Matriz RACI**

| **Actividad** | **Responsable (R)** | **Aprobador (A)** | **Consultado (C)** | **Informado (I)** | **Descripción** |
|----------------|---------------------|-------------------|--------------------|-------------------|------------------|
| **Integración de Datos** | Analista de Datos | Coordinador | Área TI | Operaciones | Recolección, limpieza y consolidación de los datos históricos. |
| **Diseño del Dashboard** | Analista BI | Coordinador | Usuarios Finales | Patrocinador | Desarrollo de visualizaciones y estructura del tablero principal. |
| **Validación del Sistema** | Usuarios Finales | Coordinador | Analista de Datos | Patrocinador | Pruebas funcionales y verificación de cumplimiento de indicadores. |
| **Publicación en Wiki** | Coordinador | Patrocinador | Equipo Técnico | Dirección / Comité Académico | Publicación final del dashboard y documentación del proyecto. |
| **Control de Calidad y Comunicación** | Coordinador | Patrocinador | Usuarios / TI | Todos los interesados | Garantizar calidad de entregables y flujo de información. |

---
## 🧾 3.2 Actas de Reunión y Evidencias Documentales

Durante la ejecución del proyecto se realizaron reuniones periódicas de coordinación, seguimiento y validación con los distintos interesados.  
Cada sesión fue registrada mediante **actas de reunión** que documentan los acuerdos, decisiones y compromisos asumidos.  

Estas actas constituyen evidencia formal del trabajo colaborativo entre el **Coordinador**, el **Equipo Técnico**, los **Usuarios Finales** y el **Patrocinador**, garantizando trazabilidad de la información y control de cambios.

---

### 📅 **Listado de Actas Registradas**

| **N°** | **Fecha** | **Tema principal** | **Participantes** | **Tipo de reunión** | **Evidencia / Link** |
|--------|------------|--------------------|--------------------|----------------------|----------------------|
| 1 | 2025-09-02 | Plan de trabajo inicial y revisión del alcance | Coordinador, Analista BI, TI | Kick-off | [📄 Acta_01_Inicio.pdf](../docs/Acta_01_Inicio.pdf) |
| 2 | 2025-09-09 | Validación de estructura de datos y limpieza | Coordinador, Analista de Datos, TI | Técnica | [📄 Acta_02_Datos.pdf](../docs/Acta_02_Datos.pdf) |
| 3 | 2025-09-15 | Prototipo de dashboard y ajustes visuales | Coordinador, Analista BI, Usuarios | Validación | [📄 Acta_03_Prototipo.pdf](../docs/Acta_03_Prototipo.pdf) |
| 4 | 2025-09-22 | Revisión de indicadores y plan de comunicación | Coordinador, Patrocinador | Seguimiento | [📄 Acta_04_Seguimiento.pdf](../docs/Acta_04_Seguimiento.pdf) |
| 5 | 2025-09-30 | Validación final del dashboard | Coordinador, Usuarios, Comité Académico | Cierre técnico | [📄 Acta_05_Validacion.pdf](../docs/Acta_05_Validacion.pdf) |

---

### 🧩 **Evidencias Adicionales**

A continuación se anexan los principales documentos generados durante la ejecución:
- 📊 *Dataset consolidado* → [datasets/datos_operativos.csv](../datasets/datos_operativos.csv)  
- 📈 *Dashboard Power BI* → [visualizaciones/Dashboard.pbix](../visualizaciones/Dashboard.pbix)  
- 🧮 *Indicadores estadísticos* (media, desviación, moda, etc.) → [docs/Indicadores.xlsx](../docs/Indicadores.xlsx)  
- 📚 *Manual de usuario del Dashboard* → [docs/Manual_Usuario.pdf](../docs/Manual_Usuario.pdf)

---

## **3.3 Gestión de Calidad y Comunicación**

**Indicadores de control:**
- Precisión de datos ≥ 95%.  
- Cumplimiento del cronograma ≥ 90%.  
- Satisfacción de usuarios ≥ 85%.

Las reuniones se desarrollaron semanalmente por Teams y los avances se registraron en la wiki.

---
