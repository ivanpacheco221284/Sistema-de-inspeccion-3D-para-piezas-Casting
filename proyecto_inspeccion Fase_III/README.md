🚀 Sistema Inteligente de Inspección 3D para Piezas Casting
Aplicación de Inteligencia Artificial, Automatización Industrial y MLOps para Manufactura Inteligente

https://img.shields.io/badge/Python-3.10-blue https://img.shields.io/badge/FastAPI-REST_API-green https://img.shields.io/badge/Streamlit-Frontend-red https://img.shields.io/badge/Docker-Containerized-blue https://img.shields.io/badge/Machine_Learning-Random_Forest-orange https://img.shields.io/badge/Azure-Cloud_Scalable-0078D4

📋 Descripción General

Este proyecto implementa una solución inteligente para la inspección automática de piezas de fundición (Casting) mediante tecnologías de Inteligencia Artificial, Machine Learning, Automatización Industrial y Arquitecturas Cloud Escalables.

La solución fue desarrollada como parte de una estrategia de transformación digital orientada a la Industria 4.0, permitiendo automatizar la clasificación de piezas conformes y no conformes (PASS / FAIL), mejorar la trazabilidad de los procesos de calidad y establecer una base tecnológica para futuras iniciativas de Manufactura Inteligente.

🎯 Problema de Negocio

En los procesos tradicionales de inspección de piezas casting existen diversos desafíos:

Dependencia de sistemas locales.
Limitada escalabilidad.
Escasa visibilidad histórica de los datos.
Dificultad para implementar inteligencia artificial.
Riesgo de errores de inspección.
Costos asociados a retrabajos y desperdicio de material.

La necesidad de incrementar la calidad, trazabilidad y capacidad analítica motivó el desarrollo de esta solución basada en IA.

💡 Solución Propuesta

El proyecto integra:

✅ Sensorización industrial 3D

✅ Machine Learning para clasificación automática

✅ API REST para inferencia en tiempo real

✅ Interfaz de usuario para operación industrial

✅ Contenerización mediante Docker

✅ Control de versiones con GitHub

✅ Estrategia de escalabilidad hacia Microsoft Azure

✅ Fundamentos de MLOps e IA Responsable

🏭 Arquitectura de la Solución
Arquitectura Implementada
Plain Text
Pieza Casting
│
▼
Sensor 3D
(Keyence LJ-S640)
│
▼
Procesamiento de Datos
│
▼
Modelo AI
(Random Forest)
│
▼
FastAPI
│
▼
Streamlit
│
▼
Clasificación
PASS / FAIL

La arquitectura permite realizar inferencias automáticas sobre características de calidad previamente definidas para determinar la conformidad de una pieza industrial.

☁️ Arquitectura Empresarial Objetivo

La visión de crecimiento contempla la evolución hacia una solución Cloud Native basada en Microsoft Azure.

Plain Text
Factory Floor
│
▼
Azure IoT Edge
│
▼
Azure IoT Hub
│
▼
Azure Event Hub
│
▼
Azure Kubernetes Service
│
┌────┼────────┐
▼ ▼ ▼
ML SQL Data Lake
│
▼
Power BI

Esta arquitectura permitirá:

Escalabilidad multi-planta.
Centralización de información.
Monitoreo corporativo.
Administración de modelos de IA.
Analítica avanzada.
Optimización de costos operativos.

🧠 Modelo de Inteligencia Artificial
Algoritmo

Random Forest Classifier

El modelo fue seleccionado por:

Robustez ante ruido.
Buen desempeño en clasificación.
Facilidad de interpretación.
Capacidad de generalización.
Aplicabilidad en procesos industriales.
Objetivo del Modelo

Clasificar automáticamente una pieza como:

Plain Text
PASS
o
FAIL

según las características evaluadas por el sistema de inspección.

🛠️ Tecnologías Utilizadas
Categoría	Tecnología
Lenguaje	Python
Machine Learning	Scikit-Learn
Modelo	Random Forest
Backend	FastAPI
Frontend	Streamlit
Contenedores	Docker
Repositorio	GitHub
Desarrollo	Google Colab
Cloud	Microsoft Azure
MLOps	GitOps + Docker
Visualización	Power BI (Roadmap)

📁 Estructura del Proyecto
Plain Text
Sistema-de-inspeccion-3D-para-piezas-Casting
│
├── app.py
├── main.py
├── modelo_random_forest.pkl
├── Dockerfile
├── requirements.txt
├── README.md
│
├── docs/
│ ├── Business_Case.pdf
│ ├── Documento_Tecnico_Operacion.pdf
│ ├── Portfolio_Tecnico_Estrategico.pdf
│
├── images/
│ ├── arquitectura_actual.png
│ ├── arquitectura_futura.png
│ ├── streamlit_app.png
│ ├── docker_deployment.png
│
├── governance/
│ ├── fairness_analysis.md
│ ├── ai_governance.md
│ └── risk_assessment.md
│
└── mlops/
├── version_history.md
├── model_registry.md
└── monitoring_strategy.md

🚀 Ejecución Local
1. Clonar el repositorio
Shell
git clone https://github.com/ivanpacheco221284-coder/Sistema-de-inspeccion-3D-para-piezas-Casting.git
Shell
cd Sistema-de-inspeccion-3D-para-piezas-Casting
2. Instalar dependencias
Shell
pip install -r requirements.txt
3. Ejecutar FastAPI
Shell
uvicorn main:app --reload

La API quedará disponible en:

Plain Text
http://localhost:8000

4. Ejecutar Streamlit
Shell
streamlit run app.py

La aplicación será accesible desde:

Plain Text
http://localhost:8501

🐳 Despliegue con Docker
Construcción de Imagen
Shell
docker build -t sistema-inspeccion:latest .
Ejecución de Contenedor
Shell
docker run -d -p 8000:8000 sistema-inspeccion:latest

La API estará disponible en:

Plain Text
http://localhost:8000

🔄 Estrategia MLOps

La solución incorpora conceptos de MLOps para asegurar gobernanza, reproducibilidad y escalabilidad.

Pipeline Propuesto
Plain Text
GitHub
│
▼
Code Review
│
▼
Testing
│
▼
Model Training
│
▼
Model Registry
│
▼
Docker Build
│
▼
Deployment
 
Componentes Considerados
GitHub Actions
MLflow (Roadmap)
Docker
Azure Machine Learning
Azure Kubernetes Service
Monitoreo de Modelos

📊 Métricas de Desempeño
Indicadores Operativos
Indicador	Objetivo
Accuracy	>95%
Precision	>98%
Recall	>97%
Disponibilidad	99.9%
Latencia	<100 ms
Escalabilidad	Multi-planta

Estos objetivos fueron definidos considerando los requerimientos de manufactura industrial y escalabilidad empresarial.

⚖️ Responsible AI

La solución fue evaluada utilizando principios de Inteligencia Artificial Responsable.

Principios Aplicados
Fairness
Reliability & Safety
Privacy & Security
Inclusiveness
Transparency
Accountability

🔍 Evaluación de Fairness y Sesgos

Se analizaron posibles sesgos asociados a:

Línea de producción.
Turno operativo.
Molde utilizado.
Proveedor.
Acabado superficial.

Objetivo:

Garantizar un comportamiento consistente del modelo independientemente de las condiciones operativas del proceso.

📈 Valor de Negocio
Beneficios Operativos
Automatización de decisiones de calidad.
Disminución de variabilidad.
Incremento de velocidad de inspección.
Mejor trazabilidad.
Beneficios Estratégicos
Industria 4.0.
Transformación digital.
Manufactura inteligente.
Calidad predictiva.
Beneficios Financieros
Reducción de costos de inspección.
Reducción de desperdicio.
Escalabilidad tecnológica.
Optimización de recursos.

📚 Documentación Disponible

Este repositorio incluye documentación generada durante las distintas fases del proyecto:

Business Case.
Documento Técnico de Operación.
Portfolio Técnico-Estratégico.
Presentación Ejecutiva.
Evaluación de Fairness.
Estrategia de Escalabilidad.
Gobierno de IA.
MLOps Roadmap.

🗺️ Roadmap
Versión 1.0

✅ Modelo Random Forest

✅ FastAPI

✅ Streamlit

✅ Docker

✅ GitHub

Versión 2.0

✅ Fairness Assessment

✅ Responsible AI

✅ Arquitectura Azure

✅ FinOps Optimization

✅ Auditoría del Modelo

Versión 3.0

🔄 GitHub Actions

🔄 MLflow

🔄 Azure Machine Learning

🔄 AKS Deployment

🔄 Drift Monitoring

🔄 Model Registry

🔄 Real-Time Dashboards

🔄 Predictive Quality Analytics

👨‍💻 Autor

Pablo Iván Pacheco García

Automation Engineer | Manufacturing Automation | Industrial AI | Industry 4.0 | Machine Learning | MLOps

Proyecto desarrollado como parte del Máster en Inteligencia Artificial, aplicando tecnologías de Inteligencia Artificial, Arquitecturas Cloud, MLOps y Automatización Industrial para resolver desafíos reales de manufactura avanzada.

📄 Licencia

Este proyecto tiene fines académicos, demostrativos y de investigación aplicada en manufactura inteligente.

⭐ Resultado Final

Este proyecto no representa únicamente un modelo de Machine Learning, sino una propuesta integral de Transformación Digital para Inspección Inteligente de Calidad, alineada con los principios de Industria 4.0, IA Responsable, MLOps y Arquitecturas Escalables Empresariales.
