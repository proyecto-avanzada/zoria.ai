## Descripción
<!-- Qué implementaste o corregiste y por qué -->

## Issue relacionado
Closes #<numero-del-issue>

## Tipo de cambio
- [ ] Nueva funcionalidad (`feat`)
- [ ] Corrección de bug (`fix`)
- [ ] Refactorización (`refactor`)
- [ ] Pruebas (`test`)
- [ ] Documentación / Configuración (`docs` / `chore`)

## Cómo probarlo
1. Levantar el proyecto (`npm run start:dev` en `zoria.api` / `npm run dev` en `zoria.web` / `uvicorn app.main:app --reload` en `zoria.ai`).
2. Ir a la ruta/endpoint `...`
3. Ejecutar `...` y verificar que `...`

## Checklist de calidad
- [ ] La rama base del PR es `develop` (nunca `main`, salvo release).
- [ ] El proyecto compila y corre sin errores en local.
- [ ] No expone `.env`, credenciales, tokens ni `console.log` / `print` de depuración.
- [ ] Si aplica a datos o RAG, mantiene aislamiento estricto por `tenant_id`.

## Evidencia (captura de pantalla o respuesta JSON)
<!-- Pega aquí una imagen de la interfaz o el resultado de Postman/Thunder Client -->
