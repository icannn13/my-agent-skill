---
name: firecrawl-brand-scraper
description: Scrape any website URL using the Firecrawl API to extract complete brand identity, color palettes (hex), typography, fonts, logos, hero/header images, UI component styles (buttons, inputs, border-radius), and brand personality specs for building new web applications. Trigger whenever the user asks to scrape or extract brand data, colors, fonts, logo, or design system specs from a website URL, or mentions Firecrawl brand extraction.
---

# Firecrawl Brand & Design System Scraper

This skill enables extracting comprehensive brand identity, visual style rules, color schemes, typography, logos, and UI component styling from any target website URL using the **Firecrawl API v2** (`/scrape` endpoint with `formats: ["branding", "markdown", "images"]`).

---

## 🚀 Quick Execution Workflow

When given a website URL (e.g. `https://example.com`) to analyze or extract brand data from:

### 1. Execute Firecrawl `/scrape` Request

Use `curl` or Node/Python to make a POST request to `https://api.firecrawl.dev/v2/scrape`:

```bash
# If FIRECRAWL_API_KEY environment variable is set:
curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $FIRECRAWL_API_KEY" \
  -d '{
    "url": "<TARGET_URL>",
    "formats": ["branding", "markdown", "images"]
  }'
```

*(If no API key is specified, Firecrawl supports initial requests with lower rate limits without an API key).*

---

## 🎨 Extracting Brand Profile Structure

Parse the returned `data.branding` and `data.images` payload into the following design specification:

### A. Color System & Palette
Extract all exact HEX/RGB values from `data.branding.colors`:
- **Primary Color**: `colors.primary`
- **Secondary Color**: `colors.secondary`
- **Accent Highlight**: `colors.accent`
- **Background Fill**: `colors.background`
- **Text Color (Primary)**: `colors.textPrimary`
- **Text Color (Secondary)**: `colors.textSecondary`
- **Color Scheme Mode**: `colorScheme` (`"light"` or `"dark"`)

### B. Typography & Font Specifications
Extract typography rules from `data.branding.typography` and `data.branding.fonts`:
- **Font Families**: `typography.fontFamilies.primary`, `heading`, `code`.
- **Google Fonts / Web Fonts**: List all loaded font names from `fonts` array.
- **Font Sizes**: Heading sizes (`h1`, `h2`, `h3`) and body size.
- **Font Weights**: Regular (`400`), Medium (`500`), Bold (`700`).

### C. UI Component Styling & Spacing
Extract CSS styling parameters from `data.branding.components` and `data.branding.spacing`:
- **Border Radius**: `spacing.borderRadius` (e.g. `8px`, `16px`, `9999px`).
- **Base Spacing Unit**: `spacing.baseUnit` (e.g. `8px`).
- **Primary Button Styling**: `components.buttonPrimary` (background, textColor, borderRadius, border).
- **Secondary Button Styling**: `components.buttonSecondary` (background, textColor, borderColor).
- **Shadows & Special Effects**: Shadow offsets, text-stroke, or border highlights.

### D. Asset Extraction (Logos, Hero Images, Badges)
Extract image links from `data.branding.images` and `data.images`:
- **Brand Logo URL**: `images.logo` or `data.branding.logo`
- **Favicon**: `images.favicon`
- **OpenGraph / Hero Image**: `images.ogImage`
- **Hero & Header Images**: Filter `data.images` array for key banner/hero images.

### E. Brand Personality & Tone
- **Brand Vibe**: `data.branding.personality.tone`, `energy`, `targetAudience`.

---

## 📝 Automatic Brand Guidelines File Generation

Immediately after extracting the brand profile data from Firecrawl:
1. **Save Markdown File**: Write the extracted design specifications to a persistent `brand-guidelines.md` (or `<company_name>-brand-guidelines.md`) file in the workspace root or project directory.
2. **Reference in Future Work**: Use this saved `brand-guidelines.md` as the authoritative source of truth for all future component creation, page builds, and styling tasks for that brand.

---

## 📋 Output Specification Template

Always structure the extracted brand analysis and save it as `brand-guidelines.md`:

```markdown
# 🎨 Brand & Design System Profile: [Company / Site Name]

## 1. 🌈 Color Palette
| Token | Hex / Value | Usage Context |
| :--- | :--- | :--- |
| **Primary** | `#HEX` | Brand headers, primary buttons |
| **Secondary** | `#HEX` | Navigation, card borders |
| **Accent** | `#HEX` | Badges, call-to-action highlights |
| **Background** | `#HEX` | Page background |
| **Text Primary** | `#HEX` | Main headings |
| **Text Secondary** | `#HEX` | Subtitles, captions |

## 2. 🔤 Typography & Font System
- **Heading Font**: `'Font Name'`, sans-serif
- **Body Font**: `'Font Name'`, sans-serif
- **Font Weights**: Regular (400), Bold (700)
- **Heading 1**: Size & weight specs

## 3. 🧩 UI Components & Styling
- **Primary Button**: Background `#HEX`, Text `#HEX`, Radius `Xpx`, Border `Xpx`
- **Border Radius Standard**: `Xpx`
- **Hard / Drop Shadow**: `Xpx Xpx 0px #000`

## 4. 🖼️ Brand Assets & Images
- **Logo URL**: [Link]
- **Hero Banner Image**: [Link]
- **Favicon**: [Link]

## 5. ⚡ Technical Implementation Guidelines
- Tailwind CSS custom variable mapping
- CSS root variables (`:root { ... }`)
```

