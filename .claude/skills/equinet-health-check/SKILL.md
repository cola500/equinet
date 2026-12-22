---
name: equinet-health-check
description: Läsande hälsocheck av Equinets driftsmiljöer (produktion, staging, ev. preview/candidate) med rapport OK / åtgärd behövs / ej verifierat per miljö
argument-hint: "[valfritt fokus, t.ex. 'bara prod' eller 'inför D3']"
---

Kör en läsande hälsocheck av Equinet. Fokus: **$ARGUMENTS** (tomt = alla miljöer).

**Tidsbudget:** cirka 10 minuter. Kör oberoende kontroller parallellt.

## Spelregler

- **Endast läsande.** Ingen deploy, promote, rollback, omseedning, betaltest och ingen ändring i övervakning, brandvägg, env-variabler eller data. Sådant blir *föreslagna åtgärder* för Johans separata beslut.
- **Saknas en koppling** (Vercel CLI/MCP, UptimeRobot MCP, Supabase MCP): notera "ej verifierat – <koppling> saknas" och fortsätt med övriga kontroller. Starta inte OAuth-flöden på eget initiativ.
- **Inga hemligheter eller kunduppgifter** i rapporten: inga tokens, env-värden, e-postadresser, kundnamn eller bokningsdetaljer. Antal och statusar går bra.
- **Märk varje belägg** `[körd]` (du provade själv) eller `[läst]` (avläst ur en källa: GitHub, mejl, dashboard, dokument).
- **`429` med `x-vercel-mitigated: challenge`** betyder att kontrollen *inte nådde applikationen*. Det är inte ett appfel och inte ett OK.

## Fas 0: Slå upp nuläget (hårdkoda inget)

Läs, i den här ordningen, och notera vad som har ändrats sedan förra körningen:

1. `docs/sprints/status.md` (aktiv sprint, beslut D1–D4) och `docs/agent-handoffs/claude-code.md` (senaste handoff; kolla även öppna PR:er med `gh pr list`, handoffen kan ligga på en omergad branch: `git show origin/<branch>:docs/agent-handoffs/claude-code.md`).
2. [`docs/operations/deployment-verification-guide.md`](../../../docs/operations/deployment-verification-guide.md): miljömappning, gäller vid konflikt.
3. [`docs/operations/staging-environment-setup.md`](../../../docs/operations/staging-environment-setup.md): `preview/candidate`, promote och återgång.
4. [`docs/operations/environments.md`](../../../docs/operations/environments.md), [`monitoring.md`](../../../docs/operations/monitoring.md) och [`incident-runbook.md`](../../../docs/operations/incident-runbook.md) vid behov.

Bestäm miljölistan: produktion och staging alltid. Ta med `preview/candidate` om dess SHA skiljer sig från stagings senaste produktionsdeploy (då finns en aktiv kandidat).

## Fas 1: Commit och deploymentstatus

```bash
date -u +%FT%TZ
git fetch -q origin
git ls-remote origin refs/heads/main refs/heads/preview/candidate
vercel whoami   # utloggad => använd GitHub-posterna nedan och markera "ej bekräftat mot Vercel"
```

- **Vercel inloggad (CLI eller MCP):** lista senaste produktionsdeploy per projekt (`equinet-app`, `equinet-staging-app`) med SHA, `readyState` och URL. Det är primärkällan.
- **Alltid, som komplement** – GitHubs deploymentposter (Vercel-integrationen och deploy-workflowet skriver SHA):

```bash
gh api "repos/cola500/equinet/deployments?per_page=100" \
  --jq '.[]|select(.environment|test("roduction|staging-app"))|[.created_at,.sha[0:8],.environment,.id]|@tsv'
# status för en post: gh api repos/cola500/equinet/deployments/<id>/statuses --jq '.[0].state'
gh run list --workflow deploy-production.yml --limit 3
```

Appen exponerar inte commit-SHA i sina svar. Skriv därför ut källan till SHA:n.

## Fas 2: Quality Gates på `main`

```bash
gh run list --workflow "Quality Gates" --branch main --limit 3 \
  --json headSha,conclusion,createdAt,url
git log --format='%h %cI %s' <senaste-gate-sha>..origin/main
```

Om `main` har commits efter senaste Quality Gates-körning: kontrollera PR:ernas `Quality Gate Passed` (`gh pr checks <nr>`). Merges via auto-merge (`github-actions`) startar ingen push-körning. Notera att `deploy-production.yml` kräver en Quality Gates-körning för **exakt** den SHA som ska deployas, så en sådan `main`-HEAD är inte deploybar förrän grinden har körts.

## Fas 3: HTTP-kontroller per miljö `[körd]`

```bash
for host in equinet.johanlindengard.com equinet-staging.johanlindengard.com; do
  for p in / /login /api/health; do
    curl -s -o /dev/null -D - "https://$host$p" -A equinet-health-check --max-time 20 \
      | tr -d '\r' | awk -v u="$host$p" 'NR==1{c=$2} tolower($1)=="x-vercel-mitigated:"{m=$2} END{print u, c, m}'
  done
done
curl -s https://equinet-staging.johanlindengard.com/api/health
```

Förväntat: `200`, och `/api/health` ger `"status":"ok"` och `"database":"connected"`. Ta även med `equinet-app.vercel.app` om UptimeRobot-monitorn pekar dit.

## Fas 4: Webbläsarkontroll `[körd]` (Playwright MCP)

- **Produktion:** öppna `/api/health`, vänta cirka 8 sekunder (Vercels challenge löses i en riktig webbläsare) och läs svaret. Öppna sedan `/` och `/login`. Logga **inte** in i produktion.
- **Staging:** öppna `/login` och klicka **"Demo som leverantör"** (avsett demokonto, inga uppgifter behöver skrivas in). Verifiera att följande sidor laddar utan felmeddelande:
  - `/provider/calendar`: kalendern renderar veckan.
  - `/provider/bookings`: notera antal per status.
  - `/provider/today` (Dagens rutt): notera om det finns bokningar idag. Demoseeden placerar bokningar relativt till seeddatumet, så "Inga bokningar idag" tyder på åldrad demodata (föreslå omseedning, kör den inte).
- Läs konsolen (`browser_console_messages`, nivå warning). Förväntat brus: `401` på `/api/auth/session` före inloggning och Permissions-Policy-varningen `interest-cohort`. Rapportera övriga fel.
- Stäng webbläsaren när du är klar.

## Fas 5: Övervakning och beroenden

- **UptimeRobot:** om MCP-kopplingen finns, läs monitor 802197408 (`equinet.johanlindengard.com/api/health`, `GET`, 2xx, region `na`, sedan 2026-12-22): status, `currentStateDuration` och öppna incidenter (`list-incidents status=open`). Annars: läs senaste mejlen från UptimeRobot i Gmail (`from:uptimerobot newer_than:35d`) `[läst]`. Redovisa **monitorns bild och webbläsarkontrollens bild separat**.
- **Driftfel:** med Vercel-åtkomst, läs runtime-loggar och fel för de senaste 24 timmarna per projekt. Med Supabase MCP, läs advisors och loggar för respektive projekt (rör aldrig Equinet-tabellerna i det delade projektet, se CLAUDE.md). Annars: ej verifierat.
- **Brandvägg** (ändra ingenting): med Vercel-åtkomst, kör `vercel firewall status --project equinet-app` och `vercel firewall traffic list --project equinet-app --since 24h --action challenge --dimension rule --dimension country --dimension user-agent --json`.
  - Svensk trafik, `vercel-cron/1.0` eller `UptimeRobot` bland de utmanade anropen är ett fynd. Regeln "Geo-block non-EU traffic" ska använda `geo_country` (inte `region`, som betyder Vercels serverregion) och undanta `/api/cron` och UptimeRobots adresser. Rättat 2026-12-22.
  - `sys_dos_mitigation` mot skannrar (`/.env`, `/config.json`) är normalt.
  - Jämför UptimeRobots officiella lista (`https://uptimerobot.com/inc/files/ips/IPv4andIPv6.txt`) med `ip_address`-villkoren i regeln (`vercel firewall rules inspect rule_geo_block_non_eu_traffic_EocNBw --project equinet-app --json`). Nya adresser saknas i regeln: föreslå en uppdatering. Vercel tar högst cirka 75 värden per villkor, så listan är uppdelad på flera villkor.

## Rapportformat

```markdown
## Equinet hälsocheck – <UTC-tid>

| Miljö | Status | Deployad commit (källa) | Belägg |
|---|---|---|---|
| Produktion | OK / åtgärd behövs / ej verifierat | `<sha>` (<källa>) | <länk eller kort belägg> |
| Staging | … | … | … |
| preview/candidate | … (eller "ingen aktiv kandidat") | … | … |

### Per miljö
- `[körd]` … (HTTP, webbläsare)
- `[läst]` … (GitHub, mejl, dashboard)
- Ej verifierat: … (vilken koppling saknades)

### CI
- Senaste Quality Gates på `main`: <sha, utfall, länk>. Commits efter grinden: <antal>.

### Övervakning
- Monitorn visar: …
- Webbläsarkontrollen visar: …

### Prioriterade åtgärder (högst tre)
1. …

### Beslut från Johan
- …
```

Statusregler: **OK** = deployment hittad och sidor plus hälsokontroll svarar som väntat. **Åtgärd behövs** = något avviker. **Ej verifierat** = kärnkontrollen kunde inte genomföras. Skilj på en enskild kontroll som saknas och en hel miljö som inte kunde bedömas.
