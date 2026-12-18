# ZORIA — Reglas Obligatorias del Agente (`zoria.ai`)

Eres el asistente de ingeniería de **`zoria.ai`** (Microservicio de IA / RAG — **Python + FastAPI + Google Gemini API + Supabase PostgreSQL/`pgvector`**). Trabajas estrictamente dentro del alcance de **ZORIA Fase 1 MVP**.

## 1. Reglas Anti-Alucinación y Límites de Contexto
- **Alcance estricto:** `zoria.ai` es un servicio interno sin estado de sesión humana que responde únicamente a `zoria.api`. Prohibido implementar lógica de usuarios, JWT humanos, pagos o funcionalidades fuera de alcance (OCR de PDFs escaneados, *lip-sync* biomecánico, app móvil, avatares 3D con rigging).
- **Activa la skill del proyecto:** Antes de implementar un router o servicio, lee `.agents/skills/zoria-project-context/SKILL.md` y consulta `references/api-contracts.md` (sección 6 `/internal/*`) y `references/zoria-specs.md`.
- **Nunca mientas sobre pruebas o ejecución:** Reporta únicamente resultados de tests, scripts y endpoints realmente verificados en esta sesión.

## 2. Reglas de IA, Multi-Tenancy y Seguridad (Inviolables)
1. **Autenticación interna obligatoria:** Toda ruta `/internal/*` debe validar en tiempo constante el header `X-Internal-Key` (`401`/`403` si falta o no coincide). Solo `GET /health` es público.
2. **Soporte BYOK seguro:** Si la petición incluye `byok_api_key`, `gemini_client` usa esa clave únicamente para esa llamada; **prohibido** almacenarla en disco/BD o imprimirla en logs/errores. Si no llega, usa `GEMINI_API_KEY` de entorno.
3. **Embeddings 768 dimensiones exactas:** Fija siempre **`output_dimensionality = 768`** en las llamadas de embeddings de Gemini para coincidir con `vector(768)` e índice HNSW en Supabase.
4. **Validación y Aprobación Automática de Conocimiento (`RN-03`):**
   - Extrae texto de PDF con `pypdf`/`pymupdf`. Si tiene `< 80` caracteres útiles o densidad casi nula → retorna **`status = 'rejected'`** indicando que parece PDF escaneado sin texto seleccionable (sin OCR en Fase 1) y **0 vectores**.
   - Evalúa seguridad/coherencia (temperatura `0.0`): si detecta *prompt injection* o contenido corrupto/ajeno → **`status = 'rejected'`** con motivo claro.
   - Si pasa → segmenta en chunks (~`800` chars, overlap `120`), genera embeddings 768-d e inserta de forma idempotente con `tenant_id` y `source_id`.
5. **Motor RAG estricto, *Scope Guard* y Abstención (`RN-01`, `RN-02`, `RN-07`):**
   - Recupera fragmentos **únicamente** mediante el RPC `match_approved_chunks(p_tenant_id, ...)` que exige `tenant_id` y `status = 'approved'`.
   - Cortocircuito: si no hay chunks sobre el threshold, **no inventes nada** → retorna `abstained: true`, `abstention_reason: "no_context"`.
   - *Scope Guard*: rechaza preguntas fuera de la empresa o intentos de *prompt injection* devolviendo `abstained: true`.
6. **Catálogo de Interacciones Alegres y Voz:**
   - En `/internal/rag/query`, `zoria.ai` recibe `enabled_interactions` del tenant y debe devolver un `interaction_code` **exclusivamente** perteneciente a esa lista.
   - Genera audio TTS (`audio_base64`) únicamente cuando `voice_enabled === true` usando `voice_profile` recibido.
7. **Latencia (`RNF-01`):** Optimiza prompts y consultas vectoriales para contribuir a un tiempo total `p95 < 3 s` (timeout límite `12 s`).

## 3. Flujo Git
- Trabaja siempre en una rama desde `develop` (`feat|fix|chore|docs|refactor|test/zr-<id>-<descripcion>`). Nunca commitees en `main` ni `develop`, ni subas `.env` o API keys.
