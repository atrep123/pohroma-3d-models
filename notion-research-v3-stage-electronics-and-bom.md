# Research v3 — Stage prop electronics & Component library at scale

**Datum:** 18. 5. 2026

Tahle session jde do hloubky tam, kde už něco máš — **Rekvizity DB** a **KiCad PCB bloky DB**. Místo nových DB rozšiřuju existující o property, které vyřeší konkrétní problémy ze stage prop industry a hardware procurement praxe.

## ✅ Co bylo implementováno

### A. Rekvizity DB — Show reliability rozšíření

**9 nových property:**

| Property | Typ | K čemu |
|---|---|---|
| `Watchdog timer ✓` | checkbox | ESP32 production must-have. Pokud task pověsí, WDT reset za N sekund |
| `OTA firmware ✓` | checkbox | A/B partitioning + auto-rollback. Update bez fyzického přístupu |
| `Brownout fix ✓` | checkbox | 470µF cap na 3.3V/GND. Default brownout threshold 2.43V — Wi-Fi transmit burst sníží napětí → random reset uprostřed show |
| `Scene presety na propu ✓` | checkbox | **KRITICKÉ pro stage**: BLE má unbounded worst-case latency. Místo posílání RGB hodnot pošli jen `SCENE_ALERT` — prop má presety lokálně. Když BLE seká, scéna dohraje stabilně |
| `Thermal management` | select | Pasivní heatsink / Aktivní fan / Pasivní+cutout / Žádný / N/A |
| `Mounting safety` | multi | Safety cable / Locking mechanism / Rigging hardware / Volně stojící / Žádné |
| `Pre-show checklist` | rich text | Co kontrolovat před každou show (text) |
| `Maintenance interval (h)` | number | Po kolika provozních h kontrola |
| `Známé failure modes` | rich text | „Když odpojí baterie, LED zhasnou ihned místo dohoření..." |

**1 nový view:** `🚨 Show reliability audit` — vidí rekvizity, kde chybí Watchdog OR OTA OR Brownout fix OR Kill switch. Cíl: před nasazením do show by tabulka měla být prázdná.

### B. KiCad bloky DB — Component library at scale

**8 nových property:**

| Property | Typ | K čemu |
|---|---|---|
| `Lifecycle stav` | select | **Active / NRND / EOL / Obsolete / Sample only / Neověřeno** (Octopart pattern) |
| `Alternativní MPN` | text | Validovaná náhrada pro případ EOL |
| `Last availability check` | date | Kdy ses naposled díval. Po 90 dnech zkontroluj |
| `Octopart alert ✓` | checkbox | Máš nastavený alert na low stock? |
| `LCSC / Mouser stock` | text | Aktuální stav skladu (manuální update z alert) |
| `Datasheet URL` | URL | Odděleně od `Zdroj` (může být webový tutoriál) |
| `3D model URL` | URL | Pro Fusion 360 / KiCad import |
| `KiCad lib path` | text | Cesta v lokální KiCad library (jako SparkFun's SPARKFUN_KICAD_LIBRARY env var) |

**3 nové views:**
- `⚠️ Riziko obsolescence` — komponenty s NRND/EOL/Obsolete stavem. Cíl: replace before they break BOM
- `🛒 Active components` — bezpečné komponenty, s cenou, MPN a kde se používají
- `📊 Lifecycle breakdown` — donut chart distribuce stavů

## 🔬 Co konkrétně research přinesl

### Stage prop electronics — 5 lessons

#### 1. BLE má unbounded latency v rušném RF prostředí
Bluetooth Low Energy má AFH (Adaptive Frequency Hopping) a *eventually* doručí, ale **worst-case delay není ohraničený** — výzkum z International Conference on Embedded Wireless Systems and Networks 2019/2020 (Spoerk et al.) ukazuje, že v "noisy RF environments" jako jsou divadla s desítkami WiFi APs to nezaručuje predikovatelný timing. Pro show cues je to riziko.

**Aplikace:** Property `Scene presety na propu ✓` — místo `SET_RGB 255,0,0` pošli `SCENE_ALERT`. Prop má presety lokálně, BLE jen signalizuje. Když BLE 5 sekund neodpoví, prop dokončí předchozí scenu bezpečně.

#### 2. ESP32 brownout je častý production fail
Default brownout threshold = **2.43V**. Wi-Fi/BLE transmit burst dokáže krátkodobě stáhnout napájení pod práh → device se resetuje uprostřed show. Fix je triviální: **470µF kapacita přímo na 3.3V/GND pinech ESP32 modulu**.

**Aplikace:** Property `Brownout fix ✓` — povinný check před nasazením.

#### 3. Watchdog timer = recovery z pověšeného firmwaru
ESP32 Task WDT — každý FreeRTOS task se musí registrovat a periodicky volat `esp_task_wdt_reset()`. Pokud task pověsí (např. deadlock na I2C senzoru), WDT reset za N sekund. **Bez WDT prop tichne uprostřed show a nikdo neví proč.**

**Aplikace:** Property `Watchdog timer ✓`.

#### 4. OTA aktualizace s A/B rollback
ESP-IDF nativně podporuje A/B partitioning — dva app sloty, jeden běží, druhý dostane update. Pokud nový firmware nepass self-test (`esp_ota_mark_app_valid_cancel_rollback()`), bootloader rollback na předchozí verzi.

**Pro Tebe konkrétně:** Když máš rekvizity na druhém konci republiky a chceš opravit bug, OTA Ti ušetří cestu. **Bez OTA musíš na místo s USB kabelem.**

**Aplikace:** Property `OTA firmware ✓`.

#### 5. LoRa P2P / mesh pro multi-receiver props
Heltec WiFi LoRa 32 V3/V4 (ESP32S3 + SX1262) — Meshtastic kompatibilní, mesh capability gateway-free. Pro **multi-prop synchronizaci** (stejný efekt na 3 props současně, ~20m dosah uvnitř budovy) lepší než BLE-only. Pattern: hop-by-hop ACK + listen-before-talk + duplicate suppression.

**Aplikace:** Komunikace property už máš (BLE / LoRa P2P), Role v síti property odlišuje Master/Bridge/Slave.

### Component library / BOM management — 4 lessons

#### 1. Octopart pattern: track lifecycle, ne jen stock
[Octopart's BOM Tool](https://octopart.com/pulse/p/bom-management-software) má 95M+ parts a flaguje **EOL, NRND, Not Recommended for New Designs**. Mainline doporučení: **chytni obsolescence problémy v design fázi, ne v layoutu.** Když poletíš s prop do produkce a chybí MPN, redesign je drahý.

**Aplikace:** `Lifecycle stav` property, `Alternativní MPN`, `Octopart alert ✓`.

#### 2. SparkFun KiCad library — decision tree
[SparkFun's KiCad library](https://github.com/sparkfun/SparkFun-KiCad-Libraries) má jasná pravidla:
1. Preferuj stock KiCad symbol → 2. edit pokud potřeba → 3. od nuly jen když nutné
2. Heavy preference pro **vlastní footprinty** (vlastní = ověřené, vlastní = data o reálné toleranci)
3. Env var `SPARKFUN_KICAD_LIBRARY` ukazuje na adresář

**Aplikace:** Property `KiCad lib path` pro Tvoji lokální cestu.

#### 3. Adafruit pattern: každý komponent = page + GitHub repo
Adafruit nepoužívá database — má **Learning System** (návody) a **GitHub repos** (schémata, footprinty, firmware). Tvoje DB je v tomhle silnější — máš filtry, vazby na rekvizity, BOM rollup. Co bys mohl ještě:
- Sub-page u každého bloku s "Jak použít" obsahem
- Odkaz na vlastní GitHub repo (`Repo / firmware` URL property — máš v Rekvizity, mohl bys přidat i sem)

#### 4. Naming conventions a versioning
Industry standard: **SemVer pro component library** (MAJOR.MINOR.PATCH). Slash-separated naming (`Sensor/BME280`). Detailní change log. Tvoje DB to umožňuje díky property `Verze` (přidáno) — používej jako `v1.2.0`.

## 🎯 Konkrétní akce pro Kanon na opice

Otevři [Kanon na opice](https://www.notion.so/3636eaead418813bbbdcd1665b5ac275) a vyplň nové property:
- **Watchdog timer ✓** — pokud firmware nemá WDT, **toto je první feature, kterou implementuj před prvním nasazením**
- **OTA firmware ✓** — pokud nemáš A/B partitioning, máš teď 6 měsíců na implementaci než to bude bolet
- **Brownout fix ✓** — 470µF cap, 5 minut práce, **udělej hned**
- **Scene presety na propu ✓** — máš v dokumentaci uvedeno, že efekty budou `SCENE_CALM`, `SCENE_ALERT` atd. Pokud jsou v firmwaru jako lokální presety → ✓. Pokud telefon posílá per-frame data → ❌ a předělej
- **Thermal management** — pravděpodobně Žádný (uzavřená rekvizita s LED v boxu může přehřát)
- **Mounting safety** — pokud kanon visí na něčem → safety cable povinné
- **Pre-show checklist** — napiš si to teď: 1) baterie > 80% 2) BLE odpojeno-připojeno → spojí? 3) všechny scény projít 4) kill switch funkční 5) RSSI > -85 dBm
- **Known failure modes** — z dokumentace už máš: „Příchod ztráty spojení → efekt dobehne do bezpečného stavu nebo zhasne" → to je dobrý pattern, zapiš sem

## 🎯 Konkrétní akce pro KiCad PCB bloky

1. **Iterate přes všechny existující bloky** a vyplň `Lifecycle stav`. **Toto je nejdůležitější single field v DB.**
2. **U bloků s Riziko=Vysoké** ihned hledej alternativy → property `Alternativní MPN`
3. **Pro každý blok najdi LCSC MPN** → `Dodavatel ID`
4. **Pro Active bloky** v Octopartu nastav alert → `Octopart alert ✓`
5. **Po 90 dnech** projít všechny řádky s `Last availability check` starší než 90 dní

## Sources

### Stage prop electronics
- [Improving Timeliness of BLE in Noisy RF Environments (Spoerk 2019)](https://www.carloalbertoboano.com/documents/spoerk19timeliness.pdf)
- [BLE in Dynamic RF Environments (Spoerk 2020)](https://www.carloalbertoboano.com/documents/spoerk20tiot.pdf)
- [BLE in Noisy RF Environments (BeaconZone)](https://www.beaconzone.co.uk/blog/bluetooth-low-energy-in-noisy-rf-environments/)
- [ESP32 for Production: What Changes at 10000 Units (Hubble)](https://hubble.com/community/guides/esp32-for-production-what-changes-at-10000-units/)
- [ESP32 Watchdog Timer: Prevent System Freeze in Production](https://zbotic.in/esp32-watchdog-timer-prevent-system-freeze-in-production/)
- [ESP32 Firmware Rollback After Failed OTA](https://makergearlab.com/developing-a-firmware-rollback-mechanism-for-esp32-devices-after-failed-ota-updates/)
- [ESP32 OTA Updates (ESP-IDF docs)](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/ota.html)
- [ESP32 Troubleshooting: Boot Loop, Brownout (Zbotic)](https://zbotic.in/esp32-troubleshooting-boot-loop-brownout-and-flash-fix/)
- [Gateway-Free LoRa Mesh on ESP32 (Sensors 2025)](https://ui.adsabs.harvard.edu/abs/2025Senso..25.6036A/abstract)
- [Heltec WiFi LoRa 32 V3](https://heltec.org/project/wifi-lora-32-v3/)
- [LED Stage Light Maintenance & Troubleshooting](https://www.litelees.com/knowledge/stage-lighting-maintenance-and-troubleshooting-extending-the-lifespan-of-equipment/)
- [Lighting Inspection Checklist for Stage LED](https://nfllaser.com/blogs/all-articles/lighting-inspection-checklist-for-stage-light)
- [A fail-safe approach to LEDs (EDN)](https://www.edn.com/a-fail-safe-approach-to-leds/)

### Component library / BOM management
- [Octopart BOM Tool: Best Practices](https://octopart.com/pulse/p/bom-tool-best-practices-new-users)
- [Octopart Agile BOM Management](https://octopart.com/pulse/p/agile-bom-management)
- [Engineer's Guide to Future-Proofing Against Obsolescence (Octopart)](https://octopart.com/es/pulse/p/future-proofing-your-design-against-component-obsolescence)
- [Octopart BOM Scrubbing](https://octopart.com/pulse/p/how-clean-your-bom-octopart)
- [From BOM to Box: Hardware Product Lifecycle 2026](https://promwad.com/news/bom-to-box-lifecycle-hardware-products)
- [SparkFun KiCad Libraries GitHub](https://github.com/sparkfun/SparkFun-KiCad-Libraries)
- [Best KiCad Component Libraries: SnapEDA, DigiKey, Mouser (PCBSync)](https://pcbsync.com/best-kicad-component-libraries/)
- [KiCad Third Party Libraries](https://www.kicad.org/libraries/third_party/)
- [Adafruit GitHub](https://github.com/adafruit)
- [Component Versioning Best Practices (Microsoft)](https://microsoft.github.io/code-with-engineering-playbook/source-control/component-versioning/)
- [Ultimate Guide to Component Libraries (numberanalytics)](https://www.numberanalytics.com/blog/ultimate-guide-to-component-libraries)
- [Semantic Versioning 2.0.0](https://semver.org/)
