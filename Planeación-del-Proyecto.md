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
