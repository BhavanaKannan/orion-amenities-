# O/ Park-N-Chow — Style Guide

> **Version:** 3.0 — aligned with the Orion Innovation brand
> Use this file as the **checkpoint** for colours, fonts, logo use and common elements. You design your own page layout, but every page must use the values and classes below, so the whole app looks like one Orion product.
> **Brand source:** Orion Innovation visual identity (`references/visual-identity.md`). If anything here conflicts with that document, the brand document wins.

---

## 1. Rules

1. Link `css/styles.css` **first** on every page; it holds all the colours, fonts and common classes.
2. **Never type a colour code** in your own CSS. Use the variables, e.g. `var(--text)`.
3. Use the **common classes** (`.btn`, `.input`, `.card`, `.badge`, `.message`...) instead of styling your own versions.
4. Your own CSS file (`css/<module>.css`) is for **layout only**: positions, grids and widths for your page.
5. **Black and white lead; colour is an accent.** Most of every screen is black, white and neutrals. Secondary colours add dimension; accent colours are for emphasis only.
6. Pick **light or dark** deliberately for each section (see §3) and stay consistent; don't alternate at random.
7. Need a new colour or element? Ask the project lead to add it to `styles.css`.

---

## 2. Colours

### 2.1 Foundation

| Variable | Hex | Use for |
|----------|-----|---------|
| `--color-black` | `#000000` | Dark backgrounds, primary buttons on light, text |
| `--color-white` | `#FFFFFF` | Light backgrounds, text on dark, primary buttons on dark |
| `--color-near-black` | `#1A1A1A` | Body text on light, raised surfaces on dark |

### 2.2 Secondary colours (use in this priority order)

| Priority | Variable | Name | Hex |
|----------|----------|------|-----|
| 1 — use first | `--color-secondary-1` | Bright Sky Blue | `#2ACCFF` |
| 2 — use second | `--color-secondary-2` | Purple | `#A634FF` |
| 3 — use third | `--color-secondary-3` | Fuschia | `#FF4398` |

When you need colour (a highlight, a selected state, chart series, an icon chip), reach for **Sky Blue first**, then **Purple**, then **Fuschia**.

### 2.3 Accent colours (sparingly, for emphasis only)

| Variable | Name | Hex | Typical use in the app |
|----------|------|-----|------------------------|
| `--color-light-fuschia` | Light Fuschia | `#F588FF` | Error text on dark |
| `--color-plum` | Plum | `#C21178` | Error text and danger buttons on light |
| `--color-violet` | Violet | `#5400DC` | Rare emphasis |
| `--color-electric-green` | Electric Green | `#46E94A` | Success badges |
| `--color-yellow` | Yellow | `#FFCF38` | Warning / pending badges |
| `--color-azure` | Azure Blue | `#0083FF` | Rare emphasis |
| `--color-cobalt` | Cobalt Blue | `#0027CD` | Links on light backgrounds |

### 2.4 Signature (Primary) gradient

```css
--gradient-primary: linear-gradient(90deg, #37B7F9 0%, #8019BE 50%, #FF6B88 100%);
```

Blue `#37B7F9` → purple `#8019BE` → coral `#FF6B88`. Use it for:
- hero banners (login, dashboard welcome)
- thin accent bars or rules (e.g. a 4px strip at the top of a card or header)
- the active-tab underline and progress bars

Rules:
- **Never put body text directly on the gradient.** It is too light in places to read. Put text on black or white next to it.
- On **dark** backgrounds the gradient can glow freely. On **light** backgrounds use it **sparingly**: one bar or rule per section.

### 2.5 Neutrals

| Variable | Hex | Use for |
|----------|-----|---------|
| `--color-grey-100` | `#F5F5F5` | Alternate rows and subtle panels on light |
| `--color-grey-300` | `#D9D9D9` | Borders on light |
| `--color-grey-500` | `#8C8C8C` | Disabled text |
| `--color-grey-600` | `#4D4D4D` | Muted / helper text on light |
| `--color-grey-400` | `#B3B3B3` | Muted / helper text on dark |
| `--color-grey-800` | `#333333` | Borders on dark |
| `--color-grey-900` | `#121212` | Cards on dark |

> Check these neutral values against the official neutrals in `references/visual-identity.md` and update them if they differ.

### 2.6 Readability rules (important)

Some brand colours are bright, so follow this table to keep text readable:

| Colour | ✅ OK | ❌ Not OK |
|--------|-------|-----------|
| Sky Blue `#2ACCFF`, Electric Green, Yellow | As a **background with black text**; as text on **black** | As text on white (too faint) |
| Purple `#A634FF` | Large text or icons on white or black | Small body text |
| Fuschia `#FF4398` | Background with black text; text on black | Text on white |
| Plum, Cobalt, Violet | Text on white | Text on black |
| Light Fuschia `#F588FF` | Text on black | Text on white |

---

## 3. Light vs Dark Sections

Both are fully on-brand. Choose based on **what the section is for**:

| Use **DARK** (black) when the moment is about… | Use **LIGHT** (white) when the moment is about… |
|-----------------------------------------------|-------------------------------------------------|
| Impact, vision, welcome | Clarity and lots of information |
| Login / register page | Tables (bookings, orders, payments, users) |
| Dashboard welcome banner and big stats | Forms (booking, grievance, profile) |
| Section banners at the top of a module page | Admin lists and management screens |
| Empty "get started" hero areas | Receipts, details pages, anything printed |

**What flips between them:** only the background, the text colour and the logo variant. Fonts, palette, spacing and components stay the same.

| | Light section | Dark section |
|-|---------------|--------------|
| Background | `#FFFFFF` | `#000000` |
| Text | `#000000` / `#1A1A1A` | `#FFFFFF` |
| Logo | black logo | white logo |
| Colour use | in chips, headers and rules; gradient sparingly | as glowing accents; gradient freely |
| Primary button | black with white text | white with black text |

**How to use it in code:** pages are light by default. Add the class `theme-dark` to any section (or to `<body>` for a fully dark page such as login):

```html
<section class="theme-dark hero">
  <h1>Welcome back, Priya</h1>
  <p class="stat-number">3</p><p class="stat-label">Upcoming bookings</p>
</section>
<section>  <!-- light by default -->
  <table class="table">...</table>
</section>
```

Inside your CSS, always use the **semantic variables** (`--bg`, `--surface`, `--text`, `--text-muted`, `--border`, `--link`), so the same CSS works on both light and dark.

---

## 4. Typography

### 4.1 Which font

This is a **website/web app**, so the brand rule is **Circular Std**.

| Font | Use in this app | Variable |
|------|-----------------|----------|
| **Circular Std** | **Everything**: headings, body, buttons, forms, tables, list/step numbers | `--font-primary` |
| **Playfair** (serif) | **Only** big number highlights and callouts, e.g. a dashboard stat ("3 bookings"), an admin total ("₹12,450"), a chart figure. Always paired with a Circular label. | `--font-highlight` |
| Arial | Fallback only, if Circular can't load. Also used for any emails the app sends. | (in the font stack) |
| Inter | **Not used** in the app; it is for video and social graphics | — |

- ❌ Never use Playfair for list, agenda or step numbers (01 / 02 / 03), table numbers, prices in lists or body text. Those stay in Circular.
- Font files go in `frontend/assets/fonts/` and are loaded with `@font-face` in `styles.css`. Circular Std is a licensed font, so get the approved web-font files from the brand team.

### 4.2 Sizes & weights

| Variable | Size | Weight | Use for |
|----------|------|--------|---------|
| `--font-size-small` | `12px` | 400 | Hints, dates, badges |
| `--font-size-label` | `14px` | 500 | Labels, table text |
| `--font-size-body` | `16px` | 400 | Normal text, inputs, buttons (500) |
| `--font-size-h3` | `20px` | 700 | Card titles |
| `--font-size-h2` | `24px` | 700 | Section titles |
| `--font-size-h1` | `32px` | 700 | Page title (one per page) |
| `--font-size-stat` | `48px` | 700 (Playfair) | Big number highlights only |

**Sentence case** for titles and buttons: "Book a slot", not "BOOK A SLOT" or "Book A Slot".

---

## 5. App Name, Logo & Tagline

### 5.1 App name

| Where | Write it as |
|-------|-------------|
| Full name | **O/ Park-N-Chow** |
| On screen (header, login page) | The **O/ logo image** followed by the text **Park-N-Chow** (see §5.3) |
| Plain text (page `<title>`, emails, documents) | `O/ Park-N-Chow`, e.g. `<title>Food · O/ Park-N-Chow</title>` |
| Code, file and folder names | `park-n-chow` (kebab-case), e.g. `park-n-chow-backend` |

- Always write **Park-N-Chow** with capital P, N and C, joined by hyphens. Never "Park n Chow", "ParkNChow" or "PARK-N-CHOW".
- On screen, never type "O/" as text next to the logo image; the image *is* the "O/".

### 5.2 Logo files

| File | Location | Use on |
|------|----------|--------|
| `oi-logo-black.png` (150 × 93 px, transparent) | `frontend/assets/logos/` | **Light** sections (white backgrounds) |
| `oi-logo-white.png` *(to be added)* | `frontend/assets/logos/` | **Dark** sections (black backgrounds) |

> Until `oi-logo-white.png` is added, dark sections may use the black file with the `.brand-logo-on-dark` class, which turns it pure white (`filter: brightness(0) invert(1)`). Replace it with the official white file as soon as it is available.

### 5.3 Logo rules

| Rule | Detail |
|------|--------|
| Approved files only | Use only the files in `frontend/assets/logos/`. Never redraw, retype or screenshot the logo. |
| Colours | **Black on light, white on dark.** These are the only two approved versions. |
| Minimum size | **70px wide** on screen (`.brand-logo`). |
| Clear space | Keep empty space around the logo; nothing (text, buttons, edges) may come closer than `--space-md` (16px). |
| Don'ts | Don't recolour it (no gradient, blue or other colours), stretch or squash it, add shadows/glows/effects, crowd it, rotate it, or place it on a busy background or the gradient. |
| App name text | "Park-N-Chow" sits **to the right** of the logo in Circular Std, weight 700, `--font-size-h3`, colour `--text`, separated by the clear space. Never merge the text into the image. |
| Where | Top-left of the app header; centred above the login and register forms. |

> **Brand check:** the Orion brand rules say the "O/" mark should not be used alone except in approved pre-made artwork. Because our app name uses the "O/" mark, confirm this usage with the brand/marketing team before the app is shared widely.

### 5.4 Code

```html
<!-- Light section (default) -->
<a href="dashboard.html" class="brand" aria-label="O/ Park-N-Chow home">
  <img src="../assets/logos/oi-logo-black.png" alt="O/" class="brand-logo" />
  <span class="brand-app-name">Park-N-Chow</span>
</a>

<!-- Dark section -->
<section class="theme-dark">
  <a href="dashboard.html" class="brand" aria-label="O/ Park-N-Chow home">
    <img src="../assets/logos/oi-logo-black.png" alt="O/" class="brand-logo brand-logo-on-dark" />
    <span class="brand-app-name">Park-N-Chow</span>
  </a>
</section>
```

(From `index.html`, which sits at the root of `frontend/`, the path is `assets/logos/oi-logo-black.png`.)

### 5.5 Tagline

*Envision what's next. Build what matters.* Use it on the login page (below the app name) and in the footer. Write it exactly as shown, and never change the words.

---

## 6. Spacing, Corners & Shadows

| Variable | Value | Use for |
|----------|-------|---------|
| `--space-xs` | `4px` | Between icon and text |
| `--space-sm` | `8px` | Inside small elements |
| `--space-md` | `16px` | Between form fields, inside cards on mobile |
| `--space-lg` | `24px` | Inside cards, between cards |
| `--space-xl` | `32px` | Between page sections |
| `--radius-sm` | `4px` | Badges |
| `--radius-md` | `8px` | Buttons, inputs |
| `--radius-lg` | `12px` | Cards, popups |
| `--shadow` | `0 2px 8px rgba(0,0,0,0.08)` | Cards on light (no shadows on dark; use borders) |

---

## 7. Common Elements (classes in `styles.css`)

### Buttons
| Class | On light | On dark | Use for |
|-------|----------|---------|---------|
| `.btn .btn-primary` | Black, white text | White, black text | The main action (one per section): "Book slot", "Pay now" |
| `.btn .btn-secondary` | Black outline, black text | White outline, white text | Other actions: "Cancel", "Back" |
| `.btn .btn-danger` | Plum, white text | Fuschia, black text | Delete / cancel booking |
| `.btn:disabled` | Grey, not clickable | Grey, not clickable | While saving, or when not allowed |

Buttons are 40px tall with `--radius-md` corners, Circular at 16px / weight 500. Hover slightly lightens the background; focus shows a **Sky Blue** outline.

### Form fields
| Class | Use |
|-------|-----|
| `.form-group` | Wraps a label + input + error |
| `.label` | Label above the field (put `*` on required fields) |
| `.input`, `.select`, `.textarea` | 40px tall, `--border` border; on focus a black (light) or white (dark) border with a Sky Blue glow |
| `.input-error` | Error-coloured border on an invalid field |
| `.error-text` | Small error text below the field (Plum on light, Light Fuschia on dark) |

### Cards, tables, stats & badges
| Class | Use |
|-------|-----|
| `.card` | Box with `--radius-lg` and `--space-lg` padding: white with shadow on light, `#121212` with border on dark |
| `.card-accent` | Adds a 4px signature-gradient bar at the top of a card (max one per section on light) |
| `.table` | Tables: black header row with white text, light grey row borders, light grey hover |
| `.stat-number` + `.stat-label` | A big Playfair number with a small Circular label beneath, for dashboard/admin highlights |
| `.chip` | Small Sky Blue pill with black text for categories and filters (e.g. "Breakfast", "Veg") |
| `.badge` + `.badge-success` / `-warning` / `-danger` / `-info` / `-neutral` | Status labels (see §8) |

### Messages
| Class | Use |
|-------|-----|
| `.message .message-success` | "Slot booked successfully." |
| `.message .message-error` | "Something went wrong. Please try again." |
| `.message .message-info` | Tips, "No bookings yet." |

Messages have a neutral background with a 4px coloured left border (green / plum or fuschia / sky blue). Use `showMessage(text, type)` from `js/common/ui.js`.

### Charts (if any)
Series colours in order: Sky Blue → Purple → Fuschia → then accents (Electric Green, Yellow, Azure). Chart figures and big numbers may use Playfair; axis labels and legends use Circular.

---

## 8. Status Colours (same in every module)

Always use `statusBadge(status)` from `ui.js`. All badges use a **solid colour background with black text**, so they read on both light and dark.

| Badge | Background | Statuses |
|-------|-----------|----------|
| `badge-success` | Electric Green `#46E94A` | `CONFIRMED`, `PAID`, `DELIVERED`, `RESOLVED` |
| `badge-warning` | Yellow `#FFCF38` | `PENDING`, `IN_PROGRESS`, `PREPARING` |
| `badge-danger` | Fuschia `#FF4398` | `CANCELLED`, `FAILED`, `REJECTED` |
| `badge-info` | Sky Blue `#2ACCFF` | `OPEN` |
| `badge-neutral` | Grey `#D9D9D9` | `COMPLETED` |

Badge text is shown in normal words: `IN_PROGRESS` → "In progress".

---

## 9. Formats & Writing

| What | Show as | Helper in `ui.js` |
|------|---------|-------------------|
| Money | `₹1,250.00` | `formatCurrency(1250)` |
| Date | `15 Dec 2026` | `formatDate(iso)` |
| Date & time | `15 Dec 2026, 07:10 PM` | `formatDateTime(iso)` |
| Phone | `+91 98765 43210` | `formatPhone('9876543210')` |

Keep messages short and friendly, and say what to do next:
- ✅ "This slot is already booked. Please choose another time."
- ❌ "Error 409"

---

## 10. Starter `styles.css`

This is the shared file everyone links. Only the project lead edits it.

```css
/* ===== Fonts (licensed files from the brand team) ===== */
@font-face { font-family: 'Circular Std'; src: url('../assets/fonts/CircularStd-Book.woff2') format('woff2'); font-weight: 400; font-display: swap; }
@font-face { font-family: 'Circular Std'; src: url('../assets/fonts/CircularStd-Medium.woff2') format('woff2'); font-weight: 500; font-display: swap; }
@font-face { font-family: 'Circular Std'; src: url('../assets/fonts/CircularStd-Bold.woff2') format('woff2'); font-weight: 700; font-display: swap; }
@font-face { font-family: 'Playfair Display'; src: url('../assets/fonts/PlayfairDisplay-Bold.woff2') format('woff2'); font-weight: 700; font-display: swap; }

/* ===== Brand palette: the ONLY place colour codes are written ===== */
:root {
  /* Foundation */
  --color-black: #000000;
  --color-white: #ffffff;
  --color-near-black: #1a1a1a;

  /* Secondary (priority order) */
  --color-secondary-1: #2accff; /* Bright Sky Blue */
  --color-secondary-2: #a634ff; /* Purple */
  --color-secondary-3: #ff4398; /* Fuschia */

  /* Accents (sparingly) */
  --color-light-fuschia: #f588ff;
  --color-plum: #c21178;
  --color-violet: #5400dc;
  --color-electric-green: #46e94a;
  --color-yellow: #ffcf38;
  --color-azure: #0083ff;
  --color-cobalt: #0027cd;

  /* Signature gradient */
  --gradient-primary: linear-gradient(90deg, #37b7f9 0%, #8019be 50%, #ff6b88 100%);

  /* Neutrals (confirm against brand neutrals) */
  --color-grey-100: #f5f5f5;
  --color-grey-300: #d9d9d9;
  --color-grey-400: #b3b3b3;
  --color-grey-500: #8c8c8c;
  --color-grey-600: #4d4d4d;
  --color-grey-800: #333333;
  --color-grey-900: #121212;

  /* Fonts */
  --font-primary: 'Circular Std', Arial, sans-serif;
  --font-highlight: 'Playfair Display', Georgia, serif;
  --font-size-small: 12px;
  --font-size-label: 14px;
  --font-size-body: 16px;
  --font-size-h3: 20px;
  --font-size-h2: 24px;
  --font-size-h1: 32px;
  --font-size-stat: 48px;

  /* Spacing, corners, shadow */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --shadow: 0 2px 8px rgba(0, 0, 0, 0.08);

  /* ===== Semantic variables: LIGHT (default). Use these in your CSS. ===== */
  --bg: var(--color-white);
  --surface: var(--color-white);
  --surface-alt: var(--color-grey-100);
  --text: var(--color-near-black);
  --text-muted: var(--color-grey-600);
  --border: var(--color-grey-300);
  --link: var(--color-cobalt);
  --focus: var(--color-secondary-1);
  --error: var(--color-plum);
  --btn-primary-bg: var(--color-black);
  --btn-primary-text: var(--color-white);
  --btn-primary-hover: var(--color-grey-800);
  --btn-danger-bg: var(--color-plum);
  --btn-danger-text: var(--color-white);
  --card-shadow: var(--shadow);
}

/* ===== Semantic variables: DARK ===== */
.theme-dark {
  --bg: var(--color-black);
  --surface: var(--color-grey-900);
  --surface-alt: var(--color-near-black);
  --text: var(--color-white);
  --text-muted: var(--color-grey-400);
  --border: var(--color-grey-800);
  --link: var(--color-secondary-1);
  --error: var(--color-light-fuschia);
  --btn-primary-bg: var(--color-white);
  --btn-primary-text: var(--color-black);
  --btn-primary-hover: var(--color-grey-300);
  --btn-danger-bg: var(--color-secondary-3);
  --btn-danger-text: var(--color-black);
  --card-shadow: none;
  background: var(--bg);
  color: var(--text);
}

/* ===== Base ===== */
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: var(--font-primary);
  font-size: var(--font-size-body);
  color: var(--text);
  background: var(--bg);
}
h1 { font-size: var(--font-size-h1); font-weight: 700; }
h2 { font-size: var(--font-size-h2); font-weight: 700; }
h3 { font-size: var(--font-size-h3); font-weight: 700; }
a { color: var(--link); }
:focus-visible { outline: 2px solid var(--focus); outline-offset: 2px; }

/* ===== Brand ===== */
.brand { display: inline-flex; align-items: center; gap: var(--space-md); text-decoration: none; color: var(--text); }
.brand-logo { width: 70px; height: auto; }
.brand-logo-on-dark { filter: brightness(0) invert(1); } /* temporary until oi-logo-white.png is added */
.brand-app-name { font-size: var(--font-size-h3); font-weight: 700; }
.tagline { color: var(--text-muted); font-size: var(--font-size-label); }
.gradient-bar { height: 4px; background: var(--gradient-primary); border: 0; }

/* ===== Buttons ===== */
.btn {
  height: 40px;
  padding: 0 var(--space-md);
  border: 1px solid transparent;
  border-radius: var(--radius-md);
  font-family: inherit;
  font-size: var(--font-size-body);
  font-weight: 500;
  cursor: pointer;
}
.btn-primary { background: var(--btn-primary-bg); color: var(--btn-primary-text); }
.btn-primary:hover { background: var(--btn-primary-hover); }
.btn-secondary { background: transparent; color: var(--text); border-color: var(--text); }
.btn-secondary:hover { background: var(--surface-alt); }
.btn-danger { background: var(--btn-danger-bg); color: var(--btn-danger-text); }
.btn:disabled { background: var(--color-grey-300); color: var(--color-grey-500); border-color: transparent; cursor: not-allowed; }

/* ===== Forms ===== */
.form-group { display: flex; flex-direction: column; gap: var(--space-xs); margin-bottom: var(--space-md); }
.label { font-size: var(--font-size-label); font-weight: 500; }
.input, .select, .textarea {
  height: 40px;
  padding: 0 var(--space-sm);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  font-family: inherit;
  font-size: var(--font-size-body);
  color: var(--text);
  background: var(--surface);
}
.textarea { height: auto; min-height: 96px; padding: var(--space-sm); }
.input:focus, .select:focus, .textarea:focus {
  outline: none;
  border-color: var(--text);
  box-shadow: 0 0 0 3px var(--focus);
}
.input-error { border-color: var(--error); }
.error-text { font-size: var(--font-size-small); color: var(--error); }

/* ===== Cards & stats ===== */
.card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  box-shadow: var(--card-shadow);
  padding: var(--space-lg);
}
.card-accent { position: relative; overflow: hidden; }
.card-accent::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 4px; background: var(--gradient-primary); }
.stat-number { font-family: var(--font-highlight); font-size: var(--font-size-stat); font-weight: 700; margin: 0; }
.stat-label { font-size: var(--font-size-label); color: var(--text-muted); margin: 0; }
.chip {
  display: inline-block;
  padding: 2px var(--space-sm);
  border-radius: 999px;
  background: var(--color-secondary-1);
  color: var(--color-black);
  font-size: var(--font-size-small);
  font-weight: 500;
}

/* ===== Table ===== */
.table { width: 100%; border-collapse: collapse; background: var(--surface); font-size: var(--font-size-label); }
.table th { text-align: left; background: var(--color-black); color: var(--color-white); font-weight: 500; }
.table th, .table td { padding: var(--space-sm) var(--space-md); border-bottom: 1px solid var(--border); }
.table tr:hover td { background: var(--surface-alt); }

/* ===== Badges (black text on solid colour: works on light and dark) ===== */
.badge { display: inline-block; padding: 2px var(--space-sm); border-radius: var(--radius-sm); font-size: var(--font-size-small); font-weight: 500; color: var(--color-black); }
.badge-success { background: var(--color-electric-green); }
.badge-warning { background: var(--color-yellow); }
.badge-danger  { background: var(--color-secondary-3); }
.badge-info    { background: var(--color-secondary-1); }
.badge-neutral { background: var(--color-grey-300); }

/* ===== Messages ===== */
.message { padding: var(--space-sm) var(--space-md); border-radius: var(--radius-md); margin-bottom: var(--space-md); background: var(--surface-alt); color: var(--text); border-left: 4px solid; }
.message-success { border-left-color: var(--color-electric-green); }
.message-error   { border-left-color: var(--error); }
.message-info    { border-left-color: var(--color-secondary-1); }
```

---

## 11. Quick check before your PR

- [ ] `styles.css` is linked first on my page
- [ ] No colour codes in my own CSS, only `var(--...)` (prefer the semantic ones: `--bg`, `--text`, `--border`...)
- [ ] Black and white lead; colour is used as an accent, in priority order (Sky Blue → Purple → Fuschia)
- [ ] Each section is deliberately light or dark (`theme-dark`), not mixed at random
- [ ] No body text sits on the gradient; the gradient is used sparingly on light sections
- [ ] Circular for all text; Playfair **only** for big stat numbers (never for list or step numbers)
- [ ] Logo: approved file, black on light / white on dark, ® attached, ≥ 70px wide, clear space kept, not recoloured
- [ ] Buttons, inputs, cards, tables and badges use the common classes; only one `.btn-primary` per section
- [ ] Statuses use `statusBadge()`; money and dates use the `ui.js` formatters
- [ ] The page looks fine on a phone-sized screen (about 360px wide)
