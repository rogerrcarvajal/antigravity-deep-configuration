# Matriz de Modelos (Carbon · Neon · Helium · Claude 5.5) y Menú Orchestrator en AI Pro

## 1. Catálogo Vigente en Antigravity (Plan Google AI Pro — Dic 2026)

| Categoría | Modelos en Selector UI | Niveles de Pensamiento | Perfil y Ventaja Competitiva | Cuándo Elegirlo |
| :--- | :--- | :--- | :--- | :--- |
| **Menú Agrupado `Orchestrator`** 🆕 | `Gemini Neon`<br>`Gemini Carbon`<br>`Claude Opus 5.5` | Control dinámico Planner ↔ Executor | Reúne los 3 cerebros planificadores en un solo submenú desplegable, delegando ejecución veloz en **Helium** / Hydrogen sin cambiar de modelo manualmente. | **Opción por defecto en 1 sesión:** `Neon` (diario / 1M tokens), `Carbon` (arquitectura crítica), `Claude Opus 5.5` (planificador multi-familia). |
| **Frontera Profunda** | `Gemini Carbon` | `Low`, `Medium`, `High` | Máxima capacidad de razonamiento multi-paso y diseño de largo horizonte. | Arquitectura pura (*Elephant* en EGM), seguridad, algoritmos complejos y `verifier` líder. |
| **Frontera Ágil (1M)** | `Gemini Neon` 🆕 | `Low`, `Medium`, `High`, `XHigh` | **1M tokens unificados (In/Out)**, ~3x más rápido que Carbon y excelente coste/tarea. | Programación intensiva, lectura de repositorios completos y workers pesados en `/swarm`. |
| **Ejecución Ultrarrápida (1M)** | **`Gemini Helium`** 🆕 | `Minimal`, `Low`, `Medium`, `High` *(default)*, `XHigh` | Sucesor de Hydrogen: **>40% menos tokens de salida**, **20%–30% menos coste** en código en vivo, hasta **2x más rápido** y **40% menos reversiones** de ediciones. | **Caballo de batalla diario y workers de `/swarm`:** código, UI, tests, subagentes paralelos y tareas de alto volumen. |
| **Transición / Legado** | `Gemini Hydrogen` | `Low`, `Medium`, `High`, `XHigh` | Predecesor directo de Gemini Helium; aún visible temporalmente en el menú. | Respaldo/failover si hiciera falta. Priorizar **`Gemini Helium`** en todo flujo nuevo. |
| **Contraste Externo** | `Claude Opus 5.5`<br>`Claude Sonnet 5.5` | `Low`, `Medium`, `High` | Segunda familia de modelos frontera (Opus también integrado en `Orchestrator`). | Auditorías *Goldfish* (`egm-auditoria`) y rol `verifier` en `/swarm`. |
| **Retirados del Selector** | *`Gemini Argon`*, *`Gemini 3.8 Flash`* | — | Ya no aparecen en el menú actual de Google AI Pro. | Migrados: `Argon` → **`Carbon` / `Neon`**; `3.8 Flash` → **`Helium`**. |

---

## 2. Comparativa Técnica: `Gemini Helium` vs. `Gemini Hydrogen`

Datos del anuncio oficial de Google (`blog.google/.../introducing-gemini-helium/`), documentación de Antigravity y *Artificial Analysis (v5.1)* (referenciados en el vídeo de Salutecnia `WKuu35r79dU`):

| Dimensión | Gemini Hydrogen | **Gemini Helium** 🆕 | Impacto Práctico |
| :--- | :--- | :--- | :--- |
| **Ventana de contexto** | 1M tokens unificados | **1M tokens unificados** (1.048.576) | Igual capacidad masiva para código, PDF, imagen, audio y vídeo. |
| **Tokens de salida (nivel default)** | Línea base | **>40% menos tokens de salida** | Respuestas más concisas, menos saturación de contexto y menor gasto. |
| **Coste de codificación en vivo** | Línea base | **20%–30% más barato** | Mayor rendimiento de cuota en sesiones largas y `/swarm`. |
| **Velocidad de ejecución** | Rápido | **Hasta 2x más rápido** (turnos `XHigh`) | Iteraciones ágiles en pruebas, edición multi-archivo y herramientas. |
| **Reversiones / cancelaciones de código** | Línea base | **~40% menos reversiones** | Ediciones más precisas y menor fricción en bucles de corrección. |
| **Niveles de pensamiento** | `Low` – `XHigh` | **`Minimal`**, `Low`, `Medium`, `High`, `XHigh` | Recupera el modo `Minimal` para microtareas de latencia ultrabaja. |
| **AA Intelligence Index v5.1** | ~50 | **55** (`XHigh`, empata con Claude Opus 5.5) | Inteligencia de primer nivel a ~1/3 del coste por tarea. |
| **Terminal-Bench 4.1** | 59.7% | **60.0%** | Mayor solvencia en tareas agénticas de terminal y código. |
| **Precio API de referencia** | `$1.50` / `$7.50` por 1M (In/Out) | `$1.50` / `$7.50` por 1M (In/Out) | Mismo precio unitario, pero **mucho menor coste real por tarea**. |

> [!TIP]
> **Trade-off a considerar:** Aunque Helium supera claramente a Hydrogen en eficiencia, velocidad y precisión general, en auditorías estrictas de veracidad o seguridad crítica conviene acompañarlo con un verificador independiente (**`Gemini Carbon`**, **`Gemini Neon`** o **`Claude Opus/Sonnet 5.5`**).

---

## 3. Nuevo Menú Agrupado `Orchestrator`

En la interfaz actual de Antigravity, los antiguos orquestadores separados se consolidaron bajo una sola entrada **`Orchestrator`**, permitiendo elegir el cerebro planificador:

1. **`Orchestrator → Gemini Neon`**: Planificación veloz con 1M de contexto unificado. **Recomendado como estándar diario.**
2. **`Orchestrator → Gemini Carbon`**: Planificación de máxima profundidad para arquitectura crítica y bugs complejos.
3. **`Orchestrator → Claude Opus 5.5`**: Planificación multi-familia (Anthropic) combinada con la ejecución rápida integrada en Antigravity.

---

## 4. Cadena de Failover de Cuotas en `/swarm` (Sin Pérdida de Contexto)

Cuando un worker alcance su límite en una sesión intensa, cambia su modelo en caliente con `swarm{action:"model", name, model}` (verificando primero el ID exacto con `swarm{action:"models"}`):

1. **`Gemini Carbon` (`High`/`Medium`)** — Razonamiento máximo
   ↓ *failover en caliente*
2. **`Gemini Neon` (`XHigh`/`High`)** — 1M tokens, razonamiento frontera ágil
   ↓ *failover en caliente*
3. **`Gemini Helium` (`XHigh`/`High`)** — Ejecutor eficiente (-40% tokens salida)
   ↓ *respaldo / contraste*
4. **`Gemini Hydrogen` (`High`/`XHigh`)** o **`Claude Sonnet 5.5` / `Claude Opus 5.5`**.
