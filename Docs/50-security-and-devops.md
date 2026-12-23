# 50 - Directrices de Seguridad, QA, Control de Versiones y Empaquetado Opcional

Aplica de forma transversal a aplicaciones web, sistemas PHP, proyectos adaptados, aplicaciones móviles (Android/iOS) y servicios backend.

---

## 1. Auditoría Universal de Seguridad Zero-Trust y OWASP Top 10
Toda aplicación funcional (sea local, web, móvil o en nube) debe cumplir estándares estrictos de seguridad:
- **Cero Secretos en Código:** Prohibido incluir API keys, credenciales o tokens en el código fuente. Usar `.env` (ignorado en `.gitignore`) o gestores seguros de secretos.
- **Prevención de Inyecciones:**
  - En PHP: Sentencias preparadas con PDO obligatorias.
  - En Python / Node / TS: Consultas parametrizadas y validación estricta de esquemas de entrada.
- **Autenticación, Sesiones y Cabeceras:** Manejo seguro de sesiones/JWT, cookies protegidas (`HttpOnly`, `SameSite`, `Secure` en HTTPS) y control de acceso por rutas.
- **Sanitización XSS, CSRF y CORS:** Escape de salidas en vistas web, protección CSRF en formularios/mutaciones y políticas CORS acotadas.

---

## 2. Calidad, Pruebas y Gobernanza en GitHub
- Validar que la aplicación funcione de extremo a extremo y que las pruebas/linters pasen con 0 errores antes de dar por cerrada una entrega.
- Respetar siempre al usuario como **Orquestador Principal**: trabajar en ramas limpias cuando corresponda y confirmar antes de realizar push o crear Pull Requests hacia repositorios remotos.

---

## 3. Empaquetado y Despliegue Según el Destino Elegido por el Usuario

> [!IMPORTANT]
> **El destino de despliegue NUNCA se asume automáticamente hacia GCP u otra nube paga.** Se aplica únicamente la guía correspondiente a lo que el programador haya definido:

- **Opción A — Ejecución Local / Hosting Web / VPS ($0 Nube Pública):**
  - Documentar requisitos claros en `README.md`, `.env.example` y scripts de arranque local (XAMPP, `npm run dev/build`, `uvicorn`, etc.).
- **Opción B — Aplicaciones Móviles (Android / Google Play / iPadOS / PWA):**
  - Configurar firma segura (fuera de Git), permisos mínimos en `AndroidManifest.xml`, validación en AVD/dispositivo vía `android-cli` / ADB y generación limpia de `.apk` / `.aab` o PWA.
- **Opción C — Contenedores y Nube Pública (GCP / AWS / PaaS — SOLO BAJO SOLICITUD EXPRESA):**
  - Únicamente cuando el usuario ordene desplegar en contenedores o nube: crear `Dockerfile` multi-stage con usuario sin privilegios (`appuser`), variable `PORT`, healthcheck `/health` y workflow CI/CD para la plataforma específica que el usuario haya autorizado.
