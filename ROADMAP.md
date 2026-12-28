# ROADMAP (Fork)

Diese Datei enthält nur den Patch-Stand und Verweise. Status, Termine und offene Fragen stehen in der ROADMAP des Hubs (E18).

## Patch-Stand

- Basis: upstream v2.31.0 (23.12.2026)
- Patches: 7 von höchstens 8 (E58, freigegeben 17.11.2026; `apps/backend/src/app.module.ts`, `YsocialModule`; `apps/orchestrator/src/app.module.ts`, `YsocialOrchestratorModule`; `libraries/nestjs-libraries/src/database/prisma/prisma.service.ts`, verschlüsselte Kanal-Tokens, PR 25; `facebook.provider.ts` und `instagram.provider.ts`, Meta-Scopes für die Inbox, PR 38; `libraries/nestjs-libraries/src/temporal/temporal.module.ts`, Payload-Codec für Temporal, PR 40; `linkedin.page.provider.ts`, LinkedIn-Seiten ohne OpenID Connect (Weg A), PR 39)
- Details und neue Dateien außerhalb der ysocial-Ordner: `YSOCIAL-PATCHES.md`

28.12.2026 · Januar-Sync zur Prüfung. Staging und Freigabe offen. Betriebsplan im privaten Hub.

## Verweise

- Status und nächste Schritte: `ROADMAP.md` im Repo `florianbreide/social-hub` (lokal `../social-hub/ROADMAP.md`)
- Verbindliche Vorgabe: `docs/HANDOVER.md` im Repo `florianbreide/social-hub` (lokal `../social-hub/docs/HANDOVER.md`)
- Upstream-Sync: `YSOCIAL-PATCHES.md`, Prüfliste `docs/STAGING-TESTPLAN.md`
- Upstream-Prüfung: Workflow `.github/workflows/ysocial-upstream-check.yml`, jeden Montag, Issue „Postiz <tag> verfügbar“ (Abschnitt „Auslöser“ in `YSOCIAL-PATCHES.md`). Logik und Tests: `libraries/ysocial/upstream-check/`
- Fork-Image: Workflow `.github/workflows/ysocial-image.yml`, bei jedem Push auf `main` und von Hand, Image `ghcr.io/florianbreide/postiz`. Digest in der Zusammenfassung des Laufs
- Tests: Workflow `.github/workflows/ysocial-tests.yml`, bei jedem PR auf `main` und von Hand: ysocial-Tests (mit Wegwerf-Postgres für den Integrationstest der Token-Verschlüsselung), Bau von Backend und Orchestrator, Secret-Scan der PR-Commits
- Lokaler Start: `docs/YSOCIAL-LOKAL.md`
- Regeln für Claude Code: `.claude/CLAUDE.md`
