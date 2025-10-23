# Mapa conceptual — Arquitectura de Información (AI)
*Fecha:* 2025-10-23

Este documento presenta un **mapa conceptual** (en Mermaid) y una **descripción escrita** que definen integralmente la **Arquitectura de Información (AI)** como disciplina, conforme a los conceptos desarrollados en clase: su **propósito**, **alcance en AE/AS**, **componentes clave**, **procesos**, **marcos y artefactos**, y su **orientación a valor** (Data→Value).

---

## 1) Mapa conceptual (Mermaid — *mindmap*)
> Si tu visor no soporta `mindmap`, usa el diagrama alternativo del apartado 2.

```mermaid
mindmap
  root((Arquitectura de Información — AI))
    "Rol y propósito"
      "Conectar estrategia de negocio con datos"
      "Definir qué datos, para quién y para qué (valor)"
      "Alinear analítica y operación (Data→Value)"
    "Ubicación en AE/AS"
      "Capa de Información (en AE)"
      "Integración con Arquitectura de Solución (AS) y Empresarial (AE)"
      "Interoperabilidad entre dominios"
    "Modelo unificado de datos (AUD)"
      "Capas: Fuentes → Ingesta/Integración → Curación/Persistencia → Acceso/Serving → Consumo"
      "Transversales: Gobierno, Seguridad, Metadatos, Calidad, Linaje"
      "Transiciones por valor/costo (roadmap)"
    "Modelamiento"
      "Relacional (E/R, normalización, FKs)"
      "Dimensional (hechos/dimensiones, desnormalización controlada)"
      "Vocabularios y canónicos (MDM, modelos semánticos)"
    "Gobierno de datos"
      "Políticas, roles, responsables (RACI)"
      "Calidad, metadatos, catalogación, linaje"
      "Privacidad, cumplimiento, ética"
    "Acceso y exposición"
      "Servicios/APIs de datos (modelos canónicos)"
      "Capas semánticas para BI y autoservicio"
      "Datos listos para IA/ML (features, datasets certificados)"
    "Procesos"
      "Descubrimiento y priorización de casos de uso"
      "Diseño lógico/físico, particionamiento/índices"
      "Estandarización, versionamiento, monitoreo"
    "Ejecución y operación"
      "Plataforma (lake/warehouse/lakehouse)"
      "Pipelines batch/streaming"
      "Observabilidad y confiabilidad"
    "Valor y métricas"
      "KPIs de disponibilidad, calidad y adopción"
      "Impacto en resultados (costos, ingresos, riesgo)"
      "Ciclo de mejora continua"
```

---

## 2) Diagrama alternativo (Mermaid — *flowchart*)
> Úsalo si tu plataforma no soporta `mindmap`.

```mermaid
flowchart TB
  A[Arquitectura de Información — AI] --> B[Rol y propósito]
  A --> C[Ubicación en AE/AS]
  A --> D[Modelo Unificado de Datos (AUD)]
  A --> E[Modelamiento]
  A --> F[Gobierno de datos]
  A --> G[Acceso y exposición]
  A --> H[Procesos]
  A --> I[Ejecución y operación]
  A --> J[Valor y métricas]

  B --> B1[Conectar estrategia con datos]
  B --> B2[Para quién/para qué — valor]
  B --> B3[Alinear analítica y operación]

  C --> C1[Capa de Información en AE]
  C --> C2[Integración AI↔AS/AE]
  C --> C3[Interoperabilidad]

  D --> D1[Fuentes → Ingesta → Curación → Acceso → Consumo]
  D --> D2[Transversales: Gobierno/Seguridad/Metadatos/Calidad/Linaje]
  D --> D3[Roadmap de transiciones por valor/costo]

  E --> E1[Relacional (E/R, normalización, FKs)]
  E --> E2[Dimensional (hechos/dimensiones)]
  E --> E3[Vocabularios, canónicos, MDM]

  F --> F1[Políticas y roles (RACI)]
  F --> F2[Calidad, catálogo, linaje]
  F --> F3[Privacidad y cumplimiento]

  G --> G1[APIs de datos (modelos canónicos)]
  G --> G2[Capa semántica BI, autoservicio]
  G --> G3[Datasets/Features para IA/ML]

  H --> H1[Descubrimiento y priorización]
  H --> H2[Diseño lógico/físico, índices]
  H --> H3[Estandarización y versionamiento]

  I --> I1[Plataforma: lake/warehouse/lakehouse]
  I --> I2[Pipelines batch/streaming]
  I --> I3[Observabilidad y confiabilidad]

  J --> J1[KPIs de calidad/adopción]
  J --> J2[Impacto en costos/ingresos/riesgo]
  J --> J3[Mejora continua]
```

---

## 3) Definición integral (descripción escrita)

**Arquitectura de Información (AI)** es la disciplina que **orquesta la forma en que una organización define, produce, integra, gobierna, protege y consume sus datos** para materializar **objetivos de negocio y capacidades analíticas/operacionales**.  
Su alcance cubre:
- El **modelo unificado de datos (AUD)** que organiza el ciclo **Fuentes → Ingesta/Integración → Curación/Persistencia → Acceso/Serving → Consumo**, con **gobierno, seguridad, metadatos, calidad y linaje** como ejes transversales.
- El **modelamiento** en sus dos vertientes: **relacional** (E/R, normalización, claves y restricciones) para la operación y **dimensional** (hechos/dimensiones, desnormalización controlada) para la analítica de alto desempeño.
- La **integración con AE/AS**: AI habilita la **interoperabilidad** entre dominios y soluciones, define **modelos canónicos** y **APIs de datos**, y se alinea con la **Estrategia y Arquitectura Empresarial**.
- El **gobierno de datos**: establece **políticas, roles y responsabilidades (RACI)**, marcos de **calidad**, **catalogación y linaje**, y salvaguardas de **privacidad** y **cumplimiento**.
- La **exposición y consumo**: provee **servicios de datos**, **capas semánticas** para BI/autoservicio y **datasets/feature stores** preparados para IA/ML.
- La **operación y mejora continua**: define plataformas (data lake/warehouse/lakehouse), **pipelines batch/streaming**, **observabilidad** y **métricas de valor** (disponibilidad, calidad, adopción, impacto en costos/ingresos/riesgo).

En conjunto, AI **conecta estrategia con datos y tecnología** para acelerar el ciclo **Data→Value**, priorizando **transiciones** y **entregables iterativos** que maximizan el beneficio al negocio bajo criterios de costo, riesgo y tiempo.

---

## 4) Artefactos típicos y entregables
- **Mapa/AUD** por dominios, con catálogo y linaje.
- **Modelos lógicos y físicos** (relacional/dimensional) con convenciones de nomenclatura.
- **Contratos y APIs de datos** basados en modelos canónicos.
- **Políticas y tableros de calidad**; definiciones de DQ checks y SLAs.
- **Roadmap de transiciones** enfocado en casos de uso priorizados y métricas de valor.

---

## 5) Cómo leer el mapa
- **Nodos principales**: grandes responsabilidades de AI.
- **Hojas**: prácticas concretas, artefactos y decisiones.
- **Flechas/capas**: muestran el flujo de datos y la relación AI↔AE/AS.
- **Transversales**: gobierno, seguridad, metadatos, calidad y linaje aplican a todas las capas.

---
