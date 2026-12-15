# DESIGN.md — Brahm Women Marketplace

## 1. Visual Theme & Atmosphere

**Design Philosophy**: "Curated Elegance Meets Accessible Empowerment"

A premium fashion/beauty marketplace aesthetic adapted for women's economic empowerment. Think: **Nykaa's editorial polish** + **Myntra's discovery ease** + **Pernia's boutique intimacy** + **Garmentory's curator voice**.

**Atmosphere Keywords**:
- Editorial sophistication (not template-y)
- Warm credibility (trust through design quality)
- Spacious breathing room (products/sellers shine)
- Subtle motion that guides, not distracts
- Feminine without being pink/cliché

**One-Line Tone**: "A Vogue-worthy platform where every woman's business gets a beautiful stage."

**Visual Metaphors**:
- Magazine editorial layouts → Bento grids for categories
- Boutique window displays → Seller profile hero sections
- Curator's notes → Micro-copy with personality
- Runway spotlight → Hover spotlight on cards

---

## 2. Color Palette & Roles

### CSS Variables (all values in `:root`)

```css
:root {
  /* === BRAND — Warm Terracotta/Clay (Earthy, grounded, artisanal) === */
  --brand-50:  #fef7f5;
  --brand-100: #fdecd9;
  --brand-200: #fad6b8;
  --brand-300: #f6b888;
  --brand-400: #f19356;
  --brand-500: #ec722d;  /* PRIMARY — CTAs, active states, key accents */
  --brand-600: #dd5a1a;  /* PRIMARY HOVER */
  --brand-700: #b84514;
  --brand-800: #923715;
  --brand-900: #752e13;
  --brand-950: #3e1509;

  /* RGB for rgba() usage */
  --brand-500-rgb: 236, 114, 45;
  --brand-600-rgb: 221, 90, 26;

  /* === ACCENT — Soft Gold/Champagne (Premium, celebratory, subtle) === */
  --accent-50:  #fefce8;
  --accent-100: #fef3c7;
  --accent-200: #fde68a;
  --accent-300: #fcd34d;
  --accent-400: #fbbf24;
  --accent-500: #f59e0b;  /* ACCENT — Badges, highlights, featured */
  --accent-600: #d97706;
  --accent-700: #b45309;
  --accent-800: #92400e;
  --accent-900: #78350f;
  --accent-500-rgb: 245, 158, 11;

  /* === NEUTRAL — Warm Stone (Editorial, readable, sophisticated) === */
  --neutral-50:  #fafaf9;
  --neutral-100: #f5f5f4;
  --neutral-200: #e7e5e4;
  --neutral-300: #d6d3d1;
  --neutral-400: #a8a29e;
  --neutral-500: #78716c;
  --neutral-600: #57534e;
  --neutral-700: #44403c;
  --neutral-800: #292524;
  --neutral-900: #1c1917;
  --neutral-950: #0c0a09;

  /* === SEMANTIC === */
  --success-500:  #059669;  --success-500-rgb: 5, 150, 105;
  --success-100:  #d1fae5;
  --warning-500:  #d97706;  --warning-500-rgb: 217, 119, 6;
  --warning-100:  #fef3c7;
  --error-500:    #dc2626;  --error-500-rgb: 220, 38, 38;
  --error-100:    #fee2e2;
  --info-500:     #2563eb;  --info-500-rgb: 37, 99, 235;
  --info-100:     #dbeafe;

  /* === SURFACE & BACKGROUND === */
  --bg-primary:    var(--neutral-50);      /* Main page background */
  --bg-secondary:  #ffffff;                /* Cards, modals, dropdowns */
  --bg-tertiary:   var(--neutral-100);     /* Subtle sections, inputs */
  --bg-inverse:    var(--neutral-900);     /* Footer, dark sections */
  --bg-brand-wash: var(--brand-50);        /* Brand-tinted sections */

  --surface-elevated: #ffffff;
  --surface-sunken:   var(--neutral-100);

  /* === BORDER === */
  --border-subtle:  var(--neutral-200);
  --border-default: var(--neutral-300);
  --border-strong:  var(--neutral-400);
  --border-focus:   var(--brand-500);
  --border-error:   var(--error-500);

  /* === TEXT === */
  --text-primary:   var(--neutral-900);
  --text-secondary: var(--neutral-600);
  --text-tertiary:  var(--neutral-500);
  --text-inverse:   #ffffff;
  --text-brand:     var(--brand-700);
  --text-link:      var(--brand-600);
  --text-link-hover: var(--brand-700);

  /* === SHADOWS (Warm, diffused) === */
  --shadow-xs:  0 1px 2px 0 rgb(28 25 23 / 0.04);
  --shadow-sm:  0 1px 3px 0 rgb(28 25 23 / 0.06), 0 1px 2px -1px rgb(28 25 23 / 0.06);
  --shadow-md:  0 4px 8px -2px rgb(28 25 23 / 0.07), 0 2px 4px -2px rgb(28 25 23 / 0.05);
  --shadow-lg:  0 12px 24px -4px rgb(28 25 23 / 0.08), 0 4px 8px -4px rgb(28 25 23 / 0.05);
  --shadow-xl:  0 20px 40px -8px rgb(28 25 23 / 0.10), 0 8px 16px -8px rgb(28 25 23 / 0.06);
  --shadow-2xl: 0 32px 64px -12px rgb(28 25 23 / 0.12);
  --shadow-glow: 0 0 0 1px rgb(236 114 45 / 0.08), 0 0 24px -4px rgb(236 114 45 / 0.15);

  /* Focus ring */
  --focus-ring: 0 0 0 3px rgb(236 114 45 / 0.25);
}

/* Dark mode — refined, not inverted */
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg-primary:    var(--neutral-950);
    --bg-secondary:  var(--neutral-900);
    --bg-tertiary:   var(--neutral-800);
    --bg-inverse:    var(--neutral-50);
    --bg-brand-wash: var(--brand-950);

    --surface-elevated: var(--neutral-900);
    --surface-sunken:   var(--neutral-800);

    --border-subtle:  var(--neutral-800);
    --border-default: var(--neutral-700);
    --border-strong:  var(--neutral-600);

    --text-primary:   var(--neutral-50);
    --text-secondary: var(--neutral-400);
    --text-tertiary:  var(--neutral-500);
    --text-brand:     var(--brand-300);

    --shadow-xs:  0 1px 2px 0 rgb(0 0 0 / 0.2);
    --shadow-sm:  0 1px 3px 0 rgb(0 0 0 / 0.3), 0 1px 2px -1px rgb(0 0 0 / 0.2);
    --shadow-md:  0 4px 8px -2px rgb(0 0 0 / 0.35), 0 2px 4px -2px rgb(0 0 0 / 0.2);
    --shadow-lg:  0 12px 24px -4px rgb(0 0 0 / 0.4), 0 4px 8px -4px rgb(0 0 0 / 0.25);
    --shadow-xl:  0 20px 40px -8px rgb(0 0 0 / 0.45), 0 8px 16px -8px rgb(0 0 0 / 0.3);
    --shadow-glow: 0 0 0 1px rgb(236 114 45 / 0.15), 0 0 32px -4px rgb(236 114 45 / 0.2);

    --focus-ring: 0 0 0 3px rgb(236 114 45 / 0.35);
  }
}
```

### Color Roles Summary

| Role | Token | Usage |
|------|-------|-------|
| Primary Action | `--brand-500` / `--brand-600` | Primary buttons, active nav, key links |
| Primary Subtle | `--brand-50` / `--brand-100` | Tag backgrounds, selected states, washes |
| Accent/Highlight | `--accent-500` / `--accent-100` | Featured badges, price highlights, verification |
| Success | `--success-500` / `--success-100` | Approved status, positive metrics |
| Warning | `--warning-500` / `--warning-100` | Pending status, attention needed |
| Error | `--error-500` / `--error-100` | Rejected status, destructive actions |
| Body Background | `--bg-primary` | Page background |
| Card Background | `--bg-secondary` | All cards, modals, dropdowns |
| Section Alternate | `--bg-tertiary` | Alternate section bands |
| Text Primary | `--text-primary` | Headings, body text |
| Text Muted | `--text-secondary` | Descriptions, meta, placeholders |
| Text Subtle | `--text-tertiary` | Timestamps, helper text |
| Borders | `--border-subtle` / `--border-default` | Cards, inputs, dividers |

---

## 3. Typography Rules

### Font Families

```css
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500&family=DM+Sans:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap');

:root {
  /* Display — Editorial serif for headlines, brand moments */
  --font-display: 'Playfair Display', 'Georgia', 'Times New Roman', serif;
  
  /* Body — Humanist sans for UI, readable at small sizes */
  --font-body: 'DM Sans', 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  
  /* Mono — Code, numbers, technical */
  --font-mono: 'JetBrains Mono', 'Fira Code', 'SF Mono', monospace;
}
```

### Type Scale (Fluid, clamp-based)

| Role | Mobile | Desktop | CSS |
|------|--------|---------|-----|
| Display XL (Hero) | clamp(48px, 8vw, 80px) | clamp(56px, 7vw, 96px) | `--text-display-xl` |
| Display LG (Section Hero) | clamp(36px, 6vw, 56px) | clamp(40px, 5vw, 64px) | `--text-display-lg` |
| Display MD (Card Title) | clamp(24px, 3.5vw, 32px) | clamp(28px, 3vw, 36px) | `--text-display-md` |
| Display SM (Subtitle) | clamp(20px, 2.5vw, 24px) | clamp(22px, 2vw, 28px) | `--text-display-sm` |
| Heading 1 | 32px / 1.2 | 36px / 1.2 | `--text-h1` |
| Heading 2 | 28px / 1.25 | 30px / 1.25 | `--text-h2` |
| Heading 3 | 24px / 1.3 | 26px / 1.3 | `--text-h3` |
| Heading 4 | 20px / 1.35 | 22px / 1.35 | `--text-h4` |
| Body LG | 18px / 1.7 | 18px / 1.7 | `--text-body-lg` |
| Body MD | 16px / 1.65 | 16px / 1.65 | `--text-body-md` |
| Body SM | 14px / 1.6 | 14px / 1.6 | `--text-body-sm` |
| Caption | 13px / 1.5 | 13px / 1.5 | `--text-caption` |
| Micro | 12px / 1.5 | 12px / 1.5 | `--text-micro` |

### Font Weight Map

| Semantic | Weight | Usage |
|----------|--------|-------|
| `--fw-light` | 400 (Display italic) | Hero subhead, pull quotes |
| `--fw-regular` | 400 | Body, long form |
| `--fw-medium` | 500 | UI labels, button text, emphasis |
| `--fw-semibold` | 600 | Headings, strong emphasis |
| `--fw-bold` | 700 | Hero titles, key numbers |

### Text Decoration Rules (per text-decoration-rules.md)

| Element | Gradient? | Shadow? | Rule |
|---------|-----------|---------|------|
| Hero H1 | ✅ Yes (brand→accent) | ✅ Subtle drop | Primary brand moment |
| Section H2 | ❌ No | ❌ No | Editorial clarity |
| Card Title | ❌ No | ❌ No | Product focus |
| Button Text | ❌ No | ❌ No | Legibility |
| Price | ❌ No | ❌ No | Clarity |
| Badge | ❌ No | ❌ No | Clarity |
| Stat Number | ✅ Subtle (brand) | ❌ No | Data highlight |
| Pull Quote | ✅ Italic + brand | ❌ No | Editorial voice |

**Gradient Definition**:
```css
--gradient-brand: linear-gradient(135deg, var(--brand-600) 0%, var(--brand-800) 100%);
--gradient-brand-accent: linear-gradient(135deg, var(--brand-500) 0%, var(--accent-500) 100%);
--gradient-text-brand: background: var(--gradient-brand); -webkit-background-clip: text; background-clip: text; color: transparent;
```

### Prohibited
- ❌ Pure black `#000` / pure white `#fff` for text (use neutral scale)
- ❌ `font-weight: 300` or lighter (readability)
- ❌ Letter-spacing > 0.05em on body text
- ❌ Line-height < 1.5 on body text
- ❌ Emoji in UI (use lucide icons)

---

## 4. Component Stylings

### 4.1 Buttons

```css
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  font-family: var(--font-body);
  font-weight: 500;
  border-radius: 12px;
  transition: all 180ms cubic-bezier(0.4, 0, 0.2, 1);
  cursor: pointer;
  border: 2px solid transparent;
  text-decoration: none;
  white-space: nowrap;
  position: relative;
  overflow: hidden;
}

.btn:focus-visible {
  outline: none;
  box-shadow: var(--focus-ring);
}

.btn:active { transform: scale(0.98); }
.btn:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }

/* === PRIMARY — Brand === */
.btn-primary {
  background: var(--brand-500);
  color: #fff;
  border-color: var(--brand-500);
  box-shadow: 0 4px 14px -4px rgb(var(--brand-500-rgb) / 0.4);
}
.btn-primary:hover:not(:disabled) {
  background: var(--brand-600);
  border-color: var(--brand-600);
  box-shadow: 0 6px 20px -4px rgb(var(--brand-500-rgb) / 0.5);
  transform: translateY(-1px);
}

/* === SECONDARY — Neutral === */
.btn-secondary {
  background: var(--neutral-100);
  color: var(--neutral-900);
  border-color: var(--neutral-200);
}
.btn-secondary:hover:not(:disabled) {
  background: var(--neutral-200);
  border-color: var(--neutral-300);
}

/* === OUTLINE — Brand stroke === */
.btn-outline {
  background: transparent;
  color: var(--brand-600);
  border-color: var(--brand-500);
}
.btn-outline:hover:not(:disabled) {
  background: var(--brand-50);
  color: var(--brand-700);
  border-color: var(--brand-600);
}

/* === GHOST — Minimal === */
.btn-ghost {
  background: transparent;
  color: var(--neutral-600);
  border-color: transparent;
  padding: 0.5rem 1rem;
}
.btn-ghost:hover:not(:disabled) {
  background: var(--neutral-100);
  color: var(--neutral-900);
}

/* === DANGER === */
.btn-danger {
  background: var(--error-500);
  color: #fff;
  border-color: var(--error-500);
}
.btn-danger:hover:not(:disabled) {
  background: #b91c1c;
  border-color: #b91c1c;
}

/* === WHATSAPP — Green === */
.btn-whatsapp {
  background: #10b981;
  color: #fff;
  border-color: #10b981;
  box-shadow: 0 4px 14px -4px rgb(16 185 129 / 0.4);
}
.btn-whatsapp:hover:not(:disabled) {
  background: #059669;
  border-color: #059669;
}

/* === SIZES === */
.btn-sm { padding: 0.5rem 1rem; font-size: 13px; gap: 0.375rem; }
.btn-md { padding: 0.75rem 1.5rem; font-size: 14px; gap: 0.5rem; }
.btn-lg { padding: 1rem 2rem; font-size: 16px; gap: 0.625rem; }
.btn-xl { padding: 1.25rem 2.5rem; font-size: 18px; gap: 0.75rem; }

/* === ICON-ONLY === */
.btn-icon { padding: 0.625rem; border-radius: 10px; }
.btn-icon.btn-sm { padding: 0.375rem; }
.btn-icon.btn-lg { padding: 0.875rem; }

/* === LOADING STATE === */
.btn-loading { pointer-events: none; }
.btn-loading .btn-text { opacity: 0; }
.btn-loading::after {
  content: "";
  position: absolute;
  width: 1.25em;
  height: 1.25em;
  border: 2px solid currentColor;
  border-right-color: transparent;
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
```

### 4.2 Cards

```css
.card {
  background: var(--bg-secondary);
  border-radius: 16px;
  transition: all 220ms cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

/* === ELEVATED (default product/seller card) === */
.card-elevated {
  border: 1px solid var(--border-subtle);
  box-shadow: var(--shadow-sm);
}
.card-elevated:hover {
  box-shadow: var(--shadow-xl);
  border-color: var(--border-default);
  transform: translateY(-4px);
}

/* === OUTLINED (category, feature cards) === */
.card-outlined {
  border: 2px solid var(--border-subtle);
  box-shadow: none;
}
.card-outlined:hover {
  border-color: var(--brand-300);
  box-shadow: var(--shadow-lg);
}

/* === FILLED (section backgrounds, stats) === */
.card-filled {
  background: var(--bg-tertiary);
  border: 1px solid transparent;
}
.card-filled:hover {
  background: var(--neutral-200);
  box-shadow: var(--shadow-md);
}

/* === GLASS (overlays, hero cards) === */
.card-glass {
  background: rgba(255,255,255,0.8);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255,255,255,0.4);
  box-shadow: var(--shadow-lg);
}
@media (prefers-color-scheme: dark) {
  .card-glass {
    background: rgba(28,25,23,0.8);
    border: 1px solid rgba(255,255,255,0.08);
  }
}

/* === PADDING VARIANTS === */
.card-pad-none { padding: 0; }
.card-pad-sm { padding: 1rem; }
.card-pad-md { padding: 1.5rem; }
.card-pad-lg { padding: 2rem; }
.card-pad-xl { padding: 2.5rem; }

/* === INTERACTIVE (clickable cards) === */
.card-interactive { cursor: pointer; }
.card-interactive:focus-visible {
  outline: none;
  box-shadow: var(--focus-ring), var(--shadow-xl);
}
```

#### Product Card Anatomy (specific)

```css
.product-card {
  display: grid;
  grid-template-rows: auto 1fr auto;
  min-height: 100%;
}

.product-card__media {
  aspect-ratio: 1;
  overflow: hidden;
  background: var(--bg-tertiary);
  position: relative;
}

.product-card__media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 400ms cubic-bezier(0.4, 0, 0.2, 1);
}
.product-card:hover .product-card__media img {
  transform: scale(1.04);
}

.product-card__badges {
  position: absolute;
  top: 0.75rem;
  left: 0.75rem;
  right: 0.75rem;
  display: flex;
  flex-direction: column;
  gap: 0.375rem;
  pointer-events: none;
}

.product-card__content {
  padding: 1rem 1rem 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.product-card__category {
  font-size: 11px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-tertiary);
}

.product-card__name {
  font-family: var(--font-display);
  font-size: 15px;
  font-weight: 500;
  line-height: 1.35;
  color: var(--text-primary);
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.product-card__price-row {
  display: flex;
  align-items: baseline;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.product-card__price {
  font-family: var(--font-display);
  font-size: 18px;
  font-weight: 600;
  color: var(--text-primary);
}

.product-card__unit {
  font-size: 13px;
  color: var(--text-tertiary);
}

.product-card__moq {
  font-size: 11px;
  padding: 0.125rem 0.5rem;
  background: var(--brand-50);
  color: var(--brand-700);
  border-radius: 999px;
  font-weight: 500;
}

.product-card__meta {
  display: flex;
  align-items: center;
  gap: 1rem;
  font-size: 12px;
  color: var(--text-tertiary);
}

.product-card__seller {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding-top: 0.75rem;
  border-top: 1px solid var(--border-subtle);
  margin-top: auto;
}

.product-card__seller-avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  object-fit: cover;
  border: 1px solid var(--border-subtle);
}

.product-card__seller-name {
  font-size: 13px;
  font-weight: 500;
  color: var(--text-secondary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.product-card__cta {
  margin-top: 0.5rem;
  width: 100%;
}
```

#### Seller Card Anatomy

```css
.seller-card {
  display: flex;
  flex-direction: column;
}

.seller-card__hero {
  aspect-ratio: 16/9;
  overflow: hidden;
  background: var(--bg-tertiary);
  position: relative;
}

.seller-card__hero img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 500ms cubic-bezier(0.4, 0, 0.2, 1);
}
.seller-card:hover .seller-card__hero img {
  transform: scale(1.06);
}

.seller-card__overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, transparent 50%, rgba(28,25,23,0.6) 100%);
}

.seller-card__footer {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 1.25rem;
  color: #fff;
  z-index: 1;
}

.seller-card__avatar {
  width: 56px;
  height: 56px;
  border-radius: 12px;
  object-fit: cover;
  border: 2px solid rgba(255,255,255,0.8);
  box-shadow: var(--shadow-lg);
  margin-bottom: 0.75rem;
}

.seller-card__name {
  font-family: var(--font-display);
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 0.25rem;
}

.seller-card__location {
  display: inline-flex;
  align-items: center;
  gap: 0.375rem;
  font-size: 13px;
  opacity: 0.9;
}

.seller-card__stats {
  display: flex;
  gap: 1.25rem;
  padding: 1rem 1.25rem;
  border-top: 1px solid var(--border-subtle);
  font-size: 13px;
  color: var(--text-secondary);
}

.seller-card__stat {
  display: inline-flex;
  align-items: center;
  gap: 0.375rem;
}
```

### 4.3 Navigation

```css
/* === HEADER === */
.header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(255,255,255,0.92);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border-subtle);
  transition: all 200ms ease;
}
.header--scrolled {
  box-shadow: var(--shadow-md);
  background: rgba(255,255,255,0.98);
}

.header__inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 64px;
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

.header__logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  text-decoration: none;
  color: var(--text-primary);
}

.header__logo-mark {
  width: 40px;
  height: 40px;
  border-radius: 12px;
  background: var(--gradient-brand);
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fff;
  flex-shrink: 0;
}

.header__logo-text {
  font-family: var(--font-display);
  font-size: 20px;
  font-weight: 600;
  letter-spacing: -0.02em;
}

.header__nav {
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.header__nav-item {
  display: flex;
  align-items: center;
  gap: 0.375rem;
  padding: 0.5rem 1rem;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-secondary);
  border-radius: 10px;
  text-decoration: none;
  transition: all 150ms ease;
}
.header__nav-item:hover {
  color: var(--brand-600);
  background: var(--brand-50);
}
.header__nav-item--active {
  color: var(--brand-700);
  background: var(--brand-50);
}

.header__search {
  position: relative;
  width: 320px;
  max-width: 100%;
}

.header__search-input {
  width: 100%;
  padding: 0.625rem 1rem 0.625rem 2.5rem;
  font-size: 14px;
  font-family: var(--font-body);
  color: var(--text-primary);
  background: var(--bg-tertiary);
  border: 2px solid transparent;
  border-radius: 12px;
  transition: all 150ms ease;
}
.header__search-input:focus {
  outline: none;
  background: var(--bg-secondary);
  border-color: var(--brand-500);
  box-shadow: var(--focus-ring);
}
.header__search-input::placeholder { color: var(--text-tertiary); }

.header__search-icon {
  position: absolute;
  left: 0.875rem;
  top: 50%;
  transform: translateY(-50%);
  width: 18px;
  height: 18px;
  color: var(--text-tertiary);
  pointer-events: none;
}

.header__actions {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.header__user-menu {
  position: relative;
}

.header__user-trigger {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.375rem 0.75rem;
  border-radius: 10px;
  background: transparent;
  border: 1px solid transparent;
  cursor: pointer;
  transition: all 150ms ease;
}
.header__user-trigger:hover {
  background: var(--bg-tertiary);
}

.header__user-avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  object-fit: cover;
  background: var(--brand-100);
}
.header__user-avatar-fallback {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: var(--gradient-brand);
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fff;
  font-weight: 600;
  font-size: 13px;
}

.header__user-name {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-primary);
  max-width: 120px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

/* === MOBILE MENU === */
@media (max-width: 768px) {
  .header__nav { display: none; }
  .header__search { display: none; }
  .header__mobile-menu-btn { display: flex; }
}
```

### 4.4 Form Elements

```css
/* === LABEL === */
.field-label {
  display: block;
  font-size: 13px;
  font-weight: 500;
  color: var(--text-secondary);
  margin-bottom: 0.5rem;
}

/* === INPUT === */
.input {
  width: 100%;
  padding: 0.75rem 1rem;
  font-size: 15px;
  font-family: var(--font-body);
  color: var(--text-primary);
  background: var(--bg-secondary);
  border: 2px solid var(--border-subtle);
  border-radius: 12px;
  transition: all 150ms ease;
}
.input::placeholder { color: var(--text-tertiary); }
.input:hover { border-color: var(--border-default); }
.input:focus {
  outline: none;
  border-color: var(--brand-500);
  box-shadow: var(--focus-ring);
}
.input:disabled {
  background: var(--bg-tertiary);
  color: var(--text-tertiary);
  cursor: not-allowed;
}
.input--error { border-color: var(--error-500); }
.input--error:focus { box-shadow: 0 0 0 3px rgb(var(--error-500-rgb) / 0.2); }

/* === TEXTAREA === */
.textarea {
  min-height: 100px;
  resize: vertical;
  font-family: var(--font-body);
}

/* === SELECT === */
.select-wrapper {
  position: relative;
}
.select {
  appearance: none;
  padding-right: 2.5rem;
}
.select-wrapper::after {
  content: "";
  position: absolute;
  right: 0.875rem;
  top: 50%;
  transform: translateY(-50%);
  width: 0;
  height: 0;
  border-left: 5px solid transparent;
  border-right: 5px solid transparent;
  border-top: 6px solid var(--text-tertiary);
  pointer-events: none;
}

/* === HELPER / ERROR === */
.field-helper {
  margin-top: 0.375rem;
  font-size: 12px;
  color: var(--text-tertiary);
}
.field-error {
  margin-top: 0.375rem;
  font-size: 12px;
  color: var(--error-500);
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

/* === CHECKBOX / RADIO === */
.checkbox-wrapper {
  display: flex;
  align-items: flex-start;
  gap: 0.5rem;
  cursor: pointer;
}
.checkbox-input {
  position: absolute;
  opacity: 0;
  pointer-events: none;
}
.checkbox-box {
  width: 18px;
  height: 18px;
  border: 2px solid var(--border-default);
  border-radius: 4px;
  background: var(--bg-secondary);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 150ms ease;
  flex-shrink: 0;
  margin-top: 2px;
}
.checkbox-input:checked + .checkbox-box {
  background: var(--brand-500);
  border-color: var(--brand-500);
  color: #fff;
}
.checkbox-input:focus-visible + .checkbox-box {
  box-shadow: var(--focus-ring);
}
.checkbox-label {
  font-size: 14px;
  color: var(--text-secondary);
  line-height: 1.5;
}

/* === FILE UPLOAD === */
.upload-zone {
  border: 2px dashed var(--border-default);
  border-radius: 16px;
  padding: 2.5rem;
  text-align: center;
  background: var(--bg-secondary);
  transition: all 150ms ease;
  cursor: pointer;
}
.upload-zone:hover,
.upload-zone--drag {
  border-color: var(--brand-500);
  background: var(--brand-50);
}
.upload-zone__icon {
  width: 48px;
  height: 48px;
  color: var(--text-tertiary);
  margin: 0 auto 1rem;
}
.upload-zone__text {
  font-size: 15px;
  color: var(--text-secondary);
}
.upload-zone__hint {
  font-size: 12px;
  color: var(--text-tertiary);
  margin-top: 0.5rem;
}
```

### 4.5 Badges

```css
.badge {
  display: inline-flex;
  align-items: center;
  gap: 0.375rem;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.02em;
  padding: 0.25rem 0.625rem;
  border-radius: 999px;
  line-height: 1;
  text-transform: uppercase;
}

.badge--primary {
  background: var(--brand-100);
  color: var(--brand-800);
}
.badge--success {
  background: var(--success-100);
  color: #065f46;
}
.badge--warning {
  background: var(--accent-100);
  color: #92400e;
}
.badge--error {
  background: var(--error-100);
  color: #991b1b;
}
.badge--info {
  background: var(--info-100);
  color: #1e40af;
}
.badge--neutral {
  background: var(--neutral-100);
  color: var(--neutral-700);
}
.badge--outline {
  background: transparent;
  border: 1px solid var(--border-default);
  color: var(--text-secondary);
}

.badge--sm { padding: 0.125rem 0.5rem; font-size: 10px; }
.badge--md { padding: 0.25rem 0.625rem; font-size: 11px; }
.badge--lg { padding: 0.375rem 0.875rem; font-size: 12px; }

/* Featured badge with icon */
.badge--featured {
  background: linear-gradient(135deg, var(--accent-400), var(--accent-500));
  color: #fff;
}
.badge--featured::before {
  content: "";
  width: 8px;
  height: 8px;
  background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='white'%3E%3Cpath d='M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z'/%3E%3C/svg%3E") center/contain no-repeat;
  margin-right: 0.25rem;
}
```

### 4.6 Footer

```css
.footer {
  background: var(--neutral-950);
  color: var(--neutral-400);
  padding: 4rem 1.5rem 2rem;
}

.footer__grid {
  max-width: 1400px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 2fr repeat(4, 1fr);
  gap: 3rem;
  margin-bottom: 3rem;
}

.footer__brand {
  grid-column: span 2;
}

.footer__logo {
  display: inline-flex;
  align-items: center;
  gap: 0.625rem;
  margin-bottom: 1rem;
}

.footer__logo-mark {
  width: 44px;
  height: 44px;
  border-radius: 14px;
  background: var(--gradient-brand);
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fff;
}

.footer__logo-text {
  font-family: var(--font-display);
  font-size: 24px;
  font-weight: 700;
  color: #fff;
}

.footer__tagline {
  font-size: 15px;
  line-height: 1.7;
  color: var(--neutral-500);
  max-width: 300px;
  margin-bottom: 1.5rem;
}

.footer__social {
  display: flex;
  gap: 0.75rem;
}

.footer__social-link {
  width: 40px;
  height: 40px;
  border-radius: 10px;
  background: var(--neutral-900);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--neutral-500);
  transition: all 150ms ease;
}
.footer__social-link:hover {
  background: var(--brand-900);
  color: #fff;
  transform: translateY(-2px);
}

.footer__column-title {
  font-size: 13px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--neutral-300);
  margin-bottom: 1rem;
}

.footer__links {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
}

.footer__link {
  font-size: 14px;
  color: var(--neutral-500);
  text-decoration: none;
  transition: color 150ms ease;
}
.footer__link:hover { color: var(--brand-300); }

.footer__divider {
  max-width: 1400px;
  margin: 0 auto 2rem;
  border-top: 1px solid var(--neutral-800);
}

.footer__bottom {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--neutral-800);
  font-size: 13px;
  color: var(--neutral-600);
}

.footer__legal {
  display: flex;
  gap: 1.5rem;
}
.footer__legal-link { color: var(--neutral-500); }
.footer__legal-link:hover { color: var(--brand-300); }

@media (max-width: 768px) {
  .footer__grid {
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
  }
  .footer__brand { grid-column: span 2; }
}
```

---

## 5. Layout Principles

### Container & Grid

```css
:root {
  --container-max: 1400px;
  --container-padding: 1.5rem;
  --container-padding-lg: 2.5rem;
  
  /* 12-col grid */
  --grid-cols: 12;
  --grid-gap: 1.5rem;
  --grid-gap-lg: 2rem;
}

/* Section spacing */
.section {
  padding: 5rem 0;
}
.section-sm { padding: 3rem 0; }
.section-lg { padding: 7rem 0; }
.section-xl { padding: 9rem 0; }

/* Fluid spacing scale */
:root {
  --space-1: 0.25rem;  /* 4px */
  --space-2: 0.5rem;   /* 8px */
  --space-3: 0.75rem;  /* 12px */
  --space-4: 1rem;     /* 16px */
  --space-5: 1.25rem;  /* 20px */
  --space-6: 1.5rem;   /* 24px */
  --space-8: 2rem;     /* 32px */
  --space-10: 2.5rem;  /* 40px */
  --space-12: 3rem;    /* 48px */
  --space-16: 4rem;    /* 64px */
  --space-20: 5rem;    /* 80px */
  --space-24: 6rem;    /* 96px */
}
```

### Responsive Breakpoints

```css
/* Mobile First */
:root {
  --bp-sm: 640px;   /* Mobile landscape / small tablet */
  --bp-md: 768px;   /* Tablet */
  --bp-lg: 1024px;  /* Small desktop */
  --bp-xl: 1280px;  /* Desktop */
  --bp-2xl: 1440px; /* Large desktop */
}

/* Container queries for components */
@container (min-width: 400px) { /* Card: 2-col */ }
@container (min-width: 600px) { /* Card: 3-col */ }
@container (min-width: 900px) { /* Card: 4-col */ }
```

### Layout Patterns

| Pattern | Use Case | Implementation |
|---------|----------|----------------|
| Hero Split | Homepage, landing | 50/50 or 60/40 split, image right |
| Bento Grid | Categories, features | CSS Grid auto-fit minmax(280px, 1fr) |
| Product Grid | Search, category | 1-col → 2-col → 3-col → 4-col |
| Seller Grid | Featured sellers | 1-col → 2-col → 3-col |
| Dashboard Sidebar | Seller/admin | 260px fixed, collapsible mobile |
| Modal Centered | Auth, confirmations | max-w-md, centered |
| Full-width Hero | Category pages | Edge-to-edge media, content centered |

---

## 6. Depth & Elevation

```css
:root {
  /* Layer 0 — Base page */
  --elevation-0: none;
  
  /* Layer 1 — Cards, dropdowns */
  --elevation-1: var(--shadow-sm);
  
  /* Layer 2 — Hovered cards, modals */
  --elevation-2: var(--shadow-md);
  
  /* Layer 3 — Popovers, tooltips */
  --elevation-3: var(--shadow-lg);
  
  /* Layer 4 — Mobile drawer, side panels */
  --elevation-4: var(--shadow-xl);
  
  /* Layer 5 — Full-screen modal, mobile nav */
  --elevation-5: var(--shadow-2xl);
}

/* Z-index scale */
:root {
  --z-below: -1;
  --z-base: 0;
  --z-dropdown: 50;
  --z-sticky: 100;
  --z-header: 200;
  --z-drawer: 300;
  --z-modal-backdrop: 400;
  --z-modal: 500;
  --z-popover: 600;
  --z-tooltip: 700;
  --z-toast: 800;
}
```

### Application Rules

- **Cards**: Rest at elevation-1, hover to elevation-2/3
- **Header**: Sticky at elevation-1, scrolled adds elevation-1
- **Dropdowns/Popovers**: elevation-3
- **Mobile nav drawer**: elevation-4 with backdrop
- **Modals**: elevation-5 with backdrop at elevation-4
- **Toasts**: elevation-5 (above all)

---

## 7. Animation & Interaction

### Interaction Level: **L2 — Fluid Interactive**
- Scroll reveal (IntersectionObserver)
- Staggered entrance animations
- Header scroll state
- Hover micro-interactions
- Smooth scroll navigation
- NO scroll-jacking, NO custom cursor, NO persistent WebGL

### Motion Tokens

```css
:root {
  --duration-instant:  80ms;
  --duration-fast:    150ms;
  --duration-base:    220ms;
  --duration-slow:    350ms;
  --duration-slower:  500ms;
  
  --ease-out:         cubic-bezier(0.4, 0, 0.2, 1);
  --ease-out-expo:    cubic-bezier(0.16, 1, 0.3, 1);
  --ease-spring:      cubic-bezier(0.34, 1.56, 0.64, 1);
  --ease-bounce:      cubic-bezier(0.68, -0.55, 0.265, 1.55);
  
  --stagger-base:     60ms;
  --stagger-slow:     100ms;
}
```

### Entrance Animations (GSAP-free, CSS-only)

```css
/* Fade up — standard reveal */
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* Fade in — overlays, modals */
@keyframes fadeIn {
  from { opacity: 0; }
  to   { opacity: 1; }
}

/* Scale in — popovers, dropdowns */
@keyframes scaleIn {
  from { opacity: 0; transform: scale(0.96); }
  to   { opacity: 1; transform: scale(1); }
}

/* Slide down — mobile nav, notifications */
@keyframes slideDown {
  from { opacity: 0; transform: translateY(-12px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* Slide up — toasts, bottom sheets */
@keyframes slideUp {
  from { opacity: 0; transform: translateY(12px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* Shimmer — skeleton loading */
@keyframes shimmer {
  0%   { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}

/* Pulse — loading states */
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50%      { opacity: 0.5; }
}

/* Spin — buttons, spinners */
@keyframes spin {
  to { transform: rotate(360deg); }
}

/* Utility classes */
.animate-fade-up {
  animation: fadeUp var(--duration-slow) var(--ease-out) forwards;
  opacity: 0;
}
.animate-fade-in {
  animation: fadeIn var(--duration-base) var(--ease-out) forwards;
  opacity: 0;
}
.animate-scale-in {
  animation: scaleIn var(--duration-base) var(--ease-out) forwards;
  opacity: 0;
}
.animate-slide-down {
  animation: slideDown var(--duration-base) var(--ease-out) forwards;
  opacity: 0;
}
.animate-slide-up {
  animation: slideUp var(--duration-base) var(--ease-out) forwards;
  opacity: 0;
}

/* Stagger delays */
.stagger-1  { animation-delay: calc(1 * var(--stagger-base)); }
.stagger-2  { animation-delay: calc(2 * var(--stagger-base)); }
.stagger-3  { animation-delay: calc(3 * var(--stagger-base)); }
.stagger-4  { animation-delay: calc(4 * var(--stagger-base)); }
.stagger-5  { animation-delay: calc(5 * var(--stagger-base)); }
.stagger-6  { animation-delay: calc(6 * var(--stagger-base)); }
```

### Scroll Reveal (IntersectionObserver)

```js
// Reveal config
const revealConfig = {
  threshold: 0.1,
  rootMargin: '0px 0px -50px 0px'
};

const revealElements = document.querySelectorAll('[data-reveal]');

const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('is-revealed');
      observer.unobserve(entry.target);
    }
  });
}, revealConfig);

revealElements.forEach(el => observer.observe(el));
```

```css
[data-reveal] {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 0.6s var(--ease-out-expo),
              transform 0.6s var(--ease-out-expo);
}

[data-reveal].is-revealed {
  opacity: 1;
  transform: translateY(0);
}

/* Stagger children */
[data-reveal-group] > * {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.5s var(--ease-out-expo),
              transform 0.5s var(--ease-out-expo);
}

[data-reveal-group].is-revealed > * {
  opacity: 1;
  transform: translateY(0);
}

[data-reveal-group].is-revealed > *:nth-child(1)  { transition-delay: 0ms; }
[data-reveal-group].is-revealed > *:nth-child(2)  { transition-delay: 60ms; }
[data-reveal-group].is-revealed > *:nth-child(3)  { transition-delay: 120ms; }
[data-reveal-group].is-revealed > *:nth-child(4)  { transition-delay: 180ms; }
[data-reveal-group].is-revealed > *:nth-child(5)  { transition-delay: 240ms; }
[data-reveal-group].is-revealed > *:nth-child(6)  { transition-delay: 300ms; }
```

### Hover Interactions

```css
/* Card hover — lift + shadow */
.card-interactive {
  transition: transform var(--duration-base) var(--ease-out),
              box-shadow var(--duration-base) var(--ease-out),
              border-color var(--duration-fast) var(--ease-out);
}
.card-interactive:hover {
  transform: translateY(-4px);
}

/* Button hover — subtle lift */
.btn {
  transition: transform var(--duration-fast) var(--ease-out),
              box-shadow var(--duration-fast) var(--ease-out),
              background-color var(--duration-fast) var(--ease-out),
              border-color var(--duration-fast) var(--ease-out);
}
.btn:hover:not(:disabled) { transform: translateY(-1px); }
.btn:active:not(:disabled) { transform: scale(0.98); }

/* Link underline animation */
.link-underline {
  position: relative;
  text-decoration: none;
}
.link-underline::after {
  content: "";
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 100%;
  height: 1px;
  background: currentColor;
  transform: scaleX(0);
  transform-origin: right;
  transition: transform var(--duration-base) var(--ease-out);
}
.link-underline:hover::after {
  transform: scaleX(1);
  transform-origin: left;
}

/* Image zoom on card hover */
.card-media img {
  transition: transform 500ms var(--ease-out-expo);
}
.card-interactive:hover .card-media img {
  transform: scale(1.05);
}

/* Spotlight glow — follows mouse on featured cards */
.card-spotlight {
  position: relative;
  overflow: hidden;
}
.card-spotlight::before {
  content: "";
  position: absolute;
  inset: 0;
  background: radial-gradient(
    400px circle at var(--mx, 50%) var(--my, 50%),
    rgba(var(--brand-500-rgb), 0.08),
    transparent 70%
  );
  opacity: 0;
  transition: opacity var(--duration-base) var(--ease-out);
  pointer-events: none;
}
.card-spotlight:hover::before { opacity: 1; }
```

### Header Scroll State

```css
.header {
  transition: box-shadow var(--duration-base) var(--ease-out),
              background-color var(--duration-base) var(--ease-out);
}
.header--scrolled {
  box-shadow: var(--shadow-md);
  background: rgba(255,255,255,0.98);
}
```

### Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
  
  [data-reveal] {
    opacity: 1;
    transform: none;
    transition: none;
  }
  
  .card-interactive:hover {
    transform: none;
  }
  
  .btn:hover:not(:disabled) {
    transform: none;
  }
}
```

---

## 8. Do's and Don'ts

### Do's ✅

1. **Use CSS variables for ALL colors** — zero hardcoded hex in components
2. **Playfair Display for headlines** — it's the editorial voice
3. **DM Sans for ALL UI text** — buttons, labels, body, navigation
4. **8px spacing base** — all spacing from `--space-*` tokens
5. **Staggered reveals** — `data-reveal-group` on lists/grids
6. **Hover = lift + shadow** — consistent elevation change
7. **Whitespace generously** — cards breathe, sections have 5rem+ padding
8. **High-quality imagery** — products/sellers photos are the hero
9. **Focus rings on everything interactive** — `--focus-ring` token
10. **Loading skeletons match final layout** — no layout shift

### Don'ts ❌

1. **No pure black `#000` or pure white `#fff` text** — use neutral scale
2. **No `filter: blur()` on animated elements** — kills GPU performance
3. **No `backdrop-filter: blur()` > 14px** — expensive on scroll
4. **No scroll-jacking (Lenis, etc.)** — native scroll only
5. **No custom cursor replacement** — breaks accessibility
6. **No persistent WebGL/Three.js** — single hero max, pause offscreen
7. **No emoji in UI** — use lucide-react icons
8. **No hardcoded pixel values in components** — use tokens
9. **No layout shift on load** — reserve space for images/fonts
10. **No more than 2 font weights per text element** — clarity
11. **No centered long-form body text** — left-aligned for readability
12. **No generic "Click here" links** — descriptive link text
13. **No disabled buttons without aria-disabled** — accessibility
14. **No toast/modal without focus trap** — keyboard accessibility

---

## 9. Responsive Behavior

### Breakpoint Strategy

```css
/* Mobile First — all base styles are mobile */

/* ≥ 640px — Small tablet */
@media (min-width: 640px) {
  .header__search { display: block; width: 280px; }
  .product-grid { grid-template-columns: repeat(2, 1fr); }
  .seller-grid { grid-template-columns: repeat(2, 1fr); }
}

/* ≥ 768px — Tablet */
@media (min-width: 768px) {
  .header__nav { display: flex; }
  .header__mobile-menu-btn { display: none; }
  .hero { grid-template-columns: 1fr 1fr; }
  .dashboard-sidebar { position: sticky; top: 80px; }
}

/* ≥ 1024px — Desktop */
@media (min-width: 1024px) {
  .product-grid { grid-template-columns: repeat(3, 1fr); }
  .seller-grid { grid-template-columns: repeat(3, 1fr); }
  .category-grid { grid-template-columns: repeat(4, 1fr); }
  .section { padding: 6rem 0; }
}

/* ≥ 1280px — Large desktop */
@media (min-width: 1280px) {
  .product-grid { grid-template-columns: repeat(4, 1fr); }
  .container { padding: 0 2.5rem; }
}

/* ≥ 1440px — Max width constraint */
@media (min-width: 1440px) {
  .container { max-width: 1400px; }
}
```

### Touch Targets

```css
/* Minimum 44x44px touch targets */
@media (pointer: coarse) {
  .btn { min-height: 48px; }
  .header__nav-item { padding: 0.75rem 1rem; }
  .checkbox-box { width: 22px; height: 22px; }
  .input { padding: 1rem; }
  .footer__link { padding: 0.5rem 0; }
}

/* Hover-only enhancements */
@media (hover: hover) {
  .card-interactive:hover { /* lift effects */ }
  .btn:hover { /* lift effects */ }
  .link-underline:hover::after { /* underline animation */ }
}
```

### Component Collapse Strategies

| Component | Mobile (≤640px) | Tablet (641-1023px) | Desktop (≥1024px) |
|-----------|-----------------|---------------------|-------------------|
| Header nav | Hamburger drawer | Full inline | Full inline |
| Search | Full-width modal | Inline 280px | Inline 320px |
| Product grid | 1 col | 2 col | 3-4 col |
| Seller grid | 1 col | 2 col | 3 col |
| Dashboard sidebar | Bottom sheet | Collapsible rail | Fixed 260px |
| Footer | 2-col grid | 3-col grid | 5-col grid |
| Hero | Stacked (text first) | Split 50/50 | Split 55/45 |
| Modal | Full-screen bottom sheet | Centered max-w-md | Centered max-w-lg |

### Image Responsive Strategy

```css
/* Product images — always square */
.product-card__media img {
  aspect-ratio: 1;
  object-fit: cover;
}

/* Seller hero — 16:9 */
.seller-card__hero img {
  aspect-ratio: 16/9;
  object-fit: cover;
}

/* Category cards — 4:3 */
.category-card__image img {
  aspect-ratio: 4/3;
  object-fit: cover;
}

/* Responsive images with srcset (Next.js Image) */
/* Use Next.js Image with sizes: */
/* sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 25vw" */
```

---

## 10. Signature Moments (L2 Requirements)

Per the skill's 100-point checklist, these 6 signature moments are implemented:

| # | Category | Implementation | Location |
|---|----------|----------------|----------|
| 1 | **Text Animation — Hero H1** | `SplitText` style character-by-character fade-up with brand gradient | Homepage Hero |
| 2 | **Text Animation — Section H2** | `ScrollFloat` — slides up + fades on scroll reveal | All section headers |
| 3 | **Text Animation — Body/Label** | `ScrollReveal` — staggered line-by-line for feature lists | Features, How It Works |
| 4 | **Element Animation** | `Magnet` CTA buttons + `GlareHover` on cards | All primary CTAs, Product/Seller cards |
| 5 | **Component Interaction** | `SpotlightCard` — mouse-following radial glow | Featured seller cards, Featured product cards |
| 6 | **Background Ambience** | `Grainient` — subtle animated grain + gradient | Homepage Hero, Category Heroes |

### Implementation Notes

- All signature moments use **CSS-only** or **lightweight IntersectionObserver** — no GSAP/Lenis dependency
- `prefers-reduced-motion` fully supported — all animations disable
- Mobile: background ambience becomes static gradient
- Performance: `will-change` only on actively animating elements

---

## Appendix: Migration from Current Codebase

### Colors to Replace

| Current | New Token |
|---------|-----------|
| `indigo-600` | `var(--brand-500)` |
| `indigo-700` | `var(--brand-600)` |
| `indigo-50` | `var(--brand-50)` |
| `indigo-100` | `var(--brand-100)` |
| `gray-*` | `var(--neutral-*)` |
| `green-600` (WhatsApp) | Keep `#10b981` (platform color) |
| `red-600` | `var(--error-500)` |
| `amber-500` | `var(--accent-500)` |

### Font Updates

| Current | New |
|---------|-----|
| `font-display` (Playfair) | Keep — already configured |
| `font-body` (DM Sans) | Keep — already configured |
| `text-gray-900` | `var(--text-primary)` |
| `text-gray-600` | `var(--text-secondary)` |
| `text-gray-500` | `var(--text-tertiary)` |

### Component Class Mapping

| Current Class | New Approach |
|---------------|--------------|
| `btn-primary` | `.btn.btn-primary` |
| `card-elevated` | `.card.card-elevated.card-pad-md` |
| `input` | `.input` |
| `badge-success` | `.badge.badge--success.badge--md` |

### CSS Variable Migration (globals.css)

Replace the current `@layer components` utilities with the token system above. The current `globals.css` has good foundations — extend it with the new semantic tokens rather than rewrite.

---

**End of DESIGN.md** — Ready for Phase C implementation audit.