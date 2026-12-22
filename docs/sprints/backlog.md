---
title: "Produktbacklog"
description: "Kanonisk backlog för Equinet. Alla kända stories, uppgifter och beslut. status.md pekar hit; roadmap.md är den strategiska vyn."
category: sprint
status: active
last_updated: 2026-12-22
tags: [backlog, roadmap, planning]
sections:
  - Aktiva produktspår
  - Kräver PO-beslut
  - Blockerare
  - Live-betalningar (Production Readiness)
  - Plattformshärdning (pre-live)
  - Betalning
  - Kritiskt
  - Sökning och discovery
  - Kvalitet och säkerhet
  - Kodeffektivitet (tech debt)
  - Offline PWA-stabilitet
  - Agent-navigering
  - Pattern-katalog
  - iOS
  - Due-for-service
  - Dagens rutt (uppföljning)
  - Features som kräver arbete innan lansering
  - Messaging-epic (post-launch)
  - Besöksplats och restid-epic
  - Process & tech-debt (vid tillfälle)
  - Parking lot
  - Vid lansering
  - Arkiv / Done
  - Research
---

# Produktbacklog

> **Kanonisk backlog.** `docs/sprints/status.md` pekar hit (ingen duplicering där).
> `docs/roadmap.md` är den strategiska vyn. Prioritetsordning inom varje kategori.
> Senast genomgången: **2026-06-07** (backlog-hygien — konsolidering + arkiv).

---

## Aktiva produktspår

Vad vi faktiskt driver just nu (allt annat nedan är kö, parkerat eller arkiv):

- **Live-betalningar** — härda Stripe test-mode → live. Öppna trådar i [Live-betalningar](#live-betalningar-production-readiness) + [Plattformshärdning](#plattformshärdning-pre-live). Enda hårda blockern är **Stripe företagsverifiering** (ägare: Stripe/Johan), inte kod.
- **Demovärdig webb / staging** — Dagens rutt levererat (MVP + riktig körsträcka + demo-seed), CI-gate på staging-PR:er aktiv. Kvar: besöksplats-modell → Stall-epic (discovery).

**Vilande tills beslut/blocker löses** (ej aktivt drivna): Messaging-epic, Fortnox-fakturering, native kundupplevelse, ruttplanering live (Mapbox-token), provider subscription. Se [Kräver PO-beslut](#kräver-po-beslut).

---

## Kräver PO-beslut

Samlade produkt-/strategibeslut som väntar på Johan. Tills beslut: inget arbete startas.

| Beslut | Fråga | Påverkar |
|--------|-------|----------|
| `provider_subscription` | Vilken prismodell? Stripe subscription-infrastruktur är klar. | Monetarisering |
| `stable_profiles` | Behålla eller ta bort? Aldrig testad med riktiga användare. | Feature-yta, underhåll |
| `demo_mode` | Behövs efter lansering, eller kan släckas? | Demo-spår |
| Mapbox-token | Köpa konto/token för att aktivera `route_planning` + `route_announcements` (kod klar)? | Ruttplanering live |
| Fortnox API-access | Ansöka om access för fakturerings-integration? | Fortnox-spår |
| Seven Dimensions + teater-metodik (R8) | Behåll / förenkla / ta bort? Process-metodik-eval; fönstret (S55) passerat. Din process-kompass. | Arbetssätt |

> Process-/tech-lead-beslut (inte PO) ligger under [Process & tech-debt](#process--tech-debt-vid-tillfälle): t.ex. `gh-pr-merge`-wrapper (enforcement eller bort) och versionering av `.claude/skills`.

---

## Blockerare (väntar på Johan)

| Story | Blockerare | Effort |
|-------|-----------|--------|
| Push live (APNs) | Apple Developer 99 USD | Config, 15 min |
| Stripe live-mode | Stripe företagsverifiering | Config, 15 min |
| Swish aktivering | Stripe företagsverifiering | 1 rad kodändring |
| Uppgradera till Vercel Pro | $20/mån — Hobby tillåter inte kommersiellt bruk | Config, 5 min |

---

## Live-betalningar (Production Readiness)

> Öppna trådar inför **live-betalningar**. Härstammar från betalnings-hardening-spåret — se [wrap-up-retro](../retrospectives/2026-06-06-payment-hardening-wrapup.md).
>
> **Customer Purchase Readiness (R4, 2026-10-16): `NOT READY`.** Den prioriterade slice-listan (D1, C1–C7, D2–D5, A, B, E1–E2) med vågor och villkor för en pilot finns i [sprintdokumentet, R4-beslut](customer-purchase-readiness-2026-10.md). D1 (säljarmodell, [beslutsunderlag](../architecture/payment-marketplace-model-decision.md)) blockerar alla livebetalningar.

| Item | Storlek | Beskrivning | Trigger |
|------|---------|-------------|---------|
| Checkout Sessions Spike | S | Utvärdera Stripe Checkout Sessions (`ui_mode=elements`) mot nuvarande direkt-PaymentIntents. Se [spike-doc](../architecture/spike-stripe-checkout-sessions.md). Mer färdigt checkout-stöd, mindre egen kod. | Före production payments |
| Stripe Idempotency Keys (ersatt av C1) | S | Ersatt av readiness-slice C1 (en betalningsstart per bokning, P0). R2 visade tre bekräftningsbara PaymentIntents för samma bokning. Se [sprintdokumentet](customer-purchase-readiness-2026-10.md). | Före live |
| Restricted Stripe Keys | S | Byt `sk_` → restricted key (`rk_`) med least-privilege per miljö. En komprometterad `rk_` gör mindre skada. | Före live (test + prod) |
| 3DS Verification (omklassad 2026-10-16) | S | CSP-ändringen behövs inte: 3DS-testkortet gick igenom i staging (Customer Purchase Readiness R2), eftersom utmaningen laddas inuti Stripes egen iframe. Kvar är en go-live-kontroll med 3DS i fler webbläsare och med live-kort. Se [sprintdokumentet](customer-purchase-readiness-2026-10.md). | Vid live-E2E |

## Plattformshärdning (pre-live)

> Tvärgående robusthet inför produktion — se [wrap-up-retro](../retrospectives/2026-06-06-payment-hardening-wrapup.md).

| Item | Storlek | Beskrivning | Trigger |
|------|---------|-------------|---------|
| Service Worker Update Strategy | M | Säkerställ att ny SW tar över efter deploy (skipWaiting-prompt eller versions-trigger). Browser fastnade på gammal SW efter deploy → risk att fixar inte når användare. | Nästa SW-bugg, eller före prod |
| Payment Security Review | M | Formell oberoende säkerhetsgranskning av hela betalflödet (IDOR, server-side amount, webhook-signatur, ownership, idempotens). | Före production payments |
| Production Monitoring (ingår i D5) | M | Alerting/observability för betalningar (failed payments, webhook-fel, dedup-anomalier) via Sentry/loggar + larm. Ingår i readiness-slice D5. R3 visade att `logger` inte skickar fel till Sentry. | Vid/före live |
| Fixa fire-and-forget i AuthService + övriga notifiers | 1-2h | `AuthService.requestPasswordReset` skickar `emailService.sendPasswordReset(...).catch(() => {})` och returnerar direkt. På Fluid Compute kan instansen termineras innan fetch slutförs → mail skickas aldrig. **Bevis 2026-04-30**: 2 av 3 password-reset-mail nådde aldrig Resend. Fix: `await waitUntil(...)` från `@vercel/functions` eller blockerande `await`. Audit alla `.catch(() => {})` i `src/`. |
| CI-guard: kräv icke-tom APP_URL i prod-build | 1-2h | `APP_URL` saknades i Vercel prod-env i månader → email-länkar pekade på localhost. `scripts/check-prod-env.ts` verifierar att vars finns men inte att de har värde. Lägg till non-empty-check i `prebuild` när `VERCEL_ENV=production` (APP_URL, DATABASE_URL, NEXT_PUBLIC_SUPABASE_URL, RESEND_API_KEY, STRIPE_SECRET_KEY). |
| Utred missade påminnelser (cron stoppad av brandväggen) | S | Fynd 2026-12-22: geo-regeln i Vercels brandvägg utmanade `vercel-cron/1.0`, så `/api/cron/booking-reminders` och `/api/cron/send-reminders` fick challenge i stället för att köras. Rättat samma dag (D2). Okänt hur länge, eftersom Hobby-planen bara visar 24 timmar. Utred i Resends logg eller i databasen om påminnelser har uteblivit och om något behöver skickas i efterhand. Verifiera att båda jobben går igenom 2026-12-23. | Nu |
| Quality Gates körs inte på `main` efter Dependabots auto-merge | S | Fynd 2026-12-22: 8 Dependabot-PR:er (#580–#591) auto-mergades av `github-actions` efter gröna PR-grindar, men en sådan merge startar ingen push-körning. Senaste körningen på `main` är `9da3a961`, och `deploy-production.yml` kräver en körning för exakt den SHA som ska deployas, så HEAD på `main` är inte deploybar. Alternativ: lägg till `workflow_dispatch` i `quality-gates.yml`, eller låt auto-merge-flödet starta grinden efter merge. | Före D3 |
| Håll UptimeRobots IP-lista i brandväggsregeln aktuell | XS | Geo-regeln undantar UptimeRobots 206 adresser (tre `ip_address`-villkor, Vercel tar högst cirka 75 värden per villkor). Listan ändras ibland. Hälsocheck-skillen jämför mot `https://uptimerobot.com/inc/files/ips/IPv4andIPv6.txt`. | Vid avvikelse i hälsochecken |
| Okänt värdnamn `equinet-app-test.johanlindengard.com` | XS | Fynd 2026-12-22: 66 anrop på ett dygn (mest skannrar) till ett värdnamn som inte finns i någon driftguide. Ta reda på vilket projekt och vilken deployment det pekar på, och ta bort det eller dokumentera det. | Nu |
| Vercel Web Analytics ger 404 i prod | XS | Fynd 2026-12-22: `/_vercel/insights/script.js` ger 404 i produktion, så Web Analytics är inte aktiverat för `equinet-app`. Aktivera det eller ta bort `<Analytics />`. | Vid tillfälle |
| Staging-demons Dagens rutt är tom | XS | Fynd 2026-12-22: demoseeden lägger bokningar relativt till seeddatumet, så Dagens rutt visar "Inga bokningar idag". Ingår i omseedningen i D4 (SC-OPS-003). | D4 |

---

## Betalning

| Story | Effort | Beroende |
|-------|--------|----------|
| Swish i Payment Element | 1 rad + test | Stripe företagsverifiering |
| Provider subscription (monetarisering) | 1-2 veckor | Prissbeslut (se Kräver PO-beslut) |
| Fortnox-integration (fakturering) | 2-3 veckor | Fortnox API-access (se Kräver PO-beslut) |

## Kritiskt

| Story | Effort | Varför kritiskt |
|-------|--------|----------------|
| GDPR data retention policy + cron | 1 dag | Lagkrav. Radering av gammal data, definierade lagringsperioder. |
| **Journal enligt Jordbruksverkets krav för godkända hovslagare** | Ej uppskattat (flera veckor). Slicea med Seven Dimensions före start. | Lagkrav för målgruppen. Godkända hovslagare måste föra journal: djurhållare, hästens identitet, datum/tid, anamnes, status, ev. diagnos och behandling, utförarens namn och titel, läkemedel (namn, styrka, dos, behandlingstid, karens). Spara minst 5 år från sista införandet. Rättelser ska lämna originaltexten läsbar och signeras + dateras. Digital journal OK om kraven uppfylls ([Hovslagareföreningen](https://hovslagareforeningen.se/en/godkand-hovslagare/journalforing/)). **Gap i dag:** `HorseNote`/`ProviderCustomerNote` är fritext utan dessa fält, `updatedAt` skriver över utan ändringshistorik, `onDelete: Cascade` från `Horse` raderar anteckningar, och `DataRetentionService` (2 år inaktivitet, flagga `data_retention` av) krockar med 5-årskravet. Viktigare när titeln skyddas 2030. Konkurrenten Equikura anger att de följer reglerna. Öppet: exakt föreskrift (SJVFS-nummer) och om kraven gäller icke-godkända hovslagare. Se affärsplanen (avsnitt 5–7). |
| Justera startsidans "Hästjournal"-påstående | <0.5 dag | `src/app/page.tsx:36` lovar "Hästjournal — samlat på ett ställe". Kan läsas som att Equinet uppfyller journalkraven för godkända hovslagare, vilket det inte gör förrän raden ovan är klar. Byt till t.ex. "Hästens historik" tills vidare. |

---

## Sökning och discovery

| Story | Effort | Beskrivning |
|-------|--------|-------------|
| **providerCategory på Provider** (strukturerad tjänstekategori) | 1-2 dagar | Schemaändring: `providerCategory String?` på `Provider` (t.ex. "hovslagare", "veterinär", "tränare"). Leverantören väljer i profilformuläret. `serviceType`-filtret i `ProviderRepository` söker primärt i fältet — inte synonymhack mot tjänstenamn. Löser rotorsaken till att "Alingsås Hovservice" inte hittades **och** ersätter `SERVICE_CATEGORY_TERMS`-workarounden (hotfix 2026-04-24). Kräver: Prisma-migration + profilformulär-UI + seed-data + repo-filter + RLS-audit + ta bort `SERVICE_CATEGORY_TERMS`. *(Konsoliderar tidigare dubblett "category-fält på Service" från status.md.)* |

## Kvalitet och säkerhet

| Story | Effort | Prioritet |
|-------|--------|-----------|
| **Dependency maintenance (npm audit)** — 23 kvarvarande advisories | 8 små PR:er (LÅG/MEDEL) | **Ej drift-blocker** (Next.js high-DoS redan fixad i prod, PR #431). Kvar: 3 critical + 8 high + 11 moderate + 1 low, alla i dev/build/test-verktyg eller transitiva som inte är exploaterbara i Equinets runtime. Prioriterad plan + riskmatris i [dependency-maintenance-backlog.md](../operations/dependency-maintenance-backlog.md). Börja med PR-A `@sentry/nextjs`→10.62 (rensar ~9) + PR-B apns2-transitiver (critical fast-jwt + high undici). Ingen `audit fix --force`, en ägar-dep per PR. |
| **Staging-demo: fasta demouppgifter och realistiska seed-adresser** (readiness R2, 2026-10-16) | Read-only bedömning, 30 min | Demoknapparna har fasta inloggningsuppgifter i klartext i `src/components/landing/demo-personas.ts` i ett publikt repo, och staging-seeden använder e-postadresser på riktiga domäner (t.ex. gmail, icloud). Troligen avsiktligt för demon; bekräfta att kontona saknar behörigheter utöver demo och att adresserna inte kan tillhöra riktiga personer. Se [retro](../retrospectives/2026-10-16-customer-purchase-readiness-retro.md). |
| **Supabase Security Advisor — 3 WARN-fynd** (upptäckta 2026-09-15, ej åtgärdade) | Read-only investigation, ej uppskattad | (1) `custom_access_token_hook` + `rls_provider_id` har muterbar `search_path`. (2) `handle_new_user()` är `SECURITY DEFINER` och publikt anropbar av `anon`+`authenticated` via `/rest/v1/rpc/handle_new_user`. (3) Leaked-password-protection avstängt i Supabase Auth. Bekräftat i både prod (`xybyzflfxnqqyxnvjklv`) och staging (`zzdamokfeenencuggjjp`) via `get_advisors`. Ingen exploaterbarhet verifierad ännu — nästa steg är en separat read-only granskning av vad `handle_new_user()` faktiskt gör om den anropas direkt (utanför sin avsedda trigger-kontext) innan något ändras. |
| **Feature flag source-of-truth (beslut B)** — prod-migrering kvar | DB-reconcile + deploy + env/store-cleanup | **Beslutat B (2026-06-13): Supabase DB enda source of truth, Edge Config borttaget.** Kod + docs klara (Fas 1+2). Kvar: (1) reconcile prod-DB `follow_provider`+`municipality_watch` → true FÖRE prod-deploy (annars regression), (2) prod-deploy, (3) ta bort `EDGE_CONFIG`/`EDGE_CONFIG_ID`-env + Vercel Edge Config-store. Se [feature-flag-source-of-truth-debt.md](../operations/feature-flag-source-of-truth-debt.md). |
| Leaflet CSS lazy-load (licensrisk) | 15 min | `leaflet.css` importeras i layout.tsx (alltid). Flytta till `RouteMapVisualization.tsx` (lazy). Eliminerar Hippocratic-licenserad kod från sidor som inte använder ruttplanering. Se `docs/security/license-audit-2026-04-15.md`. |
| E-postverifiering Resend i prod (S17-5 / S22-3) | 0.5 dag | **Blockerad** — kräver domänverifiering eller Resend Pro. Gratis-konto tillåter bara eget e-post. Verifiera leverans i prod. |
| BDD integrationstester — horses, booking-series, bookings POST, group-bookings join | 1 dag | Kärndomäner saknar integration: Horses (8 routes), Booking-series (3), `POST /api/bookings`, `POST /api/group-bookings/join` (Serializable). 18/181 routes har integration. Audit: [bdd-coverage-audit-2026-04-25.md](../research/bdd-coverage-audit-2026-04-25.md). |
| Hårdkodad fel domän i `data-retention-warning.ts` | 10 min | `src/lib/email/templates/data-retention-warning.ts:4` fallback `https://equinet.vercel.app` (utan `-app`). Använd `process.env.APP_URL \|\| 'http://localhost:3000'` som övriga templates. |
| Help-data drift protection | 15-30 min | CI-validation som regenererar `articles-data.ts` och diffar mot committed version. Bevisat behov efter PR #333 (staging hade tom hjälpsektion pga `.vercelignore` + build-time-generator). Story: [help-data-drift-protection.md](../stories/help-data-drift-protection.md). |
| Audit hårdkodade framtida datum i tester (time-bomb-audit) | 30 min–1h | Booking-series-fail (fixad 2026-05-14) hade rotorsak i hårdkodat `firstBookingDate: "2026-05-01"`. Risk: fler test-fixtures har samma time-bomb. `grep -rE '"20[2-3][0-9]-..."' src/**/*.test.ts e2e/**`, byt till dynamiska datum, ev. ESLint-regel/pre-commit-check. |
| URL-konfigurationsmatris | 30 min | `docs/operations/url-configuration.md`: alla URL-config-platser (Vercel `APP_URL`, Supabase Site URL + Redirect URLs, Stripe webhook, Resend-domän, iOS prod-URL). Vi har bränt oss på trippel-miss. |
| recurring_bookings E2E-verifiering | 1 dag | Medel. |
| group_bookings E2E + UX-review | 2-3 dagar | Medel. |
| E2E: fixa skippade tester | 1-2 veckor | Låg prioritet. |
| withApiHandler resterande routes (~131 st) | Löpande | Opportunistiskt. |
| Zod `.strict()` på mobile-token | 30 min | Saknas på request body. |
| console.* i legacy docs | 0.5 dag | Låg prioritet. |
| horses-CRUD coverage-gap (S43-1) | 1-2h | `page.test.tsx` täcker bara form-nivå; delete-bekräftelsedialog, edit-flöde och `handleDelete`/`handleAddHorse` fetch-logik otestade. MSW-mockad page-test eller tunn E2E-smoke. Slå ev. ihop med BDD-coverage-item. |
| due-for-service `filter=upcoming`-test saknas (S43-2) | 15 min | Integration-test täcker `overdue` + `all` men inte `filter=upcoming` (route-URL:en dokumenterar parametern). |

## Kodeffektivitet (tech debt)

### Content-as-code (~4 000 rader)

| Fil | Rader | Problem | Lösning | Effort |
|-----|-------|---------|---------|--------|
| `src/lib/help/articles.provider.ts` | 1335 | Hjälpartiklar hårdkodade i TS | Flytta till markdown, läs vid build | 0.5 dag |
| `src/lib/help/articles.customer.ts` | 788 | Samma | Samma | Ingår ovan |

### Stora filer (>500 rader)

| Fil | Åtgärd | Effort |
|-----|--------|--------|
| 10+ filer runt 520-620 rader | Gränsfall, åtgärda vid nästa ändring | Löpande |

## Offline PWA-stabilitet

| Story | Effort | Beskrivning |
|-------|--------|-------------|
| Kund-offline (fas 4) | 1-2 dagar | **Parkerad** (2026-04-17) — fokus på leverantörens upplevelse. Se [Parking lot](#parking-lot). |
| Utloggad hård-navigering till skyddad `/provider/*`-route fastnar på skeleton | 0.5-1 dag (undersökning + fix) | **Upptäckt 2026-09-26** under demo-verifiering på staging (befintligt beteende, reproducerat både lokalt och på staging — orelaterat till PWA-cachefixen i samma session). En utloggad besökare som hård-navigerar direkt till t.ex. `/provider/calendar` blir kvar på URL:en och fastnar på `<CalendarSkeleton />` för evigt (`if (isLoading \|\| !isProvider) return <CalendarSkeleton />` i `src/app/provider/calendar/page.tsx:427`) istället för att redirectas till `/login`. `middleware.ts` matchar `/provider/:path*` och redirectar till `/login` för routes utan giltig Supabase-session — men i den reproducerade sekvensen skedde ingen redirect (headern visade "Logga in", URL:en förblev `/provider/calendar`), vilket tyder på att requesten aldrig nådde/utvärderades korrekt av middleware för denna navigeringsväg. Ingen datexponering (ingen användardata syns, bara en tom skeleton) — ren UX-brist, inte en säkerhetsbugg. Kräver undersökning: (1) verifiera om service workerns NetworkFirst-hantering av navigation-requests kan kringgå middleware-utvärdering för denna route, (2) lägg annars till en klient-side fallback (`router.push("/login")`) i sidor som villkorar rendering på `isProvider`/`isCustomer` istället för att bara visa skeleton i oändlighet. |

## Agent-navigering (kodkarta)

> **Hypotes:** Domänkarta i `.claude/rules/code-map.md` sparar 3-5 sökningar/uppgift. Steg 0 klart (20 domäner, 169 routes).

| Story | Effort | Beskrivning |
|-------|--------|-------------|
| Feature flag → fil-mapping | 1h | Vilka filer berörs av varje flagga. Grep-baserat. |
| Domän-metadata i koden | 2h | JSDoc överst i varje Service: routes, repos, flagga. |

## Pattern-katalog (djupdokumentera guldkorn)

> Mönster (2026-04-17) som är smartare än vanligt men bara finns som kod. ~1 dags docs-arbete totalt. Full motivering i chat-retro 2026-04-17.

| Story | Effort | Värde |
|-------|--------|-------|
| Dubbelt skyddslager (auth + RLS) som pattern | 1h | Defense in depth. Framtida integrationer följer samma tänk. |
| AI Service-mönster (generic) | 1h | 2 AI-features med samma struktur (Zod-output, prompt-injection-skydd, rate limiting). |
| Gateway abstraction (Payment/Accounting/...) | 1h | Interface + impl för utbytbara tredjeparter. Konkret vid Fortnox. |
| Circuit breaker (generaliserat) | 30 min | Finns i sync-engine, kan generaliseras. |
| Feature flag prioritet (env > DB > code) | 30 min | Missförstås ofta. |
| Optimistic UI med revert (iOS + webb-port) | 30 min | Pattern från iOS, kan porteras till webb. |
| Fire-and-forget notifier (utöka rad) | 15 min | Varför pattern existerar. |
| E2E-spec-taggning för cleanup | 15 min | Rad i patterns.md. |

---

## iOS

> *(S29-stories i sprint 29: iOS Polish + mobile-mcp-verifiering.)*

### iOS-migrering (6 kvarvarande provider WebView-skärmar)

| Skärm | Bakom flagga | Komplexitet | Beroende |
|-------|-------------|-------------|----------|
| Röstloggning | voice_logging | Hög (Speech + AI) | Inget |
| Annonsering | route_announcements | Medel | Inget |
| Business insights | business_insights | Medel | Inget |
| Ruttplanering | route_planning | Hög | Mapbox-token |
| Gruppbokningar | group_bookings | Hög | Inget |
| Hjälpcentral | help_center | Låg | Inget |

**Kundskärmar (alla WebView):** Bokningar, hästar, gruppbokningar, profil, FAQ, hjälp, export.

### iOS-kontrakt och repo-utbrytning

> Förstudie 2026-10-07: [ios-api-contract-study.md](../architecture/ios-api-contract-study.md). **Beslut: iOS ligger kvar i monorepot** tills minst en trigger inträffar (självständig releasecykel, separat team/ägarskap, iOS-CI belastar huvudrepot väsentligt, separata åtkomstbehörigheter, versionerat och oberoende verifierbart API-kontrakt, monorepots storlek/verktygsprestanda blir ett konkret problem). Parkerad migrationsplan: [ios-repo-extraction-plan.md](../plans/ios-repo-extraction-plan.md).

| Story | Effort | Beskrivning |
|-------|--------|-------------|
| Repo-utbrytning av `ios/` (PARKERAD, trigger-styrd) | Se plan | Kräver Johans godkännande per steg. Checkpoint-SHA, Git-bundle, temporär klon, secret scan före push, parallellperiod med en källa, separat reversibel PR som tar bort `ios/`. |
| Ta bort `mobile-token`-rest | 1h | `requestMobileTokenForNative` anropar `/api/auth/mobile-token` som inte finns; iOS ignorerar `requestMobileToken`. Rensa även Keychain-servicenamn och rate-limit-prefix. Studie Fynd 2. |
| Verifiera `APNS_BUNDLE_ID` | 30 min | Kod-default och `.env.example` säger `com.equinet.app`, appen är `com.equinet.Equinet`. Kontrollera att miljövariabeln är satt; överväg test. Studie Fynd 3. |
| Kontraktsfixtures + kontraktstester | 1-2 dagar | `contracts/ios/` med delade JSON-fixtures, Vitest (route) + XCTest (Codable) mot samma filer; push- och widgetpayload; gruppbokningsroutes saknar tester. Studie "Testgap". |
| Versionshandshake | 0.5 dag | iOS skickar `X-App-Version`; backend loggar och kan svara 426 på `/api/native/*` vid min-version. Börja med loggning. Billigast innan första release. |

### iOS: deinit-krasch på iOS 26.2-runtime (workaround på 5 klasser)

> Upptäckt 2026-10-08. Rotorsak: `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` gör `deinit` implicit isolerad (`swift_task_deinitOnExecutor`), vilket aborterar i Swift-concurrency-runtimen på iOS 26.2 ("pointer being freed was not allocated"). Syns inte på iOS 26.5. Åtgärd (PR #545): `nonisolated deinit { }` på de fem klasser där kraschen reproducerats (`NetworkMonitor`, `DashboardViewModel`, `SpeechRecognizer`, `BridgeHandler`, `CalendarSyncManager`) + regressionstester (`DeinitSafetyTests`). CI-skip-listan är borttagen.

| Observation | Beskrivning |
|-------------|-------------|
| 17 övriga klasser med isolerad deinit (ej ändrade) | Alla andra projektklasser (view models, `AuthManager`, `APIClient`, `PushManager`, `AppCoordinator`, `AppDelegate`, `WeakScriptMessageHandler` m.fl.) genererar också `swift_task_deinitOnExecutor` men har inte reproducerat någon krasch. Ändra först om ett verkligt test eller användarflöde kraschar. Osäkert om riktiga enheter på iOS 26.2 påverkas; ej testat på enhet. |
| Ingen deinit-städning i de fem klasserna | `Timer` i `NetworkMonitor`/`SpeechRecognizer` invalideras bara i `stop()`, inte vid deallokering (closures har `weak self`). Befintligt beteende, ej ändrat. |

Ta bort workarounden när lägsta stödda iOS inte längre inkluderar den påverkade runtimen.

### iOS övrigt

| Story | Effort | Beskrivning |
|-------|--------|-------------|
| Native schema-redigering | 1 dag | AvailabilitySchedule + AvailabilityException redigeras idag i WebView. Provider använder dagligen. |
| iOS Snapshot-tester | 0.5-1 dag | Swift Snapshot Testing över 15 native-vyer. Fångar visuella regressioner. |
| iOS auth-polish (S48-0 review-follow-up) | 2-3h | 7 minor-fynd: HTTPCookieStorage domän-scope-verifiering, re-exchange vid JWT-rotation, cookie-rensning i logout, defensiv domän-filter, refresh-token i header, utökade mock-tester, user-facing fallback vid exchange-fel. Alla defense-in-depth/UX-polish. |
| Live Activity för pågående bokning (iOS 16+) | 1-1.5 dag | Lock Screen + Dynamic Island. Wow-feature. *(Parking lot-kandidat.)* |
| Siri Shortcut "Nästa bokning" | 0.5 dag | NSUserActivity + App Intent. *(Parking lot-kandidat.)* |
| LoginError `emailNotConfirmed` eget fall | 30 min | S34-3: ger "fel e-post/lösenord" istället för "verifiera din e-post". |
| LoginError `.cancelled` URLError | 30 min | S34-3: mappas till `.networkUnavailable` men kan triggas av app-navigering. |
| ios-learnings + patterns från S34 | 30 min | `.confirmationDialog`, `LoginError`-enum, `URLError`-catch-ordning, mailto-encoding → `.claude/rules/ios-learnings.md`. |
| iOS native-flöde-audit via mobile-mcp (S42-4) | 1-1.5h | 13 native-flöden, visuell baseline. Pre-launch-värde för iOS. Avbruten från S42. |
| iOS XCUITest smoke-svit | 2-3 dagar | Plan finns ([ios-xcuitest-bootstrap.md](../plans/ios-xcuitest-bootstrap.md)). Login + 3 native-flöden. Post-launch. |

## Due-for-service (uppföljning)

| Story | Effort | Beskrivning |
|-------|--------|-------------|
| Proaktiv push-notifikation vid förfallna hästar | 45 min | Daglig cron `/api/cron/due-for-service-notify` → push via `PushDeliveryService` + `DueForServiceLookup`. Infrastrukturen finns. Teateranalys 2026-04-25 (GAP 4). |
| UX: "Boka"-knappen i förfallna-listan | 30 min | Förifyll häst + tjänst i kalendern/manuell-bokningsdialog istället för bara länk. Sprint 60 review-fynd. |

## Dagens rutt (uppföljning)

| Story | Effort | Beskrivning |
|-------|--------|-------------|
| Besöksplats-modell (→ Stall-epic) | Discovery | Dagens rutt använder i demon kundens **hemkoordinat** som proxy för **besöksplats**. Korrekt modell: stall-/besöksadress kopplad till häst/bokning (en kund kan ha hästar på olika stall). Hör hemma i kommande **Stall-epic/discovery**, inte i Dagens rutt. Demo-förbehåll dokumenterat i [verifieringsdokumentet](../discovery/dagens-rutt-verifiering-2026-06.md). |
| Provider booking-detaljvy (`/provider/bookings/[id]`) | 0.5-1 dag | Ingen per-bokning-detaljvy för leverantör finns idag (`/provider/bookings` är en listvy, ingen `[id]`-route) → stoppkortet i Dagens rutt kan **inte** länka till bokningsdetaljer. När en sådan vy byggs: gör stoppkortet klickbart dit (`stop.id` = bookingId finns redan i `today-route`-svaret). Medvetet **ej byggt** i "Navigera"-slicen 2026-06-07. |
| Hydration mismatch (React #418) på Dagens rutt | <0.5 dag | `/provider/today` loggar konsolfel **React #418 (hydration mismatch)** vid laddning. Sannolik orsak: datumsträngen ("tisdag 9 juni") renderas olika på server vs klient (locale/tidszon vid SSR). Påverkar inte stall-/ruttdata — funktionellt grönt — men bör städas (t.ex. rendera datumet client-only via `useEffect`/`suppressHydrationWarning`, eller stabilisera locale-formattering). Upptäckt vid staging-verifiering av stall-RLS 2026-06-09, se `docs/ux/visual-audit/stall-route-provider/`. |

> Klart i Dagens rutt-spåret: MVP, riktig körsträcka, demo-seed, OSRM-dedup — se [Arkiv / Done](#arkiv--done).

## Features som kräver arbete innan lansering

| Flagga | Problem | Effort |
|--------|---------|--------|
| route_planning | Kräver Mapbox-token | Konto + token + verifiering 1-2 dagar |
| route_announcements | Beroende av route_planning | Löses med route_planning |
| business_insights | Behöver realistisk data | Polish + seed-data 1-2 dagar |
| offline_mode | Komplex, inga E2E-tester | E2E + stabilisering 1-2 veckor |
| follow_provider | Värde vid volym | Verifiering vid skalning |
| municipality_watch | Värde vid volym | Verifiering vid skalning |
| stable_profiles | Aldrig testad i prod | **Beslut behövs** — hanteras via [Stall-epic](#stall-epic-post-launch). Skyddar enbart stallägar-flödet (profiler, spots, invites, nav); häst → stalltillhörighet är numera grundfunktion utan flagga. |

## Messaging-epic (post-launch)

> Slicad enligt Seven Dimensions 2026-04-18. Separat från leverantör↔leverantör-epic. Se [epic-messaging.md](../ideas/epic-messaging.md).

| Slice | Effort | Beskrivning |
|-------|--------|-------------|
| Slice 1 (MVP): per bokning, text, polling | 4-5 dagar | Ny Conversation/Message-domän, inkorg + tråd-vy, push. 80% av värdet. Post-launch. |
| Slice 2: bilagor (bild) | 1-2 dagar | Supabase Storage. Efter Slice 1 mätt. |
| Slice 3: realtid | 1-2 dagar | Ersätt polling med Supabase Realtime. Nice-to-have. |
| Slice 4: röstmeddelanden | 2-3 dagar | Återanvänd SpeechRecognizer (S8). |
| Slice 5: förfrågningar före bokning | 2-3 dagar | Kräver triage/spam-skydd-beslut. |
| Leverantör ↔ leverantör community (separat epic) | 2-3 sprintar | Nätverkseffekt (remisser, vikarier). Utforska efter messaging-epic validerats. |

**Messaging-polish (minor, post-MVP):** aria-label på ProviderNav-badge (15 min), pending-state på MessagingSection-knapp (15 min), pagination för långa trådar (1-2h), leverantörs-läskvitto (1h), typing indicator (2-3h).

## Stall-epic (post-launch)

> Slicad enligt Seven Dimensions 2026-06-07. Se [epic-stall.md](../ideas/epic-stall.md). **Discovery-fynd:** Stable-foundation (modell, stallägar-flöde, invites, spots, `Horse.stableId`) är **redan byggd** men avstängd bakom flaggan `stable_profiles`. Effort skiljer på *aktivera* (befintlig kod) och *bygga* (nytt).

| Slice | Effort | Beskrivning |
|-------|--------|-------------|
| ~~Slice 1 (grundbyggsten): häst → stalltillhörighet + namn på profil~~ **LEVERERAD 2026-06-07** | 2-4h (aktivera) | Bröts först ut till flaggan `horse_stable_link`; PO befordrade till grundfunktion → flaggan borttagen, alltid aktiv. Stallägar-flödet förblir av bakom `stable_profiles`. Demo-stall i seed. |
| Slice 2: stallprofil synlig (skapa stall, se hästar i stallet) | 0.5 dag (aktivera) | Aktivera befintlig stallägar-kod efter verifieringsrunda. |
| Slice 3: medlemskap + inbjudningar med godkännande | Medel (bygga) | Medlems-entitet + ansök/godkänn-flöde saknas idag. |
| Slice 4 (kärnvärde): gemensamt leverantörsbesök | Störst (bygga) | Stall-koppla `GroupBookingRequest`; flera hästar till ett besök. Det enda genuint nya. |
| Slice 5: roller/multi-admin, synlighet, häst i flera stall | Medel (bygga) | Schemaändring: single owner → roller; single `stableId` → m2m. |

## Besöksplats och restid-epic

> Slicad 2026-10-30. Se [epic-besoksplats-restid.md](../ideas/epic-besoksplats-restid.md). **Beslut:** besöksplatsen är stallets adress. Står hästen i ett stall som inte finns i Equinet anges platsen på hästen. Bufferten blir ett standardvärde som leverantören kan ändra. **MVP inte bestämd**; Johan tittar på förslaget igen.

| Slice | Effort | Beskrivning |
|-------|--------|-------------|
| Slice 1 (MVP-förslag): besöksplats | 2-3 dagar | Fältet "Hästen står på" på hästen. Gemensam regel stall → hästens plats → ägarens hemadress, använd i tidslistan, i bokningskontrollen och i Dagens rutt. Schemaändring på `Horse` (tech-architect). |
| Slice 2: plats krävs vid bokning | 1-2 dagar | Kunden anger plats i bokningsflödet om hästen saknar plats. API:et avvisar annars. Reserven till hemadressen tas bort. |
| Slice 3: buffert och samma plats | 1-2 dagar | Bufferten blir ett standardvärde som leverantören kan ändra (i dag hårdkodade 60 minuter). Samma plats ger ingen restid. Schemaändring på `Provider`. |
| Slice 4: riktig körtid | 1-2 dagar | OSRM-vägsträcka i restidskontrollen i stället för fågelväg × 1,2. Beror på driften av OSRM. |
| Slice 5: kontroll överallt | 1 dag | Restidskontroll även för manuella bokningar och ombokningar. |

## Process & tech-debt (vid tillfälle)

| Item | Effort | Beskrivning |
|------|--------|-------------|
| Dokumentationsstädning: `docs:validate` + trasiga länkar | ~0.5-1 dag | 287 valideringsfel i 160 filer (96 ogiltig `status`, 56 ogiltig `category`, 27 saknar `sections`, 18 saknar frontmatter; mest `docs/sprints`, `retrospectives`, `done`) och ca 44 trasiga relativa länkar i 17 filer utanför `docs/archive`. `docs:validate` körs inte i CI/hooks/`check:all`. Förslag: normalisera vokabulär (skript/utökade enum), lägg frontmatter, fixa länkar, sedan koppla in som baslinje-gate. Ingen åtgärd påbörjad. |
| **✅ LÖST 2026-06-12: Offline E2E Smoke RLS-grant-fel (blockerade prod-release)** | klart (PR fix/offline-e2e-rls-grants) | **Rotorsak (bekräftad lokalt):** `anon`/`authenticated`/`service_role`-tabellgrants på Booking/Notification/Service kom **enbart** från Supabase **default privileges** (auto-grant vid table-skapande) — inga explicita grants i migrationerna. Default privileges applieras **icke-deterministiskt** i CI (race mellan `supabase start`-init och `prisma migrate deploy`); förlorar racet → Prisma-skapade tabeller får inga grants → `permission denied for table Booking/Notification/Service` → `offline-mutations.spec.ts:230` timeoutar (bokningskort renderar ej). Inte orsakat av messaging-releasen. Passerade på #398 = vann racet. **Lösning:** explicita `GRANT ... TO anon/authenticated/service_role` på alla public-tabeller + `ALTER DEFAULT PRIVILEGES` i slutet av `supabase/auth-triggers.sql` (applieras efter migrate deploy via `--url` i CI); RLS skyddar fortfarande raderna. Bonus: `--schema` på `npm run setup` (lokal determinism). Verifierat lokalt: revoke → permission denied reproducerat → applicera auth-triggers.sql → grants återställda. **Offline-smoke-bekräftelse sker via #404-rerun** (offline-smoke körs bara på base=main). |
| Teckenkontroll ger falskt positiv på URL:er (readiness-retro 2026-10-16) | 15-30 min | `scripts/check-swedish.sh` blockerar `docs/sprints/` när en URL-sökväg innehåller ett ASCII-ord från kontrollens ordlista (hände med en Skatteverket-länk). Undanta URL:er i markdown-länkar i stället för att byta till kortlänkar. Se [retro](../retrospectives/2026-10-16-customer-purchase-readiness-retro.md). |
| Dokumenthygien efter readiness R0 (2026-10-16) | 30 min | Inaktuella påståenden: CLAUDE.md säger att `check-prod-env` saknar kontroll av tomma värden (den finns); backlograden "CI-guard: kräv icke-tom APP_URL" beskriver samma redan lösta gap; huvudkommentaren i `src/domain/payment/PaymentGateway.ts` säger att bara mock finns. Se [retro](../retrospectives/2026-10-16-customer-purchase-readiness-retro.md). |
| Review-matris: auth-UI-gap (S47-0) | 15 min | `src/components/auth/**/*.tsx` matchar bara `ui-component` → saknar security-reviewer trots säkerhets-yta. Lägg rad i `.claude/rules/review-matrix.md`. |
| Docs-sync: environments.md + .env.local-gotcha | 30-45 min | environments.md säger Docker PostgreSQL men vi använder Supabase CLI sedan S17-7. Dokumentera `.env.local`-fallgropen. |
| Versionera `.claude/skills/` (ta bort gitignore-rad) | 1-2h | 13 skills är otracked/osynkade. Granska kvalitet → ta bort `.gitignore`-rad → committa. Trade-off: förlorar per-dev-anpassade skills. *(Process-beslut.)* |
| `gh pr merge`-wrapper: enforcement eller bort | 30-45 min | `scripts/gh-pr-merge.sh` är git-alias-baserat (social norm), triggar inte per default. **Välj ett:** (A) gör self-merge omöjligt via hook/alias-shadowing, eller (B) ta bort scriptet. *(Process-beslut.)* |
| Konsolidera meta-rules-filer | 2-4h | 5 filer (team-workflow, autonomous-sprint, tech-lead, parallel-sessions, auto-assign, ~1200 rader) dokumenterar samma tema. Ingen refereras från CLAUDE.md Snabbreferens. Slå ihop, arkivera resten till `docs/archive/rules/`. *(Process-beslut.)* |
| MessagingDialog öppnar ej i headless Playwright (S50-0) | 30 min | `onClick` triggas men `open`-state flippar ej i headless. API-kedjan funkar → inte prod-blocker. Undersök `--headed` + verkliga browsers. |
| iOS WebView login-bypass för mobile-mcp (S50-0) | 45 min | WKWebView `<input type=password>` = `SecureTextField`, XCUITest kan inte skriva. Utforska: pre-seed session via API + deep link, biometri-bypass, Keychain AutoFill. Utan detta kan iOS login-flöde inte E2E-testas. |
| **✅ LÖST 2026-09-27: Developer Experience: pinna och standardisera Node-version** | klart | `.nvmrc` fanns redan (Node 20) men saknade `package.json#engines`, en `node-version-file`-koppling i CI och en lokal spärr. Standardiserades initialt på Node 20, sedan om till **Node 24 (LTS)** samma dag — Node 20 är EOL och båda Vercel-projekten körde redan Node 24.x. Löst: `engines.node: "24.x"`, `.nvmrc` = 24, CI:s `actions/setup-node` läser `.nvmrc` (en källa), nytt `scripts/check-node-version.sh` körs som `pretest:run`-hook (fångas av både `npm run test:run` och `check:all`) och stoppar tidigt med tydligt fel + åtgärd vid fel huvudversion (inklusive Node 20 och 26). Vercel-projektens `nodeVersion` verifierat = `24.x` på både `equinet-app` och `equinet-staging-app` — redan korrekt, ingen ändring behövdes där. Se [Gotcha #42](../guides/gotchas.md#gotcha-42-fel-node-huvudversion-ger-falska-jsdom-testfel). |

---

## Parking lot

> Idéer som inte drivs nu. Återaktiveras vid behov/efterfrågan.

| Idé | Varför parkerad |
|-----|-----------------|
| Kund-offline (fas 4) | Parkerad 2026-04-17 — kunder har oftast nät, leverantörer är mobila. Återaktivera vid offline-klagomål eller expansion till sämre täckning. |
| Live Activity / Siri Shortcut (iOS) | Wow-features, ej kärnvärde. Återaktivera om demo-/marknadsföringsvärde behövs. |
| Leverantör ↔ leverantör community | Annan persona, annan moderering. Efter messaging-epic validerats. |
| Mät modellval per story (Opus/Sonnet/Haiku) | Metric-dimension i generate-metrics.sh. Efter 10+ stories/modell. |
| MFA-verify minor-fynd (security polish, post-S51-0) | MFA-admin är shippat. 6 minors (distinkta audit-log-strängar för success/failure, submit-disable efter 429, test-assertions på AdminAuditLog, m.fl.). Ej blockerande. Återaktivera om MFA-spåret/forensik prioriteras. |
| Granska "redan fixat"-rate grep-pattern | Metrics-process-justering. Vilande metrics-kadens. |
| S42-3 Full-suite flake-rapport | Flake-baseline, vilande sedan S42. Återaktivera vid flaky-test-problem. |
| Audit hårdkodade framtida datum i tester (time-bomb-audit) | Teknisk kvalitet, ej aktivt. Bevarad från main vid reconcile 2026-06-10. Pre-existing booking-series-fail (fixad 2026-05-14) hade rotorsak i hårdkodat `firstBookingDate: "2026-05-01"` som tickade ner till "förflutet" och bröt 8 tester. Risk: fler test-fixtures kan ha samma time-bomb. Åtgärd vid tillfälle: `grep -rE '"20[2-3][0-9]-[0-1][0-9]-[0-3][0-9]"' src/**/*.test.ts e2e/**`, byt till dynamiska datum där schemat har relativ validering, ev. ESLint/pre-commit-varning. Återaktivera om time-bomb-fail dyker upp igen. |
| **Docs F1** — Hjälpartikel **Dagens rutt** (`/provider/today`), provider | Från docs drift audit 2026-06-11 (slice 3). Flödet är verifierat live; artikeln är klar att skriva. Återaktivera vid grönt ljus. |
| **Docs F2** — Hjälpartikel/sektion **stall som besöksplats** (provider + kund) | Från docs drift audit 2026-06-11. Provider-sidan verifierad, men **kundens stall-kopplingsflöde** (självbetjäning? via leverantör? `stable_profiles`-flagga?) är ej klarlagt → skriv inte förrän flödet bekräftats (oklar produktavsikt). |
| **Docs F3** — Kundguide **kundhem `/hem`** | Från docs drift audit 2026-06-11. Nya kundlandningen (sedan demo-access 2026-06-06) saknar hjälpartikel. Lågt risk; kan slås ihop med F2. |
| **Docs F4** — Integrera **`docs/architecture/provider-workday.md`** i `docs/INDEX.md` + länka från relevanta provider-artiklar | Från docs drift audit 2026-06-11. provider-workday.md räddades i #400 men är ännu inte länkad från INDEX. ~15 min. |

## Vid lansering

> Görs vid lansering, inte före (ingen trafik/extern klient ännu).

| Item | Effort | Motivering |
|------|--------|------------|
| Rate limit alerting → Sentry | 30 min | Ingen trafik ännu. |
| Log aggregation (Axiom/Logtail) | 0.5 dag | Sentry räcker för MVP. |
| Skew protection / rolling releases | 15 min | Kräver Vercel Pro. |
| CORS headers | 15 min | Inga externa klienter ännu (iOS same-origin via WKWebView). |
| A11y-testning (axe-core + Playwright) | 1 dag | WCAG 2.1 AA. |
| iOS accessibility audit (VoiceOver + Dynamic Type) | 0.5-1 dag | NFR-relevant. |
| Supabase Realtime | 1-2 dagar | Live-uppdatering via WebSocket, ersätter SWR-polling. |
| MFA för admin | 1 dag | Supabase TOTP. Kritiskt vid leverantör #2. |
| Lasttestning + prestandabaseline | 1-3 dagar | Vet inte om performance försämras vid volym. |

---

## Arkiv / Done

> Verifierat genomförda items, borttagna från aktiv backlog. Format: item — datum/sprint — bevis/PR.

### 2026-06 (Dagens rutt + betalnings-hardening)

| Item | När | Bevis |
|------|-----|-------|
| Dagens rutt MVP (vy + karta + kalenderingång) | 2026-06-07 | PR #367 |
| Dagens rutt: riktig körsträcka (OSRM) | 2026-06-07 | PR #367 |
| **Dubbel OSRM-call i Dagens rutt** | 2026-06-07 | **PR #370** — geometrin återanvänds via `precomputedRoutePath`-prop, 2→1 anrop. |
| CI quality gates på staging-PR:er + skip av tunga E2E | 2026-06-07 | PR #368 |
| CI: postgres-service bort från lint + type-check | 2026-06-07 | PR #370 |
| Geokoda demo-kunder + 3-stopps demodag | 2026-06-07 | PR #369 (slice 3) — [verifiering](../discovery/dagens-rutt-verifiering-2026-06.md) |
| Decouple Stripe webhook-verifiering från subscription-provider | 2026-06-06 | `StripeWebhookVerifier.ts`, `SUBSCRIPTION_PROVIDER=stripe` krävs ej längre. Config-cleanup klar (deploy `pp7wc26ne`). |
| Pre-existing booking-series-fail (8 tester, time-bomb) | 2026-05-14 | Dynamiskt datum istället för hårdkodat `2026-05-01`. Pre-push utan `--no-verify`. |
| Coverage-gap-krav för S43-2 batch-rapport | S43-2 | Uppfyllt; behålls som process-krav. |

### Tidigare (genomgång 2026-04-11)

| Item | Sprint | Bevis |
|------|--------|-------|
| Vercel Analytics | S9 | `@vercel/analytics` i package.json |
| Dependabot (+ auto-merge för patch) | S17 / S24-4 | `.github/dependabot.yml` + workflow |
| Supabase Auth (PoC + full migrering Fas 0-3) | S10-S13 | login/claims/RLS, dual-auth, NextAuth bort, iOS Swift SDK |
| RLS-migrering slice 1-6 | S14 | 28 policies, 7 domäner, 24 bevistester. Slice 7 struken — [arkitekturbeslut](../architecture/rls-roadmap.md#arkitekturbeslut-2026-04-11) |
| Voice logging polish | S7-5/S8-3 | Done-fil |
| customer_insights AI-spike | S8-2 | Riktig Anthropic API |
| Sonnet 4.5 → 4.6 | S9-4 | `claude-sonnet-4-6` alias |
| Confirm-route → withApiHandler | S17 | confirm/route.ts |
| Due-for-service iOS | S4 | Klar |
| Staging-databas / schema-isolation | S9-7 | Bekräftad |
| Preview-miljö ANTHROPIC_API_KEY | S17 | Konfigurerat |
| Stripe webhook idempotens + SubscriptionService guards | S21-1 | StripeWebhookEvent dedup, TERMINAL_STATES |
| Auth på /api/routing + blockera test-endpoints | S21-2 | getAuthUser + ALLOW_TEST_ENDPOINTS |
| Auth-routes cleanup (getClientIP, .strict(), 503) | S21-3 | 6 routes |
| Uptime-monitoring + Stripe webhook alerting | S21-4 | Betterstack + Stripe alerts docs |
| CSP pinning + HSTS preload + rate limiting | S21-5 | Pinnad CSP, preload |
| native-session-exchange Zod-validering | S21-3 | refreshToken via Zod |
| Onboarding-wizard (welcome + tom-states) | S22-1/2 | Live |
| Branch protection på GitHub | S22-4 | PR + CI obligatoriskt |
| Backup RPO/RTO + incident response-plan | S22-4 | `backup-policy.md`, `incident-runbook.md` |
| Smoke-test registreringsflödet | S22-5 | 25/25 gröna |
| Preview deploy-skydd | — | Vercel Auth via privat repo |
| BookingService refactoring (986→~600) | S24-1 | BookingValidation + DependencyFactory |
| ManualBookingDialog steg-split (752→~300) | S24-2 | Steg-komponenter |
| Haiku alias + Cron HMAC + CSP report-to | S24-3 | Säkerhetsfixar |
| CustomerCard tabs-extraktion (660→202) | S25-1 | Sektioner extraherade |
| PrismaBookingRepository gemensamma selects | S25-2 | Namngivna konstanter |

### Process & infra (verifierat klart 2026-06-07)

> Flyttade hit från "Arkiv / Kandidat" efter PO-review — koden/jobben finns redan.

| Item | Bevis |
|------|-------|
| Miljö-hardening-sprint (S48-kandidat) | `equinet-staging.johanlindengard.com` + separat Supabase + iOS staging-scheme + env-hierarki |
| Migrationstest på ren DB i CI | `migration-from-scratch`-jobbet i `quality-gates.yml` (`prisma migrate reset` från scratch) |
| Plan-commit-gate: hook + rule (S43-1) | `scripts/check-plan-commit.sh` + dokumenterat i CLAUDE.md |
| Sprint-avslut-gate: hook (S43→S44) | `scripts/check-sprint-closure.sh` |
| gh-pr-merge-wrapper (S47-4) | `scripts/gh-pr-merge.sh` + `check-own-pr-merge.sh` (enforcement/bort-beslutet bor i Process & tech-debt) |

### Superseded

| Item | Ersatt av |
|------|-----------|
| Tech-lead-review av sprint-avslut (hook, S45) | `scripts/check-sprint-closure.sh` (sprint-avslut-gate) — ingen separat tech-lead-hook behövs |

---

## Research

| Ämne | Status |
|------|--------|
| RLS med Prisma + Supabase | Klar (docs/research/rls-spike.md) |
| Voice logging AI-koppling | Klar (docs/research/voice-logging-spike.md) |
| Swish integration | Klar — Stripe + Swish rekommenderat |
| Parallella sessioner | Guide klar (docs/guides/parallel-sessions.md) |
| Supabase Auth (ersätta NextAuth) | Klar — PoC (S10), migrering (S11-S13) |
</content>
