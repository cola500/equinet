---
title: "Monitoring & Loggning"
description: "Oversikt av overvakningsverktyg, loggning, viktiga metrics och kanda begransningar"
category: operations
tags: [monitoring, logging, vercel, supabase, sentry, cron, uptimerobot, firewall]
status: active
last_updated: 2026-12-22
related:
  - deployment.md
  - incident-runbook.md
  - ../../NFR.md
sections:
  - Overvakning idag
  - Loggning
  - Viktiga metrics att folja
  - Cron-jobb
  - Kanda begransningar
---

# Monitoring & Loggning

> Relaterat: [NFR.md](../../NFR.md) (43% monitoring-tacking), [deployment.md](deployment.md)

---

## Overvakning idag

### Vercel

| Vad | Hur |
|-----|-----|
| Deploy-status | Vercel Dashboard -> Deployments |
| Serverless-loggar | Vercel Dashboard -> Logs (realtid + historik) |
| Web Analytics | Vercel Analytics (speed insights, web vitals) |
| Funktionsanrop | Vercel Dashboard -> Functions (invocations, duration, errors) |

### Supabase

| Vad | Hur |
|-----|-----|
| Databas-halsa | Supabase Dashboard -> Database Health |
| Aktiva connections | Supabase Dashboard -> Database -> Connections |
| Slow queries | Supabase Dashboard -> Database -> Query Performance |
| Storage-anvandning | Supabase Dashboard -> Storage |

### Uptime-monitoring (UptimeRobot)

| Vad | Värde (2026-12-22) |
|-----|-----|
| Monitor | UptimeRobot 802197408, typ HTTP |
| Endpoint | `GET https://equinet.johanlindengard.com/api/health`, 2xx räknas som uppe (`503` när databasen är nere) |
| Intervall och region | 5 minuter, Nordamerika (`na`) |
| Alert-kanal | E-post till Johan, plus månadsrapport |

**Beroende på Vercels brandvägg:** regeln "Geo-block non-EU traffic" i `equinet-app` ger Challenge till trafik utanför EU/EES, Storbritannien och Schweiz. UptimeRobots adresser och `/api/cron` är undantagna. Challenge besvaras med `429` och `x-vercel-mitigated: challenge`, vilket monitorn ser som nere. Om monitorn går ned utan att appen gör det: kontrollera först brandväggen (`vercel firewall traffic list --project equinet-app --action challenge --dimension rule --dimension user-agent`) och om UptimeRobots IP-lista (`https://uptimerobot.com/inc/files/ips/IPv4andIPv6.txt`) har ändrats. Se [Utfall D2](../sprints/aterstallning-2026-11.md#utfall-d2-2026-12-22).

**Fallgrop:** villkorstypen `region` i Vercels brandvägg betyder Vercels serverregion (`arn1`, `fra1`), inte land. Land heter `geo_country`. Felet gjorde att regeln utmanade all trafik, även cron-jobben, fram till 2026-12-22.

Den återkommande läsande kontrollen görs med skillen `/equinet-health-check`.

### Stripe webhook alerting

| Vad | Hur |
|-----|-----|
| Dashboard | Stripe Dashboard -> Developers -> Webhooks -> webhook-endpoint |
| Alerts | Aktivera e-post-alerts for misslyckade webhooks |

**Setup-steg:**
1. Ga till Stripe Dashboard -> Developers -> Webhooks
2. Valj webhook-endpointen (`/api/webhooks/stripe`)
3. Klicka "Edit" -> aktivera "Email alerts for failed deliveries"
4. Verifiera att alerts ar aktiva

### Sentry (konfigurerat, ej fullt aktiverat)

Miljovariabler ar forberedda (`NEXT_PUBLIC_SENTRY_DSN`, `SENTRY_ORG`, `SENTRY_PROJECT`). Nar Sentry aktiveras fangas:
- Ohanterade undantag (server + klient)
- Performance traces
- Source maps (kraver `SENTRY_AUTH_TOKEN`)

### Upstash Redis

| Vad | Hur |
|-----|-----|
| Rate limit-traffar | Upstash Console -> Data Browser |
| Kommandon/sekund | Upstash Console -> Metrics |

---

## Loggning

### Server-side

All loggning gar genom `src/lib/logger.ts`:

```typescript
logger.info("Booking created", { bookingId, customerId })
logger.warn("Rate limit near threshold", { ip, remaining })
logger.error("Failed to send email", error)
logger.security("CSRF state mismatch", "high", { userId })
```

**Loggniva-hierarki:** `error` > `warn` > `info` > `debug`

I produktion (Vercel) visas loggar i:
- **Vercel Dashboard -> Logs** (realtid)
- **Vercel CLI:** `vercel logs <deployment-url>`

### Klient-side

Klient-errors fangas av React Error Boundaries (`error.tsx`). Offline-relaterade fel hanteras i `OfflineBanner` och `useOnlineStatus`.

---

## Viktiga metrics att folja

### Prestanda

| Metric | Mal | Hur |
|--------|-----|-----|
| API-svarstid (p95) | < 500ms | Vercel Functions |
| Databas-svarstid | < 100ms | Supabase Query Performance |
| Web Vitals (LCP) | < 2.5s | Vercel Analytics |
| Web Vitals (FID) | < 100ms | Vercel Analytics |

### Tillforlitlighet

| Metric | Mal | Hur |
|--------|-----|-----|
| Serverfel (5xx) | < 0.1% | Vercel Logs (filter: status >= 500) |
| Databas-connections | < 80% av pool | Supabase Connections |
| Rate limit-avslag | Trend | Upstash Metrics |
| Cron-jobbstatus | Alla OK | Vercel Crons |

### Affar

| Metric | Hur |
|--------|-----|
| Aktiva bokningar/dag | SQL-query eller Admin Dashboard |
| Nya registreringar/vecka | Admin Dashboard |
| Stripe webhook-status | Stripe Dashboard |

---

## Cron-jobb

Konfigurerade i `vercel.json`:

| Jobb | Schema | Beskrivning |
|------|--------|-------------|
| `/api/cron/send-reminders` | Varje dag 08:00 UTC | Paminnelser |
| `/api/cron/booking-reminders` | Varje dag 06:00 UTC | Bokningspaminnelser |

Cron-jobb autentiseras med `CRON_SECRET` (Bearer token).

---

## Kanda begransningar

1. **Ingen centraliserad logg-aggregering** -- loggar lever i Vercel och forsvinner efter 24h-7d beroende pa plan
2. **Uptime-alerting via UptimeRobot** -- grundläggande, kontroller bara från Nordamerika och beroende av undantaget i brandväggen
3. **Sentry ar forberett men inte fullt aktiverat** -- DSN konfigurerad men klientintegration behover slutforas
4. **Ingen APM (Application Performance Monitoring)** -- saknar distribuerade traces over tjanstgranser

> Se [NFR.md](../../NFR.md) for planerade forbattringar (P1/P2).

---

*Senast uppdaterad: 2026-12-22*
