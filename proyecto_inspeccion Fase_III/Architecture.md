
ARCHITECTURE
Sistema Inteligente de Inspección 3D para Piezas Casting
1. Descripción General
La arquitectura del proyecto fue diseñada para automatizar la inspección de calidad de piezas de fundición (casting) mediante Inteligencia Artificial, integrando sensores industriales, procesamiento de datos, Machine Learning y plataformas escalables de despliegue.

La solución permite capturar información dimensional de piezas, procesarla mediante algoritmos de Machine Learning y emitir automáticamente una clasificación de conformidad (PASS o FAIL) para apoyar los procesos de aseguramiento de calidad. 【1-4030bd】【2-8eab8b】

2. Arquitectura Actual
Diagrama de Alto Nivel
┌──────────────────────┐
│  Pieza Casting       │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Keyence LJ-S640      │
│ Sensor 3D            │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Captura de Datos     │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Random Forest Model  │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ FastAPI REST API     │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Streamlit Dashboard  │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ PASS / FAIL Result   │
└──────────────────────┘
La arquitectura actual permite ejecutar inferencias en tiempo real utilizando una API REST y una interfaz gráfica que simplifica la interacción con operadores e ingenieros de calidad. 【1-4030bd】【2-8eab8b】

3. Componentes de la Solución
Sensor de Inspección
Keyence LJ-S640
Responsable de:

Captura tridimensional.
Obtención de mediciones críticas.
Generación de datos para análisis.
Validación dimensional de las piezas.
Beneficios
Alta precisión.
Captura rápida.
Aplicación industrial.
Integración con sistemas de automatización.
【3-933896】【2-8eab8b】

Procesamiento de Datos
Funciones
Normalización.
Limpieza de registros.
Preparación para inferencia.
Validación de datos de entrada.
Tecnologías
Python
Pandas
NumPy
【1-4030bd】

Motor de Inteligencia Artificial
Modelo
Random Forest Classifier

Objetivo
Determinar automáticamente si una pieza debe ser clasificada como:

PASS
o

FAIL
Justificación de Selección
Robustez.
Buen desempeño.
Bajo riesgo de sobreajuste.
Fácil mantenimiento.
Aplicación industrial comprobada.
【1-4030bd】

API de Inferencia
FastAPI
La API permite:

Enviar datos de inspección.
Ejecutar inferencias.
Devolver resultados.
Integrarse con sistemas externos.
Beneficios
Baja latencia.
Alto desempeño.
Fácil integración.
Escalabilidad.
【1-4030bd】

Interfaz de Usuario
Streamlit
Responsable de:

Visualización de resultados.
Interacción con operadores.
Presentación de clasificaciones.
Validación de datos de entrada.
Beneficios
Interfaz simple.
Desarrollo rápido.
Fácil mantenimiento.
【1-4030bd】

4. Infraestructura de Despliegue
Docker
Toda la aplicación está preparada para ejecución mediante contenedores.

Componentes Contenerizados
FastAPI
Random Forest
Dependencias Python
Configuración
Beneficios
Portabilidad.
Consistencia entre entornos.
Escalabilidad.
Facilidad de despliegue.
【1-4030bd】

5. Arquitectura de Datos
Flujo de Información
Sensor 3D
     │
     ▼
Captura de Medidas
     │
     ▼
Preprocesamiento
     │
     ▼
Modelo AI
     │
     ▼
Resultado
     │
     ▼
Visualización
Entradas
Mediciones dimensionales.
Parámetros geométricos.
Resultados de inspección.
Salidas
PASS
FAIL
Resultado de clasificación
【1-4030bd】【2-8eab8b】

6. Arquitectura MLOps Objetivo
Pipeline de Machine Learning
GitHub Repository
        │
        ▼
GitHub Actions
        │
        ▼
Unit Testing
        │
        ▼
Model Validation
        │
        ▼
Model Registry
        │
        ▼
Docker Build
        │
        ▼
Production Deployment
Objetivos
Automatización.
Reproducibilidad.
Trazabilidad.
Gobierno de modelos.
Escalabilidad.
【2-8eab8b】

7. Arquitectura Cloud Objetivo
La estrategia futura considera migrar la solución hacia Microsoft Azure para habilitar capacidades empresariales.

Arquitectura de Referencia
Manufacturing Plant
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
 ┌──────┼─────────┐
 ▼      ▼         ▼
Azure   Azure     Azure
ML      SQL       Data Lake
        │
        ▼
Power BI
Beneficios
Escalabilidad horizontal.
Alta disponibilidad.
Administración centralizada.
Integración multi-planta.
Almacenamiento histórico.
Analítica avanzada.
【2-8eab8b】

8. Observabilidad y Monitoreo
Monitoreo de Aplicación
Indicadores:

Disponibilidad.
Latencia.
Throughput.
Utilización de recursos.
Monitoreo del Modelo
Indicadores:

Accuracy.
Precision.
Recall.
F1 Score.
Monitoreo de Datos
Indicadores:

Valores faltantes.
Distribuciones.
Outliers.
Calidad de datos.
Drift Monitoring
Data Drift
Cambios en los datos de entrada.

Concept Drift
Cambios en el comportamiento del proceso.

Performance Drift
Degradación del desempeño del modelo.

【2-8eab8b】

9. Seguridad y Gobierno
Controles Implementados
Seguridad
Control de acceso.
Protección de datos.
Gestión de credenciales.
Gobierno
Versionamiento de código.
Control de modelos.
Auditorías técnicas.
Gestión de cambios.
Cumplimiento
ISO 9001
ISO 27001
ISO/IEC 42001
Microsoft Responsible AI
【2-8eab8b】

10. Escalabilidad
Estado Actual
1 Planta
1 Estación
1 Modelo
Estado Objetivo
Múltiples Plantas
Múltiples Líneas
Múltiples Modelos
Integración Corporativa
Capacidades Futuras
Autoescalamiento.
Model Registry.
Retraining Automático.
Detección de Drift.
Dashboards en Tiempo Real.
【2-8eab8b】

11. Decisiones Arquitectónicas Principales
Decisión	Justificación
Random Forest	Robustez y facilidad de implementación
FastAPI	Bajo tiempo de respuesta
Streamlit	Rapidez de desarrollo
Docker	Portabilidad y despliegue
GitHub	Control de versiones
Azure	Escalabilidad empresarial
MLOps	Gobierno y trazabilidad
【1-4030bd】【2-8eab8b】

12. Arquitectura Objetivo Final
La visión de largo plazo es evolucionar esta solución hacia una plataforma de manufactura inteligente capaz de combinar:

✅ Inteligencia Artificial

✅ Analítica Predictiva

✅ MLOps

✅ IA Responsable

✅ Automatización Industrial

✅ Arquitecturas Cloud

✅ Monitoreo Continuo

✅ Industria 4.0

Esta arquitectura permitirá transformar el proceso de inspección en una capacidad estratégica de negocio orientada a calidad predictiva, toma de decisiones basada en datos y escalabilidad corporativa. 【3-933896】【1-4030bd】【2-8eab8b】

Autor: Pablo Iván Pacheco García
Proyecto: Sistema Inteligente de Inspección 3D para Piezas Casting