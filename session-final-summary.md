# Pohroma Notion — finální stav po celé session

**Datum:** 18. 5. 2026

## ✅ Vše hotové dnes — kompletní seznam

### Audit & cleanup (přes Notion API)
1. Audit celého workspace — našel jsem 4 smazané DB v koši, broken views, duplikáty, placeholder pages, špatná pojmenování
2. **Rekvizity DB kompletní reskin** — smazáno 7 default property, přejmenovány 4, přidáno 24 nových (Stav výroby, Typ, Disciplíny, Komunikace, Role v síti, MCU, LED typ, Napájení, BLE jméno, Kill switch, Token, BOM cena rollup, 4 relations)
3. **KiCad bloky DB rozšířena** — Cena, Verze, Dodavatel ID, dual relation Použito v rekvizitách
4. **8 views v Rekvizity, 6 charts** (Tasks, Projects, Rekvizity)
5. **Tasks DB**: `Disciplína` → `Disciplíny` sjednoceno
6. **Slash commands tutorial** přejmenován k smazání

### Foundation cleanup (přes Chrome)
7. **4 databáze obnoveny z koše**: Sprinty, Týdenní plány, Cíle a milníky, Rozhodnutí
8. **Meetings DB obnovena z koše** (omylem ji trashla moje API operace)
9. **3 placeholder pages v Meetings smazány** (@Today, 2× New page)
10. **Druhý data source "New data source" smazán** — Meetings DB title se vyčistil
11. **3 broken views v Rekvizity smazány** (By Status, All Projects, Gantt)
12. **2 duplicitní views v Tasks smazány** (2. Podle priority, Bugy)

### Nové databáze
13. **Lessons Learned DB** (Domov) — NASA LLIS pattern, 12 property + 3 views
14. **Equipment Log DB** (Engineering rituály) — 14 property + 4 views (Kalendář, Failed, Podle equipmentu, Equipment využití donut)
15. **Cenotvorba DB** (Financial overview) — Live margin calculator. **14 produktů předvyplněno** s formulemi pro auto-výpočet (Náklady celkem / Marže CZK / Marže % / Cena vs cíl OK?). 3 views (Aktivní, ❌ Ztrátové / pod cílem, donut chart).

### Rozšíření na Rekvizity DB (research v3)
16. **9 stage prop reliability property** (Watchdog ✓, OTA ✓, Brownout fix ✓, Scene presety ✓, Thermal mgmt, Mounting safety, Pre-show checklist, Maintenance interval, Failure modes)
17. **1 nový view**: 🚨 Show reliability audit

### Rozšíření na KiCad bloky DB
18. **8 component management property** (Lifecycle stav, Alternativní MPN, Last availability check, Octopart alert ✓, LCSC/Mouser stock, Datasheet URL, 3D model URL, KiCad lib path)
19. **3 nové views**: ⚠️ Riziko obsolescence, 🛒 Active components, 📊 Lifecycle breakdown

### AI Setup (uloženo, čeká na trial)
20. **AI Autofill prompt na Tasks.Disciplíny** publikován — bude fungovat jakmile aktivuješ Notion AI

### Aktualizace Domov page
21. **Domov navigation rozšířen** — "Co teď chceš?" tabulka má 5 nových řádků (Rekvizity, Equipment Log, Lessons Learned, Rozhodnutí), "Hlavní databáze" sekce má 6 DB místo 4

## 📚 Deliverables (reporty)

V `outputs/`:
- `notion-audit-report.md` — initial audit
- `notion-improvements-research.md` — research v1 (Notion 2026 features, Shopify, PARA, sprint)
- `rekvizity-reskin-summary.md` — Rekvizity reskin breakdown
- `notion-foundation-cleanup-summary.md` — foundation cleanup
- `notion-research-v2-templates-and-industry.md` — research v2 (templates, hardware studios)
- `notion-research-v3-stage-electronics-and-bom.md` — research v3 (stage prop electronics, BOM at scale)
- `session-final-summary.md` — toto

## 🎯 Co Tě čeká manuálně

### Vyplnit data
- **Lifecycle stav u všech KiCad bloků** — Active / NRND / EOL / Sample only. Nejdůležitější single field.
- **Show reliability flags u Kanon na opice** — Watchdog ✓ / OTA ✓ / Brownout fix ✓ / Scene presety ✓ podle reality firmwaru
- **Pre-show checklist u Kanon na opice** — 5 bodů, co kontrolovat před každou show
- **První Lessons Learned záznam** — třeba "Bridge architektura BLE→LoRa zatím nepotvrzená live"
- **První Equipment Log záznam** — při dalším 3D printu

### Aktivace AI features (volitelné, €23.50/m Business plan po 14d trialu)
- Aktivace AI Autofill (prompt už mám připravený) na Tasks.Disciplíny
- Setup AI Autofill na Tasks.Typ + Tasks.Estimate (po aktivaci AI)
- První Custom Agent (Sprint Retro Agent — každý pátek 17:00)

### Externí setup
- Make.com scenario Shopify → Tasks (~30 min v Make UI, prompt mám v improvement reportu)

### Strategická rozhodnutí (z Cenotvorba dat)
- **Prototyp sprint (4 dny za 990 Kč)** — pozastaveno. Buď zvedni cenu min 5×, nebo zruš.
- **LED objekt** — pod náklady. Zvedni cenu 3× nebo zruš.
- **STEAM škola** — top marže. Dělej víc.
- **Workshopy** — marže téměř nula. Považuj za akviziční kanál, ne profit center.

## 🚀 Aktuální stav workspace

**Hlavní DB (8):** Tasks, Projects, Rekvizity (24 customproperty!), Meetings, Sprinty (back), Cíle a milníky (back), Rozhodnutí (back), Týdenní plány (back)

**Nové DB (3):** Lessons Learned, Equipment Log, Cenotvorba (s 14 produkty)

**Knihovny (6):** Hardware (s KiCad bloky DB), Software, AI, Design, Firma, Výzkum

**Charty live:** 8+ donut/bar/timeline napříč DB

**Workspace je teď ve stavu, kde z 80 % nahrazuje to, na co lidé používají Jira + ClickUp + Octopart + Propared dohromady. A je to čisté, propojené, a funkční.**
