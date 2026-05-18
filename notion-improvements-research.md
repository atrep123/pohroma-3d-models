# Pohroma Notion — research & doporučená vylepšení

**Datum:** 18. 5. 2026
**Workspace:** Pohroma (maker/workshop business + Shopify e-shop)

---

## TL;DR — 5 největších páček

1. **Pusť na sebe Custom Agenty + AI Autofill** (Notion 3.0+). U Tvojeho workspace s 16 disciplínami a 14 produkty by Ti to ušetřilo stovky kliků měsíčně.
2. **Připoj Shopify objednávky přes Make/n8n nebo Notion Workers** (od srpna 2026 nativní). Dnes ručně přepisovat — krátkozraké, máš to v Domov označené jako TODO.
3. **Postav PARA strukturu nad Knihovnami** — máš už 80 % hotovo, ale chybí explicitní rozdělení Projects/Areas/Resources/Archive.
4. **Nahraď mermaid TODO pomocí Notion Chart Views** — pro Velocity, Burndown, Disciplíny breakdown už nepotřebuješ Lucid TODO.
5. **Dej KiCad PCB bloky druhý život jako oficiální Components Library** s BOM rollup do Projects.

---

## 1️⃣ Moderní Notion features 2026, které ještě nevyužíváš

### 🤖 Custom Agents (od února 2026, dnes >1M agentů)
Specializovaný AI agent uvnitř Notionu, který běží v pozadí a dělá konkrétní úkol. Pro Tvůj workspace by dávalo smysl:

| Agent | Co dělá | Jak by Ti pomohl |
|---|---|---|
| **Sprint Retro Agent** | Každý pátek 17:00 projde uzavřené tasky sprintu a sepíše Retro highlights | Místo manuálního retra dostaneš draft |
| **Backlog Groomer** | Denně mrkne na tasky bez Estimate/Discipline a navrhne hodnoty | Tasks DB zůstane čistá automaticky |
| **Daily Briefing** | Ráno v 7:00 napíše Ti shrnutí: co je dnes due, co je blocked, co je P0 | Místo otevírání 3 views vidíš jednu zprávu |
| **Decision Revisitor** | Týdně připomene rozhodnutí s prošlým „Revisit date" v Rozhodnutí DB | Strategická rozhodnutí se nezakouřují |

**Setup:** Settings → Notion AI → Agents → Create Custom Agent. Vyber Tasks/Sprinty DB jako kontext.

### 🧠 AI Autofill v databázích (Notion 3.4, duben 2026)
Naplní property z LLM podle obsahu stránky. **Toto je pro Tebe killer feature:**

- **Tasks → Disciplína** se vyplní automaticky z názvu tasku („Vyfrézovat základní desku" → CNC, Mechanika)
- **Tasks → Typ** (Feature/Bug/Research/...) z popisu
- **Tasks → Estimate** odhadne podle podobných předchozích tasků
- **KiCad bloky → Kategorie + Stav** z datasheet URL
- **Hardware DB → Oblast + Role v demu** z poznámky

**Setup:** V property → Edit → AI Autofill → napsat prompt jako „Podle názvu a obsahu tasku vyber jednu nebo více disciplín ze seznamu: Mechanika, Design, CAD, Laser, CNC..."

### 🔌 External Agents API + Claude integrace
**Claude funguje out-of-the-box přímo v Notionu.** Můžeš Claudovi v Notion sidebaru říct „seznam mě s touto stránkou KiCad bloku, navrhni rizika layoutu" — odpoví na základě skutečného obsahu stránky.

### ⚡ Workers (developer platform, srpen 2026 GA)
Custom kód běžící v Notion sandboxu. Pro Tebe relevantní pro **přímý Shopify→Notion sync bez Zapieru** — viz sekce 2.

### 📊 Chart blocks (native, GA 2024)
Nepotřebuješ Lucid pro Velocity chart, který máš v „Možnosti Notionu — inspirace". Nativní chart view:
- **Bar**, **Line**, **Pie**, **Area**, **Donut** v jakékoli databázi
- Pozor: X/Y nemůže být rollup, button, unique ID nebo formula s listem
- Tip: dej charty na **filtered view**, aby čerpaly jen relevantní řádky (rychlejší render)

**Konkrétní návrhy pro Pohromu:**
- **Sprinty DB → Velocity line chart** (X: Sprint, Y: Velocity auto)
- **Tasks DB → Pie chart** podle Disciplíny (kde tečou kapacity)
- **Tasks DB → Bar chart** Status × Týden (sprint burndown)
- **Projects DB → Bar chart** Stage × počet projektů
- **KiCad bloky → Pie chart** podle Riziko × Stav (audit dashboard)

### 🧮 Formulas 2.0
Multi-line editor, type-checking, podporuje **pages, dates, people, lists** jako output. Pro Tebe:

- **Story points** v Tasks už máš formuli, ale dnes umí napsat „TSK-undefined" když ID chybí — Formula 2.0 to vyřeší elegantněji s if() větvením
- **„Co dělat dál"** formuli, která vrátí page z relations (např. první P0 task v sprintu)
- **„Health score"** projektu (kombinace #tasks done / #total + days_left)

### 🔘 Database Buttons (super-mocné)
Můžeš mít tlačítko, které **vytvoří task z meeting zápisu jedním klikem.** Action: Create page in Tasks DB, autofill: Project=current.Project, Typ=Feature.

**Konkrétní use cases pro Pohromu:**
- Meeting → tlačítko „Vytvořit follow-up task" (auto-propojí Project a Sprint)
- Sprint → tlačítko „Uzavřít sprint" (Status=Uzavřeno, snapshot velocity, nová stránka Retro)
- Task → tlačítko „Eskalovat" (Priorita→P0, add to current sprint, ping Assignee)
- Rozhodnutí → tlačítko „Revisit za 30 dní" (Revisit date=today+30, Stav=Ověřit)

---

## 2️⃣ Shopify → Notion automatizace

### Stav v Tvém workspace
Domov, e-shop a Automatizace pages mají TODO „nastavit Zapier/Make ať každá Shopify objednávka udělá Task". **Ještě se nestalo.**

### 3 cesty, jak na to (od nejjednodušší)

#### A) Make (dříve Integromat) — doporučeno pro Tebe
- Vizuální workflow editor, dobrá CZ komunita
- ~13 € / měsíc základní plán (1000 ops, stačí na ~30 objednávek/den)
- **Scenario:** Shopify [New Order] → Notion [Create Database Item v Tasks]
- Mapování: Order ID → Tasks.userDefined:ID, Customer name → Tasks (title), Product name → match na produkt v e-shopu, Disciplíny → podle product tags (Tvoje tabulka „Mapování na disciplíny" je hotová!)

#### B) n8n (self-hosted nebo cloud)
- Free self-hosted, $20/měsíc cloud
- Mocnější, ale steeper learning curve
- Plus: může běžet lokálně, žádné externí závislosti

#### C) Notion Workers (nativní, GA srpen 2026)
- **Webhook trigger z Shopify přímo do Notion Workers**
- Žádný prostředník — Notion to umí sám
- Run on Notion credits (od srpen 2026)
- **Toto bude nejlepší, jakmile GA.** Do té doby Make/n8n.

### Konkrétní workflow pro Tebe
```
Shopify objednávka
  ↓
[Webhook] orders/create
  ↓
Make/n8n scenario
  ├─ Match product.handle → vybrat Disciplíny (z Tvojí tabulky)
  ├─ Match product.tags → Typ (workshop/zakazka/sada)
  └─ Create Notion Task
      • Tasks (title): "[Shopify #ORDER_ID] product.title — customer.name"
      • Typ: Feature
      • Status: Not started
      • Priorita: P1 (default)
      • Disciplína: [z mapování]
      • Sprint: [aktuální sprint, lookup]
      • Repo / Link: Shopify admin URL na order
  ↓
(Volitelně) Slack ping do #pohroma-alerts
```

### Druhým směrem: Notion → Shopify
Méně časté, ale např. „Když je task Done → update Shopify order fulfillment status". To už platforma Make taky umí.

---

## 3️⃣ Sprint & maker workflow patterns

### Co máš dobře
- 2-týdenní sprinty s Sprint Goal ✅
- 16 disciplín jako multi-select ✅
- Estimate škála XS-XL ✅
- Rollup Velocity z Tasks do Sprint ✅
- Retro highlights field ✅
- Engineering rituály jako separátní stránka (DoD, WIP) ✅

### Co Ti chybí (podle 2026 best practice)

#### 🎯 Sprint Capacity Planning
Před sprintem řekni, kolik máš dostupných hodin per disciplína. Doporučení z best practice: „Sprint plans fail when teams assume capacity instead of discussing it."

**Implementace:** Sprint má novou property `Kapacita per disciplína` (rich text) nebo lépe — separátní DB „Kapacity" s rows per disciplína a sprint relation.

#### 🐌 Burndown / Burnup chart
Native chart view: X = Den sprintu, Y = Story points remaining. Potřebuje denní snapshot — můžeš to udělat Custom Agent který každý den v 18:00 zapíše do snapshot DB.

#### 🔗 Definition of Ready (DoR) checklist
Task před vstupem do sprintu by měl mít: Estimate ✅, Disciplínu ✅, Akceptační kritéria ✅, Repo/Link ✅. **Buttons** to mohou validovat.

#### 📋 Sprint review template
Tvůj „Šablona sprint planningu" v Sprinty page je výborná. Doplň **Sprint Review** šablonu: Co jsme dodali, Demo, Stakeholder feedback, Změny do backlogu.

### KiCad / Hardware specific

**Tvůj KiCad PCB bloky DB je výborný — best practice na 90 %.** Doporučení:

#### Přidej tyto property
- **Verze** (text) — „v1.2" — bloky se vyvíjí
- **Footprint validation status** (select: Nezvalidováno / Ověřeno na DRC / Vyrobeno) — máš `Stav KiCad`, ale tohle je granularnější
- **Cena** (number, CZK) — pro odhad BOM costu projektů
- **Dodavatel + LCSC/Mouser ID** (text) — odděleně od `Zdroj` URL
- **Použito v projektech** (relation → Projects) — vidíš, kde blok běží

#### Vytvoř BOM dashboard pro každý projekt
V Projects DB přidat:
- **BOM cena** (rollup, sum přes KiCad bloky → Cena)
- **Vysoké riziko #** (rollup count přes bloky s Riziko=Vysoké)
- **Nezvalidováno #** (rollup count přes bloky se stavem ≠ Hotovo)

Pak Projects table view = okamžitý dashboard zdraví hardwaru.

---

## 4️⃣ Knowledge base — PARA pro Knihovny

### Co máš
Šest knihoven: Hardware, Software, AI, Design, Firma, Výzkum. Každá je samostatná stránka/DB. Dobrý začátek.

### Problém
- **Žádný rozdíl mezi Resource a Project** — zdroj (PCB komponenta) leží stejně jako milník (cíl Q3).
- **Žádný explicitní Archive** — staré tasky jsou v Done/Archived status, ale ne v separátní zóně.
- **Chybí Inbox** — kam padá rychlá poznámka, co bude později kategorizovaná.

### PARA aplikováno na Pohromu

```
🏠 Domov
├── 🚀 Projects (already)        ← časově omezené cíle s deadline
├── 🌳 Areas                     ← dlouhodobé zodpovědnosti
│    ├── 🛍️ E-shop
│    ├── 🏃 Sprint metodika
│    ├── 💰 Finance
│    └── 🧭 Vedení & rozhodnutí
├── 📚 Resources (Knihovny)      ← referenční materiály
│    ├── 🔧 Hardware (KiCad bloky, součástky)
│    ├── 💻 Software
│    ├── 🤖 AI
│    ├── 🎨 Design
│    └── 🔬 Výzkum
└── 📦 Archive                   ← uzavřené projekty + staré sprinty
     ├── Uzavřené sprinty
     ├── Uzavřené projekty
     └── Zrušená rozhodnutí
```

**Workflow:**
1. **Capture** → Inbox database (jeden řádek, jen Name + Date)
2. **Process** (každý pátek) → roztřídit do Tasks / Project / Resource / archivovat
3. **Reflect** → weekly review 20-30 min: empty Inbox, review aktivní Projects, archivovat hotové, naplánovat top 3 priority příští týden

### Zettelkasten pro Výzkum knihovnu

Tvoje **Výzkum** knihovna je perfektní kandidát na Zettelkasten:

- Každá poznámka = **atomická** (jedna myšlenka, ne dump 5 myšlenek)
- Property: `Typ` (Fleeting / Literature / Permanent), `Source URL`, `Connected to` (relation na sebe sama)
- Relation `Connected to` + automatický backlink `Mentioned in` = síť znalostí
- Nepiš v souboru kapitoly — piš atomy a propojuj přes `@`

**Konkrétní setup:** V Výzkum DB přidej self-relation property „Connected to" (dual property, druhá strana „Mentioned in"). Pak pomocí `@název poznámky` v textu vytvoříš link, který bude prokliknutelný oběma směry.

---

## 5️⃣ Mermaid vs. Notion Chart — co kde

Aktuálně máš mermaid grafy všude. Některé tam patří, jiné nahraď nativním chart blokem:

| Co máš dnes | Doporučení |
|---|---|
| Mermaid `flowchart` (workspace mapa) | **Nechej** — vztahy, ne data |
| Mermaid `gantt` (sprint cyklus) | **Nechej** — statický timeline |
| Mermaid `pie` (nákladové kategorie) | **Nahrad' Notion Pie chart** — bude se updatovat ze živého DB |
| Mermaid `pie` (disciplíny pokrytí v e-shopu) | **Nahrad'** — generovat z Tasks DB |
| Mermaid `quadrantChart` (úsilí × cena) | **Nechej** — Notion to neumí |
| Mermaid `journey` (customer journey) | **Nechej** — narativ |
| „📊 Velocity chart — line chart v Sprinty databázi" (TODO) | **Implementuj** jako Notion line chart, ne Lucid |
| „Lucid TODO: Retro canvas šablona" | **Spíš Notion** template stránku, není potřeba Lucid |

---

## 6️⃣ Akční plán — co dělat teď a v jakém pořadí

### 🚑 Tento týden (foundation)
1. **Obnov 4 smazané DB z koše** (Sprinty, Týdenní plány, Cíle a milníky, Rozhodnutí) — viz první audit report
2. **Sjednoť `Disciplína` → `Disciplíny`** v Tasks a Projects
3. **Smaž placeholder stránky** (2× New page, Slash commands, @Today)
4. **Přejmenuj Meetings DB** (odstraň „and New data source") + smaž druhý data source

### ⚡ Příští sprint (quick wins)
5. **Nasaď AI Autofill** na Tasks.Disciplíny + Tasks.Typ
6. **Vyrob 3 native charts**: Velocity (Sprinty), Disciplíny pie (Tasks), BOM cena (Projects rollup)
7. **První Database Button**: „Uzavřít sprint" v Sprinty DB
8. **Postav Make scenario** Shopify→Tasks (zkušebně s 1 produktem)

### 🏗️ Quarter (struktura)
9. **PARA reorganizace**: vytvoř Areas, Archive, Inbox sekce
10. **První Custom Agent**: Sprint Retro Agent
11. **Doplň KiCad bloky DB** o Verze, Cena, Použito v
12. **Postav BOM dashboard** v Projects DB s rollupy
13. **Zettelkasten setup** ve Výzkum knihovně (self-relation)

### 🌅 Long-term (až bude GA)
14. **Přejít na Notion Workers** pro Shopify sync (srpen 2026)
15. **External Agents** — připojit Claude/Codex pro KiCad code review

---

## Sources

### Notion 2026 features
- [What's New – Notion releases](https://www.notion.com/releases)
- [Notion 3.5: Developer Platform (May 2026)](https://www.notion.com/releases/2026-05-13)
- [Notion 3.4 part 2 (April 2026)](https://www.notion.com/releases/2026-04-14)
- [Notion 3.2: Mobile AI, new models (January 2026)](https://www.notion.com/releases/2026-01-20)
- [TechCrunch: Notion turns workspace into AI agent hub](https://techcrunch.com/2026/05/13/notion-just-turned-its-workspace-into-a-hub-for-ai-agents/)
- [Notion AI Features 2026 tested](https://fazm.ai/blog/notion-ai-features-2026)
- [Notion Workers: Dev Day 2026 Complete Guide](https://matthiasfrank.de/en/notion-workers-dev-day-2026/)
- [Notion 3 AI Agents: Features, Pricing & Workflows](https://www.techaheadcorp.com/blog/notion-3-ai-agents/)

### Charts, formulas, buttons
- [Chart view – Notion Help Center](https://www.notion.com/help/charts)
- [Database buttons – Notion Help Center](https://www.notion.com/help/database-buttons)
- [Formulas 2.0: What's changed](https://www.notion.com/help/guides/new-formulas-whats-changed)
- [Notion Formulas 2.0: Cheat Sheet (2026)](https://thomasjfrank.com/notion-formula-cheat-sheet/)
- [Notion Charts Made Easy](https://www.blocky.so/blog/how-to-create-custom-charts-in-notion)

### Shopify integrace
- [Notion + Shopify on Make](https://www.make.com/en/integrations/notion/shopify)
- [Notion + Shopify on n8n](https://n8n.io/integrations/notion/and/shopify/)
- [Shopify to Notion Automations (MESA)](https://www.getmesa.com/apps/shopify/integrate/notion)
- [How to connect Shopify to Notion (dev.to)](https://dev.to/gabeb03/how-to-connect-shopify-to-notion-2ac7)
- [Albato Notion-Shopify](https://albato.com/connect/notion-with-shopify)

### Sprint, scrum, hardware
- [Agile sprint planning best practices (Notion blog)](https://www.notion.com/blog/agile-sprint)
- [8 Best Notion Sprint Planning Templates 2026](https://super.so/templates/notion-sprint-planning-templates)
- [Bill of Materials Management Template](https://www.notion.com/templates/bill-of-materials-management)
- [Engineering Tech Spec Templates](https://www.notion.com/templates/category/engineering-tech-spec)
- [Best Kanban for Hardware Engineers](https://www.notion.com/templates/collections/best-kanban-templates-for-computer-hardware-engineers)

### PARA, Zettelkasten, Second Brain
- [Building a Second Brain (Tiago Forte)](https://www.buildingasecondbrain.com/)
- [Second Brain PARA Method Template](https://www.notion.com/templates/second-brain-para-method)
- [Build a Second Brain in Notion (2026 Guide)](https://dev.to/ottoaria/how-to-build-a-second-brain-in-notion-complete-2026-guide-for-beginners-1852)
- [Zettelkasten Method in Notion (Medium)](https://medium.com/beingauxuidesigner/remembering-everything-how-to-build-your-zettelkasten-knowledge-system-in-notion-fef05d445548)
- [Zettelkasten for Notion (Matthias Frank)](https://matthiasfrank.de/en/zettelkasten-for-notion/)
