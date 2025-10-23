# Solución al Laboratorio – Arquitectura de Información
*Fecha de entrega:* 2025-10-23

> **Fuentes permitidas:** Documentos oficiales de la asignatura ARTI-4202 (Modelamiento de datos relacional y dimensional, AUD, integración AS/AE) y las notas de clase. Todas las respuestas se basan **exclusivamente** en estos materiales.

---

## Pregunta 7 – Modelo Dimensional de Ventas
**Enunciado resumido.** A partir del modelo relacional provisto (productos, clientes, tiendas, promociones, canales, etc.), diseñar un **modelo dimensional** con una **tabla de hechos** (ingresos, costos, cantidades, márgenes) y dimensiones para cortes por **producto, cliente, tienda, fecha, canal y promoción**.  
*Referencia del enunciado:* fileciteturn4file4L87-L112

### 7.1 Consideraciones de diseño (curso)
- Los **modelos dimensionales** representan una forma óptima de **presentación analítica** (consultas rápidas, agregados, cubos) y tienden a la **desnormalización** con **hechos** y **dimensiones**. fileciteturn4file8L27-L56  
- El objetivo es responder preguntas de negocio como “márgenes por región”, “ventas mensuales por canal”, etc. (alineado con Data‑to‑Value y capa de acceso semántica). fileciteturn4file7L41-L46

### 7.2 Esquema estrella propuesto (Mermaid – ER)
```mermaid
erDiagram
    HECHOS_VENTAS {
        int id_hecho PK
        date fecha_key
        float ingresos
        float costos
        float cantidad
        float margen
        int id_producto FK
        int id_cliente  FK
        int id_tienda   FK
        int id_canal    FK
        int id_promocion FK
    }

    DIM_FECHA {
        date fecha_key PK
        int anio
        int mes
        int dia
        int trimestre
        string nombre_mes
        string nombre_dia
    }

    DIM_PRODUCTO {
        int id_producto PK
        string nombre
        string descripcion
        int id_categoria FK
        int id_marca     FK
        int id_proveedor FK
    }

    DIM_CATEGORIA {
        int id_categoria PK
        string nombre_categoria
    }

    DIM_MARCA {
        int id_marca PK
        string nombre_marca
    }

    DIM_PROVEEDOR {
        int id_proveedor PK
        string nombre_proveedor
    }

    DIM_CLIENTE {
        int id_cliente PK
        string nombre
        string genero
        date  fecha_nacimiento
        string ciudad
        string nivel_socioeconomico
    }

    DIM_TIENDA {
        int id_tienda PK
        string nombre
        string ciudad
        string region
        string tipo_tienda
    }

    DIM_CANAL {
        int id_canal PK
        string nombre_canal
    }

    DIM_PROMOCION {
        int id_promocion PK
        string tipo_promocion
        float porcentaje_descuento
        date  fecha_inicio
        date  fecha_fin
    }

    HECHOS_VENTAS }o--|| DIM_FECHA : "tiempo"
    HECHOS_VENTAS }o--|| DIM_PRODUCTO : "producto"
    HECHOS_VENTAS }o--|| DIM_CLIENTE  : "cliente"
    HECHOS_VENTAS }o--|| DIM_TIENDA   : "tienda"
    HECHOS_VENTAS }o--|| DIM_CANAL    : "canal"
    HECHOS_VENTAS }o--o{ DIM_PROMOCION : "promoción (opcional)"

    DIM_PRODUCTO ||--o{ DIM_CATEGORIA : "pertenece a"
    DIM_PRODUCTO ||--o{ DIM_MARCA     : "marca"
    DIM_PRODUCTO ||--o{ DIM_PROVEEDOR : "proveedor"
```

### 7.3 Ejemplos de consultas que habilita
- **Márgenes por región y producto:** sumar `margen` agrupando por `DIM_TIENDA.region` y `DIM_PRODUCTO.nombre` (filtrando por `DIM_FECHA.mes`).  
- **Ventas mensuales por canal:** sumar `ingresos` agrupando por `DIM_FECHA.anio`, `DIM_FECHA.mes`, `DIM_CANAL.nombre_canal`.  
- **Promociones más efectivas:** contar/sumar `cantidad` y `ingresos` por `DIM_PROMOCION.tipo_promocion`, ordenando por `ingresos`.

**Referencias de clase:** Modelo dimensional y capa de acceso semántica/cubos. fileciteturn4file8L27-L56 fileciteturn4file11L1-L14

---

## Pregunta 8 – Diseño del Modelo Dimensional a partir del modelo relacional
**Tablas operacionales (resumen):** ventas, detalle_venta, productos, categorías, marcas, proveedores, clientes, tiendas, promociones, canales.  
**Objetivo:** identificar **tabla(s) de hechos** y **dimensiones** que permitan responder: márgenes por región, ventas por canal/mes, efectividad de promociones, puntos de venta bajo el promedio, y segmentos de clientes por canal/categoría.  
*Soporte del enunciado:* fileciteturn4file3L27-L41 fileciteturn4file3L141-L151

### 8.1 Granularidad recomendada
- **Hecho a nivel de detalle de venta** (una fila por *producto* vendido en una *venta*): máxima granularidad para analizar cantidades, ingresos, costos y márgenes por **producto/tienda/canal/fecha/promoción**.  
- **Hecho a nivel cabecera de venta** (opcional): para métricas agregadas por venta, útil para KPIs de ticket promedio o número de ventas.  
Este enfoque refleja lo visto en clase: elegir la granularidad del **proceso de negocio** y sacrificar normalización para acelerar analítica (modelo dimensional). fileciteturn4file2L36-L49 fileciteturn4file10L14-L25

### 8.2 Cálculo de métricas
- `ingresos = cantidad * precio_unitario`
- `costos = cantidad * costo_unitario`
- `margen = ingresos - costos`

### 8.3 Esquema estrella (nivel detalle) – Mermaid ER
```mermaid
erDiagram
    F_VENTAS_DETALLE {
        int id_hecho PK
        date fecha_key
        int  id_venta
        float cantidad
        float ingresos
        float costos
        float margen
        int id_producto FK
        int id_cliente  FK
        int id_tienda   FK
        int id_canal    FK
        int id_promocion FK
    }

    D_FECHA {
        date fecha_key PK
        int anio
        int mes
        int dia
        int trimestre
    }

    D_PRODUCTO {
        int id_producto PK
        string nombre
        string descripcion
        int id_categoria FK
        int id_marca     FK
        int id_proveedor FK
    }

    D_CATEGORIA {
        int id_categoria PK
        string nombre_categoria
    }

    D_MARCA {
        int id_marca PK
        string nombre_marca
    }

    D_PROVEEDOR {
        int id_proveedor PK
        string nombre_proveedor
    }

    D_CLIENTE {
        int id_cliente PK
        string nombre
        string genero
        date  fecha_nacimiento
        string ciudad
        string nivel_socioeconomico
    }

    D_TIENDA {
        int id_tienda PK
        string nombre
        string ciudad
        string region
        string tipo_tienda
    }

    D_CANAL {
        int id_canal PK
        string nombre_canal
    }

    D_PROMOCION {
        int id_promocion PK
        string tipo_promocion
        float porcentaje_descuento
        date  fecha_inicio
        date  fecha_fin
    }

    F_VENTAS_DETALLE }o--|| D_FECHA : "tiempo"
    F_VENTAS_DETALLE }o--|| D_PRODUCTO : "producto"
    F_VENTAS_DETALLE }o--|| D_CLIENTE  : "cliente"
    F_VENTAS_DETALLE }o--|| D_TIENDA   : "tienda"
    F_VENTAS_DETALLE }o--|| D_CANAL    : "canal"
    F_VENTAS_DETALLE }o--o{ D_PROMOCION : "promoción (opcional)"

    D_PRODUCTO ||--o{ D_CATEGORIA : "pertenece a"
    D_PRODUCTO ||--o{ D_MARCA     : "marca"
    D_PRODUCTO ||--o{ D_PROVEEDOR : "proveedor"
```

### 8.4 (Opcional) Hecho de cabecera de venta – Mermaid ER
```mermaid
erDiagram
    F_VENTAS {
        int id_venta PK
        date fecha_key
        float total_venta
        int id_cliente  FK
        int id_tienda   FK
        int id_canal    FK
    }

    D_FECHA {
        date fecha_key PK
        int anio
        int mes
        int dia
        int trimestre
    }

    D_CLIENTE {
        int id_cliente PK
        string nombre
        string genero
        date  fecha_nacimiento
        string ciudad
        string nivel_socioeconomico
    }

    D_TIENDA {
        int id_tienda PK
        string nombre
        string ciudad
        string region
        string tipo_tienda
    }

    D_CANAL {
        int id_canal PK
        string nombre_canal
    }

    F_VENTAS }o--|| D_FECHA : "tiempo"
    F_VENTAS }o--|| D_CLIENTE  : "cliente"
    F_VENTAS }o--|| D_TIENDA   : "tienda"
    F_VENTAS }o--|| D_CANAL    : "canal"
```

### 8.5 Notas de modelado
- **Promoción opcional:** cuando no hay promoción, `id_promocion` puede ser `NULL` o usar un código "sin promoción" en la dimensión.  
- **Dimensiones conformadas:** `D_FECHA`, `D_CLIENTE`, `D_TIENDA`, `D_CANAL` se comparten entre ambos hechos (detalle y cabecera).  
- **Cortes solicitados:**
  - *Márgenes por región y producto:* `F_VENTAS_DETALLE.margen` + `D_TIENDA.region` + `D_PRODUCTO.nombre`.
  - *Ventas mensual por canal:* `F_VENTAS_DETALLE.ingresos` + `D_FECHA.anio/mes` + `D_CANAL.nombre_canal`.
  - *Promociones efectivas:* `F_VENTAS_DETALLE.cantidad/ingresos` por `D_PROMOCION.tipo_promocion`.
  - *Tiendas bajo el promedio:* comparar `ingresos` o `margen` por `D_TIENDA.region` contra promedio nacional.
  - *Segmentos por canal/categoría:* `F_VENTAS_DETALLE` + `D_CLIENTE.nivel_socioeconomico` + `D_CANAL` + `D_CATEGORIA`.

**Soportes de clase:** elección de granularidad del proceso de negocio y desnormalización para analítica masiva (modelo dimensional, cubos). fileciteturn4file2L36-L49 fileciteturn4file10L14-L25 fileciteturn4file10L58-L71

---

## Pregunta 9 – E/R del Sistema de Control de Vuelos
**Enunciado resumido.** Definir entidades y relaciones para **Aeropuertos, Modelos de avión (capacidad), Programas de vuelo** (número único, línea aérea, días, salida/llegada), **Vuelos** (fecha, plazas vacías, modelo) y **Escalas técnicas** (ordenadas, sin alta/baja de pasajeros). Además, indicar los cambios si en escalas **sí** pueden subir/bajar pasajeros.  
*Referencia del enunciado:* fileciteturn4file0L23-L66

### 9.1 Modelo E/R base (escala **técnica**)
```mermaid
erDiagram
    AEROPUERTO {
        string codigo PK
        string nombre
        string ciudad
        string pais
    }

    MODELO_AVION {
        string id_modelo PK
        string nombre_modelo
        int capacidad
    }

    PROGRAMA_VUELO {
        string num_vuelo PK
        string linea_aerea
        string dias_semana
        string aeropuerto_salida FK
        string aeropuerto_llegada FK
    }

    VUELO {
        string id_vuelo PK
        string num_vuelo  FK
        date   fecha
        int    plazas_vacias
        string id_modelo  FK
    }

    ESCALA_TECNICA {
        int    id_escala PK
        string id_vuelo  FK
        string aeropuerto_escala FK
        int    orden
    }

    AEROPUERTO ||--o{ PROGRAMA_VUELO : "origen/llegada"
    PROGRAMA_VUELO ||--o{ VUELO : "genera"
    MODELO_AVION  ||--o{ VUELO : "utiliza"
    VUELO ||--o{ ESCALA_TECNICA : "incluye"
    AEROPUERTO ||--o{ ESCALA_TECNICA : "ocurre_en"
```

### 9.2 Extensión cuando hay **embarque/desembarque** en escalas
```mermaid
erDiagram
    ESCALA {
        int    id_escala PK
        string id_vuelo  FK
        string aeropuerto_escala FK
        int    orden
        boolean permite_embarque
        boolean permite_desembarque
    }

    PASAJERO {
        int    id_pasajero PK
        string nombre
        string documento
    }

    PASAJERO_ESCALA {
        int    id_pasajero FK
        int    id_escala   FK
        string tipo_movimiento
    }

    ESCALA   ||--o{ PASAJERO_ESCALA : "movimiento"
    PASAJERO ||--o{ PASAJERO_ESCALA : "realiza"
```

### 9.3 Justificación desarrollada
En el **modelo base**, una *escala técnica* es un evento puramente **logístico** del vuelo —aterrizaje y despegue consecutivos sin cambios de pasajeros—; sirve para **trazar la ruta** y el orden de paradas. Cuando en las escalas **sí** puede haber **embarques/desembarques**, la escala deja de ser solo técnica y pasa a ser un **evento operacional** que afecta la **ocupación** y la **trazabilidad por pasajero**.

**Implicaciones de modelado:**  
1) `ESCALA` incorpora flags de operatividad (`permite_embarque`, `permite_desembarque`).  
2) Se modela `PASAJERO` como entidad normalizada.  
3) Se añade `PASAJERO_ESCALA` como **tabla asociativa** (muchos‑a‑muchos) para registrar el **evento granular** por pasajero y escala (`tipo_movimiento = 'sube'|'baja'`).  
4) **Efectos analíticos:** permite calcular ocupación por tramo/escala, tráfico por aeropuerto intermedio y trazabilidad completa de viajes.

Este refinamiento corresponde a un **aumento de granularidad** y a una transición desde un **modelo conceptual** hacia uno **lógico** con mayor detalle, coherente con la progresión de modelos y buenas prácticas vistas en clase (normalización para entidades y relaciones; precisión en cardinalidades). fileciteturn4file4L23-L33 fileciteturn4file4L57-L67 fileciteturn4file13L1-L17

---

## Pregunta 10 – Árbol Binario de Búsqueda (ABB)
**Enunciado.** (1) Crear y **graficar** un ABB con los elementos: `50, 30, 70, 20, 40, 60, 80, 15, 25, 35, 45, 0, 1, 7, 9, 13`. (2) ¿Cuántos **pasos** debo dar para buscar los números **80** y **9**?  
*Referencia del enunciado:* fileciteturn4file13L37-L43

### 10.1 Inserción (orden de llegada)
- Raíz `50`; Izq: `30`; Der: `70`; Izq de 30: `20`; Der de 30: `40`; Der de 70: `80`; …

### 10.2 Gráfico del ABB (Mermaid)
```mermaid
graph TD
    n50["50"]
    n30["30"] --> n20["20"]
    n30 --> n40["40"]
    n20 --> n15["15"]
    n20 --> n25["25"]
    n40 --> n35["35"]
    n40 --> n45["45"]
    n50 --> n30
    n50 --> n70["70"]
    n70 --> n60["60"]
    n70 --> n80["80"]
    n0["0"] --> n1["1"]
    n7["7"] --> n9["9"]
    n13["13"]
    n15 --> n0
    n15 --> n7
    n9 --> n13
```

> **Nota:** Mermaid no tiene un tipo “árbol binario” nativo; se representa con **graph** y flechas lógicas (izquierda = menor, derecha = mayor).

### 10.3 Pasos de búsqueda
- **Buscar 80:** 50 → 70 → 80 → **3 pasos**.  
- **Buscar 9:** 50 → 30 → 20 → 15 → 7 → 9 → **6 pasos**.  

---

## Pregunta 11 – Seleccione los que **NO** son tipos de modelos no relacionales
**Opciones enunciadas:** Documental, Aleatorios, Grafos, Forecasting, Dimensional, Clave‑Valor, Canvas, Externos. fileciteturn4file13L53-L81

**Respuesta:** **NO** son tipos NoSQL → **Aleatorios, Forecasting, Dimensional, Canvas, Externos**.  
**Sí** son tipos/jerarquías comunes NoSQL → **Documental, Grafos, Clave‑Valor**.  
**Soporte de clase:** discusión de **modelos no relacionales** (documental, clave‑valor, combinaciones) y contraste con relacional/dimensional. fileciteturn4file11L17-L45

---

## Pregunta 12 – Características del modelo dimensional
**Opciones enunciadas:**  
- Son la única solución para gestionar información no estructurada.  
- Manejan **tablas de hechos** (métricas) y **dimensiones** (referencias).  
- Son los que sientan las bases de los sistemas relacionales.  
- Un **Data‑Mart** se representa con un modelo dimensional y varios Data‑Marts conforman un **Data‑Warehouse**.  
- Son el mínimo nivel de agrupación de los **Data‑Lakes**.  
- Tienden hacia la **desnormalización**.  
- Diseñados para **recuperación rápida** en entornos analíticos. fileciteturn4file13L85-L108

**Respuesta (verdadero según curso):**  
- ✅ **Hechos y Dimensiones.**  
- ✅ **Data‑Mart** (y varios DM → **Data‑Warehouse**).  
- ✅ **Desnormalización** (comparado con relacional OLTP).  
- ✅ **Recuperación rápida** en analítica (cubos/vistas). fileciteturn4file8L27-L56

**Falsas o fuera de alcance:**  
- ❌ “Única solución” para no estructurados (no).  
- ❌ “Sientan las bases de lo relacional” (históricamente es al revés).  
- ❌ “Mínimo nivel de los Data‑Lakes” (no aplica).  

---

## Referencias de Curso (ARTI‑4202)
- **Clase 8 – AUD‑AS‑AE:** modelos dimensionales, cubos, transición por preguntas de negocio, capa semántica. fileciteturn4file8L27-L56 fileciteturn4file7L11-L18  
- **Clase 5–6 – Modelamiento relacional:** cardinalidades y evolución conceptual→lógico→físico. fileciteturn4file12L14-L30 fileciteturn4file16L34-L61  
- **Clase 7 – MD #3 y AUD:** patrones, documentación automatizada, decisiones de modelado y gobierno. fileciteturn4file6L45-L56 fileciteturn4file5L49-L56

---

> **Nota de alineación:** Las respuestas siguen **AUD**, **modelamiento relacional y dimensional**, y emplean **Mermaid** para diagramación reproducible.
