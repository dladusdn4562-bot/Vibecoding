# Badminton Community: Reference Analysis

- Date: 2026-11-27
- Concept: **"Sporty & Clean Community"**, a login-based badminton community where members post and talk
  - Keywords: energetic, trustworthy, easy to post, local and club-centered
  - Color: white / cool light-gray base + one strong sporty blue as the point color
  - Type: one neutral Korean sans-serif (Pretendard or SUIT) with bold, large headings
  - Layout: board list first, category chips, clear write CTA, simple login card
  - Interaction: restrained motion (hover, chip toggle, rotating keyword, light scroll reveal)
- References: the 3 links provided by the user, plus **kokmoongchi.com** (added by the user, the only badminton community among them) and **bwfbadminton.com** (added to reach the 5-reference minimum and cover the badminton domain).
- Method: each site was opened directly in a Playwright browser (1440×900 viewport, plus 390px mobile for Medi-Lab). Colors, fonts, radii and sizes come from computed styles in the rendered page. Viewport screenshots were reviewed. Anything not observed is marked **unverified**.

---

## 1. Soijeong Medi-Lab (provided)

- URL: https://medi.soijeong.com/
- Concept: hospital website / CMS agency landing page. "High-end" and trustworthy, product (admin UI) shown as 3D visuals.
- Color
  - Text: `#1A1A1C` (main), `#525662`, `#6F7380` (sub), `#C1C1C1` (disabled)
  - Point: `#3E55C4` (indigo blue, primary CTA "GEO 무료진단")
  - Surfaces: `#FFFFFF`, `#F5F9FF` (blue-tinted light), `#D8DDF3`, `#F9F9F9`, `#F6F6F6`
- Typography
  - `Pretendard Web` only
  - Section H2 26px / 700 at mobile width, two-line headings with a line break. Small English eyebrow labels above them ("Overview of Medi-Lab", "Why Medi-Lab").
  - Desktop hero: very large English wordmark ("SOIJEONG Medi-Lab") + small Korean tagline.
- Layout
  - Fixed transparent header (80px): logo left, CTA group right (primary + secondary + menu icon) in a dark rounded capsule.
  - About 15 long sections (page height ~19,000px at mobile). Problem → solution → feature → plan structure.
  - "Pain point" lists phrased in the user's voice ("의료진의 전문성이 잘 드러나지 않아요.").
  - Mobile: bottom fixed CTA bar (primary, portfolio, inquiry, scroll-to-top).
- Interaction
  - Libraries loaded: GSAP + ScrollTrigger, Lenis (smooth scroll), Swiper, jQuery.
  - Transitions: `0.3s ease-in-out` on color / opacity / transform, `background 0.6s`.
  - Popup with "다시 보지 않기 (don't show again)" and paging (2 / 2).
- Radius: buttons 6px, portfolio cards 15px.
- Reference points
  - Pretendard + one indigo-blue point color on white gives a trustworthy tone.
  - English eyebrow + two-line Korean heading pattern for section titles.
  - Writing problems in the user's own words → good for empty states and onboarding copy.
  - Mobile bottom action bar → idea for a fixed "글쓰기" button on mobile.

## 2. Toss Place (provided)

- URL: https://tossplace.com/
- Concept: POS / payment solution for shop owners. Emotional full-screen photo hero with one short message.
- Color
  - Primary: `#3182F6` (Toss blue), soft primary bg `#E8F3FF`
  - Text: `#212529`, white on photo
  - Gray surface: `#F2F4F6`, `#B0B8C1`
- Typography
  - `Toss Product Sans` (proprietary; not usable for us)
  - Hero CTA text 19px.
- Layout
  - Transparent nav over a full-bleed photo/video hero: logo + sub-label top-left, 7 menu items center, 2 text CTAs right.
  - Hero copy centered: social-proof counter "500,000 매장의 선택" + "잘 되는 [매장/식당…]의 기준".
  - Two pill buttons side by side: primary filled (`#3182F6`) and secondary tinted (`#E8F3FF` bg, blue text).
  - Scroll-down chevron at the bottom.
- Interaction
  - The keyword in the headline rotates (observed text changed from "매장" to "식당").
  - The counter and the headline crossfade/overlap.
  - Content below the hero was not loaded in the headless session (page height stayed 909px), so section structure below the hero is **unverified**.
- Radius: pill buttons `100px`.
- Reference points
  - Primary + tinted-secondary pill button pair → main/secondary CTA style.
  - Rotating keyword headline → hero copy idea ("함께 치는 [클럽/파트너/게스트]를 찾는 곳").
  - Social-proof number in the hero (e.g. member count, posts today).

## 3. Milk T Login (provided)

- URL: https://web.milkt.co.kr/AppLogin
- Concept: login page for a kids' learning service (trial users). Warm and friendly with a mascot.
- Color
  - Page bg: `#F6E7D4` (warm beige)
  - Card: `#FFFFFF`, radius 20px, no shadow
  - Primary button: `#F77C19` (orange), secondary buttons: `#BFA685` (tan), point text `#0022FF`
  - Input: bg `#F4F4F4`, border `1px #E6E4E4`
- Typography
  - `Noto Sans KR` (body), `Nanum Gothic` (buttons), `BM JUA`, `Paperlogy` (display)
  - Login button text 30px, find buttons 23px
- Layout
  - Top banner strip "기존 바로체험 신청 고객 전용 페이지입니다." + "체험을 도와줘" help tab.
  - Centered white card (660px): labels left, ID/PW inputs (60px tall), one large square login button on the right spanning both inputs.
  - "아이디 저장" checkbox with a security note: use it only on personal devices.
  - Below the card: "아이디 찾기" / "비밀번호 찾기" buttons, then terms and privacy links.
  - Mascot (polar bear holding a tablet) overlaps the card corner.
- Interaction: none observed beyond standard form controls. Consultation-request modal exists in the DOM (hidden).
- Radius: inputs and buttons 5px, card 20px.
- Reference points
  - Login is one focused card with everything needed: inputs, remember-ID, find ID/PW, terms.
  - Security note next to "remember me".
  - A mascot or illustration makes the login screen friendly → a shuttlecock character could be considered.
  - Do not copy: large 30px button text and multiple display fonts feel heavy for an adult community.

## 4. Kokmoongchi (added by user, badminton community)

- URL: https://kokmoongchi.com/ (also checked `/community.lua`, `/login.lua`)
- Concept: badminton platform "PLAY BADMINTON, GROW TOGETHER" with clubs, coaches, community, tournaments and exchange matches.
- Color
  - Primary: `#0B50CC` (deep sporty blue), accent `#2878FF`
  - Navy: `#071E3D` (active chip, search button), `#0B1731`
  - Text: `#373737`, `#65758B`, `#8A98AF`
  - Light surfaces: `#EDF4FB`, `#E8F0FF`, `#F1F4FA`, `#F3F5F9`
  - Card border: `1px #E2EBF0`
  - Kakao login: `#FEE500`
- Typography
  - `SUIT Variable` only
  - Landing H2 44–66px / 800, feature H3 32px / 750, community hero title is very bold with tight letter-spacing.
  - English eyebrow labels ("KOK MUNGCHI COMMUNITY", "JOIN THE CLUB").
- Layout
  - Global nav: logo left, 대회 · 클럽 · 코치 · 커뮤니티 · 교류전 · 송년회 center, outlined pill "로그인 / 회원가입" right. Active menu has a blue underline.
  - **Community page**:
    - Hero: eyebrow + 2-line title + one-line description, big blue circular **글쓰기** button on the right.
    - Category chips: 전체 · 소식 · 클럽 홍보 · 게스트 모집 · 파트너 모집 · 일반게시판 (radius 10px, active = navy fill).
    - Search bar (title, content, region) with a navy search button.
    - Post list in one bordered card (radius 18px). Each row shows a colored category badge, title (bold), 1-line excerpt, author · region · club · relative time, and like / view / comment counts on the right.
    - "더 보기" load-more button.
  - **Login page**: social only. 카카오로 로그인 (yellow), Google로 계속하기 (white), Apple로 계속하기 (black). Note: "선택한 로그인 서비스에서 동의한 정보만 사용합니다."
  - Landing: feature list 01–04 (community, club management, coach matching, record/growth), club card mock (members, monthly meetups, attendance rate, next schedule), marquee text band, app download, support section.
- Interaction
  - Intro loader: towel-texture background, a circle that cycles badminton items (racket, headband, whistle) and a blue progress bar.
  - Scroll story / layered motion scripts (`scroll-story.js`, `app-layer-motion.js`), marquee band, accordion-like feature list (01–04 with "+").
  - Pill buttons with "↗" arrow.
  - Cookie consent card (거부 / 분석 허용).
- Radius: pills 30–100px, chips 10px, list card 18px, small buttons 5px, FAB 50%.
- Observation: the live feed contained repeated spam posts (casino ads with messenger IDs) across several categories. **A community needs reporting, moderation and spam limits from day one.**
- Reference points
  - Closest domain match: category set, badge colors, row meta (region, club) and the write FAB.
  - Badminton-specific board types: guest recruiting, partner recruiting, club promotion.
  - Social login (Kakao first) for a low-friction start.
  - Sporty blue + navy + SUIT bold headings.

## 5. BWF Badminton (added, official federation)

- URL: https://bwfbadminton.com/
- Concept: official site of the Badminton World Federation: news, tournaments, live scores, rankings.
- Color
  - Primary: `#DF2027` (BWF red), dark `#960E14`
  - Neutrals: `#333333`, `#1C1C1C`, `#EFEFEF`, white
  - LIVE badge: green pill
- Typography
  - `Roboto` (UI), `Nunito Sans` (content), uppercase nav and section titles ("LATEST STORIES" 36px)
- Layout
  - 3 tiers of header: utility links + social icons, red main nav (RANKINGS · CALENDAR · PLAYERS · NEWS & MEDIA · MATCH CENTRE), then a LIVE ticker.
  - Hero with 3 tournament cards (logo, name, dates, CTA such as VIEW RESULTS / LIVE SCORES).
  - Latest stories (featured image + tags + relative time "8h", "1d"), schedule tabs (THIS WEEK / NEXT WEEK / LAST VISITED), world ranking top 10, player spotlight.
- Interaction: tabs for schedule, LIVE badges, cookie consent modal (blocked part of the hero; not dismissed, so hover states are **unverified**).
- Reference points
  - "Tournament / schedule" information as a separate board type with dates and status badges (모집 중, 진행 중, 종료).
  - Relative time + tag chips on news cards.
  - Do not copy: dense 3-tier header and the red brand are too heavy and too close to BWF identity.

---

## Summary: what to take

| Area | Decision draft | Source |
|---|---|---|
| Point color | Sporty blue (around `#0B50CC`–`#3182F6`) + navy for strong UI | Kokmoongchi, Toss Place, Medi-Lab |
| Base | White + cool light gray / blue-tinted light surfaces | Medi-Lab, Kokmoongchi |
| Font | Pretendard (free, already familiar) or SUIT | Medi-Lab / Kokmoongchi |
| Heading pattern | English eyebrow + bold 2-line Korean heading | Medi-Lab, Kokmoongchi |
| Buttons | Primary filled + tinted secondary, pill shape | Toss Place, Kokmoongchi |
| Board | Category chips, search, list rows with badge + meta + counts | Kokmoongchi |
| Write CTA | Big circular "글쓰기" (desktop), fixed bottom button (mobile) | Kokmoongchi, Medi-Lab |
| Login | One focused card, social first, find ID/PW, terms, "remember me" note | Milk T, Kokmoongchi |
| Hero copy | Rotating keyword + social-proof number | Toss Place |
| Events | Tournament/schedule cards with status badges | BWF |
| Safety | Report, moderation, posting limits against spam | Kokmoongchi (observed problem) |
