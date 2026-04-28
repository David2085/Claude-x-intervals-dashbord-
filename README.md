# Sport Dashboard + Dagelijkse AI Trainingscoach

Een dagelijks bijgewerkt trainingsdashboard voor triathleten, aangedreven door Claude AI.  
Elke ochtend analyseert een geplande Claude-taak je trainingsdata uit [Intervals.icu](https://intervals.icu), berekent een **readiness score**, past indien nodig je schema automatisch aan, en werkt het dashboard bij.

---

## Wat het doet

- **Readiness score** (-6 t/m +6) op basis van HRV, slaap en Form (TSB)
- **Automatische schema-aanpassing** in Intervals.icu bij lage readiness
- **CTL voortgangsbalk** t.o.v. je doelcurve richting de race
- **Trend-analyse**: HRV-trend, slaappatroon, CTL-groei per week
- **Loopzone-check**: waarschuwt als je structureel te hoog in Z2 loopt
- **Dashboard** met CTL/ATL/Form grafiek, HRV-trend en slaapgrafiek

### Screenshot

![Dashboard voorbeeld](https://via.placeholder.com/800x500?text=Sport+Dashboard+Preview)

---

## Hoe het werkt

```
Elke ochtend 08:00
       ↓
Claude haalt data op uit Intervals.icu
       ↓
Readiness score berekenen (HRV + Slaap + Form)
       ↓
Schema aanpassen in Intervals.icu (indien nodig)
       ↓
Dashboard bijwerken met verse data
       ↓
Obsidian notities bijwerken (optioneel)
```

Het dashboard is een zelfstandig HTML-bestand dat werkt met ingebedde data.  
Er is geen server, database of backend nodig.

---

## Vereisten

| Tool | Waarvoor |
|------|----------|
| [Claude Cowork](https://claude.ai) | Geplande taken uitvoeren |
| [Intervals.icu](https://intervals.icu) MCP-connector | Trainingsdata ophalen en schema aanpassen |
| Intervals.icu account | Je trainingsdata |

---

## Installatie

### 1. Dashboard instellen

Download `dashboard.html` en open het in je browser.  
Het laadt automatisch de voorbeelddata uit `sample-data.json`.

Pas het `CONFIG`-object bovenaan `dashboard.html` aan voor jouw situatie:

```javascript
const CONFIG = {
  raceDate:    '2026-06-27',  // datum van je doelwedstrijd
  raceName:    'Zeewolde',    // naam voor de countdown
  ctlStart:    18,            // jouw CTL op de startdatum
  ctlGoal:     34,            // gewenste CTL bij piekweek
  planStart:   '2026-04-28',  // eerste dag trainingsplan
  planPeak:    '2026-06-10',  // piekweek
  z2RunLow:    120,           // Z2 hartslag lopen (ondergrens)
  z2RunHigh:   135,           // Z2 hartslag lopen (bovengrens)
  sleepBaseline: 6.4,         // jouw gemiddelde slaap (uur)
};
```

### 2. Geplande taak aanmaken in Cowork

1. Open Claude Cowork
2. Installeer de **Intervals.icu MCP-connector**
3. Ga naar **Scheduled Tasks** → **New Task**
4. Plak de volledige prompt uit `scheduled-task-prompt.md`
5. Vervang alle `[PLACEHOLDER]` waarden door jouw eigen gegevens
6. Stel de planning in: `0 8 * * *` (elke dag 08:00)
7. Klik **Run now** om permissies te bevestigen

### 3. Dashboard koppelen

De geplande taak zoekt automatisch naar een artifact met id `sport-dashboard`.  
Maak dit artifact aan in Cowork door de inhoud van `dashboard.html` te plakken.

---

## Readiness algoritme

De dagelijkse score wordt berekend op drie dimensies:

| Dimensie | Meting | +2 | +1 | 0 | -1 | -2 |
|----------|--------|----|----|---|----|----|
| **HRV** | Vandaag / 7d-gemiddelde | ≥105% | 95–104% | 85–94% | 75–84% | <75% |
| **Slaap** | Gem. laatste 2 nachten | ≥7,5u | 6,5–7,4u | 5,5–6,4u | 4,5–5,4u | <4,5u |
| **Form (TSB)** | CTL − ATL | +5..+25 | -5..+4 | -20..-6 | -35..-21 | <-35 |

**Totaalscore en actie:**

| Score | Status | Actie |
|-------|--------|-------|
| +4 t/m +6 | 🟢 Uitstekend | Training verlengen / verzwaren |
| +1 t/m +3 | 🟢 Goed | Uitvoeren zoals gepland |
| -1 t/m 0 | 🟡 Matig | 20-30% korter, zones omlaag |
| -3 t/m -2 | 🔴 Herstel | Z1 hersteltraining 30-45 min |
| -6 t/m -4 | 🔴 Rust | Rustdag aanbevolen |

**Override:** loopsessie gepland én HRV < 68 → altijd terug naar Z1, ongeacht totaalscore.

---

## Lokaal testen

Open `dashboard.html` via een lokale webserver (zodat `fetch()` werkt):

```bash
# Python
python3 -m http.server 8000

# Node.js
npx serve .
```

Ga daarna naar `http://localhost:8000/dashboard.html`.

Of pas de voorbeelddata in `sample-data.json` aan en open het bestand direct.

---

## Licentie

MIT — vrij te gebruiken, aan te passen en te delen.

---

## Credits

Gebouwd met [Claude AI](https://claude.ai) (Cowork), [Intervals.icu](https://intervals.icu) en [Chart.js](https://www.chartjs.org/).
