---
name: brand-guidelines
description: Applies Anthropic's official brand colors and typography to any sort of artifact that may benefit from having Anthropic's look-and-feel. Use it when brand colors or style guidelines, visual formatting, or company design standards apply.
license: Complete terms in LICENSE.txt
---

# Anthropic Brand Styling

## Overview

To access Anthropic's official brand identity and style resources, use this skill.

**Keywords**: branding, corporate identity, visual identity, post-processing, styling, brand colors, typography, Anthropic brand, visual formatting, visual design

## Dynamic Brand Guidelines & Extraction Integration

Whenever brand guidelines or visual design assets are extracted via **`firecrawl-brand-scraper`** or custom design discovery:

1. **Update Active Brand Profile**: Update the active brand specification with all newly extracted HEX color palettes, font families (`fontFamilies.primary/heading/code`), spacing units, border radius, component styles (`buttonPrimary`, `buttonSecondary`), and image assets (`logo`, `heroImage`, `favicon`).
2. **Generate / Update `brand-guidelines.md`**: Automatically write or update `brand-guidelines.md` in the current project root so it acts as the persistent, single source of truth.
3. **Apply Brand System to Artifacts & Components**: Apply the extracted color tokens, typography rules, button classes, and visual themes across all newly generated React components, CSS files, and markdown deliverables.

---

## 🎨 Active Extracted Brand Guidelines Profile: FEASTABLES

Extracted from `https://feastables.com/pages/our-cocoa-story` and `https://feastables.com/pages/ethicalsourcing`:

```markdown
# 🎨 Brand & Design System Profile: FEASTABLES

## 1. 🌈 Color Palette
- **Primary Sky Blue**: `#73D2FA` / `#00A3E0`
- **Cyber Yellow (Pop)**: `#FFE600` / `#FFCC00`
- **Hot Pink / Magenta**: `#FF007A` / `#E60067`
- **Royal Violet**: `#6C3CE9` / `#4A25A9`
- **Crisp Cream**: `#FFFDF7`
- **Pitch Black**: `#000000` (4px solid borders, text stroke, 6px offset shadow)

## 2. 🔤 Typography & Font System
- **Display Headings**: `'Lilita One'`, `'Bungee'`, `'Rubik'` (Weight: 900)
  - *Text Stroke Effect*: `-webkit-text-stroke: 1.5px #000`
  - *Drop Shadow*: `drop-shadow-[4px_4px_0px_#000]`
- **Subheadings & Badges**: `'Fredoka'`, `'Bungee'` (Weight: 700)
- **Body Text**: `'Plus Jakarta Sans'`, `'Inter'`, sans-serif (Weight: 500/700)

## 3. 🧩 UI Components & Styling Rules
- **Pop Buttons (`.btn-feast-yellow`)**: Background `#FFE600`, Border `3px solid #000`, Shadow `4px 4px 0px #000`
- **Candy Cards (`.candy-card`)**: Border `4px solid #000`, Shadow `6px 6px 0px #000`, Radius `24px`
- **Sticker Badges (`.sticker-badge`)**: `rotate(-3deg)`, Border `2px solid #000`

## 4. 🍫 Ethical Cocoa Sourcing Mission
1. **100% Fairtrade Certified Cocoa**: Sourcing all cocoa on Fairtrade terms in Côte d'Ivoire and Ghana.
2. **Living Income Reference Price**: Paying farmers the Fairtrade Living Income Reference Price.
3. **Child Labor Prevention (CLMRS)**: Implementing Child Labor Monitoring & Remediation Systems.
```


