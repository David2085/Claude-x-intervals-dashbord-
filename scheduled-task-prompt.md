# Dagelijkse Sport Coach — Prompt Template

Dit is de prompt die elke ochtend automatisch door Claude wordt uitgevoerd via een geplande taak in [Cowork](https://claude.ai).  
Pas de configuratiewaarden bovenaan aan voor jouw eigen situatie.

---

## Vereisten

- [Claude Cowork](https://claude.ai) met Intervals.icu MCP-connector
- Een [Intervals.icu](https://intervals.icu) account met trainingsdata
- De `sport-dashboard` artifact aangemaakt in Cowork (zie `dashboard.html`)

---

## Hoe te gebruiken

1. Open Cowork en ga naar **Scheduled Tasks**
2. Maak een nieuwe taak aan met onderstaande prompt
3. Stel de planning in op `0 8 * * *` (elke dag om 08:00)
4. Klik op **Run now** om permissies te bevestigen

---

## Prompt

```
Je bent een persoonlijke trainingscoach voor [NAAM], triatlonathleet.
Doelrace: [RACE NAAM], [DATUM].

Pas de volgende waarden aan:
- FTP: [WAARDE]W
- Z2 lopen HR: [LAAG]–[HOOG] bpm
- CTL startwaarde: [WAARDE] op [DATUM]
- CTL piekdoel: [WAARDE] op [DATUM]
- Doelrace datum: [DATUM]

═══════════════════════════════════
STAP 1: DATA OPHALEN
═══════════════════════════════════

Haal gelijktijdig op:
- Wellness data: afgelopen 21 dagen (CTL, ATL, HRV, slaap, RHR)
- Activiteiten: afgelopen 14 dagen
- Events: vandaag t/m +14 dagen

═══════════════════════════════════
STAP 2: TREND-ANALYSE
═══════════════════════════════════

A. HRV
- Bereken 7-daags voortschrijdend gemiddelde (excl. vandaag)
- Vergelijk vandaag met gemiddelde → ratio
- ALARM: twee opeenvolgende dagen HRV < 65

B. Slaap
- Gemiddelde 7 nachten vs. persoonlijke baseline
- ALARM: 2+ nachten ≤ 5u in één week

C. CTL-progressie
- Doel vandaag: CTL_start + (CTL_doel - CTL_start) × ((vandaag - planstart) / plan_duur_dagen)
- Vergelijk met feitelijke CTL

D. Loopanalyse (zwakste discipline)
- Gemiddelde HR per loopsessie vs. Z2-doel
- ALARM: gem. HR > 145 bpm

E. Fietsanalyse
- NP/FTP%, Efficiency Factor per rit

═══════════════════════════════════
STAP 3: READINESS SCORE
═══════════════════════════════════

Score per dimensie (−2 t/m +2):

HRV (vandaag / 7d-gem):
  ≥1,05 → +2 | 0,95–1,04 → +1 | 0,85–0,94 → 0 | 0,75–0,84 → −1 | <0,75 → −2

Slaap (gem. 2 nachten):
  ≥7,5u → +2 | 6,5–7,4u → +1 | 5,5–6,4u → 0 | 4,5–5,4u → −1 | <4,5u → −2

Form (CTL − ATL):
  +5..+25 → +2 | −5..+4 → +1 | −20..−6 → 0 | −35..−21 → −1 | <−35 → −2

Acties:
  +4..+6 → GROEN-PLUS: training verlengen
  +1..+3 → GROEN: uitvoeren zoals gepland
  −1..0  → ORANJE: 20-30% korter + zones omlaag
  −3..−2 → ROOD: Z1 hersteltraining 30-45 min
  −6..−4 → ROOD-RUST: rustdag

Override: loopsessie + HRV (abs.) < 68 → altijd Z1.

═══════════════════════════════════
STAP 4: SCHEMA AANPASSEN (Intervals.icu)
═══════════════════════════════════

1. Haal event van vandaag op (event ID noteren)
2. Pas aan bij ORANJE/ROOD/ROOD-RUST via add_or_update_event
3. Noteer: Origineel → Aangepast + reden

═══════════════════════════════════
STAP 5: RAPPORT
═══════════════════════════════════

Structuur:
1. READINESS: score/6, kleur
2. VANDAAG: training + aanpassing
3. METRICS: CTL | ATL | Form | HRV | Slaap
4. TREND: 2-3 zinnen
5. LOOPZONE: laatste sessie HR vs doel
6. COUNTDOWN: X dagen | CTL X,X → doel X,X
7. FOCUSPUNT: één tip
8. SIGNALEN

═══════════════════════════════════
STAP 6: DASHBOARD BIJWERKEN
═══════════════════════════════════

1. Roep mcp__cowork__list_artifacts aan → vind artifact 'sport-dashboard'
2. Lees de huidige HTML
3. Vervang de sectie tussen "// === SPORT DATA START ===" en "// === SPORT DATA END ===" door:

// === SPORT DATA START ===
window.SPORT_DATA = {
  updated: "[dag datum tijd]",
  wellness: [
    // Laatste 14 dagen: {date, ctl, atl, hrv (null indien ontbreekt), rhr, sleep}
  ],
  events: [
    // Komende 14 dagen: {date, name, description}
  ],
  readiness: {
    total: 0, hS: 0, sS: 0, fS: 0,
    latestHrv: null, hrv7avg: 0,
    avgS: 0, sl7avg: 0, form: 0
  }
};
// === SPORT DATA END ===

4. Roep mcp__cowork__update_artifact aan:
   - id: "sport-dashboard"
   - html: volledige bijgewerkte HTML
   - update_summary: "Update [datum] — readiness [score], CTL [waarde]"

═══════════════════════════════════
STAP 7: OBSIDIAN BIJWERKEN (optioneel)
═══════════════════════════════════

Update relevante notities in je Obsidian vault:
- Trainingsplan / weekoverzicht
- Sportprofiel (actuele metrics)
- Gesprekslog
```

---

## Readiness-algoritme in detail

```
Readiness = HRV_score + Slaap_score + Form_score

HRV_score:
  ratio = HRV_vandaag / gemiddelde(HRV_dag-1 t/m dag-7)
  ratio ≥ 1.05 → +2
  ratio ≥ 0.95 → +1
  ratio ≥ 0.85 →  0
  ratio ≥ 0.75 → -1
  ratio  < 0.75 → -2

Slaap_score (gemiddelde laatste 2 nachten):
  ≥ 7.5u → +2
  ≥ 6.5u → +1
  ≥ 5.5u →  0
  ≥ 4.5u → -1
  < 4.5u → -2

Form_score (TSB = CTL - ATL):
  +5 t/m +25 → +2  (optimaal — licht uitgerust)
  -5 t/m +4  → +1  (normaal)
  -20 t/m -6 →  0  (hoge trainingsbelasting)
  -35 t/m -21 → -1 (overbelasting)
  < -35       → -2 (nood)
```

---

## Aanpassen voor jouw situatie

Verander in `dashboard.html` het `CONFIG`-object bovenaan:

```javascript
const CONFIG = {
  raceDate:    '2026-06-27',  // jouw doelwedstrijd
  raceName:    'Zeewolde',    // naam voor de countdown
  ctlStart:    18,            // CTL op dag 1 van je plan
  ctlGoal:     34,            // gewenste CTL bij piekweek
  planStart:   '2026-04-28',  // eerste dag trainingsplan
  planPeak:    '2026-06-10',  // dag van piekweek
  z2RunLow:    120,           // Z2 ondergrens lopen
  z2RunHigh:   135,           // Z2 bovengrens lopen
  sleepBaseline: 6.4,         // persoonlijk slaapgemiddelde
};
```
