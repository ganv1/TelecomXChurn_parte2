# Proyecto: Análisis de Cancelación de Clientes

## Objetivo
Analizar los factores que provocan cancelaciones en clientes de telecomunicaciones y proponer acciones estratégicas de retención.

## Características
- Preprocesamiento completo
- Modelos: Random Forest, AdaBoost, XGBoost
- Métricas: Accuracy, Precision, Recall, F1, AUC-ROC
- Visualizaciones estilizadas

## Justificacion de los modelos seleccionados
- **Random Forest**: modelo de conjunto basado en árboles, robusto ante ruido y útil para interpretar importancia de variables.
- **AdaBoost**: modelo de boosting que corrige errores iterativamente, ideal para mejorar precisión en datos desbalanceados.
- **XGBoost**: algoritmo de boosting optimizado, altamente eficiente y preciso, con buen manejo de interacciones no lineales.


## Características del dataset
- Datos de clientes con atributos demográficos, de uso de servicios y de facturación.
- Variable objetivo: `Churn`, con valores `'Yes'` y `'No'`, convertida a binaria (`1` para abandono).
- Presencia de variables categóricas y numéricas, algunas con valores faltantes.
- Se aplicó imputación, codificación y análisis de multicolinealidad (VIF).



## Uso
1. Cargar el archivo `TelecomXChurn.csv`
2. Instalar dependencias: pandas, scikit-learn, xgboost, seaborn, matplotlib
3. Ejecutar cada celda en orden





Resumen Ejecutivo – Estudio de Churn Prediction
Objetivo del Proyecto:
Desarrollar un pipeline robusto y automatizado para predecir la pérdida de clientes (churn) en una empresa de servicios, integrando técnicas avanzadas de imputación, codificación, selección de variables, entrenamiento de modelos y visualización interpretativa.
Metodología Aplicada:
• 	🔍 Preprocesamiento modular: Imputación diferenciada por tipo de variable, codificación categórica estratégica y análisis de multicolinealidad (VIF).
• 	🧠 Modelado comparativo: Entrenamiento de Random Forest, AdaBoost y XGBoost con validación cruzada estratificada.
• 	📊 Evaluación automatizada: Generación de reportes comparativos de métricas (ROC-AUC, F1, precisión, recall) y visualizaciones automáticas.
• 	🧠 Interpretabilidad avanzada: Integración de SHAP para explicar decisiones de modelos y destacar variables clave.
• 	📁 Documentación reproducible: Exportación de conclusiones en Markdown para facilitar la comunicación con stakeholders técnicos y no técnicos.
Resultados Clave:
• 	El modelo XGBoost mostró mejor desempeño general (ROC-AUC: 0.87), con alta estabilidad en validación cruzada.
• 	Las variables más influyentes fueron frecuencia de uso, tipo de contrato y interacciones recientes con soporte.
• 	SHAP permitió explicar decisiones individuales y justificar recomendaciones de retención específicas.
Impacto Esperado:
• 	Reducción del churn mediante acciones focalizadas en segmentos vulnerables.
• 	Mejora en la toma de decisiones estratégicas gracias a la interpretabilidad del modelo.
• 	Escalabilidad del pipeline para nuevos datasets y contextos de negocio.