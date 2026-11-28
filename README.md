# Gestión de Costos Operativos en un Proyecto de Construcción (`Price_Equipo1` y `Price_Equipo2`)

**Autor:** Johan Paez

**Aspirante a rol** Cientifico de Datos.

---
# *Caso de Negocio* : Gestión de Costos Operativos en un Proyecto de Construcción

## *1. Explicacion del caso: Price_Equipo1 y Price_Equipo2.*
El cliente necesita resolver el problema de pérdidas financieras y sobrecostos al momento de adquirir ciertos equipos, ya que no cuenta con un método práctico y riguroso para realizar la adquisición confiable de estos, y a su vez no poder tener un control presupuestal adecuado. 

## *Supuestos:*
Existe un indicio de que los precios de ciertos materiales pueden influir en el costo de adquisición de los equipos. Dado esto, se realizá el análisis  de forma comparativa (con y sin estos componentes `X`, `Y` y `Z`) con el objetivo de contar con mayor evidencia al evaluar el desempeño de los modelos.

## *Formas para resolver el caso y la opción tomada en esta prueba*
El problema lo aborde con dos modelos de series de tiempo. *Arima* y *Arimax*. El primero (Arima) lo uso como base, para tener el primer acercamiento en los valores que genera el modelo sin inclir las variables (precios de materiales `X`, `Y` y `Z`). El segundo Arimax lo uso para ver el efecto de los  materiales de contrucción (`Price_X`, `Price_Y` y `Price_Z`) que pueden afectar o no el valor del equipo.

A continuación, presento unos items que desarrolle para llegar a mis conclusiones:

### a. Datos y preprocesamiento
- **Cobertura:** 3,530 registros diarios hábiles (`2010-01-04` a `2023-08-31`), frente a 3,564 días hábiles teóricos (34 días faltantes por festivos/sin cotización).

| Serie | Nulos | Nulos (%) | Repetidos | Repetidos (%) |
| :--- | ---: | ---: | ---: | ---: |
| **Price_X** | 0 | 0.0% | 10 | 0.28% |
| **Price_Y** | 0 | 0.0% | 1,959 | 55.50% |
| **Price_Z** | 0 | 0.0% | 145 | 4.11% |
| **Price_Equipo1** | 0 | 0.0% | 1 | 0.03% |
| **Price_Equipo2** | 0 | 0.0% | 3 | 0.08% |

**Nota de calidad de datos:** `Price_Y` presenta un 55.50% de valores repetidos, lo cual es relevante considerar.

| Métrica | Valor |
| :--- | :--- |
| **Fecha inicial** | 2010-01-04 |
| **Fecha final** | 2023-08-31 |
| **Total registros** | 3,530 |
| **Frecuencia efectiva (moda en días)** | 1 |
| **Días hábiles teóricos (Lun–Vie)** | 3,564 |
| **Diferencia (festivos o huecos)** | 34 |

### b. MODELADO
El problema lo aborde con dos modelos de series de tiempo. *Arima* y *Arimax*. El primero lo uso como base, para tener el primer acercamiento en los valores que genera el modelo. El segundo modelo lo uso para ver el efecto de las variables exogenas materiales de contrucción (`Price_X`, `Price_Y` y `Price_Z`) que pueden afectar el valor del equipo. 

### c. ESTACIONALIDAD

### Variación por mes (`Date`)

| Mes | `Price_Equipo1` | `Price_Equipo2` |
| :---: | ---: | ---: |
| 1 | 0.125 | 0.067 |
| 2 | 0.169 | 0.143 |
| 3 | 0.102 | 0.024 |
| 4 | 0.019 | 0.030 |
| 5 | -0.101 | -0.078 |
| 6 | -0.111 | -0.047 |
| 7 | 0.114 | 0.101 |
| 8 | -0.047 | 0.037 |
| 9 | 0.001 | 0.021 |
| 10 | -0.057 | 0.012 |
| 11 | 0.104 | 0.022 |
| 12 | 0.136 | 0.126 |

### Variación por día de la semana

| Día | `Price_Equipo1` | `Price_Equipo2` |
| :--- | ---: | ---: |
| Lunes (0) | 0.281 | -0.179 |
| Martes (1) | -0.084 | 0.039 |
| Miércoles (2) | 0.041 | 0.204 |
| Jueves (3) | -0.011 | -0.051 |
| Viernes (4) | -0.046 | 0.175 |

**Conclusion estacionalidad** En los datos de la serie no se observan picos pronunciados ni comportamientos cíclicos recurrentes que evidencien un patrón estacionalidad.

### c. ATIPICOS:
### Atipicos Price_Equipo1 - Arima

<img width="989" height="290" alt="image" src="https://github.com/user-attachments/assets/7191e439-b6db-4d89-b2c2-08086659375a" />

### Atipicos Price_Equipo2 - Arima
<img width="989" height="290" alt="image" src="https://github.com/user-attachments/assets/a6c679b6-ba0c-436c-98fc-a0752d89aa64" />

### Atipicos Price_Equipo1 - Arimax
<img width="989" height="290" alt="image" src="https://github.com/user-attachments/assets/36bd931a-3c9b-4e9f-be2b-3758e290b5ce" />

### Atipicos Price_Equipo1 - Arimax
<img width="989" height="290" alt="image" src="https://github.com/user-attachments/assets/1634d46f-6cd8-4a8a-83be-262adcc6a1ad" />

**Conclusion Atipicos** 
* Los valores atipicos no se eliminan, ya que son pocos, y pueden ser datos mal registrados.
* En el modelo *Arimax* no se evidencian valores atipicos al usar ese modelo, ya que los valores de los residuos estandarizados permanecen desde lo limites.

## Resultados del análisis de los datos y los modelos (Metricas Modelos Arima y Arimax)

| Serie | Modelo | N Test | MAE | MSE | RMSE | MAPE (%) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Price_Equipo1** | ARIMA  | 261 | 27.43 | 1,195.19 | 34.57 | 5.54 |
| **Price_Equipo1** | ARIMAX  | 261 | 7.88 | 82.71 | 9.09 | 1.63 |
| **Price_Equipo2** | ARIMA  | 261 | 44.68 | 3,053.34 | 55.26 | 4.63 |
| **Price_Equipo2** | ARIMAX  | 261 | 14.54 | 293.61 | 17.13 | 1.48 |

**Conclusiones Metricas**
* Se identifica que el modelo de Arimax, tiene mejores metricas teniendo en cuenta que en este participan los precios de `Price_X`, `Price_Y` y `Price_Z`
* Haber adicionado las variables `Price_X`, `Price_Y` y `Price_Z` redijo drásticamente el error porcentual promedio (`MAPE` de **5.54% a 1.63%** en `Price_Equipo1` y de **4.63% a 1.48%** en `Price_Equipo2`) y disminuye fuertemente `RMSE` y `MSE`, limitando errores grandes.

## Proyección de costos y horizonte de predicción

### === Price_Equipo1 — Resumen mensual (86 días hábiles) ===

| Mes | Dias_Habiles | Pronostico_Prom | Pronostico_Max | IC80_Inf_Prom | IC80_Sup_Prom | IC95_Inf_Prom | IC95_Sup_Prom |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2023-09` | 21 | 452.08 | 453.53 | 410.79 | 498.09 | 390.66 | 524.55 |
| `2023-10` | 22 | 450.70 | 451.08 | 377.59 | 538.13 | 343.87 | 591.16 |
| `2023-11` | 22 | 450.36 | 450.44 | 357.56 | 567.34 | 316.47 | 641.16 |
| `2023-12` | 21 | 450.29 | 450.30 | 342.67 | 591.77 | 296.56 | 683.90 |

### === Price_Equipo2 — Resumen mensual (86 días hábiles) ===

| Mes | Dias_Habiles | Pronostico_Prom | Pronostico_Max | IC80_Inf_Prom | IC80_Sup_Prom | IC95_Inf_Prom | IC95_Sup_Prom |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2023-09` | 21 | 933.31 | 934.45 | 851.31 | 1,024.28 | 811.21 | 1,076.42 |
| `2023-10` | 22 | 931.80 | 932.41 | 786.14 | 1,104.77 | 718.57 | 1,209.12 |
| `2023-11` | 22 | 930.74 | 931.20 | 745.72 | 1,161.87 | 663.22 | 1,306.71 |
| `2023-12` | 21 | 929.85 | 930.26 | 715.29 | 1,208.92 | 622.57 | 1,389.17 |

# Futuros ajustes o mejoras
- Ampliar el analisis a mas proveedores, es decir, incorporar datos historicos de otros proveedores para realizar un comparativo de los precios.
- Incluir los datos de las compras reales. Esto permitira en un futuro tener un valor real del error, y calibrar el modelo.
- Despliegue en la nube. Llevar el pipeline a una arquitectura cloud escalable y automatizada
- Implementar MLops y Monitoreo.
- Automatizar ingestas: Implementar ingestas diarias o deltas semanales sin perder el objetivo diario de los datos. 

---
# 2 ARQUITECTURA CLOUD

<img width="1080" height="360" alt="ARQUITECTURA" src="https://github.com/user-attachments/assets/8c7736de-93ed-4eca-9f7d-64a4443b31db" />
