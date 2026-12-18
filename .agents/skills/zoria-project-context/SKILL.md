---
name: zoria-project-context
description: >-
  Contexto oficial, contratos /internal/*, validación IA, embeddings 768d, RAG Scope Guard y BYOK de ZORIA para zoria.ai.
  Activar siempre al diseñar o implementar routers, engines de Gemini, chunking o evaluación RAG en zoria.ai.
---

# ZORIA AI / RAG Context (`zoria.ai`)

## Cuándo usar esta skill
Actívala antes de escribir o modificar routers, servicios de Gemini, extractores PDF, validadores, RAG o pruebas de evaluación en `zoria.ai` (Python + FastAPI).

## Documentos de referencia locales
- Reglas de negocio, roles y requisitos: [zoria-specs.md](./references/zoria-specs.md)
- Contratos `/internal/*` esperados por `zoria.api`: [api-contracts.md](./references/api-contracts.md)

## Procedimiento obligatorio de desarrollo
1. **Seguridad interna y BYOK:**
   - Valida `X-Internal-Key` en tiempo constante en toda ruta `/internal/*`.
   - En `gemini_client.py`, si el request trae `byok_api_key`, úsala únicamente en esa llamada sin guardarla ni imprimirla en logs.
2. **Ingesta y Aprobación Automática (`RN-03`):**
   - PDFs digitales sin OCR: si el texto extraído tiene `< 80` caracteres útiles → retorna `status = 'rejected'` con motivo legible y `0` vectores.
   - Aplica filtro de seguridad/coherencia (temperatura `0.0`) para rechazar *prompt injection* o texto corrupto.
   - Embeddings: fija siempre **`output_dimensionality = 768`** y guarda chunks de forma idempotente (`tenant_id`, `source_id`, `chunk_index`).
3. **Motor RAG estricto (`RN-01`, `RN-02`, `RNF-07`):**
   - Consulta vectores exclusivamente vía el RPC `match_approved_chunks(p_tenant_id, ...)` garantizando `tenant_id` y `status = 'approved'`.
   - Si no hay chunks sobre el threshold → retorna `abstained: true`, `abstention_reason: "no_context"` sin inventar respuesta.
   - Aplica *Scope Guard* contra temas ajenos a la empresa o *prompt injection*.
   - Selecciona `interaction_code` **únicamente** dentro de `enabled_interactions` enviado en la petición.
   - Genera audio (`audio_base64`) solo si `voice_enabled === true`.
4. **Verificación antes de abrir PR:**
   - Ejecuta `pytest` (incluyendo batería `eval_dataset.json` de `0 %` fuga entre tenants y `0 %` alucinaciones) y verifica que `uvicorn` levante y `GET /health` devuelva `200 OK`.
