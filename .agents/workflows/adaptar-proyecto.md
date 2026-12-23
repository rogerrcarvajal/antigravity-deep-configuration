---
name: adaptar-proyecto
description: Analiza y adapta un repositorio externo (ej. creado en Claude Work, Claude Code, Cursor u OpenAI) al entorno Google Antigravity y modelos Gemini como aplicacion funcional y segura, sin convertirlo en MVP ni forzar despliegue en GCP.
---

# Workflow: adaptar-proyecto

Ejecuta una adaptación limpia, fiel y segura de un repositorio externo al ecosistema de **Google Antigravity**, respetando al usuario como Orquestador Principal:

1. **Inspección Silenciosa del Repositorio Original:**
   - Analiza `README.md`, archivos de configuración (`package.json`, `requirements.txt`, `composer.json`, `.env.example`) y carpetas de otros entornos (`.claude/`, `CLAUDE.md`, llamadas a SDKs de Anthropic/OpenAI, prompts).
2. **Diagnóstico y Confirmación con el Usuario (Compuerta Obligatoria):**
   - Resume en pocas líneas qué hace la aplicación completa, qué piezas dependen de otro modelo/entorno LLM y cómo corre localmente.
   - Confirma con el usuario el plan de adaptación antes de editar archivos.
   - **Reglas Inviolables:**
     - **NUNCA** degradar ni replantear la aplicación como un "MVP": mantener su carácter de **aplicación funcional completa y segura**.
     - **NUNCA** agregar `Dockerfile`, `cloudbuild.yaml` ni despliegues a **GCP / AWS** salvo que el usuario lo pida explícitamente.
3. **Ejecución de la Adaptación Cross-LLM y Seguridad:**
   - Homologa las integraciones de IA hacia **Gemini / Antigravity** (usando variables en `.env` sin secretos hardcodeados).
   - Verifica seguridad OWASP básica (manejo de `.env`, sanitización, dependencias sanas) y funcionamiento local completo.
