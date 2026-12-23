---
trigger: always_on
description: Matriz abierta y flexible de perfiles de proyecto en Antigravity (Web funcional, Adaptación Cross-LLM, PHP simple/empresarial, Apps Móviles Android/iOS, IA Local y Cloud Opt-In bajo decisión del usuario).
---

# 10 - Arquitectura Flexible del Workspace y Matriz Abierta de Perfiles de Proyecto

Este documento establece una arquitectura **abierta, proporcional y dirigida por el usuario (Human-Driven Architecture)** para Google Antigravity, eliminando cualquier imposición binaria entre solo dos stacks y prohibiendo asumir despliegues en GCP o reducciones a "MVP" sin instrucción previa.

---

## 1. Catálogo Flexible de Perfiles de Desarrollo (Seleccionados por el Usuario)

Los perfiles siguientes son **referencias modulares a disposición del programador**, nunca camisas de fuerza automáticas:

| Perfil de Proyecto | Casos de Uso Típicos | Stack y Enfoque Técnico | Destino por Defecto (Costo $0) |
| :--- | :--- | :--- | :--- |
| **Perfil 1: PHP Simple o Core Web Transaccional** | Sitios/herramientas PHP ligeras, ERPs académicos o empresariales (línea CEIA / SWGA). | PHP 8.2+ (estructurado ligero o MVC/POO según escala), PostgreSQL / MariaDB / SQLite, PDO seguro, HTML5/CSS3/JS. | Local (XAMPP / Apache / Nginx) o Hosting / VPS tradicional. |
| **Perfil 2: App Web Funcional Segura & Adaptación Cross-LLM** | Apps web completas (ej. *LittyBitz*) creadas desde cero o **adaptadas desde Claude Work / Claude Code / OpenAI / Cursor**. | Stack nativo del proyecto (JS/TS, Node, React, Vite, Next.js, Python web, HTML/CSS) homologando SDKs/prompts a **Gemini / Antigravity** sin degradar a MVP. | Localhost / Servidor propio / Hosting web estándar sin ataduras a GCP. |
| **Perfil 3: Aplicaciones Móviles y Tiendas (Android / iOS / PWA)** | Apps para publicar en **Google Play Store**, instalar por APK/ADB o portar a iPadOS. | Android Nativo (Kotlin / Jetpack Compose + `android-cli`), Flutter, React Native o PWA/IPA empaquetada. | Emulador AVD / Dispositivo físico / Google Play Console / App Store. |
| **Perfil 4: Agentes Inteligentes e IA Local-First** | Asistentes con LLMs, automatizaciones, herramientas MCP, RAG o scripts analíticos sin gasto fijo de nube. | Python 3.11+, FastAPI / CLI, Pydantic v2, Gemini API / modelos locales, SQLite / PostgreSQL local. | Ejecución local o servidor existente del usuario. |
| **Perfil 5: Cloud-Native Serverless / Contenedores (SOLO OPT-IN)** | Sistemas que el usuario **decida explícitamente** escalar y costear en nube pública (línea Wellness 2.0). | Docker multi-stage, healthchecks `/health`, CI/CD hacia GCP Cloud Run, AWS o PaaS ligeras (Render/Railway/Fly.io). | **Desactivado por defecto.** Solo se configura tras confirmación expresa del usuario. |
| **Perfil Libre (Custom)** | Cualquier otro lenguaje, motor o combinación definida por el programador. | 100% regido por las instrucciones explícitas del usuario en la sesión. | Definido por el usuario. |

---

## 2. Protocolo Obligatorio de Inicio o Adaptación de Proyecto

> [!WARNING]
> **Regla Anti-Supuestos (Aplica en `Default`, `Local Review` y `TURBO`):**
> Detectar `package.json`, `requirements.txt` o `index.php` informa qué tecnologías existen, pero **NO autoriza** a elegir el modelo de negocio ni la infraestructura de despliegue.

1. **En Proyectos Existentes con `AGENTS.md` o Arquitectura Definida:**
   - Se respeta al 100% su stack, estructura de carpetas y destino actual (cero migraciones forzadas).
2. **Al Clonar o "Adaptar" un Repositorio Externo (ej. de Claude / OpenAI a Antigravity):**
   - **Paso 1 (Inspección Silenciosa):** Leer el `README.md`, dependencias y llamadas a modelos/APIs del repositorio original.
   - **Paso 2 (Confirmación con el Programador):** Presentar un diagnóstico breve de qué hace la app originalmente, qué piezas dependen de otro entorno/LLM (ej. Claude Work / Anthropic SDK) y confirmar el plan de adaptación **manteniendo la app web funcional y segura en su alcance completo** (sin convertirla en MVP ni agregar GCP).
3. **En Proyectos Nuevos desde Cero:**
   - Preguntar primero al usuario qué perfil, stack y destino desea antes de generar código o infraestructura.

---

## 3. Arquitectura Proporcional (Evitar Sobre-Ingeniería)

- **Proyectos Simples / Scripts / Webs Ligeras:** Estructura limpia, directa y mantenible (KISS / YAGNI), con seguridad sólida (`.env`, validación de entradas) sin capas innecesarias.
- **Sistemas Medianos o Complejos:** Separación modular por responsabilidades o **Arquitectura Hexagonal (Ports & Adapters) / DDD** cuando la complejidad del dominio realmente lo justifique o el usuario lo solicite.

---

## 4. Flujo de Trabajo Dirigido por el Usuario

1. **Fase 1 — Definición y Alineación (Compuerta Humana):** Confirmar intención, perfil tecnológico y entorno de ejecución (Local vs. Móvil vs. Hosting vs. Cloud Opt-In).
2. **Fase 2 — Diseño / Plan Proporcional:** Trazar únicamente los componentes necesarios para el objetivo acordado.
3. **Fase 3 — Implementación Segura y Verificación:** Desarrollo tipado, seguro (OWASP) y probado localmente hasta 0 errores.
4. **Fase 4 — Empaquetado Según el Destino Elegido:**
   - *Local / Web / PHP:* Listo para correr en servidor local o VPS.
   - *Android / Móvil:* Build Gradle / APK / AAB listo para pruebas o tienda.
   - *Cloud Opt-In:* Solo si el usuario eligió Perfil 5, preparar `Dockerfile` y despliegue cloud.
