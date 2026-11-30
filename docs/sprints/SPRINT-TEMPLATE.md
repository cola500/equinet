---
title: "Mall – specifikationsdriven sprint"
description: "Kopierbar mall för sprintar där mål, regler, scenarier och belägg styr arbetet. Bygger på återställningssprinten 2026-11 och C3/C2-piloten 2026-10."
category: sprint
status: active
last_updated: 2026-11-30
tags: [template, sprint, specifications, verification]
related:
  - docs/sprints/aterstallning-2026-11.md
  - docs/specifications/README.md
  - docs/retrospectives/2026-10-24-c3-c2-sdd-pilot-retro.md
sections:
  - Så använder du mallen
  - Mål och avgränsning
  - Regler och beslut
  - Scenarier och verifiering
  - Antaganden att prova tidigt
  - Genomförande och avslut
---

# Mall – specifikationsdriven sprint

## Så använder du mallen

1. Skapa `docs/sprints/<namn>-<åååå-mm>.md` och kopiera avsnitten från "Mål och avgränsning" och nedåt.
2. Skriv ny frontmatter med `title`, `description`, `category: sprint`, `status: draft` tills sprinten startar, `last_updated`, `depends_on` (gällande regler och kontrakt) och `sections` (sprintens H2-rubriker).
3. Ersätt `<…>` och stryk rader som inte är relevanta. Lägg inte till avsnitt "för säkerhets skull".
4. Länka sprinten från `docs/sprints/status.md`.

Märk påståenden med `[beslut]`, `[läst]`, `[körd]` eller `[tolkning]` enligt `docs/specifications/README.md`.

**Exempel:**
- [Återställningssprint – november 2026](aterstallning-2026-11.md): driftkrav, releasekandidat och stagingverifiering.
- C3/C2-piloten: [affärsregler](../specifications/business-rules/booking-payment.md), [scenarier](../specifications/contracts/booking-payment-scenarios.md), [implementationskontrakt](../specifications/implementation/booking-completion-payment.md) och [retro](../retrospectives/2026-10-24-c3-c2-sdd-pilot-retro.md).

---

## Mål och avgränsning

**Önskat utfall:** <en eller två meningar om vad som är sant när sprinten är klar, och för vem.>

**Utgångsläge:**

- <Nuläge med belägg: deployad SHA per miljö, relevanta körningar och data.> `[läst]`/`[körd]`
- <Kända problem som sprinten utgår från.>

**Utanför sprinten:** <det som uttryckligen inte görs, till exempel produktionsdeploy, riktiga betalningar, beroendeuppgraderingar och angränsande buggar.>

## Regler och beslut

Reglerna har en gemensam källa i `docs/specifications/`. Länka dit och skriv inte om reglerna här. Saknas en regel: lägg till den som `föreslagen` i specifikationen. Bara Johan flyttar en regel till `beslutad`.

| Regel eller driftkrav | Källa | Status |
|---|---|---|
| <BR-XXX-NNN eller driftkrav> | <länk till specifikation eller driftguide> | beslutad / föreslagen |

| Öppen fråga | Påverkar | Beslutas av | Senast |
|---|---|---|---|
| <Q-XXX-NNN eller D1…> | <scenario eller steg> | <Johan / annan> | <före vilket steg> |

## Scenarier och verifiering

Återanvänd befintliga scenario-ID:n (`SC-<DOMÄN>-<NNN>`) från `docs/specifications/contracts/`. Nya produktscenarier läggs där. Sprintspecifika drift- och acceptansscenarier (till exempel `SC-OPS-…`) kan ligga här.

| ID | Givet | När | Så | Test eller kontroll | Commit och miljö | Status | Belägg |
|---|---|---|---|---|---|---|---|
| <SC-XXX-NNN> | <utgångsläge> | <händelse> | <observerbart utfall> | <testfil, CI-jobb eller manuell kontroll> | <SHA; lokal / CI / staging / prod> | ej påbörjat / pågår / verifierat / blockerat | <länk till körning, protokoll eller skärmbild> |

- **Commit och miljö** anges alltid när slutsatsen beror på dem, till exempel CI-körningar, staging-verifiering och data. Byts SHA:n görs berörda scenarier om.
- **Belägg** ska gå att följa av någon annan: länk till körning, boknings-ID, tidpunkter och statusar. Inga hemligheter eller kunduppgifter.
- **Blockerat** anger vad som saknas, vem som kan lösa det och vilket belägg som återstår.

## Antaganden att prova tidigt

Prova det som är relevant **före RED**, eller före första skrivningen mot en miljö. Det var oprövade antaganden, inte bristande spårbarhet, som kostade omtag i C3/C2.

| Område | Antagande | Hur det provas | Resultat |
|---|---|---|---|
| Dataformat mellan lager | <t.ex. datum och tidszon i API, klient och databas> | <test eller avläsning> | <`[körd]` …> |
| Samtidiga ändringar | <t.ex. två skrivningar mot samma post> | <villkorad skrivning, test> | |
| Externa beroenden | <t.ex. gateway-läge, delad sandbox, CLI- eller runner-version> | <läsande kontroll i miljön> | |
| Felvägar | <t.ex. fel från extern tjänst, offline, nekad behörighet> | <test eller kontroll> | |
| Testdata | <t.ex. finns data på båda sidor om en gräns?> | <avläsning av seed eller databas> | |

## Genomförande och avslut

**Arbetsordning och beslutspunkter:**

1. <D1 – …> (beslutas av <…>. Kan göras parallellt med: <…>.)
2. <D2 – …>

Skrivande steg mot staging eller prod (deploy, seed, betaltest, konfiguration) kräver var för sig ett uttryckligt klartecken.

**Release, när sprinten omfattar en:**

- **Kandidat:** exakt SHA, grön Quality Gates på `main`, ändringar sedan driftversionen, migrationsstatus och miljöskillnader.
- **Deploy:** väg (till exempel `preview/candidate` till staging). Belägg: deployment-ID, `READY`, alias och `githubCommitSha`.
- **Återgång:** deployment-ID och SHA att rulla tillbaka till, per miljö.

**Definition of Done:**

- [ ] Alla scenarier är verifierade med belägg, eller blockerade med angivet vad som saknas
- [ ] Antagandekontrollen är ifylld för de relevanta områdena
- [ ] `npm run check:all` och Quality Gates är gröna för den SHA som slutsatsen gäller (kodsprintar)
- [ ] Hjälpartiklar och testing-guide är uppdaterade om användarvänt beteende har ändrats
- [ ] `docs/sprints/status.md` och handoffen är uppdaterade

**Överlämning av avvikelser:** kvarstående avvikelser och uppföljningar listas här, med belägg och föreslagen ägare, och förs till [backlog.md](backlog.md) eller handoffen. Beslut och lärdomar flyttas till sprintens retro i `docs/retrospectives/` innan sprinten stängs.

| Avvikelse eller uppföljning | Belägg | Föreslagen hantering |
|---|---|---|
| <…> | <…> | <backlog / separat PR / beslut> |
