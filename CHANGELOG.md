# Changelog

Todos los cambios notables en este proyecto serán documentados en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [23 Noviembre 2025]

### Modificado
- **architecture-diagram.md**: Detalla las 8 etapas del pipeline en `Pipeline MLOps.md`.
  - Diagrama de arquitectura técnica para mapear exactamente las 8 etapas del pipeline.
  - Actualizado título principal: "Arquitectura End-to-End del Pipeline (8 Etapas)".
  - Agregada referencia cruzada a `Pipeline MLOps.md` en la descripción inicial.
  - Renombradas todas las capas para reflejar las etapas correspondientes:
    - Etapa 1: Diseño del Sistema y Requisitos
    - Etapa 2: Ingesta y Gestión de Datos (incluye almacenamiento)
    - Etapa 3: Preprocesamiento y Análisis Exploratorio
    - Etapa 4: Entrenamiento y Experimentación
    - Etapa 5: Validación y Evaluación del Modelo
    - Etapa 6: Despliegue en Producción (CI/CD + IaC + Despliegue Dual Local/Cloud)
    - Etapa 7: Monitoreo Continuo y Alertas
    - Etapa 8: Retroalimentación y Reentrenamiento

- **Pipeline MLOps.md**: Agregado enlace directo al diagrama de arquitectura detallado.
  - Insertado acceso directo destacado después del diagrama simplificado del pipeline.
  - El enlace facilita la navegación desde el documento conceptual al diagrama técnico completo.
  - Formato destacado con icono 📊 para mayor visibilidad.

### Agregado
- **Sección de Validación y Evaluación (Etapa 5)** en `architecture-diagram.md`:
  - Estrategia de validación con división 70/15/15 y k-fold cross-validation estratificada.
  - Métricas de evaluación clave: AUC-ROC, Recall, F1-Score, Precisión.
  - Herramientas de interpretabilidad: SHAP, LIME, análisis de importancia de características.

## [22 Noviembre 2025]

### Modificado
- **Pipeline MLOps.md**: Reestructuración completa con enfoque para audiencias técnicas y no técnicas.
  - Expandido de 7 a 8 secciones con explicaciones detalladas.
  - Agregada introducción comprensiva a conceptos de MLOps.
  - Integrados todos los procesos esenciales de MLOps, para la solución al problema: CI/CD, IaC, Monitoring, Cloud Computing, Ciclo de Vida MLOps, Serverless y Microservicios.
  - Incluido modo de despliegue dual (local + nube) con justificaciones detalladas.
  - Agregadas tablas resumen, glosario y referencia de conceptos clave.
  - En esta versión se presentan justificaciones tecnológicas, sin llegar a detallar implementaciones de código.
  - Mejorada interpretabilidad y accesibilidad para audiencias mixtas.
  - Agregado diagrama visual del pipeline con etapas MLOps.

### Agregado
- Documentación inicial del proyecto.
- Archivo README.md con estructura básica del workspace.
