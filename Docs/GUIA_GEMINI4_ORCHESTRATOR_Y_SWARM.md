# Guía Maestra: Gemini 4 (Carbon · Neon · Helium), Menú `Orchestrator` y `/swarm` en Antigravity

## 1. Catálogo Vigente en Google AI Pro (Actualización Diciembre 2026)

Con el lanzamiento de **Gemini Helium** (sucesor eficiente de **Gemini Hydrogen**) y la nueva agrupación del menú **`Orchestrator`** en Antigravity, tu selector bajo **Google AI Pro** queda organizado así:

| Opción en Selector UI | Estado | Perfil Técnico | Uso Recomendado |
| :--- | :--- | :--- | :--- |
| **`Orchestrator`** *(menú agrupado)* 🆕 | ✅ Activo | **3 planificadores** (`Gemini Neon`, `Gemini Carbon`, `Claude Opus 5.5`) ↔ ejecutor veloz (**Helium** / Hydrogen) | Modo principal en 1 sola conversación: `Neon` (diario / 1M tokens), `Carbon` (arquitectura crítica), `Claude Opus 5.5` (planificador multi-familia). |
| **`Gemini Neon`** (`Low`–`XHigh`) 🆕 | ✅ Activo | **1M tokens unificados (In/Out)** · ~3x más rápido que Carbon | Lectura de repositorios completos, refactorización multi-archivo y workers pesados de `/swarm`. |
| **`Gemini Carbon`** (`Low`–`High`) 🧠 | ✅ Activo | Razonamiento frontera de largo horizonte | Arquitectura pura (*Elephant* en EGM), seguridad, algoritmos complejos y `verifier` líder en `/swarm`. |
| **`Gemini Helium`** (`Minimal`–`XHigh`) 🆕 | ✅ Activo | **1M tokens**, **>40% menos tokens de salida**, **20%–30% menos coste** en código y hasta **2x más rápido** | **Nuevo ejecutor estrella (reemplaza a Hydrogen):** código diario, UI, tests y workers paralelos en `/swarm`. |
| **`Gemini Hydrogen`** (`Low`–`XHigh`) | 🟡 Transición | Predecesor directo de Helium | Respaldo/failover temporal mientras migras flujos nuevos a **Gemini Helium**. |
| **`Claude Opus 5.5` / `Sonnet 5.5`** | ✅ Activo | Contraste multi-familia (Opus también dentro de `Orchestrator`) | Revisores independientes (*Goldfish* / `verifier`) y planificación alternativa. |
| *`Gemini Argon` / `Gemini 3.8 Flash`* | ⛔ Retirados | Ya no figuran en el selector de AI Pro | Sustituidos por **Carbon/Neon** (Argon) y **Helium** (Flash 3.8 / Hydrogen). |

---

## 2. Qué Aporta `Gemini Helium` Frente a `Gemini Hydrogen`

Según el anuncio oficial de Google ([Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)), el vídeo de análisis de Salutecnia (`WKuu35r79dU`) y *Artificial Analysis (v5.1)*:

- **>40% menos tokens de salida** (nivel de pensamiento por defecto) igualando el techo de inteligencia de Hydrogen.
- **20%–30% de ahorro** en codificación en vivo y **hasta 2x más rápido** en turnos de código (`XHigh`).
- **~40% menos reversiones/cancelaciones** en ediciones de código y mayor disciplina de repositorio.
- **Ventana unificada de 1M de tokens** (1.048.576) y **5 niveles de pensamiento** (`Minimal`, `Low`, `Medium`, `High` por defecto y `XHigh`).
- **AA Intelligence Index v5.1:** **55** en `XHigh` (vs. ~50 en Hydrogen), empatando con `Claude Opus 5.5` a ~1/3 del coste por tarea.
- **Terminal-Bench 4.1:** **60.0%** (vs. 59.7% en Hydrogen).
- **Precio API de referencia:** `$1.50 / 1M` entrada y `$7.50 / 1M` salida (mismo precio por token que Hydrogen, pero menor coste real por tarea gracias a la concisión).

> [!TIP]
> **Buena práctica:** Aunque Helium es mucho más rápido y económico, en validaciones críticas de exactitud o seguridad conviene emparejarlo con un verificador independiente (**`Gemini Carbon`**, **`Gemini Neon`** o **`Claude 5.5`**).

---

## 3. Arquitectura de Coordinación: Menú `Orchestrator` vs. `/swarm-pro`

```mermaid
flowchart LR
    subgraph Modo A: Nuevo Menú Agrupado Orchestrator (1 Sesión)
        P1["Planner a elegir:<br/>⚡ Gemini Neon (1M)<br/>🧠 Gemini Carbon (Crítico)<br/>🧩 Claude Opus 5.5"] <-->|"Relevo dinámico<br/>automático"| E1["🚀 Ejecutor Veloz<br/>(Helium / Hydrogen)"]
    end

    subgraph Modo B: /swarm-pro (Enjambre Paralelo)
        C0["🎯 Coordinador<br/>(Carbon / Neon)"] --> W1["🧠 Core / Dominio<br/>Carbon · share"]
        C0 --> W2["⚡ APIs / Servicios (1M)<br/>Neon · share"]
        C0 --> W3["🚀 UI / Tests / Refactors<br/>Helium · share"]
        C0 --> V1["🛡️ Lead Verifier<br/>Carbon / Claude 5.5 · inherit"]
        W1 & W2 & W3 <-->|"Tablero (@mentions)"| V1
    end
```

---

## 4. Reglas Rápidas de Selección

1. **Día a día y proyectos web/apps completos:** `Orchestrator → Gemini Neon`.
2. **Arquitectura crítica, seguridad o bugs complejos:** `Orchestrator → Gemini Carbon` (o `Gemini Carbon` puro en diseño).
3. **Segunda perspectiva planificadora:** `Orchestrator → Claude Opus 5.5`.
4. **Workers paralelos en `/swarm`, UI, tests y velocidad pura:** **`Gemini Helium`** (`Medium` / `High` / `XHigh`) en lugar de Hydrogen.
5. **Failover continuo en `/swarm`:** `Carbon` → `Neon (XHigh)` → **`Helium (XHigh)`** → `Hydrogen` / `Claude Sonnet 5.5`.
6. **Sinergia con otras herramientas:** Combínalo con **`graphify`** (hasta 80% menos tokens en consultas estructurales) y **`egm-auditoria`** antes de entregar a producción o clientes.
