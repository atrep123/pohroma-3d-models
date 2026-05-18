# Pohroma session — closing summary

**Datum:** 18. 5. 2026

## ✅ Co se reálně stalo v této finální iteraci

### 1. Vyplnění Kanon na opice rekvizity
Property v Rekvizity DB:
- **Scene presety na propu ✓ = YES** — potvrzeno z dokumentace (SCENE_CALM, SCENE_PULSE, SCENE_RAINBOW, SCENE_ALERT jsou lokálně na propu)
- **Pre-show checklist** = 8-bodový ritual (baterie, BLE connect, PING, scene cycle, STRIP_WHITE/OFF, STATUS RSSI, warmup test, kill switch)
- **Známé failure modes** = popis ošetřených problémů (duplicate seq, ACK retry timeout) + otevřené rizik (BLE outage, brownout, no WDT, no kill switch, no OTA)
- **Klient / Produkce** = "Interni demo — Pohroma R&D"
- **Repo / firmware** = placeholder "(doplnit GitHub URL)"

### 2. Tři Lessons Learned záznamy z Kanon na opice docs
Všechny **propojené s Kanon na opice rekvizitou**:

| Lekce | Kategorie | Stav | Dopad |
|---|---|---|---|
| 🟢 seq + CRC + ACK pattern eliminoval duplikace efektů | Co fungovalo | Aplikováno | Vysoký |
| 🔴 Bez fyzického kill switch nelze prop vypnout při BLE selhání | Risk / safety | **Open insight** | **Kritický** |
| 🟡 Komunikace s remote propy musí být event-based, ne state-streaming | Co měníme příště | Aplikováno | Vysoký |

Každá lekce má detailní obsah (kontext, řešení, akce, trade-offs).

### 3. Engineering rituály page rozšířena
- **Hardware Best Practices (SOP)** — 4 oddíly (Komunikace, Firmware, Hardware reliability, Bezpečnost) s konkrétními pravidly odvozenými z lessons
- **Definition of Ready (prop deployment)** — 7 povinných ✓ checklist před show + 4 doporučené
- **Equipment provoz** odkaz na Equipment Log hub

## 📊 Stav Tvého workspace teď

**Rekvizity DB**: Kanon na opice má vyplněnou většinu show reliability property. View **🚨 Show reliability audit** Ti ukazuje, kde chybí flagy (Watchdog, OTA, Brownout, Kill switch, Token = 5 missing). Cíl: před nasazením prop projít listu a doplnit.

**Lessons Learned DB**: 3 první záznamy živé. Pattern pro budoucí: po každé show / sprintu / failed test → 1-2 lekce. Po měsíci máš vlastní knowledge base, co funguje.

**Engineering rituály**: Hub pro pravidla. Když přijde nová prop, postup začíná tady → Hardware Best Practices SOP → Rekvizity DB.

## 🎯 Konkrétní Tvoje akce (15 minut)

### Nejvyšší priorita — kritický blocker
1. **Přidat fyzický kill switch na Kanon na opice** — Risk/safety lesson "Kritický" dopad. Bez toho prop NESMÍ na first show.

### High value — quick wins
2. **Vyplnit `Repo / firmware` URL** u Kanon na opice (Tvůj GitHub repo)
3. **Implementovat Watchdog timer** v firmware (Task WDT v ESP-IDF — 30 min práce)
4. **Brownout fix**: 470 µF cap na 3.3V/GND ESP32 (5 min hardware práce)
5. **Po dokončení každé z 2-4** → set checkbox ✓ v Rekvizity DB

### Medium term
6. **OTA firmware setup** — A/B partitioning + rollback (1-2 dny práce, ale platí navždy)
7. **Token v příkazu** — sdílený klíč v BLE packet headers (1 hodina)
8. **Vyzkoušet 3D viewer** — drag `KANON_Full_System.glb` na sketchfab.com → embed do Rekvizity hub

## 📚 Co jsi dnes získal v Pohroma workspace

**11 databází** (Tasks, Projects, Rekvizity, Meetings, Sprinty, Cíle a milníky, Týdenní plány, Rozhodnutí, Lessons Learned, Equipment Log, Cenotvorba) + **6 knihoven**

**4 hub pages** (Rekvizity, Lessons Learned, Equipment Log, + Engineering rituály rozšířena)

**4 SVG hero diagramy** (workspace map, prop lifecycle, BLE/LoRa arch, sprint cycle)

**27 GLB 3D modelů** (3 assembly views + 11 M5Stack moduly + 8 procedurální komponenty + 6 generic cases)

**8 mermaid map** napříč Domov a hub pages

**14 produktů v Cenotvorba** s auto-margin formule

**3 Lessons Learned** s propojením na rekvizitu

**Hardware Best Practices SOP** + **Definition of Ready** v Engineering rituály

**~20 reportů** v outputs/ s research, návody, identitou, summary

Workspace je teď v provozním stavu, kde:
- Tasks plynou Sprint → Done s Equipment Log + Lessons Learned reflexí
- Rekvizity mají production lifecycle + show reliability audit
- KiCad bloky mají BOM management s lifecycle stavem komponent
- Cenotvorba ukazuje reálné marže (3 produkty pod náklady identifikovány)
- Vše propojeno přes relations, audit views, charts

**Co ti za to dají chybět:** Notion AI subscription (pro AI Autofill + Custom Agents), Make.com setup (pro Shopify→Tasks automatizaci), Sketchfab account (pro 3D embed). Ne core funkce — quality of life add-ons.

---

[← Zpět na Domov v Notion](https://www.notion.so/3606eaead41881db9f63c04adc24921d)
