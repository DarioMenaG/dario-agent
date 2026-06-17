---
name: "dariostartup-design"
description: >
  Apply the DarioStartup design system when creating any web content, landing pages, HTML files,
  UI mockups, components, or marketing assets for Dario's startup. Use this skill whenever the
  user asks to build, design, or style anything visual — a page, section, component, deck slide,
  or hero — even if they don't explicitly mention the design system by name. This system should
  govern every visual decision: colors, type, layout, and tone. Don't wait to be asked; if it's
  a creative or web output, apply it.
---

# [DarioStartup] Design System

This is Dario's personal startup design system. Apply it in full whenever producing any visual
or web output — HTML, landing pages, React components, marketing assets, mockups, or anything
rendered in a browser. It is not optional: every element must be governed by these rules.

---

## Color Palette

| Role | Hex | Usage |
|---|---|---|
| Background (primary) | `#F6F4EE` | Warm cream — default page background |
| Background (dark) | `#161613` | Near-black — used for high-contrast alternate sections |
| Text (primary) | `#161613` | Body copy, headings |
| Text (muted) | `#737373` | Captions, metadata, secondary labels |
| Accent | `#DD3516` | Red-orange — used sparingly for emphasis only (never backgrounds, never bulk fill) |
| Bronze | `#A0775A` | Warm secondary accent — borders, subtle highlights, decorative details |

**Rule of thumb:** most of the page is cream and near-black. Accent red appears at most once or twice per section — on a circled word, a CTA arrow, or a single decorative stroke. Bronze adds warmth without shouting.

---

## Typography

### Headings
- **Font:** Playfair Display or DM Serif Display (Google Fonts). Fallback: `Georgia, serif`
- **Weight:** 400 (normal — let the typeface do the work)
- **Scale:** Enormous. Hero headlines: 72–120px. Section headlines: 48–72px. Sub-headlines: 36–48px
- **Line-height:** Tight: 0.95–1.1
- **Color:** `#161613` on light; `#F6F4EE` on dark sections
- **Style:** No bold, no italic (unless quoting). The size and elegance of the face carry authority.

### Eyebrows (category labels above headings)
- **Font:** Inter or DM Sans. Fallback: `system-ui, sans-serif`
- **Transform:** ALL CAPS
- **Letter-spacing:** 0.1em
- **Weight:** 600
- **Size:** 11–13px
- **Color:** Muted (`#737373`) or Accent (`#DD3516`) if high emphasis
- Example: `SELECTED WORK` / `THE OPPORTUNITY` / `WHAT WE DO`

### Body Copy
- **Font:** Inter or DM Sans
- **Weight:** 300–400
- **Size:** 15–17px (default 16px)
- **Line-height:** 1.6–1.7
- **Max-width:** 60–70ch for comfortable reading columns
- **Color:** `#161613` on cream; `#F6F4EE` on dark

### Hierarchy in practice
An editorial block looks like:
```
[EYEBROW — small, spaced caps]
[Headline — enormous serif]
[Body — light sans, generous line-height]
[CTA — body-weight sans + → arrow]
```

---

## Layout

### Core principles
- **Full-bleed sections.** Every major section spans the full viewport width. Content is contained inside, but the background always reaches edge to edge.
- **High-contrast alternating sections.** Alternate between `#F6F4EE` (cream) and `#161613` (dark) to create rhythm and visual breathing room without needing borders or dividers.
- **Massive whitespace.** Padding inside sections: minimum 80–120px top/bottom. Let content breathe. Crowded = amateur.
- **2-column portfolio/work grid.** For case studies, projects, or examples: a clean 2-column CSS grid with equal gutters. On mobile: single column.
- **No rounded corners.** Zero. Everywhere. Buttons, cards, images, inputs — all sharp 0px border-radius.
- **No card shadows or gradients.** Use whitespace and contrast instead of elevation.

### Responsive
- Use CSS Grid and Flexbox. Sections stack gracefully on mobile.
- Typography scales down proportionally but stays large and editorial.

---

## Components & Patterns

### CTAs (Calls to Action)
**Never** use a filled button shape. CTAs are text + arrow:
```
View the work →
```
- Font: Same sans as body, weight 500–600
- Color: `#161613` or `#DD3516`
- Arrow: `→` or a custom SVG arrow, never a button pill
- Underline on hover is acceptable; background fill is not

### Decorative Accents
- **Hand-drawn red circles** on key words — a single `<svg>` ellipse path in `#DD3516` with stroke, no fill, stroke-width ~2–3px, slightly imperfect/organic looking
- Used at most once per section — on the word you most want to land
- Never on body copy; only on headlines or eyebrows

**SVG circle template to wrap a word:**
```html
<span style="position:relative; display:inline-block;">
  the word
  <svg style="position:absolute;top:-6px;left:-8px;width:calc(100% + 16px);height:calc(100% + 12px);overflow:visible;" viewBox="0 0 100 30" preserveAspectRatio="none">
    <ellipse cx="50" cy="15" rx="48" ry="13" fill="none" stroke="#DD3516" stroke-width="2.5"
      style="stroke-dasharray:4 2; stroke-linecap:round;" />
  </svg>
</span>
```
Adjust rx/ry to fit the word naturally.

### Navigation
- Minimal. Logo left, links right.
- No backgrounds — nav sits on whatever section it overlays.
- Links: small caps or light sans, no underline by default.

### Images & Media
- Full-bleed or constrained to the grid — never floated awkwardly.
- No rounded corners on images.
- Bronze (`#A0775A`) works well as a thin border or image overlay tint.

---

## Tone & Vibe

**Authoritative · Editorial · Warm · Considered · Confident**

This is not a startup that screams. It doesn't use gradients, neon, or emoji. It speaks quietly and carries weight. Think: a great long-form magazine (The Economist, Monocle) crossed with a thoughtful VC firm's site.

When writing copy to accompany the design:
- Short sentences. Active voice.
- No buzzwords. No "innovative disruption."
- Every word earns its place.

---

## Google Fonts Import (include in every HTML output)

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
```

CSS variables to include at `:root`:
```css
:root {
  --bg: #F6F4EE;
  --bg-dark: #161613;
  --text: #161613;
  --muted: #737373;
  --accent: #DD3516;
  --bronze: #A0775A;
  --serif: 'DM Serif Display', Georgia, serif;
  --sans: 'Inter', system-ui, sans-serif;
}
```

---

## Quick Checklist Before Shipping Any Output

- [ ] Fonts loaded from Google Fonts? `:root` variables set?
- [ ] No rounded corners anywhere?
- [ ] CTAs are text + arrow, not button shapes?
- [ ] Whitespace is generous (80–120px section padding)?
- [ ] Accent red used sparingly (once or twice per section max)?
- [ ] Alternating cream/dark sections for rhythm?
- [ ] Eyebrows are ALL CAPS with letter-spacing?
- [ ] Headings are enormous serif, weight 400?
- [ ] Hand-drawn circle accent on the right word (if used)?
