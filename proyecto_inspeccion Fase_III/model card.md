MODEL CARD
Sistema Inteligente de Inspección 3D para Piezas Casting
Información General
Campo	Valor
Nombre del Modelo	Clasificador de Conformidad para Piezas Casting
Tipo de Modelo	Machine Learning
Algoritmo	Random Forest Classifier
Versión	1.0
Estado	Producción Piloto
Fecha de Liberación	Noviembre 2026
Autor	Pablo Iván Pacheco García
Proyecto	Sistema Inteligente de Inspección 3D para Piezas Casting
Repositorio	Sistema-de-inspeccion-3D-para-piezas-Casting
Industria	Manufactura Automotriz
Área de Aplicación	Calidad e Inspección Industrial
Modelo desarrollado para automatizar la clasificación de piezas de fundición mediante técnicas de Inteligencia Artificial, permitiendo determinar si una pieza cumple o no con los criterios de calidad establecidos. 【1-112489】【2-ee39f8】

Propósito del Modelo
Objetivo
El modelo tiene como objetivo clasificar automáticamente piezas de fundición (casting) como:

PASS
o

FAIL
con base en las características dimensionales y de inspección obtenidas durante el proceso productivo. 【1-112489】

Problema de Negocio que Resuelve
La solución busca reducir:

Variabilidad en procesos de inspección.
Errores humanos.
Tiempo de evaluación.
Riesgo de liberar piezas fuera de especificación.
Costos asociados a retrabajo y scrap.
Asimismo, incrementa:

Trazabilidad.
Estandarización.
Escalabilidad.
Capacidad analítica.
【3-d6890d】【2-ee39f8】

Usuarios Objetivo
El modelo está diseñado para apoyar a:

Ingenieros de Calidad.
Ingenieros de Manufactura.
Ingenieros de Automatización.
Supervisores de Producción.
Especialistas de Mejora Continua.
Personal de Inspección.
Arquitectura de la Solución
Pieza Casting
│
▼
Sensor 3D
(Keyence LJ-S640)
│
▼
Captura de Datos
│
▼
Random Forest
│
▼
FastAPI
│
▼
Streamlit
│
▼
Resultado PASS / FAIL
La inferencia se realiza en tiempo real mediante una API REST implementada con FastAPI y una interfaz gráfica desarrollada en Streamlit. 【1-112489】【2-ee39f8】

Datos de Entrada
Fuente de Datos
Datos obtenidos del sistema de inspección industrial utilizado para evaluar características dimensionales y criterios de calidad de piezas casting. 【2-ee39f8】

Variables de Entrada
Ejemplos:

Dimensiones críticas.
Mediciones de cámaras.
Parámetros geométricos.
Resultados de inspección.
Características de calidad.
Las características exactas dependen del conjunto de datos utilizado durante el entrenamiento.

Salida del Modelo
Clasificación Binaria
PASS
La pieza cumple con los criterios de aceptación establecidos.

FAIL
La pieza presenta desviaciones que requieren revisión, retrabajo o rechazo.

Algoritmo Seleccionado
Random Forest Classifier
Motivos de Selección
Buen desempeño en clasificación.
Robustez frente a ruido.
Capacidad de generalización.
Bajo riesgo de sobreajuste.
Facilidad de mantenimiento.
Interpretabilidad razonable para ambientes industriales.
【1-112489】

Métricas Objetivo
Las metas operativas del proyecto consideran:

Métrica	Objetivo
Accuracy	>95%
Precision	>98%
Recall	>97%
Disponibilidad	99.9%
Latencia	<100 ms
Cobertura de Validación	>90%
【2-ee39f8】

Supuestos Operativos
El modelo asume que:

Los datos de entrada son válidos.
Los sistemas de captura funcionan correctamente.
Los sensores están calibrados.
Los procesos de medición se encuentran bajo control estadístico.
Los criterios de aceptación permanecen vigentes.
Limitaciones Conocidas
Técnicas
Dependencia de la calidad de datos.
Dependencia de la calibración del sistema de medición.
Posibles cambios de comportamiento de proceso a largo plazo.
Operativas
Requiere monitoreo periódico.
Puede necesitar reentrenamiento ante cambios significativos de producto o proceso.
Debe validarse nuevamente ante modificaciones importantes de manufactura.
Riesgos Identificados
Riesgo	Impacto
Data Drift	Medio
Concept Drift	Alto
Datos Incorrectos	Alto
Sensores Descalibrados	Alto
Falsos Negativos	Crítico
Falsos Positivos	Medio
【2-ee39f8】

Evaluación de Fairness
Se consideraron posibles diferencias de desempeño asociadas a:

Línea de producción.
Turno operativo.
Molde utilizado.
Proveedor de materia prima.
Acabado superficial.
Objetivo:

Garantizar un comportamiento consistente e imparcial del modelo dentro de las distintas condiciones de manufactura evaluadas. 【2-ee39f8】

Responsible AI Assessment
La evaluación del modelo se alineó con principios de IA Responsable.

Principio	Aplicación
Fairness	Evaluación de sesgos
Reliability \& Safety	Pruebas y monitoreo
Privacy \& Security	Protección de información
Inclusiveness	Diseño orientado a usuarios industriales
Transparency	Documentación completa
Accountability	Auditoría y seguimiento
【2-ee39f8】

Estrategia de Monitoreo
Monitoreo Operativo
Indicadores monitoreados:

Accuracy.
Precision.
Recall.
Tiempo de inferencia.
Disponibilidad del servicio.
Throughput.
Monitoreo de Datos
Evaluación periódica de:

Calidad de datos.
Datos faltantes.
Distribuciones estadísticas.
Comportamiento anómalo.
Monitoreo de Drift
Data Drift
Cambios en las distribuciones de entrada.

Concept Drift
Cambios en el comportamiento del proceso productivo.

Performance Drift
Reducción en el desempeño del modelo.

【2-ee39f8】

Estrategia de Reentrenamiento
El modelo deberá evaluarse para reentrenamiento cuando ocurra alguna de las siguientes condiciones:

Desempeño
Accuracy < 95%
Precision < 98%
Recall < 97%
Cambios Operativos
Nueva línea de producción.
Nuevo producto.
Modificación del herramental.
Cambio significativo de proceso.
Monitoreo
Data Drift significativo.
Concept Drift identificado.
Versionamiento
Historial de Versiones
v1.0
Primer modelo productivo.
Random Forest.
Integración FastAPI.
Integración Streamlit.
Dockerización.
【1-112489】

Roadmap del Modelo
Próxima Versión (v2.0)
Mejoras Planeadas
GitHub Actions.
MLflow.
Model Registry.
Drift Monitoring.
Explainable AI.
Dashboards en tiempo real.
【2-ee39f8】

Cumplimiento y Gobierno
La evolución futura del modelo considera alineación con:

ISO 9001
ISO 27001
ISO/IEC 42001
NIST AI Risk Management Framework
Principios Microsoft Responsible AI
【2-ee39f8】

Contacto
Pablo Iván Pacheco García

Automation Engineer | Industrial AI | Industry 4.0 | Machine Learning | MLOps | Smart Manufacturing

Proyecto desarrollado como parte del Máster en Inteligencia Artificial con enfoque en automatización industrial, inspección inteligente y transformación digital para manufactura avanzada. 【3-d6890d】【1-112489】【2-ee39f8】

Resumen Ejecutivo
Este modelo representa el componente central de una solución de inspección inteligente para piezas de fundición, diseñada para mejorar la calidad, aumentar la trazabilidad y habilitar estrategias de manufactura inteligente mediante Inteligencia Artificial, MLOps e Infraestructura Escalable.

