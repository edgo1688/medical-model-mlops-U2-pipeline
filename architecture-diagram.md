# Diagrama de Arquitectura del Sistema MLOps

## Arquitectura End-to-End del Pipeline (8 Etapas)

Este diagrama representa la **arquitectura técnica detallada** del pipeline MLOps descrito en [`Pipeline MLOps.md`](./Pipeline%20MLOps.md). La arquitectura se organiza en capas que corresponden a las 8 etapas del pipeline.

```
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                   ETAPA 1: DISEÑO DEL SISTEMA Y REQUISITOS                               │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Análisis de Requisitos                                                         │     │
│  │  - Problema: Predicción de enfermedades comunes y huérfanas                     │     │
│  │  - Restricciones: Desbalance de datos, privacidad (HIPAA/GDPR)                  │     │
│  │  - Explicabilidad: Modelos interpretables para personal médico                  │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────┼─────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                ETAPA 2: INGESTA Y GESTIÓN DE DATOS                                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                 │
│  │  EHR/EMR     │  │  Orphanet    │  │  Hospitales  │  │ Estudios     │                 │
│  │  Systems     │  │  Databases   │  │  Registries  │  │ Clínicos     │                 │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘                 │
│         │                 │                 │                 │                          │
│         └─────────────────┴─────────────────┴─────────────────┘                          │
│                                     │                                                     │
└─────────────────────────────────────┼─────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                  ETAPA 2 (CONTINUACIÓN): ALMACENAMIENTO                                   │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  AWS S3 / Azure Blob Storage / GCP Cloud Storage (Data Lake)                    │     │
│  │  - Datos crudos encriptados (AES-256)                                           │     │
│  │  - Versionado de datasets (DVC/MLflow)                                          │     │
│  │  - Políticas de retención y compliance (HIPAA/GDPR)                             │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
│                                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Data Warehouse (Snowflake / BigQuery / Redshift)                               │     │
│  │  - Datos estructurados procesados                                               │     │
│  │  - Esquemas normalizados (FHIR/HL7)                                             │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────┼─────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│           ETAPA 3: PREPROCESAMIENTO Y ANÁLISIS EXPLORATORIO                               │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Apache Spark / Dask / Ray                                                      │     │
│  │  - Limpieza y normalización de datos                                            │     │
│  │  - Imputación de valores faltantes                                              │     │
│  │  - Feature engineering automatizado                                             │     │
│  │  - Balanceo de clases (SMOTE, ADASYN)                                           │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
│                                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Feature Store (Feast / Tecton / AWS Feature Store)                             │     │
│  │  - Registro centralizado de features                                            │     │
│  │  - Versionado de features                                                       │     │
│  │  - Servicio online/offline features                                             │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────┼─────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                 ETAPA 4: ENTRENAMIENTO Y EXPERIMENTACIÓN                                  │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  MLflow / Weights & Biases / Neptune.ai                                         │     │
│  │  - Tracking de experimentos                                                     │     │
│  │  - Registro de hiperparámetros                                                  │     │
│  │  - Comparación de métricas                                                      │     │
│  │  - Versionado de modelos                                                        │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
│                                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Infraestructura de Entrenamiento                                               │     │
│  │  - AWS SageMaker / Azure ML / GCP Vertex AI                                     │     │
│  │  - Kubernetes + Kubeflow para orquestación                                      │     │
│  │  - GPU/TPU clusters para modelos complejos                                      │     │
│  │  - AutoML para optimización de hiperparámetros                                  │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
│                                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Estrategias de Modelado                                                        │     │
│  │  - Transfer Learning (enfermedades huérfanas)                                   │     │
│  │  - Ensemble models (Random Forest, XGBoost, LightGBM)                           │     │
│  │  - Meta-learning (MAML, Prototypical Networks)                                  │     │
│  │  - Interpretabilidad (SHAP, LIME, Integrated Gradients)                         │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────┼─────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                 ETAPA 5: VALIDACIÓN Y EVALUACIÓN DEL MODELO                               │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Estrategia de Validación                                                       │     │
│  │  - División: 70% entrenamiento, 15% validación, 15% prueba                      │     │
│  │  - K-fold cross-validation estratificada                                        │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
│                                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Métricas de Evaluación                                                         │     │
│  │  - AUC-ROC: Capacidad de discriminación                                         │     │
│  │  - Recall: Detección de enfermedades (crítico)                                  │     │
│  │  - F1-Score: Balance precisión-recall                                           │     │
│  │  - Precisión: Evitar falsos positivos                                           │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
│                                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Interpretabilidad                                                              │     │
│  │  - SHAP (SHapley Additive exPlanations)                                         │     │
│  │  - LIME (Local Interpretable Model-agnostic Explanations)                       │     │
│  │  - Análisis de importancia de características                                   │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────┼─────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                ETAPA 6: DESPLIEGUE EN PRODUCCIÓN (CI/CD + IaC)                            │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │                         CI/CD PIPELINE (GitHub Actions)                         │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Continuous Integration                                                         │     │
│  │  ├─ Unit tests (pytest)                                                         │     │
│  │  ├─ Integration tests                                                           │     │
│  │  ├─ Data validation (Great Expectations)                                        │     │
│  │  ├─ Model tests (performance regression)                                        │     │
│  │  └─ Code quality (pylint, black, mypy)                                          │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
│                                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Continuous Deployment                                                          │     │
│  │  ├─ Model registry (MLflow Model Registry)                                      │     │
│  │  ├─ A/B testing framework                                                       │     │
│  │  ├─ Canary deployments                                                          │     │
│  │  ├─ Blue/Green deployments                                                      │     │
│  │  └─ Rollback automático                                                         │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
│                                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Infrastructure as Code (IaC)                                                   │     │
│  │  - Terraform para provisión de recursos cloud                                   │     │
│  │  - Ansible para configuración de servidores                                     │     │
│  │  - Docker para containerización                                                 │     │
│  │  - Kubernetes manifests (Helm charts)                                           │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────┼─────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│            ETAPA 6 (CONTINUACIÓN): DESPLIEGUE DUAL (LOCAL Y CLOUD)                        │
│  ┌───────────────────────────────┐  ┌──────────────────────────────────────────────┐     │
│  │   OPCIÓN 1: CLOUD DEPLOYMENT  │  │   OPCIÓN 2: LOCAL DEPLOYMENT                 │     │
│  │                               │  │                                              │     │
│  │  ┌────────────────────────┐   │  │  ┌────────────────────────┐                 │     │
│  │  │ Microservicios API     │   │  │  │ Docker Container       │                 │     │
│  │  │ - FastAPI/Flask        │   │  │  │ - Modelo empaquetado   │                 │     │
│  │  │ - REST/gRPC endpoints  │   │  │  │ - CLI interface        │                 │     │
│  │  └────────────────────────┘   │  │  │ - Minimal dependencies │                 │     │
│  │                               │  │  └────────────────────────┘                 │     │
│  │  ┌────────────────────────┐   │  │                                              │     │
│  │  │ Serverless Functions   │   │  │  ┌────────────────────────┐                 │     │
│  │  │ - AWS Lambda           │   │  │  │ Streamlit/Gradio UI    │                 │     │
│  │  │ - Azure Functions      │   │  │  │ - Interface médica     │                 │     │
│  │  │ - GCP Cloud Functions  │   │  │  │ - Explicabilidad       │                 │     │
│  │  └────────────────────────┘   │  │  └────────────────────────┘                 │     │
│  │                               │  │                                              │     │
│  │  ┌────────────────────────┐   │  │  Requisitos:                                 │     │
│  │  │ Load Balancer          │   │  │  - CPU: 2+ cores                             │     │
│  │  │ - Auto-scaling         │   │  │  - RAM: 4GB+                                 │     │
│  │  │ - Health checks        │   │  │  - Storage: 10GB+                            │     │
│  │  └────────────────────────┘   │  │                                              │     │
│  └───────────────────────────────┘  └──────────────────────────────────────────────┘     │
│                                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  API Gateway / Service Mesh                                                     │     │
│  │  - Autenticación (OAuth 2.0, JWT)                                               │     │
│  │  - Rate limiting                                                                │     │
│  │  - Request validation                                                           │     │
│  │  - HTTPS/TLS encryption                                                         │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────┼─────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                   ETAPA 7: MONITOREO CONTINUO Y ALERTAS                                   │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Model Performance Monitoring                                                   │     │
│  │  - Evidently AI / Whylabs / Fiddler                                             │     │
│  │  - Métricas: Accuracy, AUC-ROC, F1, Precision, Recall                           │     │
│  │  - Detección de data drift (KS test, PSI)                                       │     │
│  │  - Detección de concept drift                                                   │     │
│  │  - Alertas automáticas                                                          │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
│                                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Infrastructure Monitoring                                                      │     │
│  │  - Prometheus + Grafana                                                         │     │
│  │  - CloudWatch / Azure Monitor / Stackdriver                                     │     │
│  │  - Métricas: Latencia, throughput, CPU, memoria                                 │     │
│  │  - Logs centralizados (ELK Stack / Splunk)                                      │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
│                                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Business Metrics Dashboard                                                     │     │
│  │  - Predicciones por día/semana/mes                                              │     │
│  │  - Distribución de enfermedades detectadas                                      │     │
│  │  - Tasa de confianza promedio                                                   │     │
│  │  - Feedback médico agregado                                                     │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────┼─────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                ETAPA 8: RETROALIMENTACIÓN Y REENTRENAMIENTO                               │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Feedback Loop                                                                  │     │
│  │  - Recolección de diagnósticos confirmados                                      │     │
│  │  - Anotación de casos ambiguos                                                  │     │
│  │  - Active learning para casos inciertos                                         │     │
│  │  - Human-in-the-loop validation                                                 │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
│                                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐     │
│  │  Automated Retraining Pipeline                                                  │     │
│  │  - Trigger: Performance degradation > threshold                                 │     │
│  │  - Trigger: Data drift detected                                                 │     │
│  │  - Trigger: Scheduled (monthly/quarterly)                                       │     │
│  │  - Trigger: New data volume threshold                                           │     │
│  │  - Validación A/B antes de deployment                                           │     │
│  └─────────────────────────────────────────────────────────────────────────────────┘     │
└──────────────────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                                USUARIOS FINALES                                           │
│  ┌──────────────┐       ┌──────────────┐       ┌──────────────┐                          │
│  │   Médicos    │       │ Data Science │       │     DevOps   │                          │
│  │   Clínicos   │◄─────►│     Team     │◄─────►│     Team     │                          │
│  └──────────────┘       └──────────────┘       └──────────────┘                          │
│                                                                                           │
│  Interfaces:                                                                              │
│  - Web UI (navegador)                                                                     │
│  - Mobile app (iOS/Android)                                                               │
│  - CLI (terminal)                                                                         │
│  - API calls (integración sistemas hospitalarios)                                         │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

## Flujos de Datos Principales

### 1. Flujo de Entrenamiento (Offline)
```
Datos → Ingesta → Procesamiento → Feature Store → Entrenamiento → 
Validación → Registro → Aprobación → Deployment
```

### 2. Flujo de Inferencia (Online)
```
Request → API Gateway → Load Balancer → Servicio de Predicción → 
Feature Store → Modelo → Post-procesamiento → Response → Logging
```

### 3. Flujo de Monitoreo
```
Predicciones → Métricas → Detección de Drift → Alertas → 
Análisis → Decisión de Reentrenamiento
```

### 4. Flujo de Retroalimentación
```
Diagnóstico Confirmado → Etiquetado → Data Lake → 
Pipeline de Reentrenamiento → Nuevo Modelo → Validación → Deployment
```
