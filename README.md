## Por Johan Paez

-------------------------
# Hallazgos del modelo de pronóstico: Price_Equipo1 y Price_Equipo2. 



## 2. Datos y preprocesamiento
- **Cobertura:** 3,530 registros diarios hábiles (`2010-01-04` a `2023-08-31`), frente a 3,564 días hábiles teóricos (34 días faltantes por festivos/sin cotización).

| Serie | Nulos | Nulos (%) | Repetidos | Repetidos (%) | Out Z3 (%) | Out IQR (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Price_X** | 0 | 0.0 | 10 | 0.28 | 0.00 | 0.00 |
| **Price_Y** | 0 | 0.0 | 1,959 | 55.50 | 0.23 | 8.24 |
| **Price_Z** | 0 | 0.0 | 145 | 4.11 | 1.59 | 2.55 |
| **Price_Equipo1** | 0 | 0.0 | 1 | 0.03 | 0.20 | 6.32 |
| **Price_Equipo2** | 0 | 0.0 | 3 | 0.08 | 1.27 | 2.97 |

```text
               Nulos  Nulos_%  Repetidos  Repetidos_%  Out_Z3_%  Out_IQR_%
Serie                                                                     
Price_X            0      0.0         10         0.28      0.00       0.00
Price_Y            0      0.0       1959        55.50      0.23       8.24
Price_Z            0      0.0        145         4.11      1.59       2.55
Price_Equipo1      0      0.0          1         0.03      0.20       6.32
Price_Equipo2      0      0.0          3         0.08      1.27       2.97
```

- 

## 1. Resumen ejecutivo
- **Hallazgo principal:** De acuerdo al enunciado. Se abordaron dos modelos de series de tiempo. El primero modelo un modelo Arima, que no tienen en cuenta las variables exogenas. Y un segundo ejercicio realizado con un modelo Arimax, el cual si contempla las varaibles exogenas.
- **Señal vs. ruido:** [Indica qué insumos (`Price_X`, `Price_Y`, `Price_Z`) mostraron relación útil y cuáles no].
- **Impacto práctico:** Con esto se busca que la empresa tengo herramientas más formales para poder realizar la adquisción de herramientas.
