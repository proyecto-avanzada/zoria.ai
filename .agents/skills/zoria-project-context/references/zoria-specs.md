# Especificación de Requisitos de Software (ERS) — ZORIA

**Representante virtual inteligente para empresas**  
**Versión:** 0.6 (Planes 1m/6m/1a, Trial 3 días, BYOK, Catálogo de Interacciones y Voz)  
**Fecha:** 18 de diciembre de 2026  
**Estado:** Aprobada para arranque de desarrollo  

---

## 1. Propósito, stack y roles

### Stack tecnológico oficial
- **Frontend (`zoria.web`):** React + Vite + TypeScript (SPA con 3 superficies aisladas: `/admin/*`, `/z/:slug`, `/widget/:widgetKey` + `/embed.js`).
- **Backend Central (`zoria.api`):** Nest.js + TypeScript + **TypeORM** + Supabase (PostgreSQL + `pgvector` + Storage).
- **Microservicio de IA (`zoria.ai`):** Python + FastAPI + Google Gemini API (LLM, Embeddings, Imagen 2D y Voz/TTS según plan).

### Roles del sistema
* **Visitante / Cliente:** Usuario final anónimo en `/z/:slug` o widget embebido.
* **Administrador de empresa (`company_admin`):** Usuario único por empresa que configura datos corporativos, suscripción, API propia opcional (`BYOK`), onboarding, conocimiento, avatar, catálogo de interacciones y dominios del widget.
* **Super Administrador (`super_admin`):** Usuario de plataforma para soporte, auditoría, métricas globales y control operativo.
* **Empresario / Rep. Comercial (Fase 2):** Usuario autenticado en la app móvil en modo kiosco.

---

## 2. Reglas de negocio y restricciones

* **RN-01 — Fundamentación estricta y límite temático (*Scope Guard*):** ZORIA responde únicamente preguntas sobre la empresa asignada y fundamentadas exclusivamente en sus fuentes aprobadas.
* **RN-02 — Abstención obligatoria y derivación:** Si no hay respaldo en fuentes aprobadas o la pregunta sale del ámbito de la empresa, ZORIA se abstiene y muestra los **canales de contacto obligatorios** configurados.
* **RN-03 — Validación y aprobación automática por IA:** Toda fuente (onboarding, PDF, texto, FAQ) es evaluada por `zoria.ai` antes de indexarse. Válida → `approved` (indexada); ilegible/escaneada/maliciosa → `rejected` con motivo explícito. El `company_admin` puede deshabilitar o eliminar fuentes en cualquier momento.
* **RN-04 — Aislamiento multi-tenant:** Ningún documento, vector, clave API propia (`BYOK`), configuración o métrica de una empresa puede ser accesible desde otra organización.
* **RN-05 — Dominios autorizados del widget:** El widget solo inicializa y responde desde orígenes autorizados en `allowed_domains` hasta el tope numérico de dominios de su plan.
* **RN-06 — Procesamiento secuencial y anti-abuso:** En el chat público y widget solo se procesa **1 consulta por vez** por sesión, con *rate limiting* y cuotas mensuales según plan.
* **RN-07 — Registro empresarial real, Trial de 3 días y bloqueo de salida externa:** El registro exige datos corporativos reales (NIT/Tax ID único, web, correo corporativo verificado y CAPTCHA). Toda empresa inicia con **3 días de prueba gratuita** dentro de Zoria: puede configurar y previsualizar su bot internamente, pero **no puede habilitar `/z/:slug` público ni `/embed.js` fuera de Zoria** hasta pagar un plan. Si el trial vence y queda en desuso tras el período de gracia, la cuenta y todos sus datos se eliminan automáticamente.
* **RN-08 — Planes, ciclos de pago, BYOK e interacciones elegibles:** El precio varía según nivel de carga/complejidad, ciclo (**Mensual**, **6 meses pago único**, **1 año pago único**) y modalidad de API (`platform` vs `byok` propio más económico). Cada plan otorga un cupo numérico para que la empresa elija libremente sus gestos/interacciones favoritas del catálogo oficial y habilita o restringe los tipos de voz de la IA.
* **REST-01 — API unificada con microservicio IA interno:** `zoria.api` centraliza autenticación, cobros, cuotas y reglas de negocio, delegando el procesamiento de IA a `zoria.ai` mediante `X-Internal-Key`.

---

## 3. Requisitos funcionales

| ID | Título | Prioridad | Fase | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **RF-01** | Chat textual síncrono (1 consulta por vez) | Must | Fase 1 | Aprobado |
| **RF-02** | Avatar completo con catálogo de interacciones alegres | Must | Fase 1 | Aprobado |
| **RF-03** | Motor RAG estricto, scope guard y abstención | Must | Fase 1 | Aprobado |
| **RF-04** | Gestión de conocimiento con validación/aprobación IA | Must | Fase 1 | Aprobado |
| **RF-05** | Identidad visual y canales de contacto obligatorios | Must | Fase 1 | Aprobado |
| **RF-06** | Registro empresarial verificado, JWT (`company_admin`/`super_admin`) y aislamiento | Must | Fase 1 | Aprobado |
| **RF-07** | App móvil de presentación + *lip-sync* biomecánico avanzado | Could | Fase 2 | Planificado |
| **RF-08** | Widget embebible aislado (`iframe`) con whitelist por plan | Must | Fase 1 | Aprobado |
| **RF-09** | Onboarding corporativo guiado por IA | Must | Fase 1 | Aprobado |
| **RF-10** | Creación/selección híbrida de 1 avatar por empresa con cuota de regeneración | Should | Fase 1 | Aprobado |
| **RF-11** | Planes (1m / 6m / 1a), Trial 3 días, pasarela de pago, BYOK y purga por desuso | Must | Fase 1 | Aprobado |
| **RF-12** | Tipos de voz de la IA desbloqueables por plan | Should | Fase 1 | Aprobado |

### Criterios clave de requisitos actualizados

- **RF-02 (Catálogo de interacciones alegres e interactivas):**
  - El sistema provee 3 estados base obligatorios (`espera_viva`, `procesando`, `respondiendo`) más un **catálogo de 12 interacciones alegres y expresivas** (`saludo_entusiasta`, `celebracion_logro`, `guino_complice`, `asentimiento_amable`, `sorpresa_positiva`, `invitacion_contacto`, `pensativo_curioso`, `corazon_agradecimiento`, `apoyo_empatico`, `presentacion_marca`, `despedida_alegre`, `micro_reaccion_hover`).
  - Cada empresa elige **cualquiera** de ellas hasta el cupo de su plan (**Trial:** 2; **Starter:** 3; **Growth:** 6; **Enterprise:** todas).
  - En cada respuesta, `zoria.ai` selecciona únicamente una interacción permitida para ese tenant y `zoria.web` dispara la animación correspondiente (más micro-reacción al hover/click en Enterprise).

- **RF-06 & RF-11 (Registro empresarial, Trial 3 días, Planes 1m/6m/1a, Pasarela y BYOK):**
  - `POST /api/auth/register` exige `companyName`, `taxId` (NIT/RUC único), `slug`, `website`, `country`, `sector`, `phone`, `fullName`, correo corporativo (bloqueando dominios gratuitos/temporales), contraseña y token CAPTCHA.
  - Emite verificación por correo; al verificar inicia `trial` de **3 días** (`allows_external_output = false`).
  - Si intenta publicar `/z/:slug` para externos o activar `/embed.js` en `trial`, el sistema muestra el selector de planes (**Mensual**, **6 meses pago único**, **1 año pago único**) con opción **API Zoria (`platform`)** vs **API Propia (`byok`, cifrada AES-256-GCM)** y checkout con pasarela en modo sandbox/producción.
  - Si el trial vence y transcurre el período de gracia (ej. 7 días) sin pago, un job automático elimina la cuenta, sus vectores y sus archivos en Storage.

- **RF-12 (Tipos de voz de la IA por plan):**
  - En Trial y Starter el bot opera solo por texto.
  - En Growth se habilita **voz estándar** (1–2 perfiles TTS para respuestas).
  - En Enterprise se habilitan **múltiples voces avanzados** (5+ perfiles seleccionables en `/admin/branding`) + entrada opcional por micrófono (*push-to-talk*).

---

## 4. Requisitos no funcionales

* **RNF-01 — Rendimiento:** Primera respuesta textual + RAG en `p95 < 3 s` bajo 100 usuarios concurrentes.
* **RNF-02 — Disponibilidad:** Objetivo mensual `>= 99.5 %` monitoreado por `/api/health` y `/health`.
* **RNF-03 — Seguridad, BYOK y multi-tenancy:** Contraseñas con `argon2`/`bcrypt`; `tenant_id` validado en 100 % de queries y RPC; API keys `byok` cifradas con **AES-256-GCM** y jamás expuestas en respuestas GET ni logs; CAPTCHA + *rate limit* en registro; `X-Internal-Key` entre API e IA; `widgetSessionToken` para iframes.
* **RNF-04 — Compatibilidad web:** Últimas 2 versiones estables de Chrome, Edge, Firefox y Safari (escritorio y móvil).
* **RNF-05 — Privacidad y retención:** Sin PII de visitantes en `chat_turns`; purga automática a 30 días en chats y purga de cuentas trial vencidas en desuso.
* **RNF-06 — Anti-abuso y tolerancia a fallos:** Límite de fuentes/consultas/regeneraciones según plan, 1 consulta por vez por sesión, timeout `12 s` hacia IA con *fallback* a contacto.
* **RNF-07 — Calidad RAG:** Dataset de evaluación verificando `0 %` alucinaciones sin contexto y `0 %` cruce entre tenants.
