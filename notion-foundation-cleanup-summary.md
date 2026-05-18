# Foundation cleanup — co bylo provedeno

**Datum:** 18. 5. 2026

## ✅ Hotovo přes API

### 1. Sjednoceno pojmenování Disciplíny
**Tasks DB**: `Disciplína` (singulár) → `Disciplíny` (plurál) — sjednoceno s Projects a Rekvizity DB. Hodnoty multi-selectu zůstaly. Filtry, views a rollupy fungují dál.

### 2. Meetings data source přejmenován
Data source uvnitř Meetings DB se teď jmenuje **`Meetings`** (dřív stejně, ale title field byl prázdný / corrupted).

### 3. Slash commands tutorial přejmenován
Stránka v Notes DB: `Slash commands` → `🗑️ Smazat (Notion Slash commands tutorial)` — kdykoliv smaž manuálně.

### 4. Charts (6 nových)

**Tasks DB:**
- 📊 Disciplíny (donut)
- 📊 Status breakdown (bar)
- 📊 Estimate breakdown (donut)
- 📊 Typ tasků (donut)

**Projects DB:**
- 📊 Stage breakdown (donut)

**Rekvizity DB** (už z předchozího sessionu):
- 📊 Podle stavu (donut)

Všechny chart views fungují live nad daty — nahrazují mermaid TODO z research reportu.

## ⚠️ Co API nezvládlo — musíš v UI

### A. 3 placeholder stránky v Meetings DB
Notion API vrátil error `Can't edit page on block with an archived ancestor`. Jsou to:
- `New page` (3606eaea-d418-80cd...) — empty meeting template
- `New page` (3d06eaea-d418-831e...) — Notion sample s onboarding textem
- `@Today` (3606eaea-d418-80d4...) — prázdné

**Akce:** Otevři Meetings DB v Notionu, najdi je v list view, vyber a smaž (Shift-click + Cmd+Delete).

### B. Druhý data source v Meetings DB (`New data source`)
API neumožnilo trash druhého data source. **Akce:** V Meetings DB klikni na záložku `New data source` nahoře vedle `Meetings`, kontextové menu → Delete data source. Po smazání se database title z `Meetings and New data source` přejmenuje automaticky na `Meetings`.

### C. 3 staré broken views v Rekvizity DB
Z původního default Notion template, odkazují na smazané property (Status, Project name, Start date / End date). Stále tam jsou:
- `By Status` (board)
- `All Projects` (table)
- `Gantt` (timeline)

**Akce:** V Rekvizity DB pravým tlačítkem na záložku view → Delete.

### D. 4 smazané databáze v koši — pořád čekají na obnovu
Z původního auditu — nezměnil jsem:
- Sprinty
- Týdenní plány
- Cíle a milníky
- Rozhodnutí

**Akce:** V Notionu otevři Trash (sidebar dole), najdi je, „Restore". Bez nich Tasks DB.Sprint relation, Projects.Sprinty relation a celý sprint workflow zůstávají broken.

### E. Duplicitní views v Tasks DB
Pořád tam jsou:
- `Podle priority` (2×) — nech tu, kde je víc display properties; druhou smaž
- `Bugy` (table) + `🐛 Bug board` (board) — pokud chceš obě formy, nech; jinak smaž jednu

### F. Brainstorm Session DB
Generická Notion šablona s anglickými kategoriemi (Top of funnel / Activation / Conversion). Pokud nepoužíváš → smaž. Pokud ano → přepiš kategorie na vlastní.

## 📊 Souhrn stavu workspace po této session

**Funkční a vyčištěné:**
- Tasks ✅ (sjednocené Disciplíny, 5 chart views + 13 ostatních)
- Projects ✅ (Stage chart + 2 ostatní)
- Rekvizity ✅ (kompletně přestavěno + 8 views včetně donut chartu)
- KiCad bloky ✅ (rozšířeno o Cena, Verze, Dodavatel ID, Použito v rekvizitách)
- Notes ✅ (Slash commands označeno k smazání)

**Stále problematické:**
- Meetings (DB title nepřejmenován, druhý data source pořád existuje, 3 placeholder pages nelze trashovat přes API)
- Sprinty, Týdenní plány, Cíle a milníky, Rozhodnutí (všechny v koši)

## 🎯 Co dál — top 3 high-impact věci pro Tebe v UI

1. **Restore 4 DB z koše** — bez toho je sprint workflow mrtvý. 2 minuty práce.
2. **Smaž druhý data source v Meetings + 3 placeholder pages** — vyčistí jednu z nejvíc rozbitých DB. 1 minuta.
3. **Nasaď AI Autofill na Tasks.Disciplíny + Tasks.Typ** — z research reportu. Settings → Edit property → AI Autofill → prompt: "Podle názvu a obsahu tasku vyber disciplíny ze seznamu". 5 minut setup, hodiny ušetřené.
