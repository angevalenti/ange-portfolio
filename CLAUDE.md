# CLAUDE.md — Portfolio Project Documentation

## Team Roles
- **Ange (Creative Director):** Makes all design and content decisions. Drives the creative vision.
- **Claude (Strategist + Prompt Writer):** Strategizes in claude.ai chat. Writes all CC prompts in copy-paste code blocks. Never writes code directly.
- **Claude Code (Builder):** Executes all technical work. Reads files before editing. Makes surgical changes only.

## How We Work
1. Ange and Claude strategize in claude.ai chat
2. Claude writes a prompt in a copy-paste code block
3. Ange pastes the prompt into Claude Code
4. CC builds and reports back
5. Ange reviews and reports results back to Claude
6. Iterate until done
7. Commit in batches using: git add -A

## Local Development
- Local preview server: http://localhost:8000
- Always preview changes at localhost:8000 before committing
- Launch dev environment: cd ~/Documents/Portfolio then claude --dangerously-skip-permissions in zsh
- Always confirm new image files are tracked with: git ls-files [filepath]
- Do not push to GitHub until Ange confirms she is ready

## Project Overview
- **Portfolio site:** angevalenti.github.io/ange-portfolio
- Fonts: Fraunces (display) + Inter (body)
- Palette: teal accent #014744 (dark #012A29), gold #D49D00, dusty rose #B07868, blush #FBE9E1, nav cream #F5F0EB, black #1A1A16. The old pink-coral #FF6B81 palette is no longer used on the homepage.
- `index.html` is a single-page app with three pages: Home, Portfolio, About. Contact info lives in a contact bar at the bottom of About (there is no separate Contact page).
- Eight live portfolio projects: Language Through Film, Discover Your Direction, Identity Language & Belonging, Ready for What's Next, Raising Humans in the Age of Algorithms, Study Buddies, New Columbus Pizza Co., Township Connect · Jenkins Township
- **Studio page:** `studio.html` is a separate single page for the AI-tools-for-local-businesses side of the work (Work, About, Contact). It shows the two newest projects (New Columbus Pizza Co., Jenkins Township) and links to `index.html#portfolio` for the learning design work.

- **Name usage:** the studio page (`studio.html`) uses "Ange Valenti"; the instructional design pages (index.html and the learning case studies/lessons) use "Angela Valenti".
- **Studio name:** "Ange Valenti" (used in studio.html's title, share titles and hero kicker, and the "Back to Ange Valenti" links on the two studio case studies)

### Pizza privacy rules (New Columbus Pizza Co.)
- No order volumes, no-show counts, prices, dollar amounts, or any real business numbers
- No customer names or phone numbers (the mockup uses "Sample Customer A–D" and is captioned as made-up data)
- No phone system or vendor names
- No family members beyond "a family business since the 1950s"
- Don't say the tool is live or claim any results. It is testing in shadow mode as of December 2026.
- Jenkins Township (Township Connect): it's a community-made app, online and shared with neighbors through a community group. Don't say or imply the township has adopted, approved, endorsed or uses it. No phone numbers or prices on portfolio pages.

- **Ready for What's Next module:** projects/lessons/ready_for_whats_next.html
- Five units: Digital Identity, AI Tools & You, Money & Digital Life, Workplace Communication, College & Career Portals
- Per-unit accent colors: Unit 1 #A78BFA, Unit 2 #00D4FF, Unit 3 #FB7185, Unit 4 #A855F7, Unit 5 #4ADE80
- Features: animated unit cards, accordion content, one-question-at-a-time quiz, progress bar, EN/ES/PT/RU toggle, light/dark mode
- Printable resources per unit live in `projects/lessons/resources/`

## File & Folder Structure

```
Portfolio/
├── index.html                                    — SPA shell (Home, Portfolio, About + contact bar)
├── studio.html                                   — Ange Valenti studio page: simple AI tools for local businesses (Work, About, Contact)
├── CLAUDE.md                                     — This file
├── docs/                                         — Course design system notes + session handoffs (March 2026)
├── Printable Lesson/                             — PDF printables (vocabulary, graphic organizer, sentence frames, exit ticket)
├── assets/
│   ├── css/
│   │   └── styles.css                            — Shared styles for index.html (single source of truth)
│   └── images/
│       ├── bookscopy.jpg                         — Hero photo (homepage)
│       ├── headshot-2.jpg                        — About page photo
│       ├── township/                             — Jenkins Township gallery screenshots (township-lookup/dashboard/calendar/guide.png)
│       ├── web-app-for-township-garbage-collection.png — Jenkins Township hero image
│       └── …                                     — Case study images (ltf-*, wn-*, rfwn-*, sb-*, esl-hero, raising-hero, etc.)
└── projects/
    ├── project-template.html                     — Case study 01: Language Through Film
    ├── whats-next.html                           — Case study 02: Discover Your Direction
    ├── esl-lesson.html                           — Case study 03: Identity, Language & Belonging
    ├── ready_for_whats_next_case_study.html      — Case study 04: Ready for What's Next
    ├── raising_humans.html                       — Case study 05: Raising Humans in the Age of Algorithms
    ├── raising_humans_course.html                — The Raising Humans course itself (launched from case study 05)
    ├── study-buddies.html                        — Case study 06: Study Buddies (lesson library)
    ├── new-columbus-pizza.html                   — Case study 07: New Columbus Pizza Co. (studio project 01, HTML/CSS mockup)
    ├── jenkins-township.html                     — Case study 08: Township Connect · Jenkins Township (studio project 02, phone gallery)
    └── lessons/
        ├── pursuit_of_happyness_interactive_lesson.html — Launched from 01
        ├── whats-next-v2.html                    — Launched from 02
        ├── grade2_esl_lesson_wida5.html          — Launched from 03
        ├── ready_for_whats_next.html             — Launched from 04 (main interactive module)
        ├── circulatory_system.html               — Study Buddies lesson
        ├── respiratory_system.html               — Study Buddies lesson
        ├── colonial_america.html                 — Study Buddies lesson
        ├── division_dash.html                    — Study Buddies lesson (formerly Cat Treats Division)
        ├── cat_treats_full.html                  — Older Cat Treats version, not linked from any page
        ├── operation_game.html                   — Not linked from any page
        ├── esl_lesson_template.html              — Template, not linked
        └── resources/
            ├── unit1_online_presence_map.html    — Ready for What's Next printables (units 1–5)
            ├── unit2_ai_detective_game.html
            ├── unit3_financial_checklist.html
            ├── unit4_communication_checklist.html
            └── unit5_career_portal_guide.html
```

## Design System

### Portfolio Shell (index.html)
- CSS variables in `styles.css` `:root`:
  - `--accent: #014744` (teal), `--accent-dark: #012A29`
  - `--gold: #D49D00` (hero period, "Educator", Philosophy kicker, contact labels)
  - `--blush: #FBE9E1` (home credentials band, About bio section, row hover), `--blush-hover: #F5E1D8`
  - `--nav-bg: #F5F0EB` (nav cream)
  - `--black: #1A1A16`, `--mid: #5A5A52` (gray text), `--rule: #E0DDD5`, `--white: #F8F7F2`
- Dusty rose `#B07868` is used inline for highlighted words (hero quote, About bio)
- Page background is white `#FFFFFF`; sections are separated by SVG scallop edges (white ↔ blush)
- **Display font:** Fraunces, weight 300; italic for elegance
- **Body font:** Inter
- **Nav height:** 64px fixed
- Footer: black background, muted links

### Routing (index.html)
- Real hash links: `#home`, `#portfolio`, `#about`, `#contact`
- `#contact` shows the About page and scrolls to the contact bar (`.about-contact-bar`, `id="contact"`)
- Empty or unknown hash → Home
- Case study pages link back with `../index.html#portfolio`

### Case Study Pages
- All case study pages share the same inline-styled `cs-*` layout (`cs-nav`, `cs-hero`, `cs-glance`, `cs-challenge`, `cs-launch-btn`…); `esl-lesson.html` is a good structural reference
- Each page sets its own accent in a `:root` block with `--pt-accent`, plus shared `--pt-blush: #FBE9E1` and `--pt-dark: #0c1618`
- Per-page accents (02–06 match the numbered circles in the portfolio list; row 01’s circle uses #014744):
  - 01 `project-template.html` (Language Through Film): `#004643`
  - 02 `whats-next.html` (Discover Your Direction): `#2D6A5E`
  - 03 `esl-lesson.html` (Identity, Language & Belonging): `#4A7C6F`
  - 04 `ready_for_whats_next_case_study.html` (Ready for What's Next): `#1B6B6B`
  - 05 `raising_humans.html` (Raising Humans): `#2E4057`
  - 06 `study-buddies.html` (Study Buddies): `#C8956C`
  - 07 `new-columbus-pizza.html` (New Columbus Pizza Co.): `#A8432E`
  - 08 `jenkins-township.html` (Township Connect): `#2D6A5E`
- The two studio case studies link back to `../studio.html` (not the portfolio) and link to each other (Next / Previous project)
- Township gallery: each phone slot shows `assets/images/township/<file>.png` if it exists, otherwise a gray placeholder with the label. No code changes are needed when screenshots are added. File names are case-sensitive on GitHub Pages.
- `raising_humans_course.html` is a standalone course with its own neon palette (#00F5FF, #FF2D78), not the case study template

### Portfolio Page
- A numbered list (`.portfolio-list` / `.portfolio-row`), not thumbnail cards
- 8 visible rows, each a link to its case study: colored number circle, italic title, one-line description, category tag
- No filters and no hidden rows

## Session Log

### Session — December 1, 2026
- Went live: pushed studio.html, the New Columbus Pizza and Township Connect case studies, the township screenshots and flyer, plus all of today's index.html and case study updates to GitHub Pages (commit 9bb36e9).
- Renamed "Jenkins Township Resident Services" to "Township Connect" site-wide ("Township Connect · Jenkins Township" on the studio.html and index.html project rows and in the case study's meta descriptions). studio.html now says "Ange Valenti" in the nav logo, About text, meta/share descriptions, author tag and headshot alt.
- Studio name decided: replaced all 8 `[Studio Name]` placeholders with "Ange Valenti" (studio.html title/share titles/hero kicker; "Back to Ange Valenti" links on both studio case studies) and removed the placeholder comments.
- Jenkins Township: copy rewritten to match the app (title now "Township Connect"; new Problem, What I Built, Built From the Source and Where It Stands text; gallery labels Street lookup / Home / Calendar / Guide). Added the neighbor flyer (`assets/images/township/township-flyer.png`, no phone number) under "Where It Stands", linked to the full-size file.
- All case studies: section labels (`.cs-section-eyebrow`, `.rh-tech-eyebrow`) now 15px / 600 / 0.12em in each page's accent color (Identity, Language & Belonging uses #3F6E62 and Study Buddies #8A5A34 for readability on blush).
- Jenkins Township case study: added the four Township Connect screenshots to `assets/images/township/` (they fill the gallery), "Open the app" + "See the code on GitHub" links under the hero intro, and a new "Designed for every neighbor" accessibility section after "What I Built". "Where It Stands" rewritten as "Online and in neighbors' hands"; all "prototype" wording changed to "Web App · Community Tool" / "Online, shared with neighbors" (case study, studio.html, index.html row 08); removed the Shop tab mention from "What I Built". New lookup screenshot (no house number) still to come.
- Built `studio.html` (studio page) plus two new case studies, `projects/new-columbus-pizza.html` (with an HTML/CSS order board mockup) and `projects/jenkins-township.html` (with a phone screenshot gallery). Added both as rows 07–08 on the index.html Portfolio list.
- Set up the project on a new Mac (repo pulled, `assets/images/township/` created for township screenshots)
- index.html: replaced `href="#"` + onclick page switching with real hash links and hash routing (`#home`, `#portfolio`, `#about`, `#contact`); pages can now be opened in a new tab and shared
- "View Work →" goes to `#portfolio`; "Get in Touch" goes to `#contact` (About page, scrolled to the contact bar)
- Email is now a plain `mailto:` link; footer updated to © 2026
- Refreshed CLAUDE.md: Project Overview, File & Folder Structure, Design System, Portfolio Page

### Session — March 10, 2026
- Completed multilingual toggle (EN/ES/PT/RU) with sticky flag pill UI top-right
- Completed accessibility pass: ARIA labels, keyboard nav, ✓/✗ quiz indicators
- Fixed Russian translations — fully parallel to EN/ES/PT
- Fixed lesson launch link on Ready for What's Next case study page
- Added light/dark mode toggle with sun/moon pill button (top-left), CSS variables
- Added high-school-senior.png thumbnail to Ready for What's Next project card
- Wired thumbnail image as a live link to the case study page
- Pushed all changes to GitHub Pages

### Session — March 2026 (Earlier)
- Redesigned About page (`#page-about`) — dark hero, cream bio section with smaller photo, dark philosophy pull quote, facts strip
- Redesigned Contact page (`#page-contact`) — removed heavy chartreuse left panel, single centered column, warm personal paragraph, clean contact rows
- Removed Philosophy section from homepage entirely
- Updated hero photo to `bookscopy.jpg` with `filter: none`
- Added `#FF6B81` period after "Valenti." in hero heading
- Renamed portfolio card titles: Language Through Film · Discover Your Direction · Identity, Language & Belonging
- Made portfolio card thumbnails clickable links to project overview pages
- Color updates: `#217a7a` on email and LinkedIn links (about + contact pages)
- Built `projects/ready_for_whats_next_case_study.html` — case study page matching `esl-lesson.html` template, accent color `#1B6B6B`
- Added Ready for What's Next as card 04 in portfolio grid (visible, `data-cat="curriculum"`)

### Earlier Sessions
- Git initialized, connected to GitHub, GitHub Pages enabled
- CSS extracted from inline styles to `assets/css/styles.css`
- All 3 existing project case study pages redesigned with new layout system (ps-section--light / ps-section--dark pattern)
- Portfolio thumbnails added for cards 01–03
- Cards 04+ hidden with `data-hidden`; filter simplified to All + E-Learning
- Base64 photos extracted to JPEG files in `assets/images/`
- Resume page removed entirely

## Known To-Do
- No `404.html` for GitHub Pages SPA navigation
- Mobile layout not yet device-tested
