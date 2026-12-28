# CLAUDE.md — AI Assistant Guide for Youth 4 A Better Future PH Website

## Project Overview

This is the official website for **Youth 4 A Better Future PH**, also known as **KPSMK** (Kabataan Para Sa Magandang Kinabukasan). It is a student-led nonprofit that brings free financial literacy seminars to K–12 learners in the Philippines. The site is hosted at **kpsmk.org** via GitHub Pages.

The entire website is a **single static HTML file** (`index.html`) with no build tools, frameworks, or package managers. HTML, CSS, JavaScript, and every image (as base64 data URIs) live in that one file.

---

## Repository Structure

```
/
├── index.html   # The entire website (HTML + CSS + JS + base64 images)
├── CNAME        # GitHub Pages custom domain: kpsmk.org
└── CLAUDE.md    # This file
```

There is no `package.json`, build config, or test suite. This is intentional.

**`index.html` is ~600 KB because the images are embedded as base64.** Don't read it whole. Either search it with Grep, or strip the base64 into a scratch copy to read the structure:

```bash
sed -E 's/base64,[A-Za-z0-9+/=]{100,}/base64,B64/g' index.html > /tmp/stripped.html
```

Make edits against the real `index.html`, never the stripped copy.

---

## Technology Stack

| Layer      | Technology                                           |
|------------|------------------------------------------------------|
| Markup     | HTML5 (semantic elements)                            |
| Styles     | CSS3, in inline `<style>` blocks in `<head>`         |
| Scripts    | Vanilla JavaScript, one inline `<script>` at the end of `<body>` |
| Fonts      | Google Fonts CDN: **Nunito** (headings), **DM Sans** (body) |
| Images     | JPEG base64 data URIs (logo, team headshots, seminar photos) |
| Contact form | [FormSubmit](https://formsubmit.co), a third-party service that emails submissions |
| Hosting    | GitHub Pages, custom domain kpsmk.org                |

No JavaScript libraries, CSS frameworks, preprocessors, or bundlers.

---

## index.html Architecture

### File layout

```
index.html
├── <!DOCTYPE html>, <html lang="en">
├── <head>
│   ├── meta charset, viewport (viewport-fit=cover), description, theme-color
│   ├── Google Fonts link
│   ├── <style> #1  — main stylesheet: :root tokens, components, responsive rules
│   ├── <style> #2  — photo CSS variables (--ph-tig, --ph-mbsra) holding base64 images
│   └── <style> #3  — phone/tablet refinements, hover:none overrides, a11y/UX additions
├── <body>
│   ├── .skip-link   — "Skip to content" link targeting #main
│   ├── <header>     — fixed nav bar: logo, .menu-btn, <nav id="nav" class="nav-links">
│   ├── <main id="main" tabindex="-1">  — six "views" (pages), one visible at a time
│   ├── <footer>     — brand, Explore links, Connect links, copyright
│   └── <script>     — hash routing, menu, scroll reveal, form validation and sending
```

### Pages (views) and sections

Each page is a `<div class="view" id="v-NAME">` containing one or more `<section>` elements. Only the view with `.active` is shown.

| URL hash     | View          | Sections inside                                                          |
|--------------|---------------|-------------------------------------------------------------------------|
| `#home`      | `#v-home`     | `#s-home` (hero), `#s-problem` (stats), `#s-goal`, `#s-teaser` (seminar photos), `#s-explore` (links to other pages) |
| `#seminars`  | `#v-seminars` | `#s-seminars`: seminar cards for each school, the five Money Moves     |
| `#about`     | `#v-about`    | `#s-about`: mission, team, vision/story/nonprofit status, five values   |
| `#work`      | `#v-work`     | `#s-work`: pillars, core modules, delivery formats, promises to partner schools, outcomes |
| `#involved`  | `#v-involved` | `#s-involved`: volunteer, partner, sponsor, social links                |
| `#contact`   | `#v-contact`  | `#s-contact`: email and the contact form                                |

Sections on the home page are separated by `<hr class="divider">`.

### Routing (hash-based SPA)

Navigation uses **plain `href="#name"` links**. There are no `onclick` attributes. All JS is inside one IIFE:

- `views` — the array of valid view names. **Add a new page name here.**
- `route()` — runs on load and on `hashchange`. Unknown hashes fall back to `home`. Fades `main` out (`.leaving`, 240 ms) unless the user prefers reduced motion, then calls `apply()`.
- `apply(name)` — toggles `.active` on views, sets `.active` and `aria-current="page"` on the matching `a[data-nav]` link, updates `document.title` from the `titles` map, scrolls to top, runs `reveal()`, and moves focus to `<main>` after the first navigation.
- `titles` — map of view name to page title (`''` for home gives just the site name).

Nav links carry `data-nav="NAME"` so the active state can be set. The deep links work: `kpsmk.org/#about` opens the About page.

### Mobile navigation

At ≤1024px, `.menu-btn` (SVG hamburger/close icons) is shown and `.nav-links` becomes a drop-down. Clicking the button toggles `.open` on `#nav` and updates `aria-expanded` and `aria-label` ("Open menu" / "Close menu"). Clicking a link or pressing Escape closes it (`closeMenu()`).

### Scroll reveal

Elements with class `.anim` fade/slide in when scrolled into view. `.d1`–`.d4` add staggered delays (80 ms steps). `reveal(view)` runs once per view: only items below the fold get `.pre` (hidden) and an IntersectionObserver removes it. Content is never hidden if JS fails (the `.js` class on `<html>` gates it).

### Contact form

`#contact-form` posts to **FormSubmit**, which emails each message to `kpsmk25@gmail.com`.

- JS sends it with `fetch` to `https://formsubmit.co/ajax/kpsmk25@gmail.com` and `FormData`. The form also has `action`/`method` so it still submits without JS.
- Hidden fields: `_subject`, `_template`, and a honeypot `_honey` (inside `.hp`). If the honeypot is filled, nothing is sent.
- Client-side validation: `check()` validates Name, Email, Message on blur and on submit, shows the matching `.ferr` message (`#e-name`, `#e-email`, `#e-msg`), sets `aria-invalid`, and focuses the first invalid field.
- While sending, the button (`#f-submit`) reads "Sending…" and is disabled. `#form-ok` (`role="status"`) shows success only after FormSubmit confirms; on failure it gets `.err` and shows the email address, and the visitor's text is kept.
- FormSubmit needs a **one-time activation**: the first submission triggers an email to the inbox with a link that must be clicked.

To change the destination address, update both the form `action` and the `fetch` URL.

---

## Design System

### Color tokens (`:root` in the first `<style>` block)

```css
--white:          #FFFFFF
--red:            #CE1126   /* Philippine flag red: buttons, accents, large headings */
--red-dark:       #a00e1e   /* button gradient end, hover */
--bg:             #0a0e1a   /* page background */
--card:           #111827
--border:         rgba(255,255,255,0.07)
--tp:             #f9fafb   /* primary text */
--ts:             #a9b1be   /* secondary text */
--phil-blue:      #0038A8   /* flag blue: accent bars, glows */
--phil-yellow:    #FCD116   /* flag yellow: accent, focus outline */
--red-soft:       #ff6b7a   /* red for SMALL text on dark (7:1 contrast) */
--red-soft-hover: #ff8f9b
--blue-soft:      #5b86f0   /* blue for text on dark (5.6:1) */
--ease:           cubic-bezier(.4,0,.2,1)
--gl / --gr:      side gutters, max(24px, safe-area inset)
```

**Contrast rule:** `--red` (#CE1126) is only 3.4:1 on `--bg`. Use it for large/bold text (≥ ~19px bold), fills, and borders. Use `--red-soft` for any small red text (labels, tags, links). Likewise `--phil-blue` is too dark for text; use `--blue-soft`.

Use variables for new colours. The existing CSS also uses many `rgba(...)` tints of white, red and blue for card backgrounds, borders and shadows; follow those patterns rather than inventing new tints.

### Typography

- Headings: **Nunito**, weights 800–900, `text-wrap: balance`.
- Body: **DM Sans**, 16px base, line-height 1.6 (1.75–1.85 in long paragraphs).
- Hero title `.hero-title`: `clamp(2.8rem, 7.5vw, 5.8rem)`.
- Section heading `.sh`: `clamp(2.4rem, 5vw, 3.8rem)`.
- Eyebrow label `.lbl`: 0.75rem uppercase, `--red-soft`.

### Heading hierarchy

- `h1` — only the hero title on the home page
- `h2.sh` — section headings
- `h3` — card and sub-section headings
- `h4` — team member names, module/format titles

### Layout helpers

- `.wrap` — centered container, max-width 1200px, safe-area gutters
- `section` — `padding-block: 7rem` (smaller on mobile)
- `.lbl` (eyebrow), `.sh` (heading), `.sub` (intro paragraph, max 600px)
- `.mt3` — 3rem top margin

### Buttons

```html
<a href="#contact" class="btn btn-red">Get in touch</a>   <!-- primary, red gradient -->
<a href="#involved" class="btn btn-ghost">Get involved</a> <!-- outline -->
<a href="#involved" class="btn btn-white">Join Us</a>      <!-- white, on cards -->
```

Pill-shaped, lift `translateY(-2px)` on hover. On mobile, hero/CTA buttons go full width.

### Cards (each section has its own card class)

| Class          | Where                    | Notes |
|----------------|--------------------------|-------|
| `.stat-card`   | Problem stats            | big `.stat-n` number + `.stat-d` text |
| `.gc` + `red` / `blue` / `yellow` / `wh` | Goal cards | coloured top bar on hover, coloured `h3` |
| `.tease`       | Home seminar teaser      | whole card is a link; photo + `.tease-cap` |
| `.go`          | Home "Where to next?"    | whole card is a link; `.go-arrow` |
| `.sem-card`    | Seminars                 | `.photo` + `.sem-body` + `.sem-meta` pills |
| `.team-card`   | About → team             | `.avatar` (img) + `.tinfo` (`h4`, `.role`, `p`) |
| `.icard`       | About → vision/story/nonprofit (`.icards`) and values (`.vals`) | red left border |
| `.pillar`, `.mod`, `.fmt` | How We Work   | pillars, modules (red left border), formats and school promises |
| `.ivc`         | Get Involved             | `.ibt` button row |

Shared look: `background: rgba(255,255,255,.03)`, `1px solid var(--border)`, 14–20px radius, hover lift with a soft red shadow. Transitions list specific properties (transform, box-shadow, border-color, background-color) at 250–300ms. **Never use `transition: all`.**

### Photos

Seminar photos are base64 JPEGs stored as CSS variables in the second `<style>` block (`--ph-tig`, `--ph-mbsra`) and applied with classes `.ph-tig` / `.ph-mbsra` on a `div.photo.has-img` that has `role="img"` and an `aria-label`. This lets one image be reused in several places without duplicating the base64. Team headshots and the logo are inline `<img>` data URIs.

### Responsive breakpoints

`@media (max-width: …)`: **1024px** (hamburger menu), **900px** (team cards go full-width rows, 2-col grids), **768px** (most grids collapse to 1 column, tighter section padding), **520px** (team cards stack, smaller card padding).

`@media (hover: none)` disables hover lifts on touch screens so they don't stick after a tap.

### Accessibility conventions

- Skip link, `aria-current` on active nav, visible `:focus-visible` outline (`--phil-yellow`).
- Icons are inline SVG with `aria-hidden="true"`. **Don't use emoji or text glyphs (☰ ✓ ●) as icons.**
- Tap targets at least 44×44px (social icons are 48×48).
- External links: `target="_blank" rel="noopener"`; icon-only ones say "(opens in a new tab)" in `aria-label`.
- `prefers-reduced-motion` turns off animations, transitions, the page fade and smooth scroll.
- Images need `alt`. A logo next to the visible site name uses `alt=""` to avoid repeating it.

---

## Content & Copy

- Organization name: **Youth 4 A Better Future PH** (full) or **KPSMK** (short).
- Contact email (used everywhere: Get Involved buttons, contact page, footer, form): **`kpsmk25@gmail.com`**.
- Social: LinkedIn (`linkedin.com/company/youth-4-a-better-future-ph`), Instagram (`@kpsmk_ph`), TikTok (`@kpsmk25`). Links appear in the Get Involved "Spread the Word" card and the footer.
- Team (About page): Ronnie Alava Jr. (Co-Founder & Executive Director), Patrick Mendoza (Co-Founder & Director), Micah Baltisoto (Director).
- Seminars (summer 2026): Tigbinan National High School and Manila Bicol South Road Academy; 350+ students; the five Money Moves: Spend Smart, Save First, Store Safely, Grow It, Guard It.
- Mission, vision, values, titles and the promises to partner schools follow the organization's constitution. Don't cite the constitution on the site or say it has been adopted until the team confirms it is signed.
- Programs run mainly through partner schools. Don't advertise formats that aren't running yet (community pop-ups, digital lessons, after-school programs).
- Only publish student names, photos or school names with the school's permission.
- Tone: inspirational, mission-driven, professional but approachable.

---

## Development Workflow

No build step:

1. Edit `index.html`.
2. Preview: `python3 -m http.server 8080` and open `http://localhost:8080/`, or open the file directly.
3. Check desktop and a phone width (390px) for horizontal scroll, and test the menu and the form.

### Branches and deployment

- **`main`** is the default and production branch. GitHub Pages deploys it to kpsmk.org within a few minutes of a push.
- `claude/*` branches are for Claude Code's proposed changes. Open a pull request into `main` for review; **never push directly to `main`**.

---

## Common Tasks

### Add a new page

1. Add a nav link in `<nav id="nav">`: `<a href="#NAME" data-nav="NAME">Label</a>`, and a matching link in the footer "Explore" list.
2. Add `<div class="view" id="v-NAME"><section id="s-NAME">…</section></div>` inside `<main>`.
3. In the script, add `'NAME'` to the `views` array and a title to the `titles` map.
4. Use `.wrap`, `.lbl`, `h2.sh`, `.sub` and existing card classes.

### Update a team member

In `#s-about`, find `.team-grid`. Each member:

```html
<div class="team-card anim">
  <div class="avatar"><img src="data:image/jpeg;base64,…" alt="Headshot of NAME"></div>
  <div class="tinfo">
    <h4>Name</h4>
    <span class="role">Title</span>
    <p>Bio…</p>
  </div>
</div>
```

Add `d1`/`d2` to stagger the reveal of later cards.

### Add a seminar

Add an `<article class="sem-card anim">` in `.sem-grid`. For the photo, either add a new CSS variable + class in the second `<style>` block (if the photo is reused, e.g. in the home teaser), or put an `<img>` inside `.photo`. Update the counts in `#s-seminars` and `#s-teaser` copy.

### Add images

Compress first (the file is already large), convert to base64 (`base64 -w0 photo.jpg`), and embed as `data:image/jpeg;base64,…`. Always give `alt` text or `role="img"` + `aria-label`.

### Change colours

Edit the `:root` tokens. Check text contrast is at least 4.5:1 against `--bg` for small text.

---

## Things to Avoid

- **Don't** add a build system, package manager, framework, or external JS/CSS library unless explicitly asked.
- **Don't** split `index.html` into multiple files or move images out of it without explicit approval.
- **Don't** add server-side code. The only outside service is FormSubmit for the contact form.
- **Don't** push to `main`. Use a `claude/*` branch and a pull request.
- **Don't** use `--red` or `--phil-blue` for small text (contrast). Use `--red-soft` / `--blue-soft`.
- **Don't** use `transition: all`, emoji/glyph icons, or hover-only interactions.
- **Don't** break routing: every page needs a `.view` with id `v-NAME`, an entry in `views`, and links via `href="#NAME"`.
- **Don't** read `index.html` whole; it's mostly base64.
