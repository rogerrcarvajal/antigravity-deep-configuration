---
trigger: model_decision
description: Orquesta la familia Gemini 4 (Carbon, Neon, Helium y Hydrogen) y el nuevo menu agrupado Orchestrator (Neon, Carbon, Claude Opus 5.5) junto con /swarm y run_workflow en el plan Google AI Pro.
---

# Gobernanza de Gemini 4 (Carbon · Neon · Helium) y `/swarm`

1. **Roles Vigentes en Google AI Pro (Dic 2026):**
   - **Menú Agrupado `Orchestrator`:** Úsalo como modo principal en sesiones únicas eligiendo el planificador según el reto: **`Gemini Neon`** (diario, 1M tokens), **`Gemini Carbon`** (arquitectura crítica y bugs complejos) o **`Claude Opus 5.5`** (contraste multi-familia), mientras el ejecutor veloz (**Helium** / Hydrogen) implementa y prueba.
   - **`Gemini Helium`** (`Minimal`, `Low`, `Medium`, `High`, `XHigh`): **Sustituto preferente de Hydrogen** para ejecución rápida, código diario, UI, tests y workers de `/swarm` (>40% menos tokens de salida, 20%–30% menos coste y hasta 2x más rápido).
   - **`Gemini Neon`** (`Low`–`XHigh`): **1M tokens unificados (In/Out)**, ~3x más rápido que Carbon; ideal para repositorios grandes y workers de lógica compleja.
   - **`Gemini Carbon`** (`Low`–`High`): Razonamiento profundo de largo horizonte (*Elephant* en EGM, seguridad y verificación líder).
   - **`Gemini Hydrogen`:** Mantener solo como respaldo/transición; **`Argon` y `3.8 Flash` ya fueron retirados** del selector AI Pro.
2. **Protocolo de Enjambre (`/swarm` y `/swarm-pro`):**
   - Cuando el usuario pida iniciar un `/swarm`, verifica primero modelos y cuotas en vivo con `swarm{action:"models"}`.
   - Divide el trabajo sin colisión de archivos (1 archivo/módulo = 1 worker autor con `workspace: "share"`).
   - Prioriza **`Gemini Helium`** para workers ejecutores rápidos, **`Gemini Neon`** para módulos de contexto amplio y **`Gemini Carbon`** o **`Claude Opus/Sonnet 5.5`** para **`verifier`** (`workspace: "inherit"`, 1 por cada 2–4 autores).
   - Ante límite de cuota, haz relevo en caliente con `swarm{action:"model", name, model}` (`Carbon` → `Neon XHigh` → `Helium XHigh` → `Hydrogen` / `Claude 5.5`) sin usar `kill`.
   - Integra siempre los cambios de `workspace: "share"` o `"branch"` antes de ejecutar `kill` sobre un worker autor.
3. **Orquestación Programática (`run_workflow`):**
   - Para procesamiento repetitivo por lotes sobre listas de archivos sin debate en tablero compartido, prefiere `run_workflow` con `parallel()` o `pipeline()`.
