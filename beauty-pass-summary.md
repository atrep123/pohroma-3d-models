# Beauty pass — co je hotové & jak to dotáhnout

**Datum:** 18. 5. 2026

## ✅ Hotové v této session

### Mermaid mapy (uvnitř Notion stránek)
1. **Domov master mapa** — 11 DB rozdělených do 6 zón (Strategie / Plánování / Denní práce / Výroba / Business / Učení) s barevnými highlights a šipkami toku — **funguje na Domov page**
2. **Lifecycle rekvizity** — 8 stadií (Návrh → Archiv) s fail-loop a maintenance-loop — **na Rekvizity hub**
3. **Architektura komunikace Kanon na opice** — Phone → BLE → TX → LoRa → RX → LED — **na Rekvizity hub**
4. **Pre-show ritual flowchart** — 5-step checklist — **na Rekvizity hub**
5. **Lifecycle lekce** (state diagram) — Open insight → Aplikováno → Archivováno — **na Lessons Learned hub**
6. **Equipment mindmap** — všechen workshop equipment seskupený — **na Equipment Log hub**
7. **Workflow logování** — diagram zápisu Equipment Log jobu — **na Equipment Log hub**
8. **Sprint cyklus** — gantt 2-týdenního sprintu — **na Sprinty page**

### Hub pages (nové wrapper pages)
- **🎭 Rekvizity — hub** ([otevřít](https://www.notion.so/3646eaead4188166ad84ff161f30cfae)) — 5 mermaid map + show reliability checklist + relations
- **📝 Lessons Learned — hub** ([otevřít](https://www.notion.so/3646eaead41881cf8eeedef5cd2033f2)) — kdy zapisovat, anatomie lekce, retro prompty
- **🔧 Equipment Log — hub** ([otevřít](https://www.notion.so/3646eaead4188132ba59e8d020e862a0)) — workflow, mindmap nástrojů, 30s quickstart
- **Domov navigation** rozšířena o 3 callout boxy v top sekci s linky na všechny huby

### SVG hero diagramy (vygenerované, čekají na upload)
4 profesionální SVG s Pohroma identitou (dark + neon, monospace font, glow effects):
1. **`pohroma-workspace-map.svg`** (1200×800) — Master mapa 6 zón s centrálním Tasks jádrem
2. **`rekvizity-lifecycle.svg`** (1400×600) — 8-stage lifecycle s fail/maintenance loops
3. **`ble-lora-architecture.svg`** (1400×600) — Kanon na opice architektura
4. **`sprint-cycle.svg`** (1200×700) — 2-týdenní sprint s daily standup, mid-check, retro

### Visual identity report
- **`pohroma-visual-identity.md`** — kompletní color palette (8 barev s hex), typografie, použití
- **6 Midjourney/DALL-E promptů** pro hero cover images (Workshop / Rekvizity / Lessons Learned / Equipment / Finance / Abstract network)
- **Notion-native vylepšení** — Unsplash covers, dividers, custom emojis, callout color strategy, DB icon doporučení
- **5 quick wins** s konkrétními kroky

## 🎁 Co s tím udělat (5 minut Tvé práce)

### 1. Nahrát workspace map jako cover Domov page
```
1. Klikni na cover Domov stránky (současný workshop photo)
2. "Change cover" → "Upload"
3. Drag-drop z C:\Users\atrep\AppData\Roaming\Claude\local-agent-mode-sessions\...\outputs\pohroma-workspace-map.svg
```
Domov bude mít unikátní workspace map jako hero image.

### 2. Vložit lifecycle diagram na Rekvizity hub page
```
1. Otevři Rekvizity — hub
2. Klikni za "Lifecycle rekvizity" sekci (kde je teď state diagram)
3. Drag-drop rekvizity-lifecycle.svg na novou řádku NEBO type /image → Upload
```
SVG diagram doplní mermaid state diagram — je krásnější a víc detailní.

### 3. BLE/LoRa architektura na Kanon na opice page
```
1. Otevři Kanon na opice (nebo Rekvizity hub)
2. Drag-drop ble-lora-architecture.svg
```

### 4. Sprint cycle na Sprinty page
```
1. Otevři Sprinty page
2. Drag-drop sprint-cycle.svg
```

### 5. (Volitelné) Vygenerovat cover photos přes DALL-E / Midjourney
Použij prompty z **pohroma-visual-identity.md** sekce "AI image generation". 6 hotových promptů, 5 minut každý.

## 🎯 Co jde ještě dotáhnout (pokud chceš pokračovat)

### Quick (do 15 minut)
- Sjednotit callout barvy podle pravidla v visual-identity reportu (green=success, yellow=warning, red=alert, blue=info, purple=strategie)
- Přidat emoji icons k DBs, které je nemají (Projects, Sprinty, Meetings)
- Vyměnit `---` divider za pretty PNG dividers z Gridfiti

### Medium (1-2 hodiny)
- Vygenerovat AI hero photos pro každý hub (6× DALL-E)
- Vytvořit "Cenotvorba hub" wrapper page (jako Rekvizity/LL/Equipment huby) — fee mě o to říct
- Rozšířit Domov o "Today" section s dynamic linked views (My tasks today, Active sprint, Open Lessons)

### Long (longer)
- Vlastní logo Pohromy přes Midjourney + vector trace (Adobe Illustrator / Inkscape)
- Webová stránka workshop s Pohroma identity (souhlasná s Notion vzhledem)
- Plně customizovaný Notion dashboard pro daily kanban

## 📂 Soubory v outputs/

```
outputs/
├── diagrams/                        (existuje, prázdná, můžeš použít)
├── pohroma-workspace-map.svg        ← 4 KB, Master mapa
├── rekvizity-lifecycle.svg          ← 4 KB, Prop lifecycle
├── ble-lora-architecture.svg        ← 4 KB, Kanon arch
├── sprint-cycle.svg                 ← 4 KB, Sprint visual
├── pohroma-visual-identity.md       ← Design system & prompty
└── [všechny dřívější reporty]
```

## 🎨 Sources

- [Cyberpunk Midjourney prompts](https://midlibrary.io/styles/cyberpunk)
- [Notion design guide](https://creatiwise.com/how-to-craft-your-notion-design-a-complete-guide/)
- [Gridfiti Notion Dividers](https://gridfiti.com/notion-dividers/)
- [Studio Brittany — Aesthetic Notion Dashboards](https://studiobrittany.com/blog/15-aesthetic-notion-dashboard-ideas)
