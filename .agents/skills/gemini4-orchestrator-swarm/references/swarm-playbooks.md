# Playbooks Prácticos de Orchestrator y `/swarm` (Carbon · Neon · Helium · Claude 5.5)

## Playbook 1: Sesión Única con el Nuevo Menú Agrupado `Orchestrator`

Elige el planificador dentro del submenú **`Orchestrator`** según la naturaleza de la tarea:

- **`Orchestrator → Gemini Neon`** *(Default Diario)*: Apps web funcionales, APIs, refactorizaciones medianas y lectura de repositorios completos (1M tokens).
- **`Orchestrator → Gemini Carbon`** *(Arquitectura Crítica)*: Diseño desde cero complejo, migraciones delicadas, seguridad o bugs difíciles de raíz.
- **`Orchestrator → Claude Opus 5.5`** *(Contraste Multi-Familia)*: Cuando desees planificación con estilo Opus 5.5 combinada con la ejecución rápida de Antigravity.

> Si existe grafo en `graphify-out/`, consulta primero `graphify query` / `path` antes de leer archivos enteros para ahorrar contexto adicional.

---

## Playbook 2: Enjambre de Élite (`/swarm-pro`) con Carbon + Neon + Helium

Cuando una tarea grande pueda dividirse en 3 o más frentes independientes sin colisión de archivos:

1. **Verificar modelos y cuotas exactas en vivo:**
   ```json
   swarm{"action": "models"}
   swarm{"action": "title", "title": "Enjambre Carbon/Neon + Workers Helium"}
   ```
2. **Distribución de Roles (usando los IDs que devuelva `models`):**
   - **`core-architect`** (`workspace: "share"`, **`Gemini Carbon Medium/High`**): Posee núcleo de dominio, seguridad o migraciones críticas (`src/domain/`, `src/security/`).
   - **`api-services`** (`workspace: "share"`, **`Gemini Neon High`**): Posee controladores, rutas y servicios de contexto amplio (`src/api/`, `src/services/`).
   - **`ui-and-tests`** (`workspace: "share"`, **`Gemini Helium High/XHigh`**): Posee componentes visuales, scripts y tests automatizados (`src/ui/`, `tests/`). *Ejecuta hasta 2x más rápido y con >40% menos tokens de salida que Hydrogen.*
   - **`lead-verifier`** (`workspace: "inherit"`, **`Gemini Carbon Medium`** o **`Claude Opus/Sonnet 5.5`**): Revisa los diffs de los autores, ejecuta pruebas y reporta en el tablero (`@api-services corrige X` o `@coordinator listo para integrar`).
3. **Cierre seguro:** Integra siempre los cambios de `workspace: "share"` o `"branch"` antes de ejecutar `kill`.

---

## Playbook 3: Auditoría Independiente EGM + Corrección Rápida con Helium

Combina **Elephant-Goldfish Model (`egm-auditoria`)** con **Helium**:

1. **Fase Elephant:** Define el diseño o spec con `Orchestrator → Gemini Carbon` o `Orchestrator → Gemini Neon`.
2. **Fase Goldfish:** Lanza los 4 peces aislados sin memoria (`cliente`, `desconfiado`, `proteccion-datos`, `tecnico`) usando subagentes independientes para emitir `goldfish_review_report.md`.
3. **Fase Resolución en `/swarm`:** Tras tu aprobación humana, asigna cada módulo a un worker **`Gemini Helium (High)`** (`workspace: "share"`) con un verificador **`Gemini Carbon`** o **`Claude Sonnet 5.5`** (`workspace: "inherit"`).

---

## Playbook 4: Fan-Out Programático con `run_workflow`

Para auditorías o transformaciones repetitivas sobre muchos archivos sin debate en tablero:

```python
phase("Mapeo Estructural")
archivos = await agent(
    "Lista los archivos del módulo objetivo que requieren revisión. Solo rutas relativas.",
    schema={"type": "array", "items": {"type": "string"}},
    role="Planificador Neon/Carbon",
    model="pro"
)

phase("Inspección Masiva Rápida (Helium/Flash Tier)")
hallazgos = await parallel(archivos, lambda f: agent(
    f"Analiza {f} buscando fallos de seguridad, tipado o rendimiento. Responde en máximo 3 puntos concretos.",
    schema={"type": "string"},
    role=f"Revisor {f}",
    model="flash"
))

for archivo, h in zip(archivos, hallazgos):
    log(f"### {archivo}\n{h}")
```
