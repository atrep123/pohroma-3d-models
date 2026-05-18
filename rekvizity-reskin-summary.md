# Rekvizity DB — reskin hotovo

**Datum:** 18. 5. 2026

## ✅ Co bylo provedeno

### Rekvizity DB — nové schema

**Smazáno** (default Notion projektová šablona):
- Budget, Team, Start value, End value, Progress, Attach file, Status (původní 3-stavový)

**Přejmenováno** (data zachována):
- `Project name` → `Rekvizita` (title)
- `Start date` → `First deployed`
- `End date` → `Last serviced`
- `Priority` → `Priorita`

**Přidáno** (24 nových property):

Identita a stav:
- `Stav výroby` — Návrh / CAD / Tisk+výroba / Elektronika / Programování / Testy / V provozu / Archiv
- `Typ rekvizity` — Scénická / Cosplay / Workshop demo / Vystavovací / Interaktivní instalace
- `Klient / Produkce` (text)
- `Disciplíny` (16 options, sjednoceno s Tasks/Projects)

Technika:
- `Komunikace` — BLE / LoRa P2P / WiFi / IR / Kabelové / Standalone
- `Role v síti` — Master / Slave / Standalone / Bridge (TX→RX)
- `Počet přijímačů`, `LED počet`, `LED typ`, `MCU`, `Napájení`
- `BLE jméno`, `MAC / DevID`
- `Repo / firmware` (URL)

Bezpečnost:
- `Kill switch` ✓
- `Token v příkazu` ✓

Provoz:
- `Počet show`, `Poznámky`

Vazby (relations):
- `KiCad bloky` ↔ `Použito v rekvizitách` (dual)
- `Projects`, `Tasks`, `Meetings`

BOM dashboard (rollups přes KiCad bloky):
- `BOM cena (CZK)` — sum
- `Vysoké riziko #` — count

### KiCad PCB bloky DB — rozšířeno
- Přidáno: `Cena (CZK)`, `Verze`, `Dodavatel ID`
- Auto-vzniklo: `Použito v rekvizitách` (dual relation)

### Rekvizity — 8 nových views

| View | Typ | K čemu slouží |
|---|---|---|
| **Vše** | table | All-purpose tabulka se vším |
| **🟢 V provozu** | table | Co dnes hraje (Stav=V provozu), seřazeno podle last serviced |
| **🔨 Ve výrobě** | board | Kanban groupBy Stav výroby (kromě V provozu / Archiv / Návrh) |
| **💡 Backlog návrhů** | table | Nápady, co čekají (Stav=Návrh), seřazeno priorita |
| **🧭 Podle disciplíny** | board | Board groupBy Disciplíny — kde tečou kapacity |
| **🛡️ Bezpečnostní audit** | table | Filtr Kill switch=false NEBO Token=false |
| **📦 Archiv** | table | Co už nehraje |
| **📊 Podle stavu** | donut chart | Pie chart Stav výroby |

### Kanon na opice — předvyplněno
Na základě dokumentace v dceřinných stránkách:
- Stav výroby: **Testy** (live test BLE→LoRa→LED ještě nepotvrzen)
- Typ: **Scénická**
- Disciplíny: Elektronika, Programování, Hardware, Software, 3D print, CAD, Mechanika
- Komunikace: BLE, LoRa P2P
- Role v síti: **Bridge (TX→RX)** (má dva moduly — TX u telefonu, RX v rekvizitě)
- MCU: ESP32-C6L
- BLE jméno: `ESP32-Demo`
- Počet přijímačů: 2

## ⚠️ Co Tě čeká manuálně

1. **Smaž 3 staré views v Rekvizity DB**: „By Status", „All Projects", „Gantt" — odkazují na smazané property a budou broken. V UI: pravým tlačítkem na záložku view → Delete.

2. **Default template „New project"** — má teď taky staré schema, přejmenuj na „Nová rekvizita" nebo smaž.

3. **Vyplň zbývající property u Kanon na opice**: LED typ, LED počet, Napájení, Kill switch ✓, Token v příkazu ✓, MAC/DevID, Repo/firmware, BOM cena (až přidáš KiCad bloky relation a Cena u nich).

4. **Propojení s KiCad bloky**: pro automatický BOM cena rollup je třeba u Kanon na opice vybrat z relation `KiCad bloky` všechny bloky, které ve výrobku jsou (ESP32-C6L module, WS2812B, napájení, atd.) a u každého bloku doplnit `Cena (CZK)`.

## 🔄 Co teď zůstává otevřené z původního auditu

Ne tyhle změny — ale připomínka, že stále:
- 4 databáze jsou v koši (Sprinty, Týdenní plány, Cíle a milníky, Rozhodnutí)
- Disciplíny vs Disciplína nekonzistence v Tasks (Projects/Rekvizity teď používají „Disciplíny")
- Meetings DB se jmenuje „Meetings and New data source"
- Duplicitní views v Sprinty (až je obnovíš) a Tasks
- Brainstorm Session DB — generická Notion šablona, neřešeno
