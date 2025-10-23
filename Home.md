# Esquema E/R — Base de datos de Carreteras del País

## 1) Objetivo
Modelar una base de datos que gestione **todas las carreteras**, sus **categorías**, sus **tramos**, el paso de los tramos por **comunas** y los casos en que un **tramo es inicio o final** de una carretera, incluyendo si **confluye** en otra carretera (y el punto exacto de dicha confluencia).

---

## 2) Entidades principales (con atributos sugeridos)

- **CATEGORIA**
  - `id_categoria` *(PK)*
  - `nombre_categoria` *(p. ej., local, comercial, regional, nacional, autovía, etc.)*

- **CARRETERA**
  - `id_carretera` *(PK)*
  - `nombre`
  - `id_categoria` *(FK → CATEGORIA)*
  - `longitud_total_km` *(opcional)*
  - `codigo` *(opcional, sigla o identificación oficial)*

- **TRAMO**
  - `id_tramo` *(PK)*
  - `id_carretera` *(FK → CARRETERA)*
  - `km_inicio` *(inicio del tramo en la carretera)*
  - `km_fin` *(fin del tramo en la carretera)*
  - `es_inicio` *(boolean)*
  - `es_fin` *(boolean)*
  - `tipo_fin` *(ENUM: {`CONCLUYE`, `CONFLUYE`, `NINGUNO`})*

- **COMUNA**
  - `id_comuna` *(PK)*
  - `nombre`
  - `municipio` *(opcional)*
  - `region` *(opcional)*

- **TRAMO_COMUNA** *(entidad asociativa N:M)*
  - `id_tramo` *(FK → TRAMO)*
  - `id_comuna` *(FK → COMUNA)*
  - `km_en_comuna_inicio` *(km de la carretera donde el tramo entra a la comuna)*
  - `km_en_comuna_fin` *(km de la carretera donde el tramo sale de la comuna)*
  - *(PK compuesta: `id_tramo`, `id_comuna`)*

- **CONFLUENCIA** *(para tramos que finalizan confluyendo en otra carretera)*
  - `id_confluencia` *(PK)*
  - `id_tramo` *(FK → TRAMO)*
  - `id_carretera_destino` *(FK → CARRETERA)*
  - `id_tramo_destino` *(FK → TRAMO, opcional cuando se conoce el tramo destino exacto)*
  - `id_comuna_destino` *(FK → COMUNA, opcional)*
  - `km_destino` *(km de la carretera destino donde ocurre la confluencia, opcional)*

> **Notas de modelado**  
> - Un **tramo pertenece siempre a una única carretera** y **no puede cambiar de carretera** (integridad referencial + restricción de negocio).  
> - El **paso por comunas** es **N:M** y guarda los **km de inicio y fin** en cada comuna para mantener trazabilidad y facilitar consultas espaciales/buscadas por jurisdicción.  
> - En **finales de carretera**: `tipo_fin = CONCLUYE` registra un fin físico; `tipo_fin = CONFLUYE` habilita la tabla **CONFLUENCIA** para documentar el destino.

---

## 3) Relaciones principales (cardinalidades)

- **CATEGORIA 1 — N CARRETERA**: una categoría clasifica muchas carreteras.  
- **CARRETERA 1 — N TRAMO**: una carretera posee varios tramos; cada tramo es de **exactamente una** carretera.  
- **TRAMO N — M COMUNA** *(vía TRAMO_COMUNA)*: un tramo puede pasar por múltiples comunas y una comuna puede contener tramos de múltiples carreteras.  
- **TRAMO 1 — 0..1 CONFLUENCIA**: aplica **solo** si `tipo_fin = CONFLUYE`; si `CONCLUYE`, no hay registro en CONFLUENCIA.

---

## 4) Diagrama E/R (Mermaid)

```mermaid
erDiagram
    CATEGORIA {
        int id_categoria PK
        string nombre_categoria
    }

    CARRETERA {
        int id_carretera PK
        string nombre
        int id_categoria FK
        float longitud_total_km
        string codigo
    }

    TRAMO {
        int id_tramo PK
        int id_carretera FK
        float km_inicio
        float km_fin
        boolean es_inicio
        boolean es_fin
        string tipo_fin  %% ENUM: CONCLUYE | CONFLUYE | NINGUNO
    }

    COMUNA {
        int id_comuna PK
        string nombre
        string municipio
        string region
    }

    TRAMO_COMUNA {
        int id_tramo FK
        int id_comuna FK
        float km_en_comuna_inicio
        float km_en_comuna_fin
        %% PK compuesta: (id_tramo, id_comuna)
    }

    CONFLUENCIA {
        int id_confluencia PK
        int id_tramo FK
        int id_carretera_destino FK
        int id_tramo_destino FK
        int id_comuna_destino FK
        float km_destino
    }

    %% Relaciones y cardinalidades
    CATEGORIA ||--o{ CARRETERA : clasifica
    CARRETERA ||--o{ TRAMO : "se_divide_en"
    TRAMO ||--o{ TRAMO_COMUNA : "atraviesa"
    COMUNA ||--o{ TRAMO_COMUNA : "contiene"
    TRAMO ||--o| CONFLUENCIA : "finaliza_confluyendo"
    CARRETERA ||--o{ CONFLUENCIA : "carretera_destino"
    TRAMO ||--o{ CONFLUENCIA : "tramo_destino?"
    COMUNA ||--o{ CONFLUENCIA : "comuna_destino?"
```

> **Lectura del diagrama**  
> - `TRAMO ||--o| CONFLUENCIA` indica que **un tramo puede tener a lo sumo una** confluencia (solo si `tipo_fin = CONFLUYE`).  
> - Las marcas `?` en relaciones de **CONFLUENCIA** hacia `TRAMO` y `COMUNA` señalan **opcionalidad** (se almacena cuando se conoce).  
> - `TRAMO_COMUNA` modela la intersección N:M incluyendo **km de entrada/salida** del tramo en la comuna.

---

## 5) Reglas e integridad (resumen)

1. **Pertenencia única de tramo**: `TRAMO.id_carretera` **no cambia** una vez creado (enforcement vía gobernanza/proceso + historización si se requieren cambios administrativos).  
2. **Dominio de `tipo_fin`**: `{CONCLUYE, CONFLUYE, NINGUNO}`. Si `CONFLUYE`, debe existir una fila en **CONFLUENCIA** para ese `id_tramo`.  
3. **Consistencia de km**: `0 ≤ km_inicio < km_fin ≤ CARRETERA.longitud_total_km` (si se carga). En `TRAMO_COMUNA`, validar `km_inicio ≤ km_en_comuna_inicio < km_en_comuna_fin ≤ km_fin`.  
4. **Cobertura espacial** (opcional): `TRAMO_COMUNA` debe cubrir la totalidad del tramo cuando se suman los segmentos por comuna (si se requiere control de completitud).

---

## 6) Consultas típicas habilitadas

- **Confluencias por categoría de carretera destino**: listar tramos cuyo `tipo_fin = CONFLUYE`, con `CATEGORIA.nombre_categoria` de la carretera destino.  
- **Mapa administrativo**: para una carretera dada, obtener todos sus tramos y las comunas atravesadas con `km_en_comuna_inicio` y `km_en_comuna_fin`.  
- **Validación de límites**: detectar tramos cuyo `km_fin - km_inicio` sea anómalo o que no estén totalmente cubiertos por `TRAMO_COMUNA` si se exige cobertura.
