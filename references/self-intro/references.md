# Self-Intro Page: Reference Analysis

- Date: 2026-11-13
- Concept: **"Soft & Tidy"** (a soft, neat introduction of who I am)
  - Keywords: clean, cute, warm, bright
  - Color: white/ivory base + 1–2 pastel points (peach, butter yellow, mint)
  - Type: rounded sans-serif, generous line height
  - Layout: one column with generous whitespace, card sections, tidy grid
  - Shape: large corner radius, light shadows, small emoji/illustration points
  - Interaction: soft reveal on scroll, slight bounce on hover
- Method: each site was opened directly. Section structure and copy come from the page text; colors, fonts, and radii were extracted from the page's HTML/CSS source. Rendered screenshots were **not** reviewed, so visual impressions not stated in the source are marked as unverified.

---

## 1. Meora (Framer template, Maya's personal site)

- **URL**: https://meora.framer.website/ (template page: https://www.framer.com/marketplace/templates/meora/)
- **Concept**: A playful one-page personal site, "Designing my internet." It shows work, personality, and interests in one place: playlists, now-reading, and small moments of life.
- **Color**
  - Main: violet `#6657FF`, light violet `rgb(141,125,255)`
  - Points: sky blue `#28B9E8`, yellow `#FFD91A`
  - Text: near-black `#101114`, gray `rgb(107,114,128)`, white `#FFFFFF`
- **Typography**: Inter (single sans-serif family). The hero uses oversized type.
- **Layout**: Header (wordmark + "SAY HELLO" button) → Hero ("I am Maya – Designing my internet.") → "Meet me in 60 seconds" (numbered 01–05) → bento-style "My internet" dashboard → "Now" (building, reading, location, learning, listening) → photo grid of small moments → Playground → Selected work cards → Latest signals (dated notes) → Pull quote → About + skill tags → Contact → Footer.
- **Interaction**: Stacked PhotoDeck that shuffles automatically or on click, micro-interactions, smooth animations, doodles. Pill-shaped buttons and tags (`border-radius: 99px / 999px`) and circular elements (`50%`).
- **Takeaways**
  - The **"Now" section** (what I'm doing, reading, and listening to these days) shows personality warmly without a long bio.
  - **"Meet me in 60 seconds"** with numbered short facts fits a tidy, careful personality.
  - Bento cards with pill tags give a clean structure, with cuteness added through small details.
  - Its violet palette is stronger than our pastel concept. Borrow the structure, not the colors.

## 2. Aida & You (brand designer Aida Mrđanović)

- **URL**: https://www.aidaandyou.com/ (featured in the Framer Gallery: https://www.framer.com/community/gallery/aida-you/)
- **Concept**: A warm, minimal personal brand site for an independent designer. The tone is friendly and witty ("I'm Aida 👋 … For founders allergic to blending in.").
- **Color**
  - Background: cream `#FFF9F3`, warm beige `#EDE8E4` / `rgb(235,229,224)`
  - Text: dark brown `#3B130C` (used instead of black)
  - Point: burnt orange `#CE5728`
  - Sub: gray `rgb(153,153,153)`
- **Typography**: Dazzed (Regular / SemiBold). The Framer Gallery describes the site as using "elegant serif type"; this was not visually verified.
- **Layout**: Featured projects (numbered 01–04) → hero headline + "Work with me" button → What I do → Capabilities (list of 7) → Recent work (4 projects with tags) → Testimonials (numbered) → Start a project (contact) → Navigation links. Per the gallery, the minimal layout is broken up by color-blocked sections.
- **Interaction**: Numbered indicators suggest carousels for projects and testimonials (inferred from the source, not verified). Other motion was not confirmed.
- **Takeaways**
  - **Cream background + dark brown text** feels much softer and warmer than white + black. It fits the "kind and bright" personality well.
  - A self-introduction headline with a **waving emoji (👋)** gives friendliness in a single line.
  - Clear numbering (01, 02…) and short lists express a neat, careful character.
  - The color palette is restrained, so pastel points could be added for more cuteness.

## 3. Mila (Framer portfolio template)

- **URL**: https://mila.framer.media/ (template page: https://www.framer.com/marketplace/templates/mila/)
- **Concept**: A personal, handmade-feeling portfolio with a scrapbook look: sticky notes, Polaroid frames, washi tape, stickers, and ruled-paper backgrounds.
- **Color** (pastel set extracted from source)
  - Paper background: `#F6F3EC`, `rgb(226,222,211)`
  - Pastels: butter yellow `#FBE9A6`, pink `#F9C6D9`, lavender `rgb(217,220,247)`, mint `rgb(205,235,221)`
  - Points: yellow `#F6C945`, pink `#F2679B`
  - Text: black `#000000`
- **Typography**: four Google Fonts
  - Pixelify Sans: pixel-style headings
  - Caveat: handwritten accents
  - DM Sans: body text
  - Space Mono: small monospaced details
- **Layout**: Introduction → Selected work → About → Services → Experience → Pricing → Journal → Client logos → FAQ → Contact. Fully responsive. Reusable stickers, Polaroid frames, cards, and notes. Radii are small (4 / 6 / 16px).
- **Interaction**: Light paint-inspired loading screen, scroll-triggered reveals that play once, FAQ accordion (one open at a time), contact form with sending/success/error states, category filters.
- **Takeaways**
  - Its **four pastel colors (yellow, pink, lavender, mint)** match our concept's pastel points almost exactly and can serve as a palette candidate.
  - **Handwritten accents (Caveat)** on small notes add cuteness without hurting readability.
  - Sticker and Polaroid elements suit "likes cute things". Use them only as small points so the page stays clean.
  - The scrapbook styling is busy overall. Keep the simple layout and borrow only the color and decoration ideas.

---

## Summary for the Design System

| Item | Candidate | Source |
|---|---|---|
| Background | Cream/ivory (`#FFF9F3`, `#F6F3EC`) | Aida & You, Mila |
| Text color | Dark brown instead of pure black (`#3B130C`) | Aida & You |
| Pastel points | Yellow `#FBE9A6`, pink `#F9C6D9`, lavender `#D9DCF7`, mint `#CDEBDD` | Mila |
| Typography | Clean sans-serif body + a handwritten font for small accents | Meora (Inter), Mila (DM Sans + Caveat) |
| Shape | Pill buttons/tags, card sections | Meora |
| Content ideas | "Now" section, numbered short facts, emoji greeting | Meora, Aida & You |
| Motion | Reveal-once on scroll, small micro-interactions | Mila, Meora |

### Items to confirm with the user
- How many pastel points to use: 1–2 as originally proposed, or all 4 from Mila.
- Whether to use a handwritten font (Korean handwritten font options are needed).
- Whether to use emoji only, or add sticker/illustration elements.
