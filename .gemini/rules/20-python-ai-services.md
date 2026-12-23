# 20 - Directrices para Aplicaciones Python, Agentes Inteligentes e Integración de Modelos LLM

Aplica a proyectos o módulos en Python (`*.py`), tanto en aplicaciones web funcionales locales/VPS como en sistemas con modelos de IA o adaptación de repositorios externos.

---

## 1. Gestión del Entorno, Paquetes y Runtime
- **Runtime:** Python 3.11+ o 3.12+ con tipado moderno (`str | None`).
- **Respeto al Gestor del Proyecto:** En repositorios existentes o adaptados, respetar su `requirements.txt` o `pyproject.toml` original. En proyectos nuevos, usar el gestor que prefiera el usuario (`venv` + `pip`, `uv` o `poetry`).

---

## 2. Desarrollo Web Seguro, Asíncrono y Validación con Pydantic v2
- **Proporcionalidad:** Usar FastAPI, Flask, Django o scripts puros según la naturaleza real del proyecto acordada con el usuario (no forzar microservicios complejos si es una utilidad o app web directa).
- **Async-First en Operaciones I/O:** Cuando se utilice FastAPI o llamadas a APIs/LLMs, emplear `async def` y clientes no bloqueantes (`httpx`, `asyncpg`).
- **Validación de Datos:** Validar entradas de usuario y esquemas con `pydantic.BaseModel` para garantizar seguridad y contratos claros.

---

## 3. Buenas Prácticas con Modelos LLM, Agentes y Adaptación Cross-LLM
- **Portabilidad y Adaptación (Claude / OpenAI → Gemini / Antigravity):**
  - Al adaptar proyectos provenientes de otros ecosistemas (como Claude Work / Anthropic SDK u OpenAI), desacoplar el cliente LLM detrás de un adaptador limpio o variables en `.env` (`GEMINI_API_KEY`, `MODEL_NAME`), preservando intacta la funcionalidad completa y seguridad de la aplicación original.
- **Orquestación de Agentes (cuando el proyecto lo requiera):**
  - Separar planificación, herramientas tipadas (con esquemas validados) y evaluación.
  - Definir `max_iterations`, timeouts y manejo de errores con reintentos controlados para evitar bucles infinitos o gastos innecesarios de tokens/API.
- **Persistencia Proporcional:**
  - Usar SQLite, PostgreSQL estándar o almacenamiento local según la escala del proyecto; reservar `pgvector`/Redis únicamente cuando el usuario solicite búsqueda vectorial o caché distribuida.

---

## 4. Despliegue Cloud y Contenedores (ESTRICTAMENTE OPT-IN / BAJO DEMANDA)
> [!IMPORTANT]
> **Política de Costo Cero por Defecto:**
> Las aplicaciones Python se configuran por defecto para ejecución **100% local o en servidor propio** sin asumir costos de nube pública.

- **Solo cuando el usuario solicite explícitamente despliegue en contenedores o nube (GCP / AWS / PaaS):**
  - Aplicar configuración 12-Factor vía `.env`, puerto configurable `${PORT:-8080}`, endpoint `/health` y `Dockerfile` multi-stage con usuario no root (`appuser`).
  - **Prohibido** generar configuraciones de GCP Cloud Run o pipelines cloud si el usuario no eligió expresamente ese destino.
