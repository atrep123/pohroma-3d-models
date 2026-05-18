# Audit Notion workspace „Pohroma" — report

**Datum:** 18. 5. 2026
**Workspace:** Pohroma (1 teamspace, 1 uživatel)

---

## 🚨 KRITICKÉ — Smazané databáze, na které navazují živé stránky

Čtyři klíčové databáze jsou **v koši**, ale celý workspace na ně dál odkazuje. To je hlavní důvod, proč Ti něco vypadá „rozbitě":

| Databáze | ID | Kdo na ni odkazuje |
|---|---|---|
| **Sprinty** | `cd095f2b9fbf...` | Domov, Sprinty page, Master Calendar, e-shop, Tasks (relation), Projects (relation) |
| **Týdenní plány** | `700e94ef323d...` | Master Calendar, Plánování |
| **Cíle a milníky** | `56765e12eb5f...` | Master Calendar, Plánování |
| **Rozhodnutí** | `44747246e622...` | Domov, Vedení |

**Důsledek:** Sprint board nefunguje, relations „Sprint" v Tasks a „Sprinty" v Projects ukazují do koše, kliknutí z Domova vede do prázdna.

**Návrh:** Obnovit všechny čtyři databáze z koše. Bez nich je celá metodika (Sprint cyklus + plánování + rozhodnutí) nefunkční.

---

## 🔁 Duplicitní views v databázích

### Sprinty DB (zatím v koši — po obnově opravit)
- **„Aktuální sprint"** — 2× (filtr Status=Aktivní)
- **„Podle stavu"** — 2× (board groupBy Status)
- **„Timeline"** — 2× (timeline by Start/Konec)
- **„Uzavřené sprinty"** vs **„Uzavřené (retro)"** — totéž jinými slovy

### Tasks DB
- **„Podle priority"** — 2× (board groupBy Priorita, jen jinak vybrané sloupce)
- **„Bugy"** (tabulka) vs **„🐛 Bug board"** (board) — oba filtrují Typ=Bug. Lze ponechat oba, pokud je úmysl mít tabulku i board, jinak smazat „Bugy".

**Návrh:** V každé dvojici nechat lepší variantu (s víc detaily a emoji v názvu), druhou smazat.

---

## 📭 Šablonové „placeholder" stránky bez obsahu

| Stránka | Umístění | Stav |
|---|---|---|
| **„New page"** (2 instance) | Meetings DB | Prázdné meeting šablony s Notion onboarding textem |
| **„New task"** | Tasks DB | Default template — prázdná, ale je default-template, nutno řešit opatrně |
| **„Slash commands"** | Notes DB | Default Notion howto karta |
| **„@Today"** | Meetings DB | Prázdné, vytvořeno automaticky |

**Návrh:**
- 2× „New page" v Meetings → smazat
- „Slash commands" v Notes → smazat
- „@Today" v Meetings → smazat, případně přejmenovat na dnešní datum
- „New task" → ponechat (template), ale ověřit, že se nezobrazuje jako běžná stránka

---

## 🧩 Špatné názvy databází

| Databáze | Problém | Návrh |
|---|---|---|
| **„Meetings and New data source"** | Title je nedotažený default. Obsahuje **2 data sources**: „Meetings" (správný) a „New data source" (1 prázdný sloupec Name, žádná data) | Přejmenovat DB na „Meetings", smazat druhý data source |
| **„Rekvizity"** | Má anglické sloupce z Notion projektové šablony: `Project name`, `Start date`, `End date`, `Budget` ($), `Team` (Account Management/HR/...). Schéma vůbec neodpovídá názvu | Buď nově navrhnout schéma pro reálné rekvizity (název, materiál, lokace, stav), nebo přejmenovat zpět na „Projects" |
| **„Brainstorm Session"** | Generická Notion šablona s kategoriemi „Top of funnel / Activation / Conversion" (e-commerce funnel) | Pokud používáš → přepsat kategorie na vaše. Jinak smazat |

---

## 🔀 Nekonzistentní pojmenování property napříč databázemi

| Tasks DB | Projects DB |
|---|---|
| `Disciplína` (jednotné číslo) | `Disciplíny` (množné číslo) |

Hodnoty options jsou stejné (Mechanika/Design/CAD/...). To rozbíjí filtrování a rollupy, které by jely napříč.

**Návrh:** Sjednotit na `Disciplíny` v obou (množné je správně, je to multi-select).

---

## 📊 Grafy a vizualizace — co je v pořádku, co ne

**OK (mermaid v dokumentech):**
- Domov: workspace map flowchart ✅
- Sprinty: gantt cyklu, flowchart navigace ✅
- Financial overview: pie chart nákladů, break-even flowchart ✅
- E-shop: quadrant chart, customer journey, pie disciplín ✅

**Pozor — content issue (ne broken, ale stojí za revizi):**
- **Financial overview**: u 2 produktů marže `−405%` a `−117%` — buďto fakt prodáváš pod náklady, nebo chybný odhad. Označeno ⚠️ v tabulce.

**Co chybí (zmíněno v Možnosti Notionu — inspirace, ale neimplementováno):**
- 📊 Velocity chart v Sprinty DB (line chart) — nebude fungovat dokud je DB v koši.

---

## 🧭 Doporučené pořadí oprav

1. **Obnovit z koše** Sprinty, Týdenní plány, Cíle a milníky, Rozhodnutí → tím se opraví většina „rozbitosti"
2. **Smazat duplicitní views** v Sprinty (3 dvojice) a Tasks (1 dvojice)
3. **Vyčistit placeholder stránky** (4 ks: 2× „New page", „Slash commands", „@Today")
4. **Opravit Meetings DB**: smazat druhý data source „New data source", přejmenovat DB na „Meetings"
5. **Sjednotit „Disciplína" → „Disciplíny"** v Tasks DB
6. **Rozhodnout o Rekvizity DB** — buď nové schéma, nebo přejmenování
7. **Brainstorm Session** — používáš, nebo smazat?
8. (Volitelné) revize čísel ve Financial overview

---

## ❓ Co potřebuju vědět před tím, než začnu mazat / opravovat

1. **Sprinty, Týdenní plány, Cíle a milníky, Rozhodnutí v koši** — chceš obnovit všechny 4? (Bez nich workspace fakticky nefunguje.)
2. **Rekvizity DB** — má to být DB pro divadelní/filmové rekvizity, nebo projects? Měla data uvnitř, nebo je prázdná?
3. **Brainstorm Session DB** — používáš ji, nebo smazat?
4. **Duplicitní views** — můžu rovnou mazat tu „horší" z každé dvojice, nebo mi je chceš ukázat?
