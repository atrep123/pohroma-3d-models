# Pohroma — Visual identity & design system

**Datum:** 18. 5. 2026

## 🎨 Vizuální identita Pohromy

### Hlavní koncept
**Maker workshop × neon electronics × scénické rekvizity** — tmavá pracovní estetika s neon LED akcenty, jako Tvůj reálný workshop (3D tiskárny svítí cyanově, ESP32 modré LED, WS2812 RGB efekty). Žádný corporate clean look — surová, autentická, technická.

### Color palette

| Role | Hex | Tailwind | Použití |
|---|---|---|---|
| **Background tmavý** | `#0a0c14` | slate-950 | Cover images, hero backgrounds |
| **Background střední** | `#1a1d2e` | slate-900 | Section divider backgrounds |
| **Background světlejší** | `#1e293b` | slate-800 | Callout boxes |
| **🔷 Cyan (primary)** | `#00d9ff` | cyan-400 | Headers, primární akcenty, Plánování, "tech" sekce |
| **🟢 Green (success)** | `#3df58a` | green-400 | Tasks, "Hotovo", success states |
| **🟣 Pink/Magenta** | `#ff3d7f` / `#ec4899` | pink-500 | Rekvizity, LED related, scénická tematika |
| **🟡 Yellow** | `#fbbf24` / `#ffcc33` | yellow-400 | Učení, Lessons Learned, varování |
| **🟠 Orange** | `#ff8c42` / `#fb923c` | orange-500 | Equipment, Workshop, výroba |
| **🟪 Purple** | `#b366ff` / `#a78bfa` | purple-400 | Strategie, Rozhodnutí, dlouhodobé |
| **🔴 Red (alert)** | `#ef4444` | red-500 | Kill switch, alerts, "Selhalo" |

### Typografie
- **Hero / nadpisy:** `JetBrains Mono`, `Fira Code` (monospace = tech feel)
- **Body:** Inter / system default (Notion default je v pohodě)
- **Accent / code:** `Fira Code` s ligatures

### Filozofie použití
- **Neon highlights na tmavém pozadí** = main vibe
- **Glow effects** přes SVG filtery — věci "září" jako reálné LED
- **Grid pattern** v pozadí (subtle, 4% opacity) = workshop blueprint vzhled
- **Monospace text** = developer/maker aesthetic, ne marketingový clean

---

## 📦 Co bylo vygenerováno (4 hero diagramy)

V outputs folderu máš:

### 1. `pohroma-workspace-map.svg`
Master mapa 6 zón workspace: Strategie / Plánování / Výroba / Znalost / Business / Provoz s centrálním "Tasks" jádrem. Neon barvy podle palety. **Použij jako cover image Domov page.**

### 2. `rekvizity-lifecycle.svg`
8-stage lifecycle rekvizity (Návrh → Archiv) s fail-loop a maintenance-loop. Růžovo-tématická. **Použij na Rekvizity hub page.**

### 3. `ble-lora-architecture.svg`
Architektura Kanon na opice: Phone → BLE → ESP32 TX → LoRa → ESP32 RX → WS2812 LED, s kill switch a klíčovým principem (lokální scene presety). **Použij na Kanon na opice page nebo Rekvizity hub.**

### 4. `sprint-cycle.svg`
2-týdenní sprint cycle s Planning / Standup / Mid-check / Review-Retro a Inputs/Outputs callouty. **Použij na Sprinty page.**

---

## 🎁 Jak to nahrát do Notion

### Metoda A — Drag-drop (jednoduchá, 2 minuty)
1. Otevři Notion stránku (např. Domov)
2. Otevři Finder / Explorer na `C:\Users\atrep\AppData\Roaming\Claude\local-agent-mode-sessions\...\outputs\`
3. Najdi `pohroma-workspace-map.svg`
4. **Pro cover image:** Klikni v Notionu na "Change cover" → "Upload" → drag soubor
5. **Pro inline obrázek:** Drag SVG přímo na pozici v page

### Metoda B — Konvertovat na PNG pro lepší rendering
Notion nativně SVG zobrazí, ale občas se nerendruje hezky inline. Pro jistotu konvertuj na PNG:

**Online konvertor (zdarma):** [cloudconvert.com/svg-to-png](https://cloudconvert.com/svg-to-png) — drag SVG, vyber output 2000×1200 (2× resolution = ostré na retina), download PNG.

**Lokálně přes ImageMagick** (pokud máš nainstalovaný):
```
magick pohroma-workspace-map.svg -resize 2400x1600 -background "#0a0c14" -flatten pohroma-workspace-map.png
```

### Metoda C — Inline embed přes URL (pokročilé)
1. Upload SVG na Imgur / GitHub Gist / Imgbb
2. V Notion napiš `/embed` → vlož URL
3. SVG se rendruje interaktivně

---

## 🤖 AI image generation — prompty pro Tebe

Pokud chceš ještě další obrázky (cover photos pro hub pages, hero shots), tady jsou hotové **Midjourney / DALL-E prompty** přesně laděné na Pohroma identitu:

### Cover image: Workshop hero
```
Dark moody maker workshop interior, 3D printers running with cyan LED 
indicators, electronic components scattered on workbench, soldering iron 
glowing, WS2812 RGB LED strips lighting walls in magenta and cyan, 
oscilloscope with green traces, dramatic side lighting, photorealistic, 
cinematic depth of field, --ar 16:9 --v 6
```

### Cover image: Rekvizity hub
```
Theatrical prop with embedded LED electronics, mysterious dark stage 
background, deep magenta and electric blue rim lighting, ESP32 module 
visible through translucent panel, scene before performance, dramatic 
contrast, cinematic prop photography, --ar 16:9 --v 6
```

### Cover image: Lessons Learned hub
```
Open vintage notebook on dark wooden desk, scattered sticky notes with 
diagrams, warm tungsten desk lamp light, fountain pen, soft golden hour 
light from window, contemplative atmosphere, photorealistic close-up, 
shallow depth of field, --ar 16:9 --v 6
```

### Cover image: Equipment Log hub
```
Industrial workshop equipment lineup, Prusa 3D printer mid-print with 
glowing PEI bed, CNC mill spindle, laser cutter with red beam visible, 
soldering station, all under cool LED workshop lighting, blueprint 
overlay subtle pattern, photorealistic, --ar 16:9 --v 6
```

### Cover image: Cenotvorba / Finance
```
Workshop financial dashboard sketched on chalkboard, calculator and 
pricing notes, coffee mug stain, warm side lighting, hands holding 
pencil mid-calculation, contemplative business mood, top-down view, 
photorealistic, --ar 16:9 --v 6
```

### Hero abstract: Workspace map
```
Abstract network of glowing nodes representing databases, neon cyan 
and magenta connections flowing between hexagonal hubs, deep navy 
background with subtle grid pattern, isometric view, technical 
infographic aesthetic, no text, --ar 21:9 --v 6
```

### Tipy pro lepší výsledky
- **`--ar 16:9`** pro Notion cover (Notion cover je široký)
- **`--v 6` nebo `--v 6.1`** pro nejnovější Midjourney engine (lepší kvalita)
- **`--style raw`** pro méně "AI-prettified" a víc autentický look
- **`--no people, faces`** pokud nechceš lidi (často gen vytváří neexistující obličeje)
- Pokud nemáš Midjourney → **DALL-E 3 přes ChatGPT** zvládne stejné prompty velmi dobře (zdarma s ChatGPT účtem, omezený počet/den)
- **Flux** (přes Replicate.com nebo Together.ai) je nejnovější open model s ještě lepší fotorealistikou než MJ

---

## 🎨 Notion-native vizuální vylepšení (bez externích nástrojů)

### 1. Cover images zdarma z Unsplash
Notion má integrované Unsplash search v cover image:
- Klikni "Add cover" → "Unsplash"
- Search keywords: `workshop dark`, `3d printer`, `electronics`, `circuit board`, `theater stage`, `tools workshop`
- Top picks pro Pohromu: photographs of Adafruit/Pimoroni workshop, theater LED, neon signs

### 2. Section dividers — galerie odkazů
Tyto stránky mají kolekce hezkých divider PNG zdarma:
- [Gridfiti — Notion Dividers](https://gridfiti.com/notion-dividers/)
- [Penguin Mind — Notion dividers](https://penguinmind.com/notion/dividers/)
- [Up North Media — Notion Separators 2025](https://upnorthmedia.co/blog/notion-separators)

Nejlepší pattern pro Pohromu: **horizontální cyan glow čára** (jako LED strip)

### 3. Custom emoji icons
Notion podporuje vlastní emoji uploadem. Pro Tvůj workspace:
- 🎭 (Rekvizity)
- 🔧 (Equipment)
- 📝 (Lessons Learned)
- ⚡ (Elektronika)
- 💡 (LED / nápad)
- 🏃 (Sprint)
- 💰 (Finance)
- 🎯 (Cíl)

### 4. Callout boxes color strategy
Konzistentně používej barvy callout boxů podle kontextu:
- **🟢 Green** = success, tips, "OK"
- **🟡 Yellow** = warning, "pozor na"
- **🔴 Red** = alert, kritické, "STOP"
- **🔵 Blue** = info, tipy, "tip"
- **🟣 Purple** = strategické, decisions
- **🟠 Orange** = workshop, equipment
- **🟤 Brown** = materials, physical things

### 5. Database icons
Každá DB v Notionu může mít vlastní icon. Pro Pohromu navrhuji:
- Tasks: ✅ Checklist green (současný)
- Rekvizity: 🎭 (současný)
- Projects: 🎯
- Sprinty: 🏃
- Meetings: 📅
- KiCad bloky: 🔧 (current)
- Equipment Log: ⚒️
- Lessons Learned: 📝
- Cenotvorba: 💰
- Rozhodnutí: ⚖️
- Cíle a milníky: 🎯

---

## 🎯 Top 5 quick wins pro maximální dopad

1. **Nahrát `pohroma-workspace-map.svg` jako cover Domov page** — okamžitě má workspace identity
2. **Vygenerovat Midjourney cover photos pro 4 hub pages** (Rekvizity / LL / Equipment / Cenotvorba) — 4 prompty výše, ~10 min v DALL-E
3. **Sjednotit callout barvy** podle kontextu (pravidlo výše)
4. **Přidat emoji icons k DBs**, které nemají (Projects, Sprinty, Meetings...)
5. **Použít `/divider` mezi sekcemi všech hub pages** místo `---` v markdown

---

## Sources

- [Midjourney Cyberpunk Style Library](https://midlibrary.io/styles/cyberpunk)
- [Best Cyberpunk AI Art Prompts 2025](https://apatero.com/blog/best-prompts-cyberpunk-art-neon-cities-2025)
- [Cyberpunk AI Art Prompts Guide](https://gptprompts.ai/ai-image-styles/cyberpunk)
- [Notion Design Complete Guide (Creatiwise)](https://creatiwise.com/how-to-craft-your-notion-design-a-complete-guide/)
- [How to Make Notion Aesthetic](https://www.notioneverything.com/blog/how-to-make-notion-aesthetic)
- [Gridfiti — Notion Dividers](https://gridfiti.com/notion-dividers/)
- [Notion Setup Tips (Locominder)](https://locominder.com/blog/notion-setup-tips)
- [Studio Brittany — 15 Aesthetic Notion Dashboard Ideas](https://studiobrittany.com/blog/15-aesthetic-notion-dashboard-ideas)
- [12 Best Notion Separators 2025](https://upnorthmedia.co/blog/notion-separators)
