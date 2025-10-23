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
  A[Arquitectura de Informacion (AI)]
  A --> B[Rol y proposito]
  A --> C[Ubicacion en AE/AS]
  A --> D[Modelo Unificado de Datos - AUD]
  A --> E[Modelamiento]
  A --> F[Gobierno de datos]
  A --> G[Acceso y exposicion]
  A --> H[Procesos]
  A --> I[Ejecucion y operacion]
  A --> J[Valor y metricas]

  %% Rol y proposito
  subgraph Rol_y_proposito
    B1[Conectar estrategia con datos]
    B2[Definir que datos, para quien y para que]
    B3[Alinear analitica y operacion]
  end
  B --> B1
  B --> B2
  B --> B3

  %% Ubicacion en AE/AS
  subgraph Ubicacion_en_AE_AS
    C1[Capa de Informacion en AE]
    C2[Integracion AI con AS y AE]
    C3[Interoperabilidad entre dominios]
  end
  C --> C1
  C --> C2
  C --> C3

  %% AUD
  subgraph AUD
    D1[Fuentes > Ingesta > Curacion > Acceso > Consumo]
    D2[Transversales: Gobierno Seguridad Metadatos Calidad Linaje]
    D3[Transiciones por valor y costo]
  end
  D --> D1
  D --> D2
  D --> D3

  %% Modelamiento
  subgraph Modelamiento
    E1[Relacional: ER, normalizacion, FKs]
    E2[Dimensional: hechos y dimensiones]
    E3[Vocabularios, canonicos, MDM]
  end
  E --> E1
  E --> E2
  E --> E3

  %% Gobierno
  subgraph Gobierno
    F1[Politicas y roles (RACI)]
    F2[Calidad, catalogo, linaje]
    F3[Privacidad y cumplimiento]
  end
  F --> F1
  F --> F2
  F --> F3

  %% Acceso
  subgraph Acceso
    G1[APIs de datos (modelos canonicos)]
    G2[Capa semantica BI y autoservicio]
    G3[Datasets y features para IA/ML]
  end
  G --> G1
  G --> G2
  G --> G3

  %% Procesos
  subgraph Procesos
    H1[Descubrimiento y priorizacion]
    H2[Diseno logico y fisico, indices]
    H3[Estandarizacion y versionamiento]
  end
  H --> H1
  H --> H2
  H --> H3

  %% Operacion
  subgraph Operacion
    I1[Plataforma: lake, warehouse, lakehouse]
    I2[Pipelines batch y streaming]
    I3[Observabilidad y confiabilidad]
  end
  I --> I1
  I --> I2
  I --> I3

  %% Valor
  subgraph Valor
    J1[KPIs de calidad y adopcion]
    J2[Impacto en costos, ingresos y riesgo]
    J3[Mejora continua]
  end
  J --> J1
  J --> J2
  J --> J3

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
