# 3D viewer v Notionu — 3 cesty od nejjednodušší

**Datum:** 18. 5. 2026

**Use case pro Tebe:** Vystavit Kanon na opice, KiCad PCB renders, Fusion 360 modely rekvizit přímo v Notion stránce. Klient/divák může otáčet, zoomovat, vidět detaily.

---

## 🎯 Porovnání možností

| Možnost | Setup čas | Cena | Best for | Formáty |
|---|---|---|---|---|
| **Sketchfab** | 5 min | Free (50 modelů, 100 MB každý) | Hotové prezentační modely | STL, GLB, FBX, OBJ, …40+ |
| **Spline** | 15 min | Free pro 1 user | Interaktivní animace, scény s prop+okolím | Vlastní scény |
| **GitHub + model-viewer** | 30 min | Free | Vlastní hosting, max kontrola | GLB/GLTF |

---

## 1️⃣ Sketchfab (NEJJEDNODUŠŠÍ — doporučuji začít tady)

### Postup
1. **Účet:** Registrace zdarma na [sketchfab.com](https://sketchfab.com)
2. **Export z Fusion 360:** File → Export → vyber `.glb` (preferované) nebo `.stl`
3. **Upload:** Klik "Upload" v Sketchfab → drag soubor → Vyber Title, Tags, Category
4. **Sdílej:** Po uploadu klik na model → Embed → zkopíruj URL (např. `https://sketchfab.com/models/abc123`)
5. **Notion:** V Notion stránce napiš `/embed` → vlož URL → Enter

**Hotovo!** Interaktivní 3D viewer přímo v Notion stránce. Diváci mohou rotovat, zoomovat, fullscreen.

### Tipy
- **VR mode**: Sketchfab umí VR — diváci s headset mohou prop projít
- **AR mode**: Na mobilu může divák umístit Kanon na opice do své reálné místnosti přes AR
- **Anotace**: V Sketchfab můžeš přidat clickable hotspots — např. "tady je ESP32-C6L", "tady je LED strip"
- **Backgrounds**: Můžeš nastavit dark + studio lighting přesně podle Pohroma estetiky

### Limit free planu
- 50 modelů celkem
- 100 MB per model (pro většinu rekvizit dostatečné)
- Po 50 musíš platit $15/měsíc nebo smazat staré

---

## 2️⃣ Spline (pro interaktivní scény)

### Kdy zvolit
Když chceš víc než jen rotovat — třeba **simulovat scénu** kde diváci klikají na různé části Kanona a rozsvítí se LED v různých efektech. Spline je 3D editor pro web.

### Postup
1. **Účet:** [spline.design](https://spline.design) → free
2. **Import:** Drag GLB do Spline editoru
3. **Animace** (volitelné): Přidej click events, hover states, kamerové úhly
4. **Public link:** Share → Get URL
5. **Notion:** `/embed` → vlož URL

### Bonusy
- Můžeš mít několik kamerových úhlů (top, front, side)
- Interaktivní hotspots: klik na LED → animuje se efekt SCENE_ALERT
- Volitelně export to React component (pokud budeš dělat web)

### Limit free
- 2 design files, 1GB cloud storage

---

## 3️⃣ Self-hosted (max kontrola, pro pokročilé)

### Kdy zvolit
- Máš víc modelů než Sketchfab dovolí
- Nechceš závislost na třetí straně
- Chceš custom branding (Pohroma černo-neon)
- Chceš embed model-viewer i v Notion i na své webové stránce

### Postup
1. **Export** GLB z Fusion 360
2. **Upload na GitHub** repo (jako `assets/kanon-na-opice-v1.glb`). Free, max 100 MB / soubor.
3. **Použij viewer HTML** ze souboru `pohroma-3d-viewer.html` (níže — vytvořil jsem ho)
4. **Host viewer** na GitHub Pages (free): zapni v Settings repa → Pages → Source = main → Save
5. **Notion embed**: `/embed` v Notionu → vlož URL na GitHub Pages

**Příklad URL:** `https://atrep-filip1.github.io/pohroma-3d-viewer/?model=kanon-na-opice-v1.glb`

---

## 🎁 Doporučení pro Tebe

**Start tady:** Sketchfab. 5 minut, hotovo. Když exportneš první GLB z Fusion 360 a uploadneš, máš živý 3D viewer na Rekvizity hub během odpolední kafe.

**Až bude potřeba:** Při 5+ rekvizitách přejdi na self-hosted (option 3) — kontrola a unifikovaný look pro všechny.

**Spline jen když:** Děláš marketingové story-driven prezentace (např. "Kanon na opice ve scéně"), jinak overkill.

---

## 🛠️ Bonus: Vystavit i KiCad PCB design ve 3D

Tvůj KiCad má 3D viewer pro PCB. Můžeš ho exportovat jako `.wrl` nebo `.glb`:

1. **V KiCad:** File → Export → STEP → vyber output `.step`
2. **Konvertuj** STEP na GLB přes [aspose.app/3d-converter](https://products.aspose.app/3d/conversion/step-to-glb) (free, web-based)
3. **Upload** GLB na Sketchfab nebo svůj host
4. **Embed** v Notion Rekvizity nebo KiCad bloky DB stránce

**Výsledek:** Klient vidí přesný PCB s LED, ESP32, konektory v 3D.

---

## Sources

- [Sketchfab — Notion embed guide](https://help.sketchfab.com/hc/en-us/articles/203509907-Embedding-your-3D-models)
- [Spline — Notion integration](https://docs.spline.design/doc/integrating-with-notion/docKOSjaNi0y)
- [Speckle — Embed 3D in Notion](https://speckle.systems/tutorials/how-to-embed-3d-models-in-notion/)
- [Google model-viewer docs](https://modelviewer.dev/)
- [Sketchfab Notion tag (příklady)](https://sketchfab.com/tags/notion)
