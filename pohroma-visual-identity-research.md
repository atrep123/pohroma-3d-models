# Pohroma — Visual Identity & Beauty research

**Datum:** 18. 5. 2026

## ✨ Co bylo přímo vyrobeno

### 1. Constellation art v chatu (custom SVG, 1200×800)
Pohroma jako workspace map jako noční obloha — každá DB je glowing node s vlastní barvou. **Tasks** (zelený) jako gravitační centrum, **Rekvizity** (pink) jako hero element, **Lessons Learned** (amber) jako moudrost ve tmě. Connections jsou pulsing lines, dotted = data flow, solid = relations. K vidění v této konverzaci výše.

### 2. Master mermaid mapa na Domov
6 zón color-coded: Strategie (purple), Plánování (cyan), Denní práce (green), Výroba (pink/orange), Business (green), Učení (amber). Velikost a barva nodů odráží význam — Tasks a Rekvizity jsou hero, ostatní jsou support.

### 3. Cover photos na 3 hub pages
| Page | Cover (Unsplash) |
|---|---|
| **Rekvizity hub** | Theater silhouettes v červeném světle — perfektní pro scénické rekvizity |
| **Lessons Learned hub** | Notebook s perem — kontemplativní reflexivní tón |
| **Equipment Log hub** | Workshop with tools — industrial maker aesthetic |

### 4. Hub pages s rich content
Každý hub má:
- Cover photo
- Page icon (emoji)
- Callout intro s color theme
- 2-4 mermaid mapy (lifecycle, architecture, ritual, workflow)
- Columns s key info
- Linked DB section
- Cross-links na related hubs

## 📚 Research findings

### A. Notion AI image generator (od března 2026)
**Klíčový nález:** Notion AI generuje cover images PŘÍMO uvnitř Notionu. Click **Change cover → AI** → napiš prompt → custom banner.

**Po aktivaci Notion AI subscription** (€23.50/m) můžeš:
- Generate covery pro každou DB a page individuálně
- Vyrobit "Pohroma visual identity pack" — všechny pages stejný stylem
- Image edit přímo v Notionu

**Prompty které bys mohl použít:**
- `Workshop with 3D printer in neon cyan glow, dark background, cinematic, ultra-wide`
- `Stage prop with LED strips glowing pink and cyan, theatrical lighting, atmospheric, 1500x600`
- `Notebook open with hand sketching electronic schematics, warm desk lamp, top-down view`
- `Hardware components arranged neatly on wooden workbench, soft natural light, minimalist`

### B. Notion Cover Generator (zdarma, externí)
[notionCoverGenerator.com](https://notioncovergenerator.com/) — 2M+ Unsplash backgrounds, custom text overlay, preview, PNG download. Funguje skvěle pokud nechceš AI.

### C. Aesthetic trends 2026
1. **Industrial maker** — dark backgrounds, neon LED accents (cyan/pink/orange), exposed wires aesthetic. Tvoje cover.
2. **Matcha calming** — sage green, beige, off-white. Klidná, "second brain" feel.
3. **Lofi minimal** — muted, low-saturation, lots of whitespace.
4. **Anime / kawaii** — ne pro Pohromu, ale TikTok trend.
5. **"That Girl"** — aspirational, light, pastel. Pro vlogy a deníky.

**Pro Pohromu doporučuji: Industrial maker + warm accents.** Tvoje workshop fotky s cyan/teal LED a teplým světlem už ten styl dělají.

### D. Mermaid styling techniques
**Co funguje pěkně:**
- `subgraph` s color-coded title labels
- `style NODE fill:#xxx,stroke:#yyy,stroke-width:3px` pro hero nodes
- `[(Database)]` cylindrický tvar pro DB
- `([Pill shape])` pro events
- `{Diamond}` pro decisions
- Solid lines pro pevné relations, dotted (`-..->`) pro tok dat

**Co nefunguje:**
- `<br/>` uvnitř labelů (zobrazí se jako literal text v Notion render)
- Příliš dlouhé node labels (overflow)
- Více než 12-15 nodů v jedné mapě (chaos)

**Tip:** Místo `<br/>` použij string s mezerou nebo rozděl do více nodů.

### E. Visual hierarchy pravidla, kterých se držet
1. **3 sizes max** — small/medium/large nodes (ne 5+)
2. **3 colors per zone** — primary, accent, muted
3. **One hero per page** — vždy 1 element, který "září"
4. **Whitespace > content density** — když page má všeho moc, je to overload

## 🎨 Pohroma color palette (navrženo)

| Role | Color | HEX | Použití |
|---|---|---|---|
| **Hero / aktivní** | Cyan glow | `#22d3ee` | Tasks, Sprinty, aktivní stavy |
| **Production** | Hot pink | `#ec4899` | Rekvizity, scénické prvky |
| **Maker / hardware** | Amber orange | `#fb923c` | KiCad, Equipment, fyzické nástroje |
| **Wisdom / reflexe** | Golden amber | `#fbbf24` | Lessons Learned, retrospektivy |
| **Strategy / power** | Violet | `#a78bfa` | Cíle, Rozhodnutí, governance |
| **Money / growth** | Emerald | `#34d399` | Shopify, Cenotvorba, e-business |
| **Background** | Slate black | `#020617` | Dark mode foundation |
| **Text primary** | Slate 200 | `#e2e8f0` | Main text |
| **Text muted** | Slate 500 | `#64748b` | Captions, labels |

**Použij tyhle barvy konzistentně ve všech budoucích mermaidech, callouts a covers.** Vytvoří to instant "Pohroma look".

## 🔥 Top doporučení co dál (visual)

### Rychlé wins (5-15 min každé)
1. **Cover photo na Domov** — fotku Tvé workshop s LED light (máš už použitou na Domov, super)
2. **Cover photo na Cenotvorba DB** — sage/matcha tón pro financial mindset
3. **Cover photo na Sprinty page** — runner / motion blur fotka pro sprint feel
4. **Custom emojis pro každý Project** — chemistry/lab/theatre emoji podle disciplíny
5. **Replace všech `<br/>` v existujících mermaid mapách** — clean rendering

### Středně velké (30-60 min)
6. **Tvoje LED workshop fotka jako Pohroma "brand cover"** — pro nejdůležitější pages stejnou fotku, vytváří identitu
7. **Cenotvorba dashboard page** — wrapper page nad DB s mermaid pricing decision tree
8. **Vedení page redesign** — současně action board, ne jen list
9. **První Custom Agent setup** (až bude AI) — Sprint Retro Agent s prompty

### Velké (multi-hour)
10. **Pohroma visual identity guide** — Notion page s pravidly: colors, fonts, emoji conventions, cover styles
11. **Generování covers s Notion AI** — po aktivaci AI subscription, vytvořit 11 covers v jednotném stylu
12. **Brand assets folder** — Lucid/Figma soubor s logotype variations, color palette swatches, mermaid templates

## 🎁 Bonus: Quick-paste mermaid template

Pro budoucí mermaid mapy v Pohrom — copy/paste tento template a uprav:

````
```mermaid
flowchart LR
    A([Start node]) --> B{Decision?}
    B -->|Yes| C[Action 1]
    B -->|No| D[Action 2]
    C --> E[Result]
    D --> E
    E -.feedback.-> A
    
    style A fill:#fef3c7,stroke:#ca8a04,stroke-width:2px
    style E fill:#bbf7d0,stroke:#16a34a,stroke-width:3px
    style B fill:#dbeafe,stroke:#2563eb,stroke-width:2px
```
````

## Sources

- [Notion AI image generation (March 2026)](https://www.notion.com/releases/2026-03-09)
- [Notion covers and headers complete guide 2sync](https://2sync.com/blog/notion-covers)
- [Notion Cover Generator (free tool)](https://notioncovergenerator.com/)
- [20+ Aesthetic Notion Templates 2026 (Notion Everything)](https://www.notioneverything.com/blog/notion-templates-aesthetic)
- [Aesthetic Notion templates inspiration (Gridfiti)](https://gridfiti.com/notion-templates-aesthetic/)
- [Minimal Covers template (Notion Marketplace)](https://www.notion.com/templates/minimal-covers-transparent-aesthetic)
- [Aesthetic Notion Covers (Hey Abdo)](https://heyabdo.com/blog/aesthetic-notion-covers)
- [Free Aesthetic Notion templates 2026 (Pathpages)](https://pathpages.com/blog/notion-templates-aesthetic)
- [AI Cover Studio with Midjourney (Notion Marketplace)](https://www.notion.com/templates/ai-cover-studio-with-midjourney)
- [AI Notion Cover Image Generator (Pixel Morpher)](https://www.pixelmorpher.com/ai-notion-cover-image-generator)
