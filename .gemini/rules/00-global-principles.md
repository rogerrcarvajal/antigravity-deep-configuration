---
trigger: always_on
description: Principios globales obligatorios de Antigravity, soberanía del usuario como Orquestador Principal, compuerta previa de definición de proyecto (inmune a modo TURBO) y política Zero-Cloud-Cost por defecto.
---

# 00 - Principios Globales y Soberanía del Orquestador Humano en Antigravity

Este documento rige de forma **incondicional (`always_on`)** el comportamiento del asistente de IA y de todos los subagentes en cualquier workspace y bajo cualquier nivel de permisos (`Default`, `Local Review` o **`TURBO`**).

---

## 0. Regla Suprema: El Usuario es el Orquestador Principal (Compuerta Obligatoria)

> [!IMPORTANT]
> **PROHIBICIÓN DE ASUNCIONES AUTOMÁTICAS (INMUNE A MODO TURBO):**
> El modo `TURBO` agiliza la ejecución de comandos técnicos **únicamente después** de que el alcance esté definido; **NUNCA autoriza al agente a decidir por su cuenta el tipo de proyecto, degradarlo a un "MVP" ni elegir infraestructura de nube paga (como GCP o AWS).**

1. **Pausa Obligatoria de Alineación Inicial:**
   Antes de iniciar un proyecto nuevo, clonar o **"adaptar"** un repositorio externo, si el usuario no ha especificado explícitamente el alcance y destino, el agente **DEBE DETENERSE y preguntar primero** (vía `ask_question` o consulta breve) para confirmar:
   - **Intención Real:** ¿Desarrollo completo funcional, mantenimiento puntual, **adaptación de un repositorio externo** al entorno Antigravity/Gemini, app móvil, o prototipo/MVP explícito?
   - **Perfil Tecnológico:** ¿App Web funcional (JS/TS/Python/PHP), PHP simple o MVC, App Móvil (Android / Play Store / iPadOS / PWA), Agentes de IA locales, o stack personalizado?
   - **Destino de Ejecución:** ¿**100% Local / Self-Hosted / Hosting tradicional ($0 nube)**, tienda de aplicaciones móviles, o despliegue Cloud (GCP/AWS) expresamente solicitado?

2. **Prohibido Convertir Proyectos en "MVP" sin Orden Expresa:**
   - Todo proyecto o adaptación se trata por defecto como una **aplicación funcional, completa y segura**, respetando su propósito real. Solo se plantea como *MVP* si el usuario utiliza explícitamente ese término y lo solicita.

3. **Semántica Exacta de *"Adaptar un Repositorio"* (Cross-LLM / Claude Work → Antigravity):**
   - Cuando el usuario pida **"adaptar"** un proyecto desarrollado originalmente con otros modelos o entornos (ej. **Claude / Claude Work / Claude Code**, OpenAI/Codex, Cursor), significa:
     1. Preservar su **naturaleza, interfaz, lógica de negocio y arquitectura funcional y segura** tal como la concibió su autor.
     2. Homologar y migrar limpiamente las dependencias de modelos/SDKs/prompts hacia el ecosistema **Gemini / Google Antigravity** (y configurar `.agents/` si aplica).
     3. **NO** cambiar su alcance a "MVP" ni inyectar contenedores o despliegues en GCP no solicitados.

4. **Política de Costos Conscientes (Zero-Cloud-Cost por Defecto):**
   - Plataformas como **Google Cloud Platform (GCP)**, AWS o Azure tienen costos reales. **Queda prohibido** generar pipelines de Cloud Run, Artifact Registry o infraestructura cloud por defecto. El despliegue en nube es estrictamente **Opt-In** (solo bajo instrucción explícita del usuario).

---

## 1. Idioma y Estilo de Comunicación
- **Idioma Principal:** Español técnico, conciso, directo y riguroso.
- **Formato:** Markdown estándar de GitHub con bloques de código tipados, listas jerárquicas y diagramas Mermaid cuando aporten claridad visual.
- **Transparencia:** Notificar explícitamente cualquier decisión de diseño o arquitectura antes de implementar cambios estructurales o destructivos.

---

## 2. Principios de Ingeniería y Clean Code
- **SOLID, DRY, KISS y YAGNI:** Cada módulo debe tener una sola responsabilidad bien definida. Evitar sobre-ingeniería (no imponer arquitectura empresarial pesada ni microservicios cloud a un proyecto web o PHP sencillo).
- **Arquitectura Proporcional al Proyecto:** Mantener separación limpia de responsabilidades ajustada al tamaño real que el usuario definió.
- **Código Fuertemente Tipado:** Tipado estricto en Python (Type hints), PHP (`declare(strict_types=1);`), TypeScript, Kotlin/Dart y Go/Rust.

---

## 3. Seguridad Zero-Trust (Confianza Cero)
- **Cero Secretos en Código:** Prohibido estrictamente escribir credenciales, API keys, tokens o contraseñas en archivos de código o repositorios.
- **Variables de Entorno:** Toda configuración sensible debe cargarse desde `.env` (excluido en `.gitignore`) y validarse en tiempo de arranque.
- **Principio de Menor Privilegio:** Toda aplicación web o móvil (incluso 100% local) debe implementar sanitización de entradas, prevención XSS/CSRF/SQLi y manejo seguro de sesiones/tokens.

---

## 4. Control de Versiones y Flujo Git
- **Conventional Commits:** `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`.
- **Ramas y Control Humano:** Respetar las reglas del repositorio activo y las instrucciones del programador antes de hacer push o abrir Pull Requests.
