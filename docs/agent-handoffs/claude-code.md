---
title: "Claude Code – överlämning"
description: "Claude Codes tillfälliga överlämning: återställningssprinten november 2026, D2 genomförd, hälsocheck och underlag inför D3"
category: sprint
status: active
last_updated: 2026-12-22
tags: [agents, collaboration, handoff, operations, ci, monitoring, staging, firewall]
sections:
  - Gjort
  - Verifierat
  - Beslut eller frågor till Johan
  - Rekommenderat nästa steg
  - Rör inte
  - Relaterade filer och PR
---

# Claude Code – överlämning

**Senast uppdaterad:** 2026-12-22 (cirka 09:40Z)\
**Aktuell uppgift:** [Återställningssprinten](../sprints/aterstallning-2026-11.md): D2 genomförd, verifieringen av SC-OPS-002 pågår. Ny hälsocheck-skill.\
**Branch eller worktree:** `chore/equinet-health-check-skill`, staplad på `docs/sprint-aterstallning-start` (#584).\
**Status:** D1 och D2 är genomförda. SC-OPS-002 väntar på ett dygns historik och ett bevis för larmvägen. D3 väntar på en deploybar `main` och Johans beslut.

## Gjort

- D1: #582 mergad (`1886241d`). Sprintdokumentet och mallen är mergade i #583 (`9da3a961`).
- Hälsocheck 2026-12-22 av prod, staging och `preview/candidate`, och en återanvändbar skill: `/equinet-health-check` (`.claude/skills/equinet-health-check/SKILL.md`).
- D2 (Johan valde A), detaljer i sprintdokumentets [Utfall D2](../sprints/aterstallning-2026-11.md#utfall-d2-2026-12-22):
  - Brandväggsregeln "Geo-block non-EU traffic" i `equinet-app` är rättad: `region` → `geo_country`, plus undantag för `/api/cron` och UptimeRobots 206 adresser. Agenten lade in utkastet, Johan publicerade 09:25Z.
  - Monitor 802197408 är omställd till `https://equinet.johanlindengard.com/api/health` med `GET` och 2xx.
- Dagens övriga fynd ligger i [backloggen](../sprints/backlog.md#plattformshärdning-pre-live).

## Verifierat

- `[läst]` CI: senaste [Quality Gates på `main`](https://github.com/cola500/equinet/actions/runs/46453933881) gäller `9da3a961` och är grön. Efter den finns 8 auto-mergade Dependabot-PR:er (HEAD `9e743d4f`) utan körning på `main`. Alla passerade sina PR-grindar.
- `[läst]` Prod och staging serverar enligt GitHubs deployposter `6c33337f` (2026-10-07). `preview/candidate` står på samma SHA, så det finns ingen aktiv kandidat.
- `[körd]` Staging 09:08–09:10Z: `/`, `/login` och `/api/health` ger `200`. Med "Demo som leverantör" laddar kalendern, bokningarna (18) och Dagens rutt (tom, demodatan har åldrats).
- `[körd]` Prod 09:26Z, efter brandväggsändringen: `/`, `/login`, `/api/health` och `manifest.webmanifest` ger `200` på båda värdnamnen. Hälsokontrollen svarar `ok` med databasen ansluten.
- `[läst]` UptimeRobot: monitorn gick från DOWN (261 dagar) till UP cirka 09:31Z. Brandväggstrafiken visar `allow` för UptimeRobot.
- `[läst]` Före ändringen (24 timmar): regeln utmanade svensk trafik, UptimeRobot och `vercel-cron/1.0` på båda påminnelsejobben.

## Beslut eller frågor till Johan

1. **SC-OPS-002:** larmvägen. Bekräfta att UP-larmet kom fram, och välj bevis för DOWN-larm (en tillfällig andra monitor mot en URL som inte svarar, som sedan tas bort).
2. **Påminnelser:** ska agenten utreda i Resend eller databasen om påminnelser har uteblivit medan cron stoppades?
3. **D3:** `main` är inte deploybar förrän Quality Gates har körts på exakt den SHA:n. Antingen följer en vanlig merge (till exempel den här PR:en) och startar grinden, eller så läggs `workflow_dispatch` till i `quality-gates.yml`.

## Rekommenderat nästa steg

1. 2026-12-23: kör `/equinet-health-check`. Bekräfta att monitorn har varit UP ett dygn och att cron-jobben 06:00Z och 08:00Z inte utmanades. Bocka sedan av SC-OPS-002, när larmvägen också är bevisad.
2. D3: föreslå kandidat-SHA (`main` med grön grind) med ändringar, migrationsstatus och återgång. Regeln "en stagingdeploy åt gången" gäller, så att `dpl_7jgC…` (`6c33337f`) förblir det direkta återgångsmålet.

## Rör inte

- Brandväggen och monitorn utöver D2-ändringen. Stagingdeploy, stagingdata och betaltest kräver separata klartecken (D3–D4).
- Equinet-tabellerna i det delade Supabase-projektet `zzdamokfeenencuggjjp`.

## Relaterade filer och PR

- `docs/sprints/aterstallning-2026-11.md`, `docs/sprints/backlog.md`, `docs/operations/monitoring.md`
- `.claude/skills/equinet-health-check/SKILL.md`
- PR #582, #583 och #584
- `docs/operations/staging-environment-setup.md` (deploy och återgång), `.github/workflows/deploy-production.yml`
