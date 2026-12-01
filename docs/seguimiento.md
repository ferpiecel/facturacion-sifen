# Seguimiento

Estado vivo del proyecto: en qué se trabaja, qué bloquea el roadmap, qué deuda queda y qué se decidió. No reemplaza a sus fuentes: las fases están en [`roadmap.md`](roadmap.md), las historias en [`backlog/mvp.md`](backlog/mvp.md), el detalle de cada feature en [`odd/tasks/`](../odd/tasks/) y las decisiones de arquitectura en [`adr/`](adr/README.md).

Cada PR que abre o cierra una deuda, o que toma una decisión, actualiza este archivo. Última actualización: 2026-12-01.

## Roles

Desde el 2026-12-01 el agente orquestador actúa como product owner por delegación del dueño del proyecto: toma las decisiones técnicas sencillas y las de push, PR y merge. Desarrolla `sifen-writer` (Sonnet), revisa `sifen-reviewer` (Sonnet) y lee o busca `sifen-reader` (Haiku).

Siguen siendo del dueño: gastos, aspectos legales y términos de terceros, credenciales, activación en producción, acciones destructivas, cambios de alcance del negocio y el consentimiento de la revisión nativa.

## Bloqueos que dependen del dueño

| Qué | Qué bloquea |
|---|---|
| Certificado y acceso a `sifen-test` (PoC) | Gates F0 a F3 del roadmap; baterías de E6, E7 y E8; evidencia del Prevalidador |
| Credenciales de un KMS en la nube | HU-E3-02 S4 |
| Captura real de eKuatia (R6.4) | Activar la consulta por CDC; R6.6 |
| Confirmar los topes diarios de captcha, 20 por tenant y 100 globales (R-3) | Activar la consulta por CDC |
| Limpieza de los fixtures de eKuatia (un teléfono con aspecto real, valores de `set-cookie`) | Nada; es una decisión de privacidad |

## Plan en curso

La recepción de documentos no figura en el roadmap original. El dueño la priorizó mientras los gates F0 a F3 esperan el certificado. Orden acordado:

1. Cerrar R8.2 (hallazgos F4, F6, F11 y F12).
2. R8.3 cobertura y rendimiento.
3. R8.4 nota de eventos del receptor.
4. R8.1 documentación final y R8.5 gates finales.
5. R6.6, cuando exista la captura real.
6. Volver al roadmap con lo que no depende del certificado, después de auditar las casillas obsoletas (D-01).

## Deuda técnica

| ID | Deuda | Origen |
|---|---|---|
| D-01 | Hay 52 casillas sin marcar en 22 archivos de `odd/tasks/`; varias parecen hechas según el historial y hay que auditarlas una por una | Mapa del 2026-12-01 |
| D-02 | Con BullMQ real `already_queued` no se detecta: un POST repetido para el mismo CDC gasta otro cupo. Falta una prueba con Redis real | #426 |
| D-03 | Sin prueba de concurrencia de las tablas de cupo contra Postgres real | #426 |
| D-04 | El cupo no se devuelve si el trabajo falla antes de resolver, y `releaseByDay` descarta errores sin registrarlos | #426 |
| D-05 | `reception_ekuatia_global_usage` sin RLS y escribible por `app_user` (F12) | #426, #428 |
| D-06 | Comentario de `enabled` en `lookup-cdc-document.ts` contradice el runbook; la razón `disabled` y el código `aborted` son inalcanzables en el worker | #427 |
| D-07 | WebP anunciado inline pero no admitido en la subida; `recepcion.md` atribuye `actor` a `needs_review` | #428 |
| D-08 | Scripts de captura: `createSolver` fuera de la cadena de errores, el anonimizador escribe sobre un directorio no vacío, huecos de `scanSensitive`, guarda de `--out` solo léxica | #425 |
| D-09 | Contrato de eKuatia y de 2Captcha sin verificar en vivo | #423, #424, #426 |
| D-10 | Visor de artefactos del portal y su CSP sin verificar en un navegador real; `response-content-disposition` sin verificar en SeaweedFS | #428 |
| D-11 | XML subido sin verificación de firma XMLDSig ni consulta a SIFEN (F4) | #428 |

## Decisiones

Decisiones de producto y técnicas que no justifican un ADR propio. Las del dueño se tomaron en la conversación de trabajo y su efecto quedó en los PRs #426 a #428.

| Fecha | Decisión | Quién |
|---|---|---|
| 2026-11 | Una consulta por CDC fallida no deja documento ni se expone por la API en esta versión | Dueño |
| 2026-11 | PDF y foto nunca se autoconfirman: siempre `needs_review` con `unverified_source` | Dueño |
| 2026-11 | Reprocesar un PDF o foto confirmado lo devuelve a `needs_review` | Dueño |
| 2026-11 | Si el QR de un PDF o foto da un CDC válido, se consulta eKuatia con él; el modelo queda como respaldo (R6.6) | Dueño |
| 2026-12-01 | F4: un XML subido no se presenta como aprobado por SIFEN; solo el obtenido de eKuatia. La verificación de firma queda como D-11 | PO |
| 2026-12-01 | F6: tope diario configurable de ingestas XML por tenant, con el mismo patrón que R5.9 | PO |
| 2026-12-01 | F10: se acepta el tope global de captcha sin reparto por tenant mientras la función esté apagada; se revisa con R-3 | PO |
| 2026-12-01 | F11: tope diario global de extracciones con el modelo, configurable | PO |
| 2026-12-01 | F12: el contador global solo se modifica por una función `SECURITY DEFINER` | PO |
