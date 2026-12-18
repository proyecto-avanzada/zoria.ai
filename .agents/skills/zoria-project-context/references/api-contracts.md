# Contratos de API (REST-01 + Comunicación Interna IA) — ZORIA

**Versión:** 1.2 (Planes 1m/6m/1a, Trial 3 días, Checkout, BYOK, Catálogo Interacciones y Voz)  
**Prefijo API Central (`zoria.api`):** `/api`  
**Prefijo Microservicio IA (`zoria.ai`):** `/internal`  

---

## 1. Convenciones globales

### Formato de error estándar (`zoria.api`)
```json
{
  "statusCode": 402,
  "error": "Payment Required",
  "message": "Tu prueba gratuita no permite publicar el widget fuera de Zoria. Elige un plan para activarlo.",
  "code": "TRIAL_EXTERNAL_OUTPUT_BLOCKED"
}
```

### Headers estándar
- **Rutas privadas (`/api/admin/*`, `/api/super-admin/*`):** `Authorization: Bearer <jwt_token>`
- **Rutas internas (`zoria.api` → `zoria.ai`):** `X-Internal-Key: <INTERNAL_API_KEY>`
- **Widget `iframe` (`/api/public/chat/query` con `channel: "widget"`):** `X-Widget-Session: <widgetSessionToken>`
- **Idempotencia en operaciones críticas:** `Idempotency-Key: <uuid>` (`POST /api/auth/register`, `POST /api/admin/billing/checkout`, `POST /api/admin/knowledge/*`, `POST /api/admin/avatar/generate`, `POST /api/admin/onboarding/finalize`).

---

## 2. Salud y API Pública (`zoria.web` ↔ `zoria.api`)

### 2.0 `GET /api/health`
Retorna `{ "status": "ok" | "degraded", "database": "up", "aiService": "up", "timestamp": "..." }`.

### 2.1 `GET /api/public/plans`
Lista el catálogo de planes disponibles con sus límites, gestos permitidos, voces y precios para `monthly`, `semiannual` (6 meses pago único) y `annual` (1 año pago único), en modalidad `platform` y `byok`.

### 2.2 `GET /api/public/interactions`
Lista el catálogo maestro de interacciones alegres disponibles (3 base + 12 elegibles).

### 2.3 `GET /api/public/tenants/:slug`
Obtiene configuración pública para `/z/:slug`.
- **Bloqueo Trial:** Si `subscription_status !== 'active'` o `is_public_active === false` o `is_suspended === true` → **`403` / `404`** (bloqueado salir fuera de Zoria durante trial o vencimiento).
- **Respuesta `200 OK`:** Incluye `branding`, `avatarConfig`, `enabledInteractions`, `voiceConfig` (`enabled`, `voiceProfile`), y `contactChannels`.

### 2.4 `GET /api/public/widget/:widgetKey/config` (Handshake `Origin` para `iframe`)
- Verifica `subscription_status === 'active'`, plan activo con cupo de dominios y que el `Origin` real coincida con `allowed_domains` (`is_active = true`).
- Si está en `trial` o vencido → `402` (`TRIAL_EXTERNAL_OUTPUT_BLOCKED`). Si el dominio no está autorizado → `403` (`WIDGET_ORIGIN_NOT_ALLOWED`).
- Retorna `{ "widgetSessionToken": "...", "tenant": { ... } }`.

### 2.5 `POST /api/public/chat/query`
Endpoint síncrono del chat público (`channel: "web" | "widget"`).
- **Request:** `{ "channel", "slug", "widgetKey", "sessionId", "clientMessageId", "message", "enableVoiceResponse": false }`
- **Response `200 OK`:**
  ```json
  {
    "answer": "¡Con gusto! Nuestro horario de atención es de lunes a viernes de 8:00 a.m. a 6:00 p.m.",
    "abstained": false,
    "interactionCode": "asentimiento_amable",
    "audioBase64": null,
    "contactChannels": null,
    "latencyMs": 1120
  }
  ```
- **Errores:** `400` (mensaje vacío/`>1000`), `402` (cuota mensual excedida o plan vencido), `403` (origen/token widget inválido), `429` (rate limit o consulta paralela activa en misma `sessionId`).

---

## 3. Autenticación y Verificación Empresarial (`zoria.web` ↔ `zoria.api`)

### 3.1 `POST /api/auth/register`
Registra empresa real + único `company_admin` e inicia verificación por correo.
- **Body:**
  ```json
  {
    "companyName": "Acme Tech S.A.S.",
    "taxId": "900123456-7",
    "slug": "acme-tech",
    "website": "https://acmetech.com",
    "country": "CO",
    "sector": "Tecnología",
    "phone": "+573001234567",
    "fullName": "Laura Gómez",
    "email": "laura@acmetech.com",
    "password": "PasswordSegura123!",
    "captchaToken": "..."
  }
  ```
- **Reglas:** Valida CAPTCHA, bloquea correos gratuitos/desechables, verifica unicidad normalizada de `companyName`, `taxId`, `slug` y `email` (`409 Conflict`). Inicia en `pending_verification`.

### 3.2 `POST /api/auth/verify-email`
- **Body:** `{ "token": "..." }`
- **Efecto:** Activa el **Trial de 3 días** (`subscription_status = 'trial'`, `trial_ends_at = +3d`, `grace_delete_at = +10d`) y emite JWT de sesión.

### 3.3 `POST /api/auth/login`, `GET /api/auth/me`, `PATCH /api/auth/password`
- `login` valida contraseña, estado `email_verified` y `is_active`. `password` incrementa `token_version`.

---

## 4. Panel Admin, Preview Trial, Planes y BYOK (`company_admin`)

### 4.1 Preview Interno en Trial (`POST /api/admin/preview/chat`)
Permite probar al bot y sus interacciones **dentro de Zoria** durante el trial de 3 días (hasta `50` consultas de prueba) sin exponer `/z/:slug` ni `/embed.js`.

### 4.2 Planes, Cobro y API Propia BYOK (`/api/admin/billing/*`)
- `GET /api/admin/billing/status` — Plan actual, `subscriptionStatus`, `trialEndsAt`, `graceDeleteAt`, uso mensual (`queriesUsed/maxQueries`, `sourcesUsed/maxSources`, `domainsUsed/maxDomains`, `avatarGenerationsUsed/max`), `aiKeyMode` y `aiKeyLast4`.
- `PUT /api/admin/billing/ai-key` — Body: `{ "aiKeyMode": "platform" | "byok", "apiKey": "AIza..." }`. Valida la clave contra Gemini antes de cifrarla con AES-256-GCM; nunca retorna la clave completa.
- `POST /api/admin/billing/checkout` — Body: `{ "planCode": "starter" | "growth" | "enterprise", "billingCycle": "monthly" | "semiannual" | "annual", "aiKeyMode": "platform" | "byok" }` → retorna `{ "checkoutUrl", "transactionId", "amountCents", "currency" }`.
- `POST /api/webhooks/payments` *(público firmado por la pasarela)* — Confirma pago, activa `subscription_status = 'active'` y asigna `current_period_end` (`+1m`, `+6m` o `+1y`).

### 4.3 Catálogo de Interacciones y Voz (`/api/admin/interactions`, `/api/admin/tenant/*`)
- `GET /api/admin/interactions` — Retorna las elegidas por el tenant, las 3 base y el cupo máximo según su plan (`maxCustomInteractions`).
- `PUT /api/admin/interactions` — Body: `{ "selectedCodes": ["saludo_entusiasta", "celebracion_logro", "corazon_agradecimiento"] }`. Valida contra el límite numérico del plan (`403` si excede).
- `PATCH /api/admin/tenant/branding` — Incluye `voiceProfile` (validado contra `plan.allowed_voices`).
- `PATCH /api/admin/tenant/contacts` — Canales obligatorios (`RN-02`).
- `PATCH /api/admin/tenant/publish` — Exige `subscription_status === 'active'`, >= 1 contacto y >= 1 fuente `approved` (si está en `trial` → `402`).

### 4.4 Dominios, Onboarding, Avatar y Conocimiento
- `/api/admin/domains/*` — Valida cupo `max_domains` del plan (`403` si excede).
- `/api/admin/onboarding/*` (`GET`, `POST /message`, `PATCH /summary`, `POST /finalize`, `POST /reset`).
- `/api/admin/avatar/*` (`POST /suggest`, `POST /generate` respetando `max_ai_avatar_regenerations`, `POST /upload`, `PATCH /select-preset`).
- `/api/admin/knowledge/*` (`GET` paginado, `GET /:id`, `POST /pdf` respetando `max_pdf_mb` y `max_sources` del plan + `SHA-256`, `POST /text`, `PATCH /:id`, `DELETE /:id`).
- `GET /api/admin/metrics`, `GET /api/admin/audit-logs`.

---

## 5. Super Admin (`super_admin`)

- `GET /api/super-admin/tenants?page=1&limit=20&status=...`
- `PATCH /api/super-admin/tenants/:tenantId/status` (`isSuspended`, `reason`)
- `PATCH /api/super-admin/tenants/:tenantId/plan` (soporte manual excepcional registrado en `audit_logs`)
- `POST /api/super-admin/tenants/:tenantId/reset-password`
- `GET /api/super-admin/metrics`

---

## 6. API Interna de IA (`zoria.api` → `zoria.ai` FastAPI)

Todos los endpoints exigen `X-Internal-Key`, `tenant_id` y aceptan opcionalmente `"byok_api_key": "..."` (si la empresa usa su propia API de Gemini).

- `GET /health`
- `POST /internal/onboarding/next`
- `POST /internal/avatar/suggest`
- `POST /internal/avatar/generate`
- `POST /internal/knowledge/validate-and-index`
- `POST /internal/rag/query`:
  - **Request incluye:** `"enabled_interactions": ["espera_viva", "saludo_entusiasta", ...]`, `"voice_enabled": bool`, `"voice_profile": "alegre_femenina" | null`, `"recent_history": [...]`.
  - **Response:** `{ "answer": "...", "abstained": bool, "abstention_reason": "...", "interaction_code": "saludo_entusiasta", "audio_base64": "...", "matched_source_ids": [...] }`.
