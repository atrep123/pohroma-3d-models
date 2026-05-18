# Research v2 + implementace — Templates marketplace & Hardware studio reality

**Datum:** 18. 5. 2026

## ✅ Co bylo přímo implementováno

### 1. Lessons Learned DB
Inspirováno **NASA Lessons Learned Information System (LLIS)** a maker space dokumentační praxí ("I liked / I learned / I wish / I would change").

**Umístění:** Domov → Lessons Learned (1094c9c5-83a9-4e4e-a80e-a5253ffad6d9)

**Schema:**
- `Lekce` (title), `Kategorie` (6 options: Co fungovalo / nefungovalo / měníme příště / Risk safety / SOP / Aha)
- `Disciplíny` (sjednoceno se zbytkem workspace), `Dopad` (Kritický → Info)
- `Stav` (Open insight / Aplikováno / Archivováno / Sporné)
- `Datum`, `Co bych řekl příště`, `Akce / next step`
- `Tags` (Bezpečnost / Process / Tool / Material / Communication / Estimate accuracy / Customer)
- Relations: **Project**, **Rekvizita**, **Tasks** (dual)

**Views:**
- 🟢 Open insights (k aplikování)
- 📋 Podle kategorie (board)
- 🔥 Kritické a vysoké

**Workflow:** Po každém uzavřeném sprintu / projektu / show kde rekvizita hrála → 5 min sednout, zapsat 1-3 lekce. Po měsíci máš vlastní KB pravidel co fungují.

### 2. Equipment Log DB
Inspirováno log sheets z makerspace praxe (UGA / Lawrence). Maker spaces u 3D tiskáren mají sheet, kdo tiskl, jaký jam vznikl. Tobě by to dalo: kolik PLA jsi spotřeboval, na kterých jobech selhal který stroj, kolik h CNC běželo na konkrétní rekvizitu.

**Umístění:** Engineering rituály → Equipment Log (2f0f8894-0790-44c0-98ae-6ac617388eed)

**Schema:**
- `Job` (title), `Job ID` (auto-increment EQ-1, EQ-2...)
- `Equipment` (10 options: 3D print Prusa / Bambu / resin, Laser CO2 / diode, CNC, Heatpress, Vacuum forming, Patinator, Pájecí stanice)
- `Datum`, `Délka (h)`, `Stav` (Plánováno → Hotovo OK / vada / Selhalo)
- `Operator`, `Materiál spotřebovaný`, `Materiál typ` (12 options PLA/PETG/ABS/...)
- `Cena materiálu (CZK)`, `Disciplíny`
- `Poznámky / chyby`
- Relations: **Project**, **Rekvizita**, **Tasks**

**Views:**
- 📅 Kalendář jobů
- ❌ Failed / vadné (post-mortem candidates → propsat do Lessons Learned)
- 🔨 Podle equipmentu (kanban)
- 📊 Equipment využití (donut chart)

**Workflow:** Spustíš tiskárnu → 30s zapíšeš Job. Po týdnu vidíš utilizaci. Po roce vidíš, který stroj má největší fail rate, kolik to stojí.

## 🔍 Research findings — Notion marketplace

### Templates, co stojí za zvážení k importu

Notion marketplace má **30 000+ templates**. Tohle by Tě mohlo zajímat:

#### 🏭 Pro Pohroma core
| Template | Co dělá | Proč Ti pomůže |
|---|---|---|
| [Workshop Hub](https://www.notion.com/templates/workshop-hub) | Checklist + planner + proposal pro workshopy | Ty děláš workshopy přes Shopify — tohle je hotový plánovač |
| [Bill of Materials Management](https://www.notion.com/templates/bill-of-materials-management) | Hierarchický BOM s auto-cost | Doplnění k Tvojemu KiCad bloky DB |
| [Shopify E-commerce Manager](https://www.notion.com/templates/shopify-e-commerce-manager) | Mirror Shopify v Notionu | Předloha jak strukturovat order tracking |
| [Inventory Management System](https://www.notion.com/templates/inventory-management-system-optimized-stock-order-trackin) | Inventář s formula-based stock | Pokud rozšíříš na hmotné produkty (Startovací sady) |
| [Small Business Operations Manual](https://www.notion.com/templates/small-business-operations-manual) | 60+ pre-written SOPs, 13 sekcí | Doplnění k Tvojemu Engineering rituály |

#### 🧠 Pro PARA / Second Brain
| Template | Proč |
|---|---|
| [Second Brain PARA Method 2026](https://www.notion.com/templates/second-brain-para-method) | Hotová PARA struktura — můžeš ji adoptovat na Knihovny |
| [Ultimate Second-Brain (Thomas Frank)](https://thomasjfrank.com/brain/) | Známá implementace, zaplacený template ale roky polished |

#### 💰 Pro Etsy/handmade pricing
Tvoje [Financial overview](https://www.notion.so/3616eaead418811cb270de665f284c79) má marže manuálně — Etsy marketplace templates počítají automaticky:
- [Pricing Calculator for Handmade](https://www.etsy.com/listing/1681091320/pricing-calculator-notion-template) — material + labor + fees → auto margin
- [Handmade Business Dashboard](https://www.etsy.com/listing/4365053045/notion-pricing-calculator-handmade) — profit, costs, fees, inventory all-in-one

**Doporučení:** Vytvoř DB „Cenotvorba" s columns: Produkt, Materiál cena, Práce h × sazba, Overhead %, Cílová marže %, Doporučená cena, Reálná Shopify cena. Pak místo statické tabulky v Financial overview máš live výpočty.

## 🔬 Research findings — Jak to dělají hardware studia

### Adafruit (open source hardware leader)
- **777+ certifikovaných open-source hardware projektů** přes OSHWA
- **Vše na GitHubu**: schémata, footprinty, firmware, dokumentace
- **Adafruit Learning System** = central hub pro tutoriály + project pages
- Pattern: každý produkt = GitHub repo (.kicad, .stl, .py) + Learn page (markdown, fotky, code)

**Pro Tebe:** Tvůj **KiCad PCB bloky DB je už ekvivalent Adafruit's components library.** Co Ti chybí:
- Public `Zdroj` URL → schéma, footprint, 3D model (máš `KiCad asset` multi-select, ale ne odkazy na soubory)
- Verze každého bloku (přidáno teď — `Verze`)
- "Learn page" stylu — link ven na blog/dev.to s tutoriálem nebo Notion sub-page jako "jak použít blok X v projektu"

### Modern hardware tooling 2026
Nově vzniklá kategorie, kterou stoji za to sledovat:
- **[Atopile](https://atopile.io/)** — kódování PCB designu místo GUI. Pro KiCad uživatele postupně relevantní.
- **[Reframe](https://www.reframe.so/)** — AI marketplace na hardware procurement, agenti automatizují BOM sourcing
- **[Topological](https://topological.ai/)** — AI-driven CAD optimization (fyzikální simulace zrychlené ML)
- **[Autodesk Fusion Manage](https://www.autodesk.com/products/fusion-manage/)** — lightweight PLM pro hardware SMB, integrace s Fusion 360 CAD

**Pro Tebe:** Pokud tě v 2026/27 začne tlačit BOM management — `Reframe` vyřeší hardware sourcing automaticky. Zatím stačí Tvůj KiCad bloky DB.

### Theater/prop master workflow (relevantní pro Rekvizity)
Tohle bylo super objev. **Existují industry-specific tools:**
- **[Propared](https://www.propared.com/)** — production planning pro arts & events
- **[Stage Write](https://www.stagewritesoftware.com/)** — prop tracking pro divadlo
- **[StudioBinder](https://www.studiobinder.com/)** — video/TV/film production management

**Props master workflow má 6 fází:**
1. Pre-rehearsal (research, design, budget)
2. Rehearsal/build period
3. Pre-technical rehearsal
4. Tech/dress/preview rehearsals
5. Running of production
6. Strike/dismantling

**Tracking responsibilities:** seznam rekvizit, rozpočet, technické výkresy, rehearsal vs real props, organizace na technické zkoušky, monitoring opotřebení, hodnocení trvanlivosti, předpověď rizika.

**Pro Tebe:** Tvoje **Rekvizity DB má 8-stupňové Stav výroby** (Návrh → CAD → ... → V provozu → Archiv), což víceméně mapuje na props master fáze. Co bys mohl ještě přidat:
- Property `Show date` (datum show, kdy poprvé hraje)
- Property `Generální zkouška` (datum tech rehearsal)
- Property `Strike date` (datum konce)
- Property `Wear & tear log` (text) — odpovídá pre-show check
- View "Před show — checklist" filtered Show date < 7 days

Tyto fáze jsi neimplementoval, **ale Lessons Learned DB to nahrazuje** — po každé show zapíšeš lekci. Pro start to stačí. Pokud bys měl 10+ rekvizit ve více produkcích současně, stojí za to to rozšířit.

## 🎯 Co teď s tím

### Dnes / tento týden
1. **Otevři Lessons Learned a Equipment Log** — jsou na Domov resp. Engineering rituály. Vyplň jednu lekci ke „Kanon na opice" (např. „Bridge architektura BLE→LoRa zatím nepotvrzena live, riskuje fail uprostřed show — testovat než půjde do produkce").
2. **Zapni Equipment Log při dalším tisku** — 30 sekund zápis stojí za hodiny analýzy později.

### Tento měsíc
3. **Import Workshop Hub template** — pro Tvoje Shopify workshopy. URL: notion.com/templates/workshop-hub. Klik → Duplicate. Propoj na e-shop.
4. **Rozhodni o Cenotvorba DB** — replace statické tabulky ve Financial overview live výpočtem. Mám-li to implementovat, řekni.
5. **Tvoje KiCad bloky → public** — pokud chceš jít Adafruit-style open hardware, vystav repo na GitHubu s odkazy z Notion DB. Občanské bonusy: backlinky, attribuce, community feedback.

### Až bude potřeba
6. Pokud poroste počet rekvizit a produkcí → rozšířit Rekvizity DB o show-specific dates (Show date / Generálka / Strike) a vytvořit Productions DB.
7. Pokud poroste hardware kapacita → sledovat Reframe / Atopile.

## Sources

### Templates marketplace
- [Notion templates landing (30,000+)](https://www.notion.com/templates)
- [Workshop Hub Template](https://www.notion.com/templates/workshop-hub)
- [Bill of Materials Management](https://www.notion.com/templates/bill-of-materials-management)
- [Shopify E-commerce Manager](https://www.notion.com/templates/shopify-e-commerce-manager)
- [Inventory Management System](https://www.notion.com/templates/inventory-management-system-optimized-stock-order-trackin)
- [Small Business Operations Manual](https://www.notion.com/templates/small-business-operations-manual)
- [Entrepreneur Business Center](https://www.notion.com/templates/entrepreneur-business-center)
- [Second Brain PARA 2026](https://www.notion.com/templates/second-brain-para-method)
- [Etsy Pricing Calculator](https://www.etsy.com/listing/1681091320/pricing-calculator-notion-template)
- [Handmade Business Dashboard](https://www.etsy.com/listing/4365053045/notion-pricing-calculator-handmade)

### Hardware studio reality
- [Adafruit Learn — Contribute workflow](https://learn.adafruit.com/contribute-to-the-adafruit-learning-system-with-git-and-github/workflow)
- [Adafruit's 777 OSHWA-certified projects](https://blog.adafruit.com/2024/08/16/adafruit-just-passed-777-certified-open-source-hardware-projects)
- [Adafruit PCB Design Files guide](https://blog.adafruit.com/2021/09/23/new-guide-accessing-and-using-adafruit-pcb-design-files-adafruitlearningsystem-opensource-adafruit/)
- [Adafruit GitHub](https://github.com/adafruit)

### Modern hardware tooling
- [Y Combinator engineering startups 2026](https://www.ycombinator.com/companies/industry/engineering-product-and-design)
- [13 best product development software 2026 (Monday blog)](https://monday.com/blog/rnd/product-development-software/)

### Maker space documentation
- [Lawrence University Makerspace Documentation](https://blogs.lawrence.edu/makerspace/documentation/)
- [NASA Lessons Learned Information System](https://www.nasa.gov/nasa-lessons-learned/)
- [Asana - Lessons Learned process](https://asana.com/resources/lessons-learned)
- [UGA Libraries Makerspace](https://guides.libs.uga.edu/makerspace/mission)

### Theater/prop master industry
- [Propared — Production planning](https://www.propared.com/)
- [Stage Write — Prop tracking](https://www.stagewritesoftware.com/)
- [Prop Master role guide](https://gomakeascene.com/resources/showbiz-dictionary/roles-and-titles/prop-master/)
- [Ithaca College Props Master Guidelines](https://www.ithaca.edu/academics/school-humanities-and-sciences/theatre-arts/department-handbook/designertechnician-guidelines/props-master-guidelines)
- [Ensuring Safety of Props in Theater](https://datacalculus.com/en/blog/theater-companies/props-master/ensuring-safety-of-props-in-theater-companies)
- [StudioBinder](https://www.studiobinder.com/)
