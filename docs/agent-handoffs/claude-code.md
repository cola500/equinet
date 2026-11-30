---
title: "Claude Code – överlämning"
description: "Claude Codes tillfälliga överlämning: hälsocheck 2026-11-30, CI-lagning i #582 och granskning av utkastet till återställningssprint"
category: sprint
status: active
last_updated: 2026-11-30
tags: [agents, collaboration, handoff, operations, health-check, ci, sprint-review]
sections:
  - Gjort
  - Verifierat
  - Beslut eller frågor till Johan
  - Rekommenderat nästa steg
  - Rör inte
  - Relaterade filer och PR
---

# Claude Code – överlämning

**Senast uppdaterad:** 2026-11-30\
**Aktuell uppgift:** Hälsocheck, CI-lagning (D1) och granskning av utkastet till återställningssprint.\
**Branch eller worktree:** `ci/pin-supabase-cli` (från `main` `19709ee4`), [PR #582](https://github.com/cola500/equinet/pull/582). Får inte mergas utan Johan.\
**Status:** #582 är grön och mergebar. Merge och sprintstart väntar på Johans beslut.

## Gjort

- Hälsocheck och uppföljning, bara med läsande kontroller.
- D1 i #582: Supabase CLI låst till `2.122.0` (`env.SUPABASE_CLI_VERSION`, 9 anrop), och E2E- och Offline-jobben låsta till `ubuntu-24.04`.
- Granskat utkastet till återställningssprint (SC-OPS-001–004) mot den här handoffen och `docs/specifications/`.

## Verifierat

- `[läst]` CI: grön på `main` 2026-10-31 med CLI 2.122.0 och `ubuntu-24.04` ([41184696477](https://github.com/cola500/equinet/actions/runs/41184696477)). Fallerar från 2026-11-02 med CLI 3.x: `inbucket ... no longer supported` ([41544051145](https://github.com/cola500/equinet/actions/runs/41544051145)). Bakom det låg ett andra fel på `ubuntu-latest` = 26.04: `Playwright does not support chromium on ubuntu26.04-x64` ([46447694008](https://github.com/cola500/equinet/actions/runs/46447694008)).
- `[läst]` #582 på `75f61def` ([46448759486](https://github.com/cola500/equinet/actions/runs/46448759486)): alla jobb gröna och `Quality Gate Passed` grön.
  - E2E: 16 passerade. Offline E2E: 10 passerade. Båda körde `ubuntu-24.04` och `supabase@2.122.0`.
  - Enhetstester: 418 testfiler passerade och 1 hoppades över. Coverage 80,08 % rader.
  - `mergeStateStatus: CLEAN`.
- `[körd]` Prod: UptimeRobot (monitor 802197408) kontrollerar `equinet-app.vercel.app/api/health` och får `429` med `x-vercel-mitigated: challenge`. `[läst]` Upptiden var 0 % i oktober, och monitorn har stått som DOWN sedan 2026-04-05. Det finns alltså i praktiken ingen extern övervakning av prod.
- `[läst]` Staging och prod kör `6c33337f`. `main` ligger 74 commits före, utan nya migrationer. `[körd]` Staging har 0 rader i `Payment`.
- `[läst]` Seeden skapar bekräftade bokningar bara 2–10 dagar framåt. Bokningar som redan har passerat är `completed`. Kördagen för Dagens rutt hamnar två dagar framåt.

## Beslut eller frågor till Johan

1. **Verifierat:** CI är återställd i #582. Utkastets regel-ID:n BR-BOOK-001 och BR-PAY-001 finns. Seeden saknar en bekräftad bokning vars sluttid har passerat.
2. **Osäkert:**
   - Vilken gateway staging använder (dokumentationen säger både `stripe` och `mock`).
   - Om bypass-regler finns på Hobby-planen.
   - Om UptimeRobot har en funktion för testlarm.
   - Varför Attack Challenge Mode slogs på.
3. **Beslut:**
   - Merge av #582.
   - SC-OPS-004 efter sluttiden: (a) vänta minst 2 dygn, (b) skapa en egen bokning med "+ Bokning", eller (c) ändra i databasen (avråds).
   - D2: monitor-URL, keyword-monitor på `"status":"ok"` och skyddsalternativ A, B eller C.
   - Om SC-OPS-scenarierna ska ligga i sprintdokumentet (rekommenderat) eller i `contracts/`.
4. **Rekommendation:** sprinten är lagom avgränsad, men den behöver kompletteras:
   - Skriv in stagingdeployen av kandidaten i avgränsningen.
   - Lista de kända avvikelserna: "Alla (18)" mot 20 i bokningslistan, migrationen `20260906120000` i prod och Dependabot-PR:erna.
   - Låt SC-OPS-004 hänvisa till SC-BOOK-001/002/005 och SC-PAY-001/003.
   - Registrera beloppet i betaltestet men bedöm det inte, eftersom Q-PAY-003 är öppen.
   - Filtrera Stripe-belägg på `metadata.bookingId`, eftersom sandboxen delas.
5. **Kan fortsätta utan beslut:** läsande env-audit och `vercel firewall status` när Johan har kört `vercel login`.

## Rekommenderat nästa steg

1. Johan mergar #582. Kontrollera sedan att Quality Gates blir grön på `main`, och kommentera `@dependabot rebase` på #577–#581.
2. Johan loggar in i Vercel. Läs Firewall-vyn och kör `audit:staging-env:safe`. Därefter beslutar Johan om D2.
3. D3: kandidat-SHA → `preview/candidate` → stagingdeploy. Sedan omseedning (Johan matar in databas-URL:en) och SC-OPS-003.
4. D4: SC-OPS-004 enligt den valda vägen, efter separat klartecken.
5. Senare, i egna PR:er: CLI 3.x med `[local_smtp]`, och en Playwright-uppgradering som tar bort låsningen till ubuntu-24.04.

## Rör inte

- Brandväggen, prod-env, produktionsdata och stagingdata tills Johan har beslutat om D2–D4.
- Equinet-tabellerna i det delade Supabase-projektet `zzdamokfeenencuggjjp`.

## Relaterade filer och PR

- `.github/workflows/quality-gates.yml`, `.github/workflows/deploy-production.yml` (#540 hanterar 429 som "EJ verifierad"), `supabase/config.toml`
- `scripts/seed-demo-provider.ts`, `scripts/seed-staging-demo.sh`, `docs/specifications/business-rules/booking-payment.md`, `docs/specifications/contracts/booking-payment-scenarios.md`
- `docs/operations/monitoring.md` och `deployment.md` (övervaknings-URL:en är inaktuell); Dependabot-PR:erna #577–#581
