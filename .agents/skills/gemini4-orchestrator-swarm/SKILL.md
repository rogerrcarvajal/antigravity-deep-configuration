---
name: gemini4-orchestrator-swarm
description: Orquesta la familia Gemini 4 (Carbon, Neon, Helium y Hydrogen) y el nuevo menu agrupado Orchestrator (Neon, Carbon, Claude Opus 5.5) junto con enjambres paralelos (/swarm y run_workflow) en el plan Gemini Pro de Google Antigravity.
---

# Gemini 4 (Carbon · Neon · Helium) Orchestrator & Swarm Pro

Habilidad maestra para aprovechar al máximo la nueva alineación de modelos en tu plan **Google AI Pro**: **`Gemini Carbon`**, **`Gemini Neon`**, **`Gemini Helium`** (nuevo sucesor veloz y eficiente de **`Gemini Hydrogen`**), **`Claude Opus 5.5` / `Sonnet 5.5`**, el **nuevo menú agrupado `Orchestrator`**, y el despliegue paralelo con **`/swarm`** y **`run_workflow`**.

---

## 1. Mapa Actualizado del Selector en Antigravity (Google AI Pro)

Alineado con el menú agrupado actual de Antigravity y el lanzamiento oficial de **Gemini Helium** (diciembre 2026):

| Modelo / Opción en UI | Estado | Perfil Técnico Clave | Rol Ideal en Ingeniería |
| :--- | :--- | :--- | :--- |
| **`Orchestrator`** *(menú agrupado)* 🆕 | ✅ Activo | **Planner + Ejecutor dinámico en la misma sesión** (3 opciones de planificador: **`Gemini Neon`**, **`Gemini Carbon`**, **`Claude Opus 5.5`**) | **Modo Principal por Defecto:** El planificador diseña y supervisa; el ejecutor veloz (**Helium** / Hydrogen) edita código y corre tests sin cambiar de modelo manualmente. |
| **`Gemini Neon`** (`Low` / `Medium` / `High` / `XHigh`) 🆕 | ✅ Activo | **1M tokens unificados (In/Out)**, ~3x más rápido que Carbon | **Programación Compleja y Repositorios Grandes:** Planificador ágil, análisis multi-archivo y workers de lógica pesada en `/swarm`. |
| **`Gemini Carbon`** (`Low` / `Medium` / `High`) 🧠 | ✅ Activo | Razonamiento profundo de largo horizonte | **Arquitecto Principal (*Elephant*) y Juez Crítico:** Sistemas complejos, algoritmos, seguridad y verificación líder. |
| **`Gemini Helium`** (`Minimal` / `Low` / `Medium` / `High` / `XHigh`) 🆕 | ✅ Activo | **1M tokens unificados**, **>40% menos tokens de salida** y hasta **2x más rápido** que Hydrogen (`XHigh`: **55** en AA Intelligence Index v5.1) | **Nuevo Ejecutor Estrella y Workers de `/swarm`:** Sustituye a Hydrogen como modelo principal para alta velocidad, subagentes paralelos, UI, tests y tareas cotidianas. |
| **`Gemini Hydrogen`** (`Low` / `Medium` / `High` / `XHigh`) | 🟡 Transición | Predecesor directo de Helium | Mantener solo como respaldo o compatibilidad puntual; migrar nuevos flujos a **`Gemini Helium`**. |
| **`Claude Opus 5.5` / `Sonnet 5.5`** | ✅ Activo | Contraste multi-familia (Opus ahora también en **Orchestrator**) | **Planificador Alternativo o Verificador Cruzado (*Goldfish* / `verifier`):** Auditorías imparciales de diffs y arquitectura. |
| *`Gemini Argon` / `Gemini 3.8 Flash`* | ⛔ Retirados | Ya no aparecen en el selector actual de AI Pro | Sustituidos por **Carbon/Neon** (en lugar de Argon) y **Helium** (en lugar de Flash 3.8 / Hydrogen). |

> [!NOTE]
> Los IDs exactos internos del motor de enjambres (como `gemini-4-helium-*` o las variantes de `Orchestrator`) pueden variar entre versiones de Antigravity. Consulta siempre `swarm{action:"models"}` únicamente cuando el usuario solicite iniciar un `/swarm` para verificar nombres exactos y cuotas en vivo.

---

## 2. El Nuevo Menú Agrupado `Orchestrator`

En lugar de entradas separadas para cada orquestador, Antigravity agrupa ahora la orquestación híbrida en un único submenú **`Orchestrator`** con **3 cerebros planificadores**:

1. **`Orchestrator → Gemini Neon`:** Planificación rápida con **1M de tokens unificados** + ejecución veloz. **Ideal como opción diaria por defecto.**
2. **`Orchestrator → Gemini Carbon`:** Planificación arquitectónica máxima de largo horizonte + ejecución veloz. **Ideal para sistemas críticos, migraciones delicadas o bugs difíciles.**
3. **`Orchestrator → Claude Opus 5.5`:** Planificación frontera multi-familia + ejecución veloz. **Ideal cuando quieras criterio arquitectónico de Anthropic ejecutado con eficiencia en Antigravity.**

> **Nota sobre cuota:** Al combinar un planificador de alto nivel con un ejecutor más ligero (**Helium** / Hydrogen), los modos **`Orchestrator`** reducen significativamente el consumo de tokens y el tiempo por turno frente a ejecutar toda la sesión en modo puro pesado.

---

## 3. ¿Por Qué Priorizar `Gemini Helium` sobre `Gemini Hydrogen`?

Según el anuncio oficial de Google DeepMind y benchmarks independientes (Artificial Analysis v5.1):
- **>40% menos tokens de salida** en su nivel de razonamiento por defecto manteniendo la misma puntuación de inteligencia máxima de Hydrogen.
- **20%–30% menos coste** en codificación en vivo y hasta **2x más rápido** en turnos de código (especialmente en `XHigh`).
- **40% menos reversiones/cancelaciones** de ediciones de código y mejor disciplina de repositorio (menos lecturas repetidas).
- **1M de tokens unificados** (entrada + salida) y **5 niveles de pensamiento configurables**: `Minimal`, `Low`, `Medium`, `High` (por defecto) y `XHigh`.
- **Intelligence Index v5.1:** **55** en `XHigh` (vs. ~50 de Hydrogen), empatando con `Claude Opus 5.5` a ~1/3 del coste por tarea.
- **Terminal-Bench 4.1:** **60.0%** (vs. 59.7% de Hydrogen).
- **Trade-off a vigilar:** En prompts de máxima estrictez factual, valida salidas críticas con un verificador independiente (**Carbon**, **Neon** o **Claude 5.5**).

---

## 4. Árbol de Decisión Rápido en Antigravity

```mermaid
flowchart TD
    A["Nueva Tarea en Antigravity"] --> B{"¿Alcance y Paralelismo?"}
    B -->|"Flujo diario / App web / Contexto 1M<br/>(1 sola conversación)"| C["⭐ Orchestrator → Gemini Neon<br/>Planifica Neon ↔ Ejecuta veloz"]
    B -->|"Arquitectura crítica / Seguridad / Bug grave<br/>(1 sola conversación)"| D["🏆 Orchestrator → Gemini Carbon<br/>Planifica Carbon ↔ Ejecuta veloz"]
    B -->|"Segunda opinión multi-familia<br/>(1 sola conversación)"| E["🧩 Orchestrator → Claude Opus 5.5<br/>Planifica Opus ↔ Ejecuta veloz"]
    B -->|"Tareas rápidas, UI, tests, scripts o<br/>subagentes paralelos de alto volumen"| F["⚡ Gemini Helium (Low / Medium / High / XHigh)<br/>Sustituto de Hydrogen (-40% tokens salida)"]
    B -->|"Proyecto grande divisible en 3+ frentes<br/>sin colisión de archivos"| G["🐝 /swarm-pro (Enjambre Mixto)<br/>Coord: Carbon/Neon · Workers: Neon + Helium"]
    B -->|"Lotes repetitivos sobre N archivos<br/>sin debate en tablero"| H["🔄 run_workflow (Python)<br/>parallel() + pipeline()"]
```

---

## 5. Protocolo `/swarm-pro` (Carbon · Neon · Helium · Claude 5.5)

### Paso 1: Inspección de Cuotas y Creación del Swarm
Al invocar `/swarm` o `/swarm-pro`:
```json
swarm{"action": "models"}
swarm{"action": "title", "title": "Ejecución Paralela Carbon/Neon + Workers Helium"}
```

### Paso 2: Asignación Óptima de Roles por Modelo
> [!IMPORTANT]
> Usa los nombres exactos devueltos por `swarm{action:"models"}`. Evita modelos retirados (`Argon`, `3.8 Flash`) y prioriza **`Gemini Helium`** frente a `Hydrogen` para workers ejecutores:
- **Worker de Núcleo / Arquitectura / Seguridad (`workspace: "share"`):** `Gemini Carbon (Medium/High)` o `Gemini Neon (High)`.
- **Worker de Servicios / APIs / Contexto Amplio 1M (`workspace: "share"`):** `Gemini Neon (Medium/High)`.
- **Worker de Ejecución Rápida / UI / Tests / Refactors Acotados (`workspace: "share"`):** **`Gemini Helium (Medium/High/XHigh)`** *(hasta 2x más rápido y >40% menos tokens de salida que Hydrogen)*.
- **Verifier Independiente (`workspace: "inherit"` — 1 por cada 2 a 4 autores):** `Gemini Carbon (Medium/High)` o `Claude Opus 5.5` / `Sonnet 5.5` (contraste multi-familia para auditar diffs y detectar alucinaciones o errores).

### Paso 3: Reglas Operativas y Failover
1. **Cero colisión de archivos:** Un archivo o carpeta pertenece a un único worker autor.
2. **Turno inicial:** Crea los workers con `swarm{action:"add"}`, muestra `open_board` y termina tu turno para activar `post_message`, `read_board` y `swarm_wait`.
3. **Referencias por secuencia:** Cita `#4`, `#6` en el tablero sin duplicar informes largos.
4. **Failover en caliente (`model` switch):** Si un worker se queda sin cuota, cambia su modelo sin usar `kill`:
   `Carbon` → `Neon (High/XHigh)` → **`Helium (XHigh)`** → `Hydrogen (High/XHigh)` / `Claude Sonnet 5.5`.
5. **Merge obligatorio antes de `kill`:** Integra los cambios de `workspace: "share"` o `"branch"` antes de eliminar cualquier worker.

---

## 6. Referencias Detalladas

- [references/model-tiers-and-quotas.md](references/model-tiers-and-quotas.md): Comparativa técnica **Gemini Helium vs. Hydrogen**, benchmarks, nuevo menú **Orchestrator** y cadena de failover.
- [references/swarm-playbooks.md](references/swarm-playbooks.md): Playbooks actualizados con **`Orchestrator` agrupado**, **`Gemini Helium`** y enjambres `/swarm`.
