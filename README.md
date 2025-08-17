# Gap analýza – generátor (v1.1.0)

**Soubor:** `gap_analyza_generator_v1_1.html`  
**Popis:** Jednostránková webová aplikace pro rychlou „gap analýzu“ s prioritizačním grafem (Impact × Effort), drag&drop úpravami a exporty.

---

## 🇨🇿 README (Čeština)

### Rychlý start
1. Otevřete soubor `gap_analyza_generator_v1_1.html` v moderním prohlížeči (Chrome, Edge, Firefox, Safari).  
2. Vyplňte hlavičku (*Projekt / Organizace*, *Autor / vlastník*, *Datum*).  
3. Přidávejte oblasti, upravujte hodnoty posuvníky a tažením bodů v grafu.  
4. Uložte/načtěte analýzu přes **Uložit JSON** / **Načíst JSON**, případně **přetažením** `.json` souboru do okna.  
5. Exportujte **CSV**, **graf do PNG/PDF**, nebo **kopírujte Markdown** pro sdílení.

### Funkce
- Drag&drop řádků v tabulce (úchop „⠿“).  
- Tažení bodů v bublinovém grafu (X = *Náročnost*, Y = *Dopad*) – hodnoty se propisují do tabulky.  
- Předlohy (pár typických oblastí) jedním klikem.  
- Automatické KPI (počet oblastí, prům. mezera/priorita, oblast s nejvyšší prioritou).  
- Auto‑generovaný **akční plán** (editovatelný).  
- Exporty: **CSV**, **PNG**/**PDF** (pouze graf s hlavičkou projektu/autora), **Markdown** tabulka do schránky.  
- **JSON** import/export celé analýzy.  
- Přepínání **světlého/tmavého** režimu.  
- Žádný build – vše běží v prohlížeči.

### Ovládání & prvky UI
- **+ Přidat oblast** – vloží nový řádek.  
- **+ Předlohy** – doplní ukázkové oblasti.  
- **Kopírovat MD** – vloží Markdown tabulku do schránky.  
- **Export CSV** – stáhne `gap_analyza.csv`.  
- **Uložit JSON** / **Načíst JSON** – uloží/načte `gap_analyza.json` (lze i přetažením).  
- **Export grafu PNG/PDF** – uloží pouze prioritizační graf s hlavičkou.  
- **Režim: Light/Dark** – přepíná téma.  
- **Vyčistit** – odebere všechny řádky (ptá se na potvrzení).

### Sloupce tabulky
- **Oblast** – název (např. Strategie / Procesy / Lidé / Technologie).  
- **Aktuální stav**, **Cílový stav** – textový popis.  
- **Skóre akt. (0–10)**, **Skóre cíl (0–10)** – mezera = `max(0, cíl – aktuální)`.  
- **Dopad (1–5)**, **Náročnost (1–5)**, **Naléhavost (1–5)**.  
- **Priorita** = `(mezera_norm × dopad × naléhavost) / (náročnost + 0.5)`; barva: zelená 🟢 (vysoká), oranžová 🟠 (střední), červená 🔴 (nízká).  
- **Vlastník**, **Termín**, **Poznámky**, **Hotovo**.

### Graf (Impact × Effort)
- Bublinový graf (Chart.js). Velikost bubliny ~ **priorita**.  
- Tažením bodu měníte **Náročnost** (X) a **Dopad** (Y); hodnoty se zároveň upraví v řádku.

### JSON formát
```json
{
  "meta": {
    "project": "EAV – Digitalizace výuky",
    "owner": "Jméno",
    "date": "2025-08-17",
    "theme": "dark"
  },
  "rows": [
    {
      "area": "Procesy",
      "curr": "Nejednotné postupy…",
      "target": "Zmapované a zjednodušené toky…",
      "currScore": 3,
      "targetScore": 8,
      "impact": 4,
      "effort": 3,
      "urgency": 3,
      "owner": "Vlastník",
      "due": "2025-09-30",
      "notes": "Poznámky",
      "done": false
    }
  ]
}
```

### Exporty
- **CSV**: `oblast, aktualni_stav, cilovy_stav, skore_akt, skore_cil, mezera, dopad, narocnost, nalehavost, priorita, vlastnik, termin, poznamky, hotovo`  
- **PNG/PDF**: jen graf s hlavičkou (*Projekt*, *Autor*).  
- **Markdown**: tabulka pro dokumentaci/report.

### Závislosti (CDN)
- [Chart.js 4.4.4] a [jsPDF 2.5.1] se načítají z jsDelivr. Pro plně offline běh je možné nahradit odkazy lokálními soubory.  

### Soukromí
- Data zůstávají pouze ve vašem prohlížeči; soubory se stahují lokálně (žádný server).

### Známé limity
- **Priorita** je jednoduchý poměr – pro jiné modely priorit může být potřeba upravit vzorec.  
- Export PNG/PDF zachycuje **jen graf**, ne celou tabulku.

### Verze & licence
- Verze aplikace: **v1.1.0**.  
- Licence: doplňte dle potřeby (např. MIT / CC BY‑SA / proprietární).  
- © 2025

---

## 🇬🇧 README (English)

### Quick start
1. Open `gap_analyza_generator_v1_1.html` in a modern browser (Chrome, Edge, Firefox, Safari).  
2. Fill in the header (*Project / Organization*, *Author / Owner*, *Date*).  
3. Add areas, use sliders, and **drag points** in the bubble chart.  
4. Save/load the analysis via **Save JSON** / **Load JSON** or simply **drag & drop** a `.json` file into the window.  
5. Export **CSV**, **graph to PNG/PDF**, or **copy a Markdown** table.

### Features
- Drag&drop table rows (handle “⠿”).  
- Draggable points in the bubble chart (X = *Effort*, Y = *Impact*) – values sync back to the table.  
- One‑click **templates** for common areas.  
- Auto **KPIs** (count, average gap/priority, top‑priority area).  
- Auto‑generated, editable **Action Plan**.  
- Exports: **CSV**, **PNG**/**PDF** (graph only with project/author header), **Markdown** table to clipboard.  
- Full **JSON** import/export.  
- **Light/Dark** theme toggle.  
- No build step – runs in the browser only.

### Table columns
- **Area**; **Current state**, **Target state** (text).  
- **Current score (0–10)**, **Target score (0–10)** – gap = `max(0, target – current)`.  
- **Impact (1–5)**, **Effort (1–5)**, **Urgency (1–5)**.  
- **Priority** = `(gap_norm × impact × urgency) / (effort + 0.5)`; color: green 🟢 (high), orange 🟠 (medium), red 🔴 (low).  
- **Owner**, **Due**, **Notes**, **Done**.

### Chart (Impact × Effort)
- Bubble chart (Chart.js). Bubble size ~ **priority**.  
- Drag to change **Effort** (X) and **Impact** (Y); the row updates accordingly.

### JSON format
```json
{
  "meta": {
    "project": "EAV – Teaching Digitalization",
    "owner": "Name",
    "date": "2025-08-17",
    "theme": "dark"
  },
  "rows": [
    {
      "area": "Processes",
      "curr": "Unstandardized procedures…",
      "target": "Mapped & simplified flows…",
      "currScore": 3,
      "targetScore": 8,
      "impact": 4,
      "effort": 3,
      "urgency": 3,
      "owner": "Owner",
      "due": "2025-09-30",
      "notes": "Notes",
      "done": false
    }
  ]
}
```

### Exports
- **CSV** header: `oblast, aktualni_stav, cilovy_stav, skore_akt, skore_cil, mezera, dopad, narocnost, nalehavost, priorita, vlastnik, termin, poznamky, hotovo` (Czech labels for compatibility with the app).  
- **PNG/PDF**: graph only with project/author header.  
- **Markdown**: table for documentation/reporting.

### Dependencies (CDN)
- Uses jsDelivr to load **Chart.js 4.4.4** and **jsPDF 2.5.1**. Replace with local files for fully offline use if desired.

### Privacy
- All data stays in your browser; downloads are local (no server involved).

### Known limitations
- The **priority** formula is intentionally simple; adjust if you need a different prioritization model.  
- PNG/PDF export captures the **graph only** (not the full table).

### Version & license
- App version: **v1.1.0**.  
- License: add your preferred license (e.g., MIT / CC BY‑SA / proprietary).  
- © 2025
