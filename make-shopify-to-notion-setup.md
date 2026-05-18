# Make.com Shopify → Notion Tasks — step-by-step setup

**Cíl:** Když přijde nová objednávka v Shopify (Zázraky na přání), vytvoří se automaticky **Task v Notionu** s mapováním na Disciplíny a Sprint.

**Časová investice:** ~30 min v Make UI + 5 min na test.

**Cena:** Make.com Free plan zvládne 1000 operations / měsíc → cca 100 objednávek/měsíc gratis. Core plan €9/m za 10 000 ops.

---

## 📋 Co budeš potřebovat

1. **Make.com účet** — registrace na [make.com](https://www.make.com). Free plan stačí pro start.
2. **Shopify admin přístup** — Tvůj obchod `zazraky-na-prani.myshopify.com`
3. **Notion integration token** — vytvoříš v `notion.so/profile/integrations`. Tu integraci pak musíš pozvat do Tasks DB.

---

## 🛠️ Krok za krokem

### KROK 1: Vytvořit Notion integraci (5 min)

1. Jdi na <https://www.notion.so/profile/integrations>
2. Klikni **New integration**
3. Pojmenuj `Make Shopify Sync`
4. Workspace: `Filip Jelen's Space`
5. **Capabilities**: zaškrtni `Read content`, `Insert content`, `Update content` (No user info)
6. Klikni **Save**
7. Zkopíruj **Internal Integration Secret** (token začíná `secret_...` nebo `ntn_...`) — budeš ho potřebovat
8. Jdi do **Tasks DB** v Notionu, klikni `···` vpravo nahoře → **Connections** → **Connect to** → vyber `Make Shopify Sync`

### KROK 2: Vytvořit Make scenario (15 min)

1. V Make.com klikni **+ Create a new scenario**
2. **Module 1 — Trigger**: klikni `+` → vyhledej **Shopify** → vyber **Watch Orders**
   - Connection: připoj svůj Shopify obchod (`zazraky-na-prani.myshopify.com`)
   - Watch orders: **From now on**
   - Order status: `Any`
   - Limit: 10 (kolik ops za jedno spuštění)
3. **Klikni "OK"**. Module je nastavený.

4. Klikni **+** napravo od Shopify modulu → vyhledej **Notion** → vyber **Create a Database Item**
   - Connection: vyber **Add** → **API token** → vlož `secret_xxx` z kroku 1
   - Database ID: vlož ID Tasks DB = `69d6eaead41883f0a151819618049e9b`
   - Klikni **OK** → načte se schema Tasks DB

5. **Vyplň fields v Notion modulu** podle tabulky níže

### KROK 3: Mapping Shopify objednávky → Tasks property

| Notion property | Mapping z Shopify | Příklad výsledku |
|---|---|---|
| **Tasks** (title) | `[Shopify #{{order.order_number}}] {{order.line_items[].name}} — {{order.customer.first_name}} {{order.customer.last_name}}` | `[Shopify #1042] Workshop základní — Jan Novák` |
| **Typ** | hardcoded: `Feature` | Feature |
| **Status** | hardcoded: `Not started` | Not started |
| **Priorita** | hardcoded: `P1 — Vysoká` | P1 |
| **Due** | `{{order.created_at}}` + 7 dní | 25.5.2026 |
| **Disciplíny** | **viz Mapping table** níže | `["3D print", "Kompletace"]` |
| **Repo / Link** | `https://zazraky-na-prani.myshopify.com/admin/orders/{{order.id}}` | URL na admin Shopify |
| **Assignee** | hardcoded: Tvoje user ID (najdi v Notion) | Filip |

### KROK 4: Mapping product → Disciplíny

V Make před modulem Notion přidej **Router** nebo **Switch / Iterator** modul s logikou:

```
Pokud product.tags obsahuje "workshop" nebo product.title obsahuje "Workshop"
  → Disciplíny: ["Vizualizace", "Kompletace"]
  
Pokud product.tags obsahuje "3d-tisk" nebo product.title obsahuje "3D tisk"
  → Disciplíny: ["3D print", "CAD"]

Pokud product.tags obsahuje "laser"
  → Disciplíny: ["Laser", "CAD"]

Pokud product.tags obsahuje "cnc"
  → Disciplíny: ["CNC", "CAD"]

Pokud product.tags obsahuje "led" nebo product.title obsahuje "LED objekt"
  → Disciplíny: ["Elektronika", "3D print", "Programování", "Kompletace"]

Pokud product.tags obsahuje "cosplay" nebo product.title obsahuje "Cosplay"
  → Disciplíny: ["Patina", "Design", "Kompletace"]

Pokud product.tags obsahuje "design" nebo product.title obsahuje "Profi design"
  → Disciplíny: ["Design", "Vizualizace"]

Pokud product.tags obsahuje "programovani" nebo product.title obsahuje "Programování"
  → Disciplíny: ["Programování", "Software"]

Pokud product.tags obsahuje "kopyto" nebo product.title obsahuje "Kopyto"
  → Disciplíny: ["Odlévání", "CAD", "3D print"]

Pokud product.tags obsahuje "steam-skola" nebo product.title obsahuje "STEAM"
  → Disciplíny: ["Vizualizace", "Kompletace"]

Pokud product.tags obsahuje "post-processing"
  → Disciplíny: ["Patina", "Kompletace"]

Pokud product.tags obsahuje "prototyp-sprint"
  → Disciplíny: ["Design", "CAD", "Vizualizace", "Kompletace"]

Default (nic z výše)
  → Disciplíny: [] (necháš prázdné, vyplníš ručně)
```

**Tip:** Místo Router můžeš použít **Tools → Switch** modul s product.tags jako klíčem — jednodušší pro paralelní mapování.

**Lepší alternativa (budoucnost):** Až budeš mít Notion AI subscription, nech Disciplíny prázdné a AI Autofill je doplní z názvu tasku (prompt už máš nakonfigurovaný).

### KROK 5: Test

1. V Make klikni **Run once** (oranžové tlačítko vlevo dole)
2. Jdi do Shopify Admin → vytvoř testovací objednávku
3. V Make uvidíš každý modul vykonaný, červené = error, zelené = OK
4. Otevři Tasks DB v Notionu → měl by tam být nový task s `[Shopify #X]` v názvu

### KROK 6: Aktivace

1. V scenari klikni **Schedule** vlevo dole
2. **Run scenario**: `On demand` → změň na `At regular intervals`
3. **Every**: `15 minutes` (free plan) nebo `5 minutes` (placený)
4. Klikni **Save** a zelený toggle vlevo nahoře = **ON**

Hotovo. Každých 15 min Make zkontroluje nové Shopify objednávky a založí Tasks.

---

## ⚠️ Edge cases a kterých si všimnout

1. **Velké objednávky s více položkami** — Shopify order může mít více `line_items`. Aktuální setup vytvoří **jeden Task per order**. Pokud chceš jeden Task per produkt, použij v Make **Iterator** přes `order.line_items`.

2. **Cancellace / refund** — pokud zákazník zruší, Task zůstane. Doporučení: přidej **Module 3 = Watch Order Cancellations** který updatuje Status existujícího Tasku na `Archived`.

3. **Duplikace** — pokud Make scenario padne uprostřed, můžeš mít duplicate Tasks. Řešení: do názvu tasku zařad `userDefined:ID` nebo unique ID property, na který v Make ověříš `Search Database Items` před `Create`.

4. **Rate limits** — Notion API má limit 3 ops/sec. Make to umí throttlovat automaticky.

---

## 🔄 Pozdější enhancement (nice to have)

### A. Notification do Slack/Discord
Přidej třetí modul **Slack — Create a Message** s payloadem:
```
🛍️ Nová objednávka v Pohrom:
{{Tasks.title}}
Disciplíny: {{Disciplíny}}
Otevřít task: {{Tasks.url}}
```

### B. Automatic Sprint assignment
Před `Create Notion Item` přidej modul **Notion — Search Database Items** v Sprinty DB s filtrem `Status = "Aktivní"`. Vrátí current sprint ID. Použij ho jako hodnotu pro property `Sprint` v Tasks.

### C. Customer-Notion relation
Pokud založíš `Zákazníci` DB v Notionu, můžeš objednávky linkovat na zákazníky — opakovaný zákazník vidí všechny své objednávky pod svým profilem.

### D. Migration na Notion Workers (od srpna 2026)
Notion 3.5 přinese nativní **Workers** s webhook triggery. Až bude GA, můžeš zrušit Make a mít přímou Shopify → Notion bez prostředníka. Stejná logika, ale bez měsíčního poplatku za Make.

---

## 📊 Náklady & ROI

| Položka | Cena |
|---|---|
| Make Free plan | 0 Kč/měsíc (1000 ops) |
| Make Core plan | ~270 Kč/měsíc (10000 ops) — pokud překročíš |
| Tvoje time setup | ~30 min |
| Tvoje time per objednávka **dnes** (manuální zápis Tasku) | ~3 min |
| Tvoje time per objednávka **po automatizaci** | 0 min |

**Break-even:** Při 10+ objednávkách/měsíc se Make Free zaplatí sám okamžitě (úspora času).

---

## Sources
- [Make.com Shopify integration](https://www.make.com/en/integrations/shopify)
- [Make.com Notion integration](https://www.make.com/en/integrations/notion)
- [Notion API quickstart](https://developers.notion.com/docs/getting-started)
- [Shopify webhook reference](https://shopify.dev/docs/api/admin-rest/2024-01/resources/webhook)
