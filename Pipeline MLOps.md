# 🧠 Pipeline MLOps para Predicción de Enfermedades (Comunes y Huérfanas)

## 📋 Introducción

Este documento describe un **pipeline MLOps end-to-end** (de extremo a extremo) para construir, desplegar y mantener un sistema de predicción de enfermedades médicas. El sistema está diseñado para:

- **Enfermedades comunes**: aquellas con abundantes datos disponibles (diabetes, hipertensión, etc.).
- **Enfermedades huérfanas/raras**: aquellas con datos muy escasos, pero críticas para diagnóstico temprano.

El pipeline integra **principios de MLOps** (Machine Learning Operations) para garantizar que el modelo sea reproducible, escalable, monitoreado y actualizable en el tiempo.

### ¿Qué es MLOps?

**MLOps** combina las mejores prácticas de desarrollo de software (DevOps) con la gestión de modelos de Machine Learning. Su objetivo es automatizar y estandarizar cada etapa del ciclo de vida del modelo, desde la experimentación hasta la producción.

---

## 🧭 Diagrama General del Pipeline

```
┌─────────────────────────────────────────────────────────┐
│          1. Diseño del Sistema y Requisitos             │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│              2. Ingesta y Gestión de Datos               │
│   (Data Lakes, Versionado de Datos, Seguridad)           │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│      3. Preprocesamiento y Análisis Exploratorio         │
│      (Limpieza, Feature Engineering, Balanceo)           │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│           4. Entrenamiento y Experimentación             │
│   (MLflow, Kubeflow, Rastreo de Experimentos)            │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│           5. Validación y Evaluación del Modelo          │
│         (Métricas, Interpretabilidad, Testing)           │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│       6. Despliegue en Producción (Dual: Local/Cloud)    │
│  (CI/CD, IaC, Microservicios, Serverless, Contenedores)  │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│         7. Monitoreo Continuo y Alertas                  │
│      (Prometheus, Grafana, Data Drift Detection)         │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│       8. Retroalimentación y Reentrenamiento             │
│         (CI/CD para Modelos, Versionado, A/B Testing)    │
└─────────────────────────────────────────────────────────┘
```

> 📊 **Para ver el diagrama de arquitectura técnica detallado** con todas las capas, tecnologías específicas y flujos de datos, consulta: [**Diagrama de Arquitectura Completo**](./architecture-diagram.md)

---

## 🔹 1. Diseño del Sistema y Requisitos

### Objetivo

Definir **qué problema se va a resolver**, **cómo se medirá el éxito** y **qué restricciones existen**.

### Supuestos Clave

- El modelo predice enfermedades a partir de **síntomas, historial clínico y resultados de laboratorio**.
- Habrá **desbalance de datos**: muchas muestras de enfermedades comunes, muy pocas de enfermedades huérfanas.
- Se debe cumplir con **normativas de privacidad** (HIPAA, GDPR) y garantizar **explicabilidad** (los médicos deben entender las predicciones).

### Implicaciones

- Se requieren **estrategias especiales para clases minoritarias** (enfermedades raras).
- La **seguridad y privacidad** deben estar integradas desde el diseño (anonimización, cifrado).
- El modelo debe ser **interpretable** (no solo preciso), usando herramientas como SHAP o LIME.

### Tipos de Datos

- **Estructurados**: edad, género, presión arterial, niveles de glucosa, etc.
- **No estructurados**: notas médicas, imágenes médicas (radiografías, resonancias).
- **Datos faltantes**: comunes en enfermedades raras debido a la escasez de registros.

---

## 🔹 2. Ingesta y Gestión de Datos

### Objetivo

Recolectar, estandarizar y almacenar los datos de forma **segura, centralizada y versionada**.

### Fuentes de Datos

- **Historias clínicas electrónicas (EHRs)**: sistemas hospitalarios.
- **Bases de datos públicas**: Orphanet (enfermedades raras), NIH, WHO, registros de estudios clínicos.
- **Datos institucionales**: registros hospitalarios y de laboratorio.

### Tecnologías Utilizadas

- **Data Lakes** (AWS S3, Azure Data Lake, Google Cloud Storage): almacenan grandes volúmenes de datos sin procesar.
- **Data Warehouses** (BigQuery, Snowflake, Redshift): datos estructurados y listos para análisis.
- **Versionado de datos** (DVC - Data Version Control): rastrea cambios en datasets como si fueran código.

### Justificación

Los Data Lakes permiten almacenar datos médicos heterogéneos (texto, imágenes, tablas) sin forzar un formato rígido, mientras que el versionado con DVC garantiza reproducibilidad y trazabilidad.

### Procesos Clave

1. **Extracción** de datos de múltiples fuentes.
2. **Estandarización** de formatos (CSV, JSON, HL7 FHIR para datos médicos).
3. **Anonimización** y **cifrado** de información sensible.
4. **Almacenamiento centralizado** con control de acceso.

### Implicaciones

- Cumplimiento con regulaciones de privacidad (HIPAA, GDPR).
- Facilita el acceso a datos de calidad para entrenar modelos.
- Permite auditorías y revisiones de datos históricos.

---

## 🔹 3. Preprocesamiento y Análisis Exploratorio

### Objetivo

Transformar los datos crudos en un **dataset limpio, balanceado y listo para modelar**.

### Actividades Principales

1. **Limpieza de datos**:
   - Eliminar duplicados.
   - Manejar valores faltantes (imputación o eliminación).
   - Detectar y corregir outliers (valores atípicos).

2. **Ingeniería de características (Feature Engineering)**:
   - Crear nuevas variables a partir de datos existentes (ej. índice de masa corporal = peso/altura²).
   - Codificar variables categóricas (género, tipo de sangre).
   - Generar embeddings de texto para notas médicas.

3. **Balanceo de clases**:
   - **Oversampling** (SMOTE): genera muestras sintéticas de clases minoritarias.
   - **Few-shot learning**: entrena con pocos ejemplos de enfermedades raras.
   - **Transfer learning**: reutiliza conocimiento de enfermedades comunes.

### Justificación

El desbalance de datos es crítico en medicina: las enfermedades raras tienen muy pocos casos. Sin estrategias de balanceo, el modelo ignoraría estas clases y solo prediciría enfermedades comunes.

### Implicaciones

- Un dataset bien preparado mejora significativamente la precisión del modelo.
- El análisis exploratorio ayuda a identificar patrones ocultos (ej. síntomas compartidos entre enfermedades).

---

## 🔹 4. Entrenamiento y Experimentación

### Objetivo

Desarrollar y comparar **múltiples modelos de Machine Learning** para seleccionar el mejor.

### Modelos Posibles

- **Modelos clásicos**: Random Forest, XGBoost, LightGBM (buenos con datos tabulares).
- **Redes neuronales**: para datos complejos (imágenes médicas, texto clínico).
- **Modelos híbridos**: combinan datos tabulares y texto/imágenes.
- **Meta-learning**: aprende a aprender de pocos ejemplos (útil para enfermedades raras).

### Tecnologías de MLOps

- **MLflow**: rastrea experimentos (parámetros, métricas, modelos).
- **Kubeflow**: ejecuta pipelines de entrenamiento en Kubernetes.
- **Weights & Biases**: alternativa a MLflow para tracking de experimentos.

### Justificación

El rastreo de experimentos evita perder resultados y permite comparar cientos de configuraciones de forma organizada. MLflow almacena automáticamente métricas, modelos y datasets usados.

### Ciclo de Vida de MLOps (MLOps Lifecycle)

1. **Experimentación**: probar diferentes modelos y parámetros.
2. **Versionado de modelos**: cada versión se guarda con su metadata.
3. **Registro de modelos**: solo los mejores modelos pasan al "Model Registry".
4. **Staging**: pruebas en entorno de pre-producción.
5. **Producción**: despliegue del modelo validado.

### Implicaciones

- Permite **reproducibilidad**: cualquier experimento puede replicarse exactamente.
- Facilita **colaboración** entre científicos de datos.
- Reduce tiempo de desarrollo al reutilizar configuraciones exitosas.

---

## 🔹 5. Validación y Evaluación del Modelo

### Objetivo

Asegurar que el modelo sea **preciso, justo y confiable** antes de desplegarlo.

### Estrategia de Validación

- **División de datos**: 70% entrenamiento, 15% validación, 15% prueba.
- **Validación cruzada estratificada** (stratified k-fold): garantiza que cada fold tenga la misma proporción de enfermedades raras.

### Métricas Recomendadas

| Métrica | Descripción | Por qué es importante |
|---------|-------------|----------------------|
| **AUC-ROC** | Área bajo la curva ROC | Evalúa capacidad de discriminación |
| **Recall** | Proporción de verdaderos positivos | Crítico: queremos detectar enfermedades, no perderlas |
| **F1-Score** | Balance entre precisión y recall | Útil con clases desbalanceadas |
| **Precisión** | Proporción de predicciones correctas | Evita falsos positivos (diagnósticos incorrectos) |

### Interpretabilidad

- **SHAP (SHapley Additive exPlanations)**: explica qué características influyeron en cada predicción.
- **LIME (Local Interpretable Model-agnostic Explanations)**: genera explicaciones locales para predicciones individuales.

### Justificación

En medicina, **explicar por qué el modelo predice una enfermedad es tan importante como la predicción misma**. Los médicos necesitan confiar en el sistema y entender su razonamiento.

### Implicaciones

- Un modelo con alta precisión pero baja interpretabilidad puede ser rechazado por profesionales de salud.
- Las métricas deben balancear la detección de enfermedades raras (recall alto) con evitar falsos positivos (precisión alta).

---

## 🔹 6. Despliegue en Producción (Dual: Local y Cloud)

### Objetivo

Poner el modelo en funcionamiento para que **médicos y sistemas hospitalarios puedan usarlo en tiempo real**.

### Modos de Despliegue

El sistema soporta **dos modalidades de despliegue**:

#### A) Despliegue Local

Para instituciones con recursos limitados o restricciones de privacidad que impiden enviar datos a la nube.

**Tecnologías**:
- **Docker**: empaqueta el modelo y sus dependencias en un contenedor portable.
- **Flask/FastAPI**: crea una API REST ligera para recibir solicitudes.

**Ventajas**:
- Control total sobre los datos (no salen del hospital).
- Funciona sin conexión a internet.

**Limitaciones**:
- Requiere hardware local para ejecutar el modelo.
- Actualizaciones manuales.

#### B) Despliegue en la Nube (Cloud Computing)

Para instituciones que prefieren escalabilidad y mantenimiento reducido.

**Tecnologías de Cloud Computing**:
- **AWS** (SageMaker, Lambda, ECS): servicios gestionados para ML.
- **Azure** (Azure ML, Functions, AKS): equivalente de Microsoft.
- **Google Cloud** (Vertex AI, Cloud Run, GKE): alternativa de Google.

**Arquitectura Basada en Microservicios**:
- **API Gateway**: recibe solicitudes HTTP y las enruta.
- **Microservicio de Predicción**: ejecuta el modelo y devuelve resultados.
- **Microservicio de Logging**: registra todas las predicciones para auditoría.
- **Microservicio de Monitoreo**: verifica la salud del sistema.

**Justificación de Microservicios**:
Cada componente se puede actualizar, escalar y monitorear independientemente. Si el modelo falla, no afecta al sistema de logging ni al monitoreo.

**Funciones Serverless (Serverless Functions)**:
- **AWS Lambda / Azure Functions / Google Cloud Functions**: ejecutan código solo cuando se recibe una solicitud (pago por uso).
- **Ventaja**: costo mínimo en periodos de baja demanda (ej. hospitales pequeños).

**Justificación de Serverless**:
Para hospitales con demanda variable (ej. más consultas en invierno por gripe), las funciones serverless escalan automáticamente y solo cobran por ejecuciones reales.

### Infraestructura como Código (IaC - Infrastructure as Code)

**¿Qué es IaC?**  
Definir la infraestructura (servidores, redes, bases de datos) mediante código en lugar de configurarla manualmente.

**Tecnologías**:
- **Terraform**: crea infraestructura en AWS, Azure, GCP con archivos de configuración.
- **CloudFormation** (AWS): alternativa específica de AWS.
- **Ansible**: automatiza configuración de servidores.

**Justificación**:
IaC garantiza que el entorno de producción sea **idéntico** al de desarrollo y pruebas, eliminando errores del tipo "funciona en mi máquina, pero no en producción".

### CI/CD (Continuous Integration / Continuous Deployment)

**¿Qué es CI/CD?**  
Automatización del proceso de **probar, validar y desplegar** nuevas versiones del modelo.

**Pipeline CI/CD**:
1. **Commit de código**: desarrollador sube cambios a GitHub/GitLab.
2. **Integración Continua (CI)**:
   - Se ejecutan pruebas automáticas (unittest, pytest).
   - Se valida que el modelo alcance métricas mínimas (ej. AUC > 0.85).
3. **Deployment Continuo (CD)**:
   - Si pasa todas las pruebas, el modelo se despliega automáticamente a staging.
   - Tras aprobación manual, se despliega a producción.

**Tecnologías**:
- **GitHub Actions**: ejecuta workflows automáticos en cada commit.
- **GitLab CI/CD**: alternativa con pipelines integrados.
- **Jenkins**: servidor de automatización tradicional.
- **CircleCI / Travis CI**: servicios en la nube para CI/CD.

**Justificación**:
Sin CI/CD, cada despliegue requiere pasos manuales propensos a errores. La automatización reduce el tiempo de despliegue de días a minutos y garantiza que cada versión pase pruebas rigurosas.

### Orquestación de Contenedores

**Kubernetes**: administra múltiples contenedores Docker, distribuyendo la carga y reiniciando automáticamente contenedores fallidos.

**Justificación**:
En producción, un solo contenedor no es suficiente. Kubernetes permite ejecutar múltiples réplicas del modelo para manejar miles de solicitudes simultáneas.

### Implicaciones

- **Modo local**: ideal para hospitales con restricciones estrictas de privacidad.
- **Modo cloud**: ideal para sistemas nacionales de salud que necesitan alta disponibilidad.
- **CI/CD + IaC**: garantizan despliegues confiables y reproducibles, reduciendo errores humanos.

---

## 🔹 7. Monitoreo Continuo y Alertas (Monitoring)

### Objetivo

Detectar problemas en el modelo **antes de que afecten a pacientes reales**.

### Tipos de Monitoreo

#### A) Monitoreo de Infraestructura

**Tecnologías**:
- **Prometheus**: recolecta métricas del sistema (CPU, memoria, tiempo de respuesta).
- **Grafana**: visualiza métricas en dashboards interactivos.
- **CloudWatch** (AWS) / **Azure Monitor** / **Stackdriver** (GCP): alternativas en la nube.

**Métricas a vigilar**:
- Latencia de predicción (tiempo de respuesta).
- Número de solicitudes por segundo.
- Tasa de errores (% de solicitudes fallidas).

#### B) Monitoreo de Desempeño del Modelo

**Data Drift Detection**:
- **¿Qué es?**: Cuando la distribución de datos de entrada cambia con el tiempo (ej. nueva variante de una enfermedad).
- **Tecnologías**: Evidently AI, Alibi Detect, NannyML.
- **Ejemplo**: Si el modelo fue entrenado con pacientes de 20-60 años, pero ahora recibe datos de pacientes de 70-90 años, las predicciones pueden ser incorrectas.

**Model Performance Degradation**:
- Comparar métricas actuales (AUC, F1) con métricas históricas.
- Alerta si AUC cae por debajo de un umbral (ej. < 0.80).

### Alertas Automáticas

**Herramientas**:
- **PagerDuty**: notifica al equipo técnico vía SMS/email si algo falla.
- **Slack/Teams Webhooks**: envía alertas a canales del equipo.
- **Prometheus Alertmanager**: configura reglas de alerta (ej. "si latencia > 2s, enviar alerta").

### Justificación

En salud, un modelo que degrada sin supervisión puede causar **diagnósticos incorrectos**. El monitoreo continuo permite detectar y corregir problemas antes de impactar pacientes.

### Implicaciones

- Sin monitoreo, los equipos descubren problemas solo cuando pacientes o médicos reportan errores (demasiado tarde).
- Dashboards en tiempo real (Grafana) permiten visualizar el estado del sistema 24/7.

---

## 🔹 8. Retroalimentación y Reentrenamiento

### Objetivo

Mantener el modelo **actualizado y relevante** a medida que aparecen nuevos datos y patrones médicos.

### Proceso de Reentrenamiento

1. **Recolección de feedback**:
   - Médicos validan predicciones del modelo (correctas/incorrectas).
   - Nuevos casos médicos se incorporan al dataset.

2. **Reentrenamiento periódico**:
   - Automático (ej. cada mes) o manual (cuando métricas caen).
   - Se usa el pipeline completo (preprocesamiento + entrenamiento + validación).

3. **Versionado de modelos**:
   - Cada nueva versión se guarda en el Model Registry (MLflow, SageMaker Model Registry).
   - Se mantiene un historial completo de versiones.

4. **A/B Testing**:
   - **¿Qué es?**: Comparar dos versiones del modelo en producción simultáneamente.
   - **Ejemplo**: 80% de solicitudes usan el modelo actual, 20% usan el nuevo modelo. Si el nuevo modelo mejora métricas, se despliega al 100%.

### CI/CD para Modelos

**Pipeline automático**:
```
Nuevos datos → Preprocesamiento → Reentrenamiento → Validación → A/B Testing → Despliegue
```

**Tecnologías**:
- **GitHub Actions** ejecuta el pipeline completo automáticamente.
- **MLflow** compara métricas del modelo nuevo vs. actual.
- **Kubernetes** despliega la nueva versión sin downtime (rolling update).

### Justificación

Las enfermedades evolucionan (nuevas variantes, nuevos tratamientos, cambios demográficos). Un modelo estático se vuelve obsoleto rápidamente. El reentrenamiento continuo garantiza precisión a largo plazo.

### Implicaciones

- El sistema es **auto-mejorable**: aprende de sus errores y de nuevos casos.
- El versionado permite **rollback** (volver a una versión anterior) si el nuevo modelo falla.
- A/B testing reduce riesgos: el nuevo modelo se prueba gradualmente antes de reemplazar al actual.

---

## 📊 Tabla Resumen del Pipeline

| Etapa | Objetivo | Tecnologías Clave | Resultado |
|-------|----------|-------------------|-----------|
| **1. Diseño** | Definir problema y restricciones | Análisis de requisitos | Plan del sistema |
| **2. Ingesta de Datos** | Recolectar y estandarizar datos | AWS S3, DVC, Data Lakes | Dataset centralizado y versionado |
| **3. Preprocesamiento** | Limpiar y balancear datos | SMOTE, Feature Engineering | Dataset listo para modelar |
| **4. Entrenamiento** | Desarrollar modelos | MLflow, Kubeflow, XGBoost | Modelo entrenado y rastreado |
| **5. Validación** | Evaluar precisión y confiabilidad | SHAP, LIME, k-fold CV | Modelo validado |
| **6. Despliegue** | Poner en producción | Docker, Kubernetes, CI/CD, IaC, AWS/Azure | API operativa (local/cloud) |
| **7. Monitoreo** | Detectar degradación y problemas | Prometheus, Grafana, Evidently AI | Sistema vigilado 24/7 |
| **8. Reentrenamiento** | Actualizar con nuevos datos | MLflow, A/B Testing, GitHub Actions | Modelo mejorado continuamente |

---

## 🔑 Conceptos Clave de MLOps Explicados

| Concepto | Explicación Breve | Por qué es Importante |
|----------|-------------------|----------------------|
| **CI/CD** | Automatización de pruebas y despliegue | Reduce errores humanos y acelera entregas |
| **IaC** | Infraestructura definida como código | Garantiza entornos reproducibles |
| **Microservicios** | Sistema dividido en componentes independientes | Permite actualizaciones sin afectar todo el sistema |
| **Serverless** | Código que se ejecuta solo cuando es necesario | Reduce costos en demanda variable |
| **Cloud Computing** | Uso de servidores remotos (AWS, Azure, GCP) | Escalabilidad y disponibilidad global |
| **Monitoring** | Vigilancia continua del sistema | Detecta problemas antes de afectar usuarios |
| **MLOps Lifecycle** | Ciclo de vida completo del modelo ML | Desde experimentación hasta retiro del modelo |
| **Data Drift** | Cambios en la distribución de datos | Indica cuándo el modelo necesita reentrenamiento |
| **Model Registry** | Repositorio centralizado de modelos | Facilita versionado, auditorías y rollbacks |

---

## ✅ Ventajas de Este Pipeline MLOps

1. **Reproducibilidad**: Cualquier experimento o despliegue puede replicarse exactamente.
2. **Escalabilidad**: Maneja desde hospitales pequeños (local) hasta sistemas nacionales (cloud).
3. **Automatización**: CI/CD reduce intervenciones manuales y errores.
4. **Monitoreo proactivo**: Detecta problemas antes de impactar pacientes.
5. **Mejora continua**: El modelo se actualiza automáticamente con nuevos datos.
6. **Flexibilidad**: Soporta despliegue local (privacidad) y cloud (escalabilidad).
7. **Interpretabilidad**: Médicos pueden entender y confiar en las predicciones.

---

## 📚 Glosario de Términos

| Término | Significado |
|---------|-------------|
| **MLOps** | Machine Learning Operations - Automatización del ciclo de vida de modelos ML |
| **CI/CD** | Continuous Integration / Continuous Deployment - Integración y despliegue continuo |
| **IaC** | Infrastructure as Code - Infraestructura como código |
| **EHR** | Electronic Health Record - Historia clínica electrónica |
| **Data Lake** | Repositorio de datos sin procesar (imágenes, texto, tablas) |
| **Data Warehouse** | Almacén de datos estructurados y listos para análisis |
| **SMOTE** | Synthetic Minority Over-sampling Technique - Técnica para balancear clases |
| **Transfer Learning** | Reutilizar conocimiento de un modelo pre-entrenado |
| **AUC-ROC** | Area Under the Curve - Métrica de capacidad de discriminación |
| **SHAP/LIME** | Herramientas para explicar predicciones de modelos |
| **Docker** | Plataforma para empaquetar aplicaciones en contenedores portables |
| **Kubernetes** | Sistema para orquestar contenedores en producción |
| **Serverless** | Modelo donde el código se ejecuta solo cuando se necesita |
| **Microservicios** | Arquitectura donde cada funcionalidad es un servicio independiente |
| **Data Drift** | Cambio en la distribución de datos de entrada |
| **Model Registry** | Repositorio de versiones de modelos ML |
| **A/B Testing** | Probar dos versiones simultáneamente para comparar rendimiento |

---

## 🚀 Próximos Pasos

1. **Definir datasets**: Identificar fuentes de datos médicos disponibles (EHRs, bases públicas).
2. **Configurar infraestructura**: Elegir entre despliegue local (Docker) o cloud (AWS/Azure/GCP).
3. **Implementar CI/CD**: Configurar GitHub Actions para automatizar pruebas y despliegues.
4. **Experimentación**: Entrenar modelos base con MLflow y comparar resultados.
5. **Despliegue piloto**: Probar el sistema con un grupo reducido de médicos.
6. **Monitoreo**: Configurar Prometheus/Grafana para vigilar el sistema.
7. **Iteración**: Reentrenar modelos periódicamente con feedback médico.