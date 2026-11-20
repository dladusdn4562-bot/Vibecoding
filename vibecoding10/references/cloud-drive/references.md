# Cloud Drive: Reference Analysis

- Date: 2026-11-20
- Concept: **"Clean Workspace"** (minimal, business-style cloud storage / webhard)
  - Keywords: tidy, trustworthy, fast, information-first
  - Color: white / light gray base + one cool point color (blue or teal)
  - Type: a single neutral sans-serif (Pretendard for Korean), strong size contrast between display headings and body
  - Layout: product UI first, generous whitespace, consistent card and section patterns
  - Interaction: restrained motion (hover scale/opacity, logo marquee, tabs, toggles)
- Base reference: **onflou.com** (provided by the user). The other sites are cloud-storage / B2B SaaS sites with a similar tidy tone.
- Method: each site was opened directly. Section structure and copy come from the page text. Colors and fonts were extracted from the page's HTML and linked CSS. Rendered screenshots were **not** reviewed, so hover/motion details not stated in the source are marked as unverified.

---

## 1. Onflou (base reference)

- **URL**: https://www.onflou.com/
- **Concept**: A Korean "UX-driven AI platform engineering" company site. The copy is short and bilingual: "DESIGNED FOR AI. BUILT FOR SERVICE.", "Good Platforms. Start with Great UX."
- **Color** (from CSS variables)
  - Primary (teal): `#00CFC5` (scale `#E6FBFA` → `#005A57`, e.g. 600 `#00B8AF`, 700 `#009E97`)
  - Secondary (blue): `#3F6DFF` (scale `#F3F7FF` → `#102463`, e.g. 600 `#315BEA`)
  - Gray: `#FAFAFA` / `#F5F5F5` / `#EAEAEA` / `#D6D6D6` / `#B5B5B5` / `#8A8A8A` / `#666` / `#444` / `#222` / `#111`
  - System: error `#FF6568`, success `#388E3C`
- **Typography**: **Pretendard** (fallback: -apple-system, Segoe UI, Roboto). Weights 400 / 600. Section titles are oversized, uppercase, and semibold (`120px`, line-height 100%), e.g. "CORE VALUES".
- **Layout**: Header (logo, STORY / PROJECTS / CONTACT, menu icon) → Hero (Korean headline + tagline) → repeating keyword strip → Core Values (big title + "HOW WE CREATE" tabs) → Capabilities (4 industry blocks, 12 project cards with thumbnail, title, one line, and tag chips) → AI Agent cards (4, with arrow icon) → CTA "Find Your Agent" → Footer. Max width 1920px, 40px side padding.
- **Interaction**
  - Logo/keyword **marquee** (`@keyframes marquee`: translateX 0 → -50%)
  - Cards: `hover:scale-105` with transform transitions (~350ms), opacity fades on hover
  - Pill buttons (`rounded-full`, gray-50 bg, gray-400 border, hover gray-100, active gray-200)
  - Radius tokens: 2 / 4 / 6 / 8 / 12 / 16 / 24 / 32px
- **Takeaways**
  - The gray scale + one teal point + a blue secondary maps directly onto a MUI palette.
  - Pretendard and big uppercase English kickers give the "tidy business" feel.
  - Pill buttons with hover/active gray steps make good, quiet toolbar buttons (upload, new folder).
  - The card pattern (thumbnail, title, one line, tag chips) can be reused for file/folder cards.

## 2. Dropbox

- **URL**: https://www.dropbox.com/ (also https://www.dropbox.com/plans)
- **Concept**: "One place to store, share, and collaborate." Calm and productivity-focused, with an enterprise lean.
- **Color** (most frequent values in CSS)
  - Brand blue: `#0061FE` (also `#3080FF`, dark `#003A97`, light `#B4D1FF`)
  - Base: warm off-white `#F7F5F2`, text `#1E1919`, near-black `#050505`
  - Accents: yellow `#FAD24B`, lime `#B4DC19`, orange `#FA551E`
  - Neutral grays: `#E5E7E9`, `#CACDD2`, `#B0B4BA`, `#363739`
- **Typography**: **Sharp Grotesk** (display) + **Atlas Grotesk** (body)
- **Layout**: Announcement bar → mega-menu nav (Sign up / Log in / Get started) → one-sentence hero + one CTA + large product UI image → "trusted by" logo strip → AI-integration card grid (6) → feature rows (Organize / Share / Find / Security: label, headline, body, 2 CTAs, screenshot) → industries grid → resource cards → footer. Plans page: monthly/yearly toggle, plan cards with a "Best Value" badge, and a comparison table that uses dashes for missing features.
- **Interaction**: Mega-menu dropdowns, billing toggle, anchor link to the full feature table. The logo strip is repeated in markup, so a marquee is likely (unverified).
- **Takeaways**
  - Show the real file UI in the hero instead of illustrations.
  - The feature sections map well to app pages: Organize, Share, Find, Security.
  - Integration cards (logo, name, one line, small outline button) fit a "connected apps" panel.

## 3. Box

- **URL**: https://www.box.com/
- **Concept**: Enterprise "Intelligent Content Management" ("Content + AI"). Corporate and feature-dense, so it is **less minimal** than the others.
- **Color**
  - Primary blue: `#0061D5` (hover `#0057C2`, light background `#F4F9FF`)
  - Text: `#151F26`; secondary text `#8EA6B2`, `#767676`, `#595959`
  - Borders / lines: `#DDE6ED`, `#C3D1D9`, `#E5E5E5`
  - Accents: `#E1AD4A`, `#C937E4`, `#1DBAF6`
- **Typography**: **Inter**
- **Layout**: Dismissible announcement carousel → mega-menu nav → hero with two CTAs (Get started / Contact us) → customer logos → alternating feature sections (heading, paragraph, link, "Watch video") → integrations image → analyst cards → testimonial pager → 3-card "Learn more" row → multi-column footer.
- **Interaction**: Carousels/pagers (announcement, product menu, testimonials) and video links. Hover behavior is unverified.
- **Takeaways**
  - The blue-gray neutrals (`#151F26`, `#8EA6B2`, `#DDE6ED`) suit a file-table UI: text, meta info, and dividers.
  - The two-CTA pairing (primary + secondary) works for "Upload" + "New folder".
  - Use it for information architecture only, not for visual density.

## 4. Proton Drive

- **URL**: https://proton.me/drive
- **Concept**: "Keep your files safe and private." End-to-end encrypted storage from Switzerland, with privacy and trust as the main message.
- **Color**
  - Primary violet: `#6D4AFF` (hover/dark `#5C3BE7`, `#4A2DC5`, `#372580`)
  - Dark: `#1B1340`, `#08031F`
  - Light tints: `#EFEBFF`, `#F7F5FF`, `#E2DBFF`, `#C5B7FF`
  - Neutral: `#F6F7F9`
- **Typography**: **ProtonSans** (body/UI) + **ProtonSerif** (accent headings)
- **Layout**: Nav with grouped mega-menu → hero (headline, trust line "5 GB free – no credit card required", primary + secondary CTA) → press/trust row → pricing (Monthly/Yearly toggle, tier cards showing storage size as a bold heading) → feature rows with screenshot carousels (storage, sharing, photos, sync, Docs) → testimonials → principles (E2E, Swiss privacy, open source) → blog cards → FAQ accordion → footer.
- **Interaction**: Screenshot carousels (prev/next), FAQ accordion, pricing toggle, app popup, mobile menu.
- **Takeaways**
  - Showing **storage size as the main number** (5 GB / 200 GB / 2 TB) works for a storage usage widget.
  - A light tint of the primary (`#F7F5FF` style) is good for selected rows and drop zones.
  - Security cues (lock, "end-to-end") belong on the share dialog.

## 5. Tresorit

- **URL**: https://tresorit.com/
- **Concept**: "Secure file exchange & collaboration made easy." Enterprise security and compliance (GDPR, HIPAA, NIS2).
- **Color** (from the stylesheets that could be fetched; part of the CSS is loaded by JS, so this list may be incomplete)
  - Blue: `#0052E3`, `#006DAB`; cyan `#00A9E2`, `#00D2E5`
  - Light: `#F4F4F4`, `#E7EBEE`, `#EBFAFF`
  - Accents: `#4829D2`, `#20CFBA`, `#F5A623`
  - Background images are named "clouds-background" and "blue-gradient-background" (visual treatment unverified)
- **Typography**: **Graphik** (fallback Helvetica, Arial)
- **Layout**: Nav with mega-menu (Log in / Watch a demo / Try for free) → hero (H1, bold subtitle, 3 benefit bullets, CTA, laptop + phone mockup) → customer logos → industry grid (6) → encryption diagram → compliance badge row → product cards → full-width blue gradient band with an "All Files" desktop mockup → resources → FAQ → footer.
- **Interaction**: Mega-menu dropdowns, mobile menu, language selector. A responsive diagram swap (horizontal/vertical) is likely (unverified).
- **Takeaways**
  - The hero pattern (one H1, three short benefit bullets, one CTA, mockup) fits a landing or login screen.
  - A small, monochrome row of compliance/trust badges is a calm way to show trust.
  - The "All Files" mockup confirms the standard webhard layout: sidebar + file list.

## 6. pCloud

- **URL**: https://www.pcloud.com/
- **Concept**: "Your data. Your rules." Swiss privacy and data sovereignty, with a light, playful secondary voice.
- **Color**
  - Primary cyan: `#17BED0` (also `#13C4D7`, `#17B1D0`)
  - Light backgrounds: `#F9F9F9`, `#FAFAFA`, `#F4F4F4`, lines `#EBEBEB`
  - Accents: `#FF8C00`, `#E93559`, `#C471ED`
- **Typography**: **Inter Display** (via CSS variable), Roboto in parts of the UI
- **Layout**: Nav (Home, Apps, Pricing, Business, Encryption, Sign in) → hero (two-line headline, one sentence, CTA, "No credit card required") → privacy section → stats strip (24M+ users, 130+ countries, 99.98% uptime, 989B+ files) → feature carousel (5 slides: uppercase eyebrow, headline, one line, link) → press quotes → persona list → review cards → closing CTA pair (Sign up free / Compare plans) → footer.
- **Interaction**: Three carousels with prev/next arrows. Autoplay and hover are unverified.
- **Takeaways**
  - A **stats strip** (large numbers) works well on the dashboard: total files, used storage, shared links.
  - Uppercase eyebrow + bold headline + one line is a reusable section header pattern.
  - Its teal-cyan primary is close to Onflou's teal, which supports a teal point color.

## 7. Linear (minimal B2B SaaS tone)

- **URL**: https://linear.app/
- **Concept**: "The product development system for teams and agents." Short, declarative copy; the product UI itself is the hero.
- **Color / Typography**: **Unverified.** The page's styles are loaded in a way that the fetched CSS did not expose usable color or font tokens, so no values are recorded.
- **Layout**: Announcement pill → H1 + sub-copy → dense product mockup (issue view with activity feed and properties sidebar) → three numbered feature items ("Fig 0.1–0.3") → feature sections (heading, blurb, "Learn more", list mockup grouped by status) → dated changelog → customer quotes + stat → closing CTA (Get started / Contact sales).
- **Interaction**: Only links and CTAs were confirmed. Hover/animation is unverified.
- **Takeaways**
  - A **list + right-side detail panel** (properties, activity) maps directly to a file list + file detail panel (size, owner, modified date, share history).
  - Grouped lists (Backlog / Todo / Done) map to grouping files by type or by date.
  - An activity log ("Recent activity") gives the app a sense of life.

---

## Summary: design direction for Cloud Drive

| Item | Direction | Source |
|---|---|---|
| Base colors | White `#FFFFFF` + gray scale `#FAFAFA`–`#111111` | Onflou, pCloud |
| Point color (candidate A) | Teal `#00CFC5` / readable dark `#00B8AF`–`#009E97` | Onflou, pCloud (`#17BED0`) |
| Point color (candidate B) | Blue `#3F6DFF` / `#0061FE` / `#0061D5` | Onflou secondary, Dropbox, Box |
| Text / lines | `#151F26` text, `#8EA6B2` meta, `#DDE6ED` dividers | Box |
| Selection / drop zone | Light tint of the primary (`#E6FBFA` or `#F3F7FF`) | Proton (`#F7F5FF` pattern), Onflou scales |
| Font | Pretendard (Korean + Latin) | Onflou |
| Headings | Large uppercase English kickers + Korean headings | Onflou, pCloud eyebrows |
| Radius | 8–16px cards, pill buttons | Onflou tokens |
| App layout | Left sidebar + top search + file list (grid/list) + right detail panel | Tresorit mockup, Linear |
| Dashboard widgets | Storage usage (big number), stats strip, recent activity | Proton, pCloud, Linear |
| Motion | Card hover scale 1.05 / opacity at ~350ms, marquee, tabs, toggle | Onflou, Dropbox |

- **Not yet decided (needs user confirmation)**: which point color (teal A or blue B), and whether to add a landing page in addition to the app screen.
