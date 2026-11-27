MLOPS_STRATEGY
Sistema Inteligente de Inspección 3D para Piezas Casting
1. Propósito
Este documento define la estrategia de MLOps (Machine Learning Operations) para el proyecto Sistema Inteligente de Inspección 3D para Piezas Casting, con el objetivo de garantizar que el ciclo de vida del modelo de Inteligencia Artificial sea trazable, reproducible, escalable y gobernado de acuerdo con las mejores prácticas de la industria. 【1-497c17】【2-b4df8e】

La estrategia propuesta busca evolucionar el proyecto desde una solución funcional de Machine Learning hacia una plataforma empresarial alineada con los principios de:

MLOps
GitOps
DevOps
Responsible AI
Industria 4.0
Smart Manufacturing
【2-b4df8e】

2. Objetivos de la Estrategia MLOps
Objetivos Técnicos
Garantizar reproducibilidad de modelos.
Automatizar entrenamiento y despliegue.
Gestionar versiones de modelos.
Monitorear desempeño en producción.
Detectar degradación del modelo.
Reducir riesgos operativos.
Objetivos de Negocio
Mejorar la calidad del proceso de inspección.
Mantener la trazabilidad de decisiones.
Escalar la solución a múltiples líneas y plantas.
Reducir tiempos de implementación.
Asegurar disponibilidad y continuidad operativa.
【3-93ef7b】【2-b4df8e】

3. Estado Actual del Proyecto
Actualmente el proyecto cuenta con una arquitectura funcional que integra:

Machine Learning
Random Forest Classifier
Backend
FastAPI
Frontend
Streamlit
Infraestructura
Docker
Gestión de Código
GitHub
Desarrollo
Google Colab
【1-497c17】

4. Arquitectura MLOps Objetivo
Pipeline Completo
GitHub Repository
         │
         ▼
GitHub Actions
         │
         ▼
Code Validation
         │
         ▼
Data Validation
         │
         ▼
Model Training
         │
         ▼
Model Evaluation
         │
         ▼
Model Registry
         │
         ▼
Docker Build
         │
         ▼
Testing
         │
         ▼
Production Deployment
         │
         ▼
Monitoring
         │
         ▼
Retraining
Esta arquitectura permite administrar el ciclo de vida completo del modelo de IA desde el desarrollo hasta la operación en producción. 【2-b4df8e】

5. GitOps Strategy
Repositorio Principal
GitHub es el punto central de control del proyecto. 【1-497c17】

Estrategia de Branches
main
 │
 ├── develop
 │
 ├── feature/model-updates
 │
 ├── feature/api-improvements
 │
 └── hotfix
main
Código estable y validado.

develop
Integración de nuevas funcionalidades.

feature
Desarrollo de mejoras específicas.

hotfix
Correcciones urgentes.

Control de Cambios
Todo cambio deberá incluir:

Pull Request.
Revisión técnica.
Evidencia de pruebas.
Actualización de documentación.
6. Gestión de Datos
Data Management
El éxito del modelo depende directamente de la calidad de datos.

Estrategia
Data Collection
      │
      ▼
Validation
      │
      ▼
Cleaning
      │
      ▼
Feature Processing
      │
      ▼
Training Dataset
Validaciones Implementadas
Calidad de Datos
Valores faltantes.
Rangos permitidos.
Tipos de datos.
Duplicados.
Reglas de Negocio
Validación dimensional.
Consistencia de registros.
Integridad del dataset.
7. Entrenamiento del Modelo
Algoritmo Actual
Random Forest
Motivos:

Robustez.
Interpretabilidad.
Desempeño estable.
Facilidad de mantenimiento.
【1-497c17】

Flujo de Entrenamiento
Training Dataset
        │
        ▼
Feature Engineering
        │
        ▼
Model Training
        │
        ▼
Validation
        │
        ▼
Performance Evaluation
Métricas de Aceptación
Métrica	Objetivo
Accuracy	>95%
Precision	>98%
Recall	>97%
F1 Score	>95%
【2-b4df8e】

8. Model Registry
Objetivo
Mantener trazabilidad completa de los modelos utilizados en producción.

Información Registrada
Versión.
Fecha de entrenamiento.
Dataset utilizado.
Métricas obtenidas.
Responsable.
Estado.
Ejemplo
Versión	Estado
v1.0	Producción
v1.1	Validación
v2.0	Planeada
9. CI/CD Pipeline
Herramienta Objetivo
GitHub Actions
Automatizar:

Pruebas unitarias.
Validación de datos.
Construcción Docker.
Publicación de artefactos.
Despliegues.
Flujo CI/CD
Push
 │
 ▼
GitHub Actions
 │
 ├── Linter
 ├── Tests
 ├── Validation
 ├── Docker Build
 └── Deploy
Beneficios
Menor tiempo de despliegue.
Mayor calidad.
Menor riesgo operativo.
10. Deployment Strategy
Estado Actual
Docker
docker build -t sistema-inspeccion .
docker run -p 8000:8000 sistema-inspeccion
【1-497c17】

Estado Futuro
Azure Kubernetes Service (AKS)
Ventajas:

Escalabilidad horizontal.
Alta disponibilidad.
Balanceo de carga.
Recuperación automática.
【2-b4df8e】

11. Estrategia de Monitoreo
Monitoreo Operativo
KPIs
Indicador	Meta
Disponibilidad	99.9%
Latencia	<100 ms
Throughput	>1000 inferencias/hora
【2-b4df8e】

Monitoreo del Modelo
Métricas
Accuracy.
Precision.
Recall.
F1 Score.
Monitoreo de Datos
Indicadores
Datos faltantes.
Distribuciones.
Outliers.
Calidad general.
12. Detección de Drift
Data Drift
¿Qué se monitorea?
Cambios en:

Distribución de entradas.
Comportamiento estadístico.
Variables críticas.
Herramientas Objetivo
Azure ML Monitoring.
MLflow.
Evidently AI.
Concept Drift
¿Qué se monitorea?
Accuracy.
Recall.
Precision.
Diferencias entre entrenamiento y producción.
Performance Drift
¿Qué se monitorea?
Latencia.
Tiempo de inferencia.
Consumo de recursos.
【2-b4df8e】

13. Estrategia de Retraining
Cuándo Reentrenar
Por Desempeño
Accuracy <95%
Precision <98%
Recall <97%
Por Negocio
Nueva pieza.
Nuevo producto.
Cambio de proceso.
Cambio de herramental.
Por Drift
Data Drift significativo.
Concept Drift identificado.
Frecuencia Recomendada
Actividad	Frecuencia
Revisión de métricas	Semanal
Monitoreo de drift	Semanal
Auditoría técnica	Mensual
Evaluación de fairness	Trimestral
Retraining	Trimestral o según necesidad
14. Responsible MLOps
La estrategia MLOps se complementa con controles de IA Responsable.

Componentes Integrados
Fairness Monitoring.
Governance.
Accountability.
Auditability.
Explainability.
Traceability.
【2-b4df8e】

15. Roadmap MLOps
Fase 1
✅ GitHub

✅ Docker

✅ FastAPI

✅ Streamlit

✅ Versionamiento

【1-497c17】

Fase 2
🔄 GitHub Actions

🔄 Model Registry

🔄 CI/CD

🔄 Automated Testing

Fase 3
🔄 MLflow

🔄 Drift Monitoring

🔄 Retraining Automation

🔄 Azure ML

Fase 4
🔄 AKS Deployment

🔄 Enterprise Monitoring

🔄 Multi-Plant Deployment

🔄 Corporate AI Governance

【2-b4df8e】

16. Visión Final
La visión de largo plazo consiste en transformar este proyecto en una plataforma corporativa de Inteligencia Artificial Industrial capaz de operar bajo una estrategia completa de MLOps, permitiendo:

✅ Modelos trazables

✅ Despliegues automatizados

✅ Monitoreo continuo

✅ Detección de drift

✅ Reentrenamiento controlado

✅ Gobierno corporativo de IA

✅ Escalabilidad multi-planta

✅ Manufactura Inteligente basada en datos

Esta estrategia permitirá que la solución evolucione desde una implementación local hacia una plataforma empresarial alineada con los principios de Industria 4.0 y transformación digital para manufactura avanzada. 【3-93ef7b】【1-497c17】【2-b4df8e】

Autor: Pablo Iván Pacheco García
Documento: MLOps Strategy v1.0
Proyecto: Sistema Inteligente de Inspección 3D para Piezas Casting