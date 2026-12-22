---
title: "Återställningssprint – november 2026"
description: "Återställ CI, återfå extern övervakning av produktionen och verifiera en namngiven releasekandidat på staging inför ett separat produktionsbeslut"
category: sprint
status: active
last_updated: 2026-12-22
tags: [operations, ci, monitoring, staging, release, booking, payment]
depends_on:
  - docs/specifications/business-rules/booking-payment.md
  - docs/specifications/contracts/booking-payment-scenarios.md
related:
  - docs/agent-handoffs/claude-code.md
  - docs/operations/staging-environment-setup.md
  - docs/operations/deployment-verification-guide.md
  - docs/operations/monitoring.md
sections:
  - Sprintmål
  - Utgångsläge
  - Kontrakt och verifiering
  - Ordning och beslut
  - Avgränsning
  - Definition of Done
  - Uppföljningar utanför sprinten
  - Retro efter sprinten
---

# Återställningssprint – november 2026

> **Status: Pågår (startad 2026-11-30).** D1 är genomförd:
> [#582](https://github.com/cola500/equinet/pull/582) är mergad och SC-OPS-001 är
> verifierat på `main`. D2 är genomförd 2026-12-22: brandväggsregeln är rättad och
> monitorn är UP. Verifieringen av SC-OPS-002 (ett dygn och larmvägen) pågår. Stagingdeploy,
> omseedning och betaltest kräver separata klartecken.

## Sprintmål

Återställ CI, återfå tillförlitlig extern övervakning av produktionen och
verifiera en namngiven releasekandidat som är deployad på staging. Sprinten
avslutas med ett underlag för produktionsbeslut.

## Utgångsläge

Enligt hälsochecken 2026-11-30 och handoffen i
[`docs/agent-handoffs/claude-code.md`](../agent-handoffs/claude-code.md):

- Staging och produktion kör `6c33337f`. När hälsochecken gjordes låg `main` (`19709ee4`) 74 commits före, utan nya migrationer.
- CI fallerade på alla PR:er från 2026-11-02. Supabase CLI 3.x avvisade `[inbucket]`, och bakom det fanns ett andra fel: `ubuntu-latest` hade blivit 26.04, där Playwright 1.57 inte kan installera Chromium. [#582](https://github.com/cola500/equinet/pull/582) låser CLI:t till `2.122.0` och E2E-jobben till `ubuntu-24.04`. PR:en mergades 2026-11-30 som `1886241d`.
- UptimeRobot (monitor 802197408) kontrollerar `https://equinet-app.vercel.app/api/health`, får `429` med `x-vercel-mitigated: challenge` och har stått som DOWN sedan 2026-04-05.
- Staging har 0 betalningar. Stripe-sandboxen delas med lokal utveckling och E2E.

Kontrollera aktuellt läge när arbetet tas upp.

## Kontrakt och verifiering

| Scenario | Givet och när | Förväntat utfall | Leveransbevis | Status |
|---|---|---|---|---|
| SC-OPS-001 · CI | När den senaste committen i #582 verifieras, och igen på `main` efter merge | Alla jobb i Quality Gates passerar, inklusive Migration From Scratch, E2E, Offline E2E Smoke och `Quality Gate Passed`. | Länk till körningen för exakt SHA, både på PR:en och på `main`. Loggar som visar `supabase@2.122.0` i jobben som startar Supabase och `Image: ubuntu-24.04` i E2E och Offline E2E. Migration From Scratch kör avsiktligt på `ubuntu-latest`. | **Verifierat 2026-11-30.** Se "Belägg för SC-OPS-001". |
| SC-OPS-002 · Prodövervakning | När den faktiska externa monitorn anropar den produktions-URL som beslutats i D2 | Monitorn får applikationens friska svar (`200` med `"status":"ok"`). En challenge, ett fel eller ett annat svar klassas som avvikelse och leder till larm enligt monitorns inställningar. | Se "Underlag för SC-OPS-002" och "Utfall D2". | Ändring genomförd 2026-12-22, monitorn UP; ett dygn och larmvägen återstår |
| SC-OPS-003 · Stagingdemo | När den godkända kandidatens SHA är deployad till staging och demodatan är omseedad | Demoleverantören kan öppna kalender, bokningar, kundregister och Dagens rutt med planerade stopp. Demokunden kan öppna bokningsvyn. | Se "Stagingdeploy av kandidaten" och "Underlag för SC-OPS-003". | Ej påbörjat, väntar på D3 och D4 |
| SC-OPS-004 · Genomförande och betalning | När två demobokningar provas på samma staging-SHA: en före sluttid och en som har passerat sluttid | Före sluttiden nekas genomförande, och betalning erbjuds inte. Efter sluttiden kan leverantören markera bokningen som genomförd och kunden slutföra betalningen med stagingens faktiska testgateway. | Se "Underlag för SC-OPS-004". | Ej påbörjat, väntar på D3 och D4 |

### Belägg för SC-OPS-001

- `[läst]` PR #582, senaste commit `998f119c`: [Quality Gates 46450064988](https://github.com/cola500/equinet/actions/runs/46450064988). Alla jobb gröna, inklusive `Quality Gate Passed`.
- `[läst]` `main` efter merge, `1886241d`: [Quality Gates 46451034401](https://github.com/cola500/equinet/actions/runs/46451034401). Alla nio jobb gröna, `Quality Gate Passed` klar 15:34:35Z.
  - E2E Tests: `Image: ubuntu-24.04`, `supabase@2.122.0`, 16 tester passerade.
  - Offline E2E Smoke: `Image: ubuntu-24.04`, `supabase@2.122.0`, 10 tester passerade.
  - Migration From Scratch: `Image: ubuntu-26.04` (avsiktligt `ubuntu-latest`), `supabase@2.122.0`.

### Stagingdeploy av kandidaten

Deployen till staging ingår i sprinten. Produktionsdeploy ingår inte.

1. Claude föreslår kandidat-SHA:n, som ska vara `main` efter merge av #582 och ha grön Quality Gates på `main`. Förslaget redovisar ändringarna sedan `6c33337f`, miljöskillnaderna, migrationsstatusen och återgångsvägen. Återgången går till nuvarande staging-deployment `dpl_7jgCSLRm3BzsgKjCGs8WCpc3ia6f` (`6c33337f`). Johan godkänner SHA:n (D3).
2. `preview/candidate` flyttas till exakt den SHA:n och deployas till `equinet-staging-app` enligt [staging-environment-setup.md](../operations/staging-environment-setup.md). Det kräver Vercel-åtkomst, alltså `vercel login` eller Johan.
3. **Bevis:** deployment-ID, `READY`, `target: production`, aliaset `equinet-staging.johanlindengard.com` pekar på deploymenten, och `githubCommitSha` är lika med den godkända SHA:n. Värdena läses via Vercel API och registreras i handoffen.

SC-OPS-003 och SC-OPS-004 körs mot exakt den här SHA:n. Om SHA:n ändras under sprinten görs båda om.

### Underlag för SC-OPS-002 (D2)

**Läsåtkomst som behövs före beslut:**

- **UptimeRobot**, dashboard för monitor 802197408. Det kan vara Johans inloggning, en skärmdelning eller en API-nyckel med enbart läsrätt. Det som ska läsas av:
  - monitortyp (HTTP eller keyword), URL, intervall och timeout
  - larmkontakter och tröskel för larm
  - incidenthistorik sedan 2026-04-05
  - om planen har en funktion för att skicka testlarm
- **Vercels brandväggsvy** för `equinet-app`. Det kan vara dashboarden under Firewall, `vercel firewall status --project equinet-app` efter `vercel login`, eller en Vercel MCP-koppling med brandväggsbehörighet (den saknas idag). Det som ska läsas av:
  - om Attack Challenge Mode är på, och sedan när
  - Bot Protection och övriga managed rulesets
  - befintliga bypass- och custom-regler, och om Hobby-planen tillåter bypass
  - trafik och attacker de senaste 30 dagarna

**Beslut i D2:** vilken URL monitorn ska kontrollera, om den ska vara en keyword-monitor på `"status":"ok"`, och vilket skyddsalternativ som ska gälla:

- **A:** bypass-regel för monitorns IP-adresser
- **B:** Attack Challenge Mode av, med annat bot-skydd
- **C:** oförändrat

Konsekvenserna redovisas före beslutet. Ingen konfiguration ändras innan dess.

**Verifiering från den faktiska monitorn:**

1. Monitorn byter från DOWN till UP efter ändringen, syns som en statusändring i monitorns historik, och ett UP-larm kommer fram till larmkontakten.
2. Minst ett dygn med 100 % upptid i monitorns historik, och svarstider som motsvarar ett riktigt anrop till appen (inte challenge-sidans svar på cirka 80 ms).
3. Larmvägen bevisas med monitorns egen testfunktion om sådan finns. Annars görs en isolerad kontroll som Johan godkänner, till exempel en tillfällig andra monitor mot en URL som säkert inte svarar `"status":"ok"`, som får larma och sedan tas bort.
4. **Bevis:** skärmbild eller export av monitorhistoriken och larmet, med tidpunkter, och den beslutade konfigurationen (utan hemligheter).

### Utfall D2 (2026-12-22)

**Rotorsak (läst via `vercel firewall`):** Attack Challenge Mode var **av**. Challengen kom från den egna regeln "Geo-block non-EU traffic", som använde villkorstypen `region` med landskoder. `region` betyder Vercels serverregion (till exempel `arn1`), inte besökarens land, så villkoret "inte någon av SE, NO, …" stämde in på alla anrop. All trafik utmanades, även:

- svenska besökare och `manifest.webmanifest`
- `vercel-cron/1.0` på `/api/cron/booking-reminders` och `/api/cron/send-reminders`, så produktionens påminnelsejobb stoppades (hur länge går inte att se på Hobby-planen, uppföljning i backloggen)
- UptimeRobot, vars kontroller kommer från Nordamerika

Vercels inbyggda DDoS-skydd (`sys_dos_mitigation`) utmanade samtidigt skannrar mot `/.env` och liknande. Det är väntat och berördes inte.

**Beslut:** Johan valde A. Eftersom "System bypass" kräver Pro och Hobby-planen redan använder sina tre egna regler genomfördes A i den befintliga regeln.

**Ändring i brandväggen** (Johan publicerade 09:25 UTC). Regeln ger Challenge bara när alla villkor stämmer:

1. `geo_country` är inte något av EU/EES-länderna, Storbritannien eller Schweiz (samma 32 länder som tidigare).
2. Sökvägen börjar inte med `/api/cron` (routerna skyddas av `CRON_SECRET`).
3. IP-adressen finns inte i UptimeRobots officiella lista (206 adresser fördelade på tre villkor; Vercel tar högst cirka 75 värden per villkor).

**Ändring i monitor 802197408:**

- URL: `https://equinet.johanlindengard.com/api/health`
- metod `GET`, bara 2xx räknas som uppe
- region `na` och intervall 5 minuter, oförändrade

Nyckelordet `"status":"ok"` kräver monitortypen KEYWORD, och typen går inte att byta på en befintlig monitor. Hälsokontrollen svarar `503` när databasen är nere, så kravet på 2xx fångar samma fel.

**Verifierat 2026-12-22:**

- `[körd]` 09:26Z: `/`, `/login`, `/api/health` och `manifest.webmanifest` svarar `200` på både custom-domänen och `equinet-app.vercel.app`.
- `[läst]` Brandväggens trafik: UptimeRobots anrop till `/api/health` får `allow`.
- `[läst]` UptimeRobot: monitorn gick från DOWN (261 dagar) till UP cirka 09:31Z.

**Återstår för SC-OPS-002:** ett dygn med 100 % upptid och rimliga svarstider, att UP-larmet nått larmkontakten och att larmvägen bevisas (punkt 1–4 ovan). Bekräfta även att cron-jobben går igenom 2026-12-23.

### Underlag för SC-OPS-003

- **Omseedning:** `bash scripts/seed-staging-demo.sh --dry-run`, sedan en full körning efter Johans klartecken (D4). Johan matar in databas-URL:en.
- **Bevis för omseedningen:** skriptets utskrift (utan hemligheter) och antalet bokningar per status efter körningen.
- Seeden räknar datumen utifrån körningsdagen. Bekräftade bokningar hamnar 2–10 dagar framåt, och kördagen för Dagens rutt hamnar **två dagar framåt**. Dagens rutt verifieras därför för det datumet.
- **Protokoll per vy:** URL, tidpunkt, deploy-SHA, demokonto, observerat utfall (antal objekt, inga felmeddelanden eller konsolfel, API-anrop med 200) och en skärmbild. För Dagens rutt dessutom antal stopp, kartlänk och att ruttoptimeringen fungerar (ändrad i PR #574).

### Underlag för SC-OPS-004 (D4)

**Före testet:** verifiera stagingens faktiska betalningsläge med `npm run audit:staging-env:safe`, som kräver `vercel login`. Värdet av `PAYMENT_PROVIDER` (`stripe` eller `mock`) registreras. Dokumentationen säger emot sig själv på den punkten, så testet startar inte förrän värdet är känt.

**Två demobokningar på samma staging-SHA, kund Lisa Andersson:**

| Bokning | Hur den skapas | Testas mot |
|---|---|---|
| **B1: före sluttid** | En seedad bokning som är `confirmed` 2–10 dagar framåt. Ingen extra skrivning behövs. | SC-BOOK-002: att markera som genomförd nekas och bokningen förblir bekräftad. SC-PAY-003: betalning erbjuds inte. |
| **B2: sluttiden har passerat** | Skapas via det vanliga leverantörsflödet "+ Bokning" (manuell bokning) för Lisa, idag, med en sluttid som redan har passerat. Flödet skapar bokningen som `confirmed`. Det kontrollerar stängda dagar, tidsfönster och överlapp, men inte om tiden redan har passerat (`[läst]` i koden, ska bekräftas i testet). Om flödet ändå avvisar tiden: välj en seedad bokning efter dess sluttid, alltså tidigast två dygn efter omseedningen. Ändra inte direkt i databasen. | SC-BOOK-001: leverantören kan markera bokningen som genomförd. SC-PAY-001: kunden kan betala, och bokningen visas som betald. |

SC-BOOK-005 (genomförd exakt vid sluttiden) ingår inte som eget manuellt fall, eftersom gränsen på sekundnivå inte kan träffas tillförlitligt för hand. Den täcks av befintliga automatiska tester, vilket noteras i protokollet.

Scenarierna finns i [booking-payment-scenarios.md](../specifications/contracts/booking-payment-scenarios.md) och reglerna (BR-BOOK-001, BR-PAY-001) i [booking-payment.md](../specifications/business-rules/booking-payment.md).

**Protokoll för varje bokning:** boknings-ID, tidpunkt (serverns tid), status före och efter varje steg, vad som visas för leverantör och kund, eventuellt felmeddelande, och raden i `Payment` för B2 (status och belopp).

**Om Stripe-sandboxen används:**

- Belägget knyts till boknings-ID:t genom att PaymentIntent med `metadata.bookingId` = B2 hämtas, liksom dess status, och webhook-leveransen för just den händelsen.
- Andra händelser i sandboxen räknas inte som belägg, eftersom den delas med lokal utveckling och E2E.
- Testkort enligt Stripes testdokumentation. Inga riktiga kort eller riktiga betalningar.

**Om läget är `mock`:** registrera att betalningen gick genom mock, och att gatewayflödet i Stripe därmed inte är verifierat på staging.

**Belopp:** beloppet registreras som det visas och sparas, utan att bedömas, så länge Q-PAY-003 (vilket belopp kunden ska betala) är öppen.

## Ordning och beslut

1. **D1 – CI. Genomförd 2026-11-30.** #582 är mergad till `main` som `1886241d`. [Quality Gates på `main`](https://github.com/cola500/equinet/actions/runs/46451034401) är grön, och SC-OPS-001 är verifierat. Dependabot-PR:erna #577–#581 hanteras utanför sprinten.
2. **D2 – övervakning. Ändring genomförd 2026-12-22** (alternativ A, se "Utfall D2"). Verifieringen från den faktiska monitorn (SC-OPS-002) pågår.
3. **D3 – kandidat.** Exakt SHA efter CI-lagningen. Johan godkänner, och deployen till staging görs och registreras.
4. **D4 – stagingdata och betaltest.** Separata klartecken för omseedningen (SC-OPS-003) och för det skrivande betaltestet, inklusive B2 (SC-OPS-004). Bekräfta före start vilken databas och vilka poster som påverkas, och vilken gateway som används.

Om ett scenario blockeras ska handoffen ange vad som saknas, vem som kan lösa det och vilket bevis som återstår.

## Avgränsning

Produktionsdeploy, riktiga betalningar, produktförändringar, Dependabot-uppdateringar och uppgraderingar av Supabase CLI och Playwright hanteras separat. Befintliga boknings- och betalregler gäller som kontrakt.

Grön CI, den verifierade staging-SHA:n, monitorbeviset och kända avvikelser lämnas i handoffen för ett separat produktionsbeslut.

## Definition of Done

- [x] SC-OPS-001 verifierat med körningslänkar för PR och `main`
- [ ] SC-OPS-002 verifierat från den faktiska monitorn, eller blockerat med angivet vad som saknas
- [ ] Kandidat-SHA godkänd och deployad till staging, med registrerat deployment-ID
- [ ] SC-OPS-003 och SC-OPS-004 verifierade på samma staging-SHA, med protokoll
- [ ] Handoffen innehåller underlaget för produktionsbeslutet: SHA, belägg och kända avvikelser
- [ ] `docs/sprints/status.md` uppdaterad

## Uppföljningar utanför sprinten

- **Bokningsräknaren:** på staging visar fliken "Alla" 18 medan de övriga flikarna summerar till 20 (observerat 2026-11-30). Inte utrett.
- **Den kända produktionsmigreringen:** `20260906120000_enable_rls_staging_parity_ten_tables` saknas i prods `_prisma_migrations`, men effekten finns redan (RLS är på för alla 10 tabeller, verifierat 2026-11-30). Den bör markeras som applicerad i en separat, godkänd åtgärd.
- **Dependabot-PR:erna #577–#581:** röda på grund av det gamla CLI-felet. Rebasas och hanteras nu när #582 är mergad, utanför sprinten.
- **Låsningarna i CI:** uppgradering till Supabase CLI 3.x (`[inbucket]` → `[local_smtp]`) och av Playwright, så att låsningen till `ubuntu-24.04` kan tas bort.

## Retro efter sprinten

Görs när sprinten avslutas, i `docs/retrospectives/`. Fokus: hur länge felen i CI och övervakningen kunde pågå utan att upptäckas, och om verifieringsformatet (scenarier med belägg) fungerade.
