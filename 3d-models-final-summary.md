# 3D modely Kanon na opice — finální stav

**Datum:** 18. 5. 2026

## ✅ Co je hotové

### 27 GLB modelů v `outputs/m5stack-models/`

**🎭 Assembly views (kompozice):**
- `KANON_Full_System.glb` — TX + RX + LED + antény (3.6 MB)
- `KANON_Assembly_TX.glb` — TX side u telefonu (1.8 MB)
- `KANON_Assembly_RX.glb` — RX side v rekvizitě (2.7 MB)

**⚡ M5Stack reálné moduly (z github.com/m5stack/M5_Hardware):**
- `Stamp_C6LoRa.glb` ⭐ — **ESP32-C6 + SX1262 LoRa** = Tvoje "C6L"
- `Stamp-S3.glb`, `StickC.glb`, `StickC-Plus.glb`
- `Unit_RGB.glb`, `Atom_Mate.glb`, `Atomic_Battery_Base.glb`
- `Atom_Mate_BuildingBlock.glb`

**🧱 Generic cases:** `Unit_Type_A/B/C.glb`, `Module_Type_A/B.glb`, `Atomic_Type_A.glb`

**🔋 Procedurální komponenty (s přesnými dimenzemi):**
- `AA_Battery_Cell.glb` (14.5 × 50.5mm)
- `AA_Battery_Holder_2x.glb` (60 × 33 × 16mm) — pro tužkové baterie
- `AA_Battery_Holder_4x.glb` (60 × 65 × 16mm)
- `Li_Ion_18650.glb` (18 × 65mm)
- `WS2812_Strip_8LED.glb` (100 × 10 × 3mm)
- `WS2812_Strip_16LED.glb` (200 × 10 × 3mm)
- `SMA_Antenna_WiFi_84mm.glb`
- `SMA_Antenna_LoRa_108mm.glb`

### Originály
- **STEP** soubory (4 MB Stamp_C6LoRa, +7 dalších) — pro Fusion 360 editaci
- **STL** soubory pro 3D tisk

### Viewer & docs
- **`pohroma-3d-viewer.html`** — dark+neon viewer s **27 preset tlačítky** rozdělenými do 4 sekcí (Assembly / Moduly / Komponenty / Cases)
- **`m5stack-models/MODELS_INDEX.md`** — kompletní seznam s velikostmi
- **`3d-viewer-in-notion.md`** — guide pro Sketchfab / GitHub Pages / lokální embed

### Notion update
- **Rekvizity hub** doplněna o sekci **"🎮 3D modely k Tvoji rekvizitě"** s:
  - List všech assembly views, modulů, komponent
  - 3-sloupcový návod (Sketchfab / GitHub Pages / drag-drop)
  - Bonus tip na pohroma-3d-viewer.html

## 🎯 Jak to dostat live do Notionu (Tvoje 5 minut)

### Nejrychlejší: Sketchfab
```
1. sketchfab.com → Free account
2. Upload "KANON_Full_System.glb" → Settings → CC-BY license
3. Po uploadu → Share → Embed → zkopíruj URL
4. V Notion Rekvizity hub: /embed + paste
5. Hotovo — interaktivní 3D viewer přímo na stránce
```

### Pro vlastní hosting: GitHub Pages
```
1. New GitHub repo "pohroma-3d-models" (public)
2. Upload: pohroma-3d-viewer.html + složka m5stack-models/
3. Settings → Pages → Source: main branch → Save
4. URL: https://USERNAME.github.io/pohroma-3d-models/pohroma-3d-viewer.html
5. V Notion: /embed + URL?model=m5stack-models/KANON_Full_System.glb
```

## 🚫 Co nepůjde automaticky

**Chrome MCP nemůže nahrát soubory přes Notion file picker** — Notion otevírá native OS dialog, který není dostupný přes browser automation. Drag-drop musíš provést ručně.

**Alternativa pro automatizaci**: použij `notion-create-pages` API s URL embedem (až bude Tvůj soubor na Sketchfab/GitHub).

## 📊 Co teď fyzicky máš

```
outputs/
├── m5stack-models/        ← 27 GLB + 8 STEP + 5 STL + MODELS_INDEX.md
├── pohroma-3d-viewer.html ← Updated s 27 preset tlačítky
├── 3d-viewer-in-notion.md
├── 3d-models-final-summary.md  ← TENTO soubor
├── pohroma-workspace-map.svg
├── rekvizity-lifecycle.svg
├── ble-lora-architecture.svg
├── sprint-cycle.svg
└── [další reporty z dnešní session]
```

## 🎁 Bonus pro budoucnost

**Až vyjde Unit C6L (U202) STEP:** Aktuálně M5Stack ještě nenahrál do `M5_Hardware` repo (produkt je novější). Sleduj [github.com/m5stack/M5_Hardware](https://github.com/m5stack/M5_Hardware) `Products/U202_*`. Stamp C6LoRa (core uvnitř Unit C6L) máš.

**Editace v Fusion 360:**
1. Insert STEP soubor (např. Stamp_C6LoRa.step)
2. Modifikuj
3. Export As Mesh → glTF
4. Nahraj `.glb` zpět

**WS2812B detailní model:** [Sketchfab CC-BY](https://sketchfab.com/3d-models/digital-5050-neopixel-led-strip-ws2812b-9ba0a9d52d144d89bff03b636e14d03b) (pro photorealistic, mé procedurální jsou jen placeholder s přesnou dimenzí)

---

Sources:
- [github.com/m5stack/M5_Hardware](https://github.com/m5stack/M5_Hardware) (MIT)
- [M5Stack C6L Unit shop page](https://shop.m5stack.com/products/m5stack-c6l-unit-for-meshtastic-sx1262-esp32-c6)
- [M5Stamp C6LoRa shop page](https://shop.m5stack.com/products/m5stamp-c6lora-module-esp32-c6-sx1262)
- Procedurální modely vytvořeny přes [trimesh](https://trimesh.org) Python library
