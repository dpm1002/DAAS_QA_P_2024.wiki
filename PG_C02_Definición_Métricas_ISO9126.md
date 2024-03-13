
| Nombre medida 1      | Tiempo de Respuesta						  |
|----------------------|--------------------------|
| Propósito            | ¿Cuánto tiempo tarda el sistema en responder a una entrada específica?                         |
| Método de aplicación | Test de rendimiento.                         |
| Medición fórmula     | X = T_respuesta                         |
| Interpretación       | 0 <= X, cuanto menor sea X, mejor.                         |
| Tipo escala          | Ratio.                         |
| Tipo medida          | T_respuesta = Time.                         |
| Fuente de medición   | Herramientas de medición de rendimiento.                         |



| Nombre medida 2      | Exactitud de Cálculo						  |
|----------------------|--------------------------|
| Propósito            | ¿Los cálculos del sistema proporcionan los resultados correctos?                         |
| Método de aplicación | Prueba de precisión de cálculo.                         |
| Medición fórmula     | X = N_errores/N_pruebas                         |
| Interpretación       | 0 <= X, cuanto menor sea X, mejor.                         |
| Tipo escala          | Intervalo.                         |
| Tipo medida          | N_errores, N_pruebas = Count.                         |
| Fuente de medición   | Informe de pruebas de precisión.                         |


| Nombre medida 3      | Facilidad de Comprensión						  |
|----------------------|--------------------------|
| Propósito            | ¿Los cálculos del sistema proporcionan los resultados correctos?                         |
| Método de aplicación | Prueba de precisión de cálculo.                         |
| Medición fórmula     | X = N_errores/N_pruebas                         |
| Interpretación       | 0 <= X, cuanto menor sea X, mejor.                         |
| Tipo escala          | Intervalo.                         |
| Tipo medida          | N_errores, N_pruebas = Count.                         |
| Fuente de medición   | Informe de pruebas de precisión.                         |


| Nombre medida 4      | Frecuencia de Fallas						  |
|----------------------|--------------------------|
| Propósito            | ¿Con qué frecuencia falla el sistema?                         |
| Método de aplicación | Prueba de estabilidad.                         |
| Medición fórmula     | X = N_fallas/T_operación                         |
| Interpretación       | 0 <= X, cuanto menor sea X, mejor.                         |
| Tipo escala          | Intervalo.                         |
| Tipo medida          | N_fallas= Count T_operación=Time                         |
| Fuente de medición   | Registro de fallas del sistema.                         |


| Nombre medida 5      | Esfuerzo de Modificación						  |
|----------------------|--------------------------|
| Propósito            | ¿Cuánto esfuerzo se requiere para modificar el sistema?                         |
| Método de aplicación | Análisis de código y seguimiento de cambios.                         |
| Medición fórmula     | X = T_modificación/N_cambios                         |
| Interpretación       | 0 <= X, cuanto menor sea X, mejor.                         |
| Tipo escala          | Ratio.                         |
| Tipo medida          | T_modificación = Time N_cambios=Count                         |
| Fuente de medición   | Sistema de control de versiones.                         |


| Nombre medida 6      | Capacidad de Adaptación						  |
|----------------------|--------------------------|
| Propósito            | ¿Qué tan fácil es adaptar el software a diferentes entornos?                         |
| Método de aplicación | Pruebas en múltiples entornos.                         |
| Medición fórmula     | X = N_entornos_adaptados/N_entornos_totales                         |
| Interpretación       | 0 <= X <= 1, cuanto mayor sea X, mejor.                         |
| Tipo escala          | Ratio.                         |
| Tipo medida          | N_entornos_adaptados, N_entornos_totales = Count                         |
| Fuente de medición   | Informe de pruebas de adaptabilidad.                         |

| Nombre medida 7     | Nivel de Confidencialidad 						  |
|----------------------|--------------------------|
| Propósito            | ¿Cuánto protege el sistema la información sensible?                          |
| Método de aplicación | Pruebas de seguridad y auditorías.                          |
| Medición fórmula     | X = N_incidentes_confidenciales/N_pruebas_seguridad                          |
| Interpretación       | 0 <= X, cuanto menor sea X, mejor.                          |
| Tipo escala          | Intervalo.                          |
| Tipo medida          | N_incidentes_confidenciales, N_pruebas_seguridad = Count.                          |
| Fuente de medición   | Informes de auditoría de seguridad.                         |