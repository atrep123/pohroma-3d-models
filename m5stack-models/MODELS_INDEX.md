# Pohroma 3D Models Bundle — kompletní

**27 GLB modelů + originals (STEP/STL)** pro Notion embed, Sketchfab upload, model-viewer.

---

## 🎭 ASSEMBLY VIEWS (kompozice Kanonu na opice)

| GLB | Co obsahuje | Velikost |
|---|---|---|
| **`KANON_Full_System.glb`** | TX module + RX module + WiFi/LoRa antény + WS2812 strip | 3.6 MB |
| **`KANON_Assembly_TX.glb`** | Stamp C6LoRa + WiFi anténa + battery holder (TX u telefonu) | 1.8 MB |
| **`KANON_Assembly_RX.glb`** | Stamp C6LoRa + LoRa anténa + LED strip + battery (RX v rekvizitě) | 2.7 MB |

---

## ⚡ M5Stack reálné moduly (z github.com/m5stack/M5_Hardware, MIT license)

| GLB | Komponenta | Velikost |
|---|---|---|
| **`Stamp_C6LoRa.glb`** 🎯 | ESP32-C6 + SX1262 LoRa | 1.0 MB |
| `Stamp-S3.glb` | M5Stamp-S3 (sister module) | 769 KB |
| `StickC.glb` | M5StickC | 333 KB |
| `StickC-Plus.glb` | M5StickC-Plus | 328 KB |
| `Unit_RGB.glb` | Unit RGB LED (WS2812 styling) | 158 KB |
| `Unit_RGB_Bottom.glb` | Unit RGB bottom shell | 137 KB |
| `Atom_Mate.glb` | Atom mating module | 123 KB |
| `Atom_Mate_BuildingBlock.glb` | Atom building block accessories | 228 KB |
| `Atomic_Battery_Base.glb` | Battery base pro Atom | 23 KB |
| `Atomic_Battery_Base_Face.glb` | Battery base face shell | 23 KB |

## 🧱 Generic cases (M5Stack templates)

| GLB | Use case |
|---|---|
| `Atomic_Type_A.glb` | Atomic generic case |
| `Module_Type_A.glb` | Module generic case A |
| `Module_Type_B.glb` | Module generic case B |
| `Unit_Type_A.glb` | Unit generic case A |
| `Unit_Type_B.glb` | Unit generic case B |
| `Unit_Type_C.glb` | Unit generic case C |

## 🔋 Procedurální komponenty (přesné dimenze, generated)

| GLB | Komponenta | Reálné rozměry |
|---|---|---|
| `AA_Battery_Cell.glb` | Tužková AA baterie | 14.5mm × 50.5mm |
| `AA_Battery_Holder_2x.glb` | 2× AA holder | 60 × 33 × 16mm |
| `AA_Battery_Holder_4x.glb` | 4× AA holder | 60 × 65 × 16mm |
| `Li_Ion_18650.glb` | 18650 Li-Ion cell | 18mm × 65mm |
| `WS2812_Strip_8LED.glb` | 8-LED WS2812 strip | 100 × 10 × 3mm |
| `WS2812_Strip_16LED.glb` | 16-LED WS2812 strip | 200 × 10 × 3mm |
| `SMA_Antenna_WiFi_84mm.glb` | WiFi anténa 2.4 GHz | 84mm pendant |
| `SMA_Antenna_LoRa_108mm.glb` | LoRa anténa 868 MHz | 108mm pendant |

---

## 💾 Originály (STEP / STL pro Fusion 360)

Vedle GLB souborů máš všechny originální STEP a STL — pro editaci v Fusion 360 / FreeCAD.

---

## 🎯 Doporučený workflow

### Nahrát na Notion (3 cesty)

1. **Sketchfab** (5 min) — Upload KANON_Full_System.glb → embed URL → Notion /embed
2. **GitHub Pages** (30 min) — Repo + pohroma-3d-viewer.html → Settings → Pages → ON
3. **Lokálně** — Dvojklik pohroma-3d-viewer.html → klik "Celý system"

### Editovat v Fusion 360

1. Insert STEP soubor
2. Modifikuj
3. Export glTF → nahraj zpět

---

## 📜 License

- **M5Stack soubory**: MIT
- **Procedurální komponenty**: Public Domain
- **Assembly views**: MIT (composed from M5Stack files)

Source: github.com/m5stack/M5_Hardware

---

## 🎮 M5Dial K130 — hlavní ovladač Kanonu (přidáno 2026-05-18)

| GLB | Komponenta | Velikost |
|---|---|---|
| **`M5Dial_Complete.glb`** 🎯 | M5Dial kompletní assembly | 1.0 MB |
| `M5Dial_Panel.glb` | Hlavní panel s 1,28" displejem | 212 KB |
| `M5Dial_Knob.glb` | Otočný knob (rotational encoder) | 386 KB |
| `M5Dial_Fixed_Ring.glb` | Pevný kroužek kolem displeje | 201 KB |
| `M5Dial_Button_Support_Ring.glb` | Kroužek pro push button | 118 KB |
| `M5Dial_Screen_Stand.glb` | Stojánek (volitelný) | 130 KB |
| `M5Dial_Fastener.glb` | Spojovací prvek | 88 KB |

**Update assembly views:**
- `KANON_Full_System_M5Dial.glb` (4.7 MB) — M5Dial TX + C6L bridge + C6L RX + LED (PRODUKČNÍ)
- `KANON_Assembly_TX_M5Dial.glb` (2.9 MB) — M5Dial + C6L bridge (TX side)

Architektura: M5Dial = dedikovaný hardware ovladač (ESP32-S3 + dotykový displej + encoder). Posílá LoRa P2P do C6L RX v rekvizitě. Android app je jen volitelný backup.
