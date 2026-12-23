---
name: swarm-pro
description: Despliega un enjambre coordinado (/swarm) con Carbon/Neon para arquitectura y Gemini Helium (sucesor de Hydrogen) para ejecucion paralela rapida, usando gemini4-orchestrator-swarm.
---

# Workflow: swarm-pro

Sigue la skill `gemini4-orchestrator-swarm` (y la skill interna `swarm`) para estructurar y lanzar un equipo de agentes en paralelo aprovechando **Gemini Carbon**, **Gemini Neon**, **Gemini Helium** y **Claude 5.5**:

1. **Verifica cuotas y IDs exactos** con `swarm{action:"models"}` (prioriza **`Gemini Helium`** sobre Hydrogen y evita modelos retirados como Argon o 3.8 Flash).
2. **Divide la tarea sin colisiones de archivos:** asigna módulos críticos a **`Gemini Carbon`** o **`Gemini Neon`**, ejecución rápida/UI/tests a **`Gemini Helium`** (`workspace: "share"`), y al menos un **`verifier`** (`workspace: "inherit"`, en **`Gemini Carbon`** o **`Claude Opus/Sonnet 5.5`**).
3. **Nombra el swarm** con `swarm{action:"title"}` y lanza los workers con briefs autocontenidos.
4. **Muestra el enlace `open_board`** al usuario al final del turno de creación y coordina mediante `swarm_wait` y `read_board`.
