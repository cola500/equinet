---
title: "Claude Code – överlämning"
description: "Claude Codes tillfälliga överlämning: hälsocheck 2026-11-30, uppföljning och låsning av Supabase CLI i CI"
category: sprint
status: active
last_updated: 2026-11-30
tags: [agents, collaboration, handoff, operations, health-check, ci]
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
**Aktuell uppgift:** Hälsocheck av staging och prod, uppföljning och D1 (återställa CI genom att låsa Supabase CLI och Ubuntu-versionen för E2E).\
**Branch eller worktree:** `ci/pin-supabase-cli` (från `main` `19709ee4`). [PR #582](https://github.com/cola500/equinet/pull/582). Får inte mergas utan Johan.\
**Status:** PR #582 har CLI-låsningen och, på Johans begäran, låsningen till ubuntu-24.04. Väntar på en ny Quality Gate-körning. Brandväggen, releasekandidaten, omseedningen och betaltestet väntar på beslut från Johan.

## Gjort

- Hälsocheck och uppföljning med enbart läsande kontroller via Vercel, Supabase, Stripe-sandbox, GitHub, Gmail (UptimeRobot) och Playwright.
- D1: `quality-gates.yml` har fått `env.SUPABASE_CLI_VERSION: "2.122.0"`, och alla 9 anrop av `npx supabase` använder den. E2E- och Offline-jobben har `runs-on: ubuntu-24.04`. Inget annat är ändrat.

## Verifierat

- `[läst]` CI är grön med CLI 2.122.0 på `main` 2026-10-31 ([körning 41184696477](https://github.com/cola500/equinet/actions/runs/41184696477)). Den fallerar med 3.0.0 från 2026-11-02 ([41544051145](https://github.com/cola500/equinet/actions/runs/41544051145)) och med 3.3.0 ([45287232224](https://github.com/cola500/equinet/actions/runs/45287232224)). Felet: `inbucket in supabase/config.toml is no longer supported`. Körningarna tar samma väg fram till `npx supabase start`, och PR-branchen är `main` plus bara en beroendeuppdatering. Branch protection kräver `Quality Gate Passed`, så alla merges blockeras (#581 `BLOCKED`).
- `[läst]` Första körningen på PR:en ([46447694008](https://github.com/cola500/equinet/actions/runs/46447694008)) använde `supabase@2.122.0`. Migration From Scratch och enhetstesterna blev gröna. E2E och Offline E2E föll på ett tidigare dolt fel: `Playwright does not support chromium on ubuntu26.04-x64`. Den gröna körningen 10-31 gick på `ubuntu-24.04`, medan `ubuntu-latest` nu är 26.04. Repot har Playwright 1.57.0, och senaste version är 1.65.1.
- `[körd]` Prod: UptimeRobot (monitor 802197408) kontrollerar `https://equinet-app.vercel.app/api/health`. Ett vanligt anrop ger `429` med `x-vercel-mitigated: challenge`, både där och på custom-domänen.
- `[läst]` UptimeRobot visar 0 % upptid i oktober. Senaste DOWN-larmet kom 2026-04-05 och inget UP-larm har kommit sedan dess. Prod har alltså i praktiken saknat extern övervakning i cirka 8 månader. Attack Challenge Mode är dokumenterat PÅ (`production-deploy-plan.md`), men varför det slogs på är inte dokumenterat.
- `[läst]` Staging och prod kör `6c33337f`, och `main` (`19709ee4`) ligger 74 commits före. Seeden räknar datumen utifrån dagens datum, så en omkörning ger kommande bokningar.
- `[körd]` Staging har 0 rader i `Payment`, alltså har genomförande → betalning aldrig provats där. Stripe-sandboxen delas med lokal utveckling och E2E: dess senaste betalningar hör till bokningar som inte finns på staging.
- Inte verifierat: `PAYMENT_PROVIDER` på staging (dokumentationen säger emot sig själv), Vercels brandväggskonfiguration och om bypass-regler finns på Hobby-planen.

## Beslut eller frågor till Johan

1. **Verifierat:** CI-felet kommer från den olåsta CLI-versionen. UptimeRobot är blind för prod. Betalflödet är aldrig provat på staging.
2. **Osäkert:** varför Attack Challenge Mode slogs på, om CLI 3.x har fler brytande ändringar och vilket värde `PAYMENT_PROVIDER` har på staging.
3. **Beslut:** D1 är tagen (ja). Kvar: D2 brandväggen (A: bypass för UptimeRobot, B: läget av, C: oförändrat), D3 releasekandidat, D4 omseedning och skrivande betaltest på staging.
4. **Rekommendation:** merga CI-lagningen när den är grön. Titta sedan i Firewall-vyn innan D2. Ta därefter releasekandidaten på staging, med omseedning och verifiering, och prod sist.
5. **Kan fortsätta utan beslut:** läsande env-audit och `vercel firewall status` efter `vercel login`.

## Rekommenderat nästa steg

1. Vänta på den nya Quality Gate-körningen i #582. Kontrollera `supabase@2.122.0` och `Image: ubuntu-24.04` i E2E-loggen, och att alla jobb blir gröna.
2. Efter merge: kommentera `@dependabot rebase` på #577–#581.
3. Senare, i egna PR:er: uppgradera till CLI 3.x tillsammans med `[inbucket]` → `[local_smtp]`, och uppgradera Playwright så att låsningen till ubuntu-24.04 kan tas bort.

## Rör inte

- Brandväggen, prod-env, produktionsdata och stagingdata tills Johan har beslutat om D2–D4.
- Equinet-tabellerna i det delade Supabase-projektet `zzdamokfeenencuggjjp`.

## Relaterade filer och PR

- `.github/workflows/quality-gates.yml`, `supabase/config.toml`, `.github/workflows/deploy-production.yml` (#540 hanterar 429 som "EJ verifierad")
- `docs/operations/monitoring.md` och `deployment.md` (övervaknings-URL:en är inaktuell), `scripts/seed-staging-demo.sh`
- Dependabot-PR:erna #577–#581
