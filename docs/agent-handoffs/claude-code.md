---
title: "Claude Code – överlämning"
description: "Claude Codes tillfälliga överlämning: återställningssprinten november 2026, läsande underlag inför D2 och D3"
category: sprint
status: active
last_updated: 2026-11-30
tags: [agents, collaboration, handoff, operations, ci, monitoring, staging]
sections:
  - Gjort
  - Verifierat
  - Beslut eller frågor till Johan
  - Rekommenderat nästa steg
  - Rör inte
  - Relaterade filer och PR
---

# Claude Code – överlämning

**Senast uppdaterad:** 2026-11-30 (cirka 15:50Z)\
**Aktuell uppgift:** [Återställningssprinten](../sprints/aterstallning-2026-11.md), som pågår sedan 2026-11-30: läsande underlag inför D2 (övervakning) och D3 (kandidat och återgång).\
**Branch eller worktree:** `docs/sprint-aterstallning-start` (sprintstart och den här handoffen).\
**Status:** D1 är klar (#582). D2 och D3 väntar på läsåtkomst och Johans beslut. Inga ändringar i övervakning, brandvägg, staging eller data är gjorda.

## Gjort

- D1: #582 mergad (`1886241d`). Sprintdokumentet och mallen är mergade i #583 (`9da3a961`).
- Läsande kontroller inför D2 och D3 via curl, Gmail (UptimeRobot), Vercel MCP och Vercels dokumentation.

## Verifierat

- `[läst]` SC-OPS-001: [Quality Gates på `main` för `1886241d`](https://github.com/cola500/equinet/actions/runs/46451034401) är grön, med `supabase@2.122.0` och `ubuntu-24.04` i E2E-jobben.
- `[körd]` D2, 15:46Z: `equinet-app.vercel.app/api/health` och `equinet.johanlindengard.com/api/health` svarar båda `429` med `x-vercel-mitigated: challenge`.
- `[läst]` UptimeRobot (monitor 802197408): senaste mejlet är oktoberrapporten (0 % upptid). Inga nya larm sedan DOWN 2026-04-05.
- D2, inte läsbart med min åtkomst:
  - Vercel MCP: brandväggskonfiguration och attackstatus ger `404 … denied access to this project's firewall configuration`.
  - Vercel CLI är utloggad.
  - UptimeRobots dashboard saknar jag åtkomst till.
- `[läst]` D3, staging deployas så här (`staging-environment-setup.md`, 2026-10-07):
  1. Fast-forward av `preview/candidate` ger ett preview-bygge.
  2. Johan kör `vercel promote <preview-url>` i sin egen session, eftersom agentens `promote` blockeras av Vercels klassificerare.
  3. SHA:n byggs om mot produktionsmiljön.
- `[läst]` D3, återgång: Vercels Hobby-plan kan bara rulla tillbaka till den **närmast föregående** produktionsdeploymenten ("To rollback further than the previous production deployment, upgrade to pro").
  - Efter en ny stagingdeploy är `dpl_7jgCSLRm3BzsgKjCGs8WCpc3ia6f` (`6c33337f`) det enda direkta återgångsmålet. Den är `READY` och `isRollbackCandidate: true` när staging-projektet listas ensamt.
  - Flaggan blev `false` när båda projekten listades i samma anrop. Det är ett artefakt av frågan, inte en ändring.
  - Filtret `rollbackCandidate` ger `403` för MCP-kopplingen.
  - Längre bakåt, eller om en andra deploy hinner göras: bygg om `6c33337f` via `preview/candidate` och kör `promote` igen.

## Beslut eller frågor till Johan

1. **Verifierat:**
   - CI är grön på `main`.
   - Prod spärrar fortfarande automatiska anrop.
   - Återgångsvägen för staging finns, men bara ett steg bakåt på Hobby-planen.
2. **Osäkert:**
   - Attack Challenge Mode: när och varför det slogs på, och om bypass-regler finns på Hobby-planen.
   - UptimeRobots monitortyp, larmkontakt och om det finns en funktion för testlarm.
3. **Åtkomst som behövs (läsande):**
   - `! vercel login`, så att jag kan köra `vercel firewall status --project equinet-app` och `npm run audit:staging-env:safe`.
   - Alternativt: koppla om Vercel MCP med brandväggsbehörighet.
   - UptimeRobot: skärmdump av monitor 802197408 (inställningar, larmkontakter, historik) eller en API-nyckel med enbart läsrätt.
4. **Rekommendation:** ge läsåtkomsten först. D2 kan inte beslutas utan Firewall-vyn. Planera D3 med regeln "en stagingdeploy åt gången", så att `dpl_7jgC…` förblir det direkta återgångsmålet.
5. **Kan fortsätta utan beslut:** inget mer läsande underlag utan ny åtkomst.

## Rekommenderat nästa steg

1. Johan ger läsåtkomst till Vercel och UptimeRobot. Därefter läser jag Firewall och monitorn och lägger fram alternativen för D2 med konsekvenser.
2. Därefter D3: föreslå kandidat-SHA (`main` efter #583) med ändringar, migrationsstatus och återgång.

## Rör inte

- Brandväggen, övervakningen, staging-deploy, stagingdata och betaltest utan separata klartecken (D2–D4).
- Equinet-tabellerna i det delade Supabase-projektet `zzdamokfeenencuggjjp`.

## Relaterade filer och PR

- `docs/sprints/aterstallning-2026-11.md`, `docs/sprints/SPRINT-TEMPLATE.md`, PR #582 och #583
- `docs/operations/staging-environment-setup.md` (deploy och återgång), `.github/workflows/deploy-production.yml`
