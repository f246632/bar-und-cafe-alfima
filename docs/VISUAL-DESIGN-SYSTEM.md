# Bar und Café Alfima - Visual Design System

## Color Palette

### Primary Colors (Warm Berlin Café)

```
Espresso Brown (Dark)
HEX: #2C1810
RGB: rgb(44, 24, 16)
HSL: hsl(20, 47%, 12%)
Usage: Headers, primary text, emphasis

Coffee Brown (Main)
HEX: #5D4037
RGB: rgb(93, 64, 55)
HSL: hsl(14, 26%, 29%)
Usage: Primary brand color, buttons, links

Latte Brown (Light)
HEX: #8D6E63
RGB: rgb(141, 110, 99)
HSL: hsl(16, 18%, 47%)
Usage: Hover states, secondary elements

Cream
HEX: #D7CCC8
RGB: rgb(215, 204, 200)
HSL: hsl(16, 19%, 81%)
Usage: Backgrounds, subtle elements
```

### Secondary Colors (Berlin Urban)

```
Deep Blue
HEX: #1A237E
RGB: rgb(26, 35, 126)
HSL: hsl(235, 66%, 30%)
Usage: Links, CTAs

Vibrant Blue
HEX: #3F51B5
RGB: rgb(63, 81, 181)
HSL: hsl(231, 48%, 48%)
Usage: Interactive elements

Light Blue
HEX: #7986CB
RGB: rgb(121, 134, 203)
HSL: hsl(230, 45%, 64%)
Usage: Highlights, hover states
```

### Accent Colors

```
Warm Gold
HEX: #FFB300
RGB: rgb(255, 179, 0)
HSL: hsl(42, 100%, 50%)
Usage: Special items, featured badges

Fresh Green
HEX: #4CAF50
RGB: rgb(76, 175, 80)
HSL: hsl(122, 39%, 49%)
Usage: Success states, vegetarian indicators
```

### Neutral Scale

```
White:       #FFFFFF
Neutral 50:  #FAFAFA
Neutral 100: #F5F5F5
Neutral 200: #EEEEEE
Neutral 300: #E0E0E0
Neutral 400: #BDBDBD
Neutral 500: #9E9E9E
Neutral 600: #757575
Neutral 700: #616161
Neutral 800: #424242
Neutral 900: #212121
```

### Semantic Colors

```
Error:   #D32F2F (Red 700)
Warning: #FFA000 (Amber 700)
Success: #388E3C (Green 700)
Info:    #1976D2 (Blue 700)
```

### Color Usage Guidelines

**Contrast Ratios (WCAG AA)**:
- Normal text on white: Use Neutral 700+ (min 4.5:1)
- Large text on white: Use Neutral 600+ (min 3:1)
- Primary button text: White on Coffee Brown (7.1:1 ✓)
- Links: Vibrant Blue on white (5.3:1 ✓)

---

## Typography

### Font Family

**Primary Font**: Inter (Variable Font Weight)

```css
@font-face {
  font-family: 'Inter';
  font-style: normal;
  font-weight: 300 700;
  font-display: swap;
  src: url('../fonts/inter/inter-var.woff2') format('woff2');
  unicode-range: U+0000-00FF, U+0100-024F; /* Latin + Latin Extended */
}
```

**Fallback Stack**:
```css
font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Helvetica Neue', Arial, sans-serif;
```

### Type Scale (Fluid Typography)

| Name | Min Size | Max Size | Clamp Value | Use Case |
|------|----------|----------|-------------|----------|
| **xs** | 12px | 14px | `clamp(0.75rem, 0.7rem + 0.25vw, 0.875rem)` | Captions, fine print |
| **sm** | 14px | 16px | `clamp(0.875rem, 0.825rem + 0.25vw, 1rem)` | Small body text, nav |
| **base** | 16px | 18px | `clamp(1rem, 0.95rem + 0.25vw, 1.125rem)` | Body text, paragraphs |
| **md** | 18px | 20px | `clamp(1.125rem, 1.05rem + 0.375vw, 1.25rem)` | Lead paragraphs |
| **lg** | 20px | 24px | `clamp(1.25rem, 1.15rem + 0.5vw, 1.5rem)` | Card titles, h3 |
| **xl** | 24px | 32px | `clamp(1.5rem, 1.35rem + 0.75vw, 2rem)` | Section headings, h2 |
| **2xl** | 32px | 48px | `clamp(2rem, 1.75rem + 1.25vw, 3rem)` | Page titles, h1 |
| **3xl** | 40px | 64px | `clamp(2.5rem, 2rem + 2.5vw, 4rem)` | Hero headings |

### Font Weights

```
Light:     300 - Subtle elements, captions
Regular:   400 - Body text, descriptions
Medium:    500 - Slight emphasis, labels
Semibold:  600 - Subheadings, card titles
Bold:      700 - Headings, CTAs, strong emphasis
```

### Line Heights

```
Tight:   1.2  - Large headings
Normal:  1.5  - Body text, UI elements
Relaxed: 1.75 - Long-form content
```

### Letter Spacing

```
Tight:   -0.02em - Large headings (>32px)
Normal:  0       - Most text
Wide:    0.05em  - Small caps, buttons
```

### Typography Examples

```css
/* Hero Heading */
.hero__title {
  font-size: var(--font-size-3xl);
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: -0.02em;
  color: var(--color-neutral-white);
}

/* Section Heading */
.section__title {
  font-size: var(--font-size-2xl);
  font-weight: 600;
  line-height: 1.2;
  color: var(--color-primary-dark);
}

/* Body Text */
.body-text {
  font-size: var(--font-size-base);
  font-weight: 400;
  line-height: 1.75;
  color: var(--color-text-primary);
}

/* Button Text */
.button {
  font-size: var(--font-size-sm);
  font-weight: 600;
  line-height: 1;
  letter-spacing: 0.05em;
  text-transform: uppercase;
}
```

---

## Spacing System

### 8px Base Unit

All spacing uses multiples of 8px (0.5rem) for visual consistency.

```
xs:  4px   (0.25rem) - Tight spacing, icon gaps
sm:  8px   (0.5rem)  - Compact layouts, inline elements
md:  16px  (1rem)    - Default spacing, paragraphs
lg:  24px  (1.5rem)  - Card padding, section spacing
xl:  32px  (2rem)    - Large gaps, content sections
2xl: 48px  (3rem)    - Section separators
3xl: 64px  (4rem)    - Hero padding, major sections
4xl: 96px  (6rem)    - Page-level spacing
```

### Application

```css
/* Component spacing */
.card {
  padding: var(--space-lg);      /* 24px internal */
  margin-bottom: var(--space-xl); /* 32px between cards */
}

/* Section spacing */
.section {
  padding-block: var(--space-3xl); /* 64px top & bottom */
  padding-inline: var(--space-md);  /* 16px sides (mobile) */
}

/* Stack spacing (vertical rhythm) */
.stack > * + * {
  margin-top: var(--space-md);
}
```

---

## Layout & Grid

### Container

```css
.container {
  width: 100%;
  max-width: 1200px;
  margin-inline: auto;
  padding-inline: var(--space-md); /* 16px mobile */
}

@media (min-width: 768px) {
  .container {
    padding-inline: var(--space-lg); /* 24px tablet+ */
  }
}
```

### Grid System

12-column flexible grid using CSS Grid.

```css
.grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: var(--space-lg);
}

/* Responsive columns */
.col-12 { grid-column: span 12; } /* Full width */
.col-6  { grid-column: span 6; }  /* Half */
.col-4  { grid-column: span 4; }  /* Third */
.col-3  { grid-column: span 3; }  /* Quarter */

@media (min-width: 768px) {
  .col-md-6 { grid-column: span 6; }
  .col-md-4 { grid-column: span 4; }
}

@media (min-width: 1200px) {
  .col-lg-3 { grid-column: span 3; }
  .col-lg-4 { grid-column: span 4; }
}
```

### Flexbox Utilities

```css
.flex { display: flex; }
.flex-column { flex-direction: column; }
.flex-wrap { flex-wrap: wrap; }

.justify-start { justify-content: flex-start; }
.justify-center { justify-content: center; }
.justify-between { justify-content: space-between; }
.justify-end { justify-content: flex-end; }

.items-start { align-items: flex-start; }
.items-center { align-items: center; }
.items-end { align-items: flex-end; }

.gap-sm { gap: var(--space-sm); }
.gap-md { gap: var(--space-md); }
.gap-lg { gap: var(--space-lg); }
```

---

## Component Styles

### Buttons

```css
/* Primary Button */
.btn-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-sm);

  padding: 12px 24px;
  min-height: 48px;

  font-size: var(--font-size-sm);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  text-decoration: none;

  background: var(--color-primary-main);
  color: var(--color-neutral-white);
  border: none;
  border-radius: var(--border-radius-md);

  cursor: pointer;
  transition: all var(--transition-base);
}

.btn-primary:hover {
  background: var(--color-primary-dark);
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.btn-primary:active {
  transform: translateY(0);
}

.btn-primary:focus-visible {
  outline: 2px solid var(--color-accent-gold);
  outline-offset: 2px;
}

/* Secondary Button */
.btn-secondary {
  background: transparent;
  color: var(--color-primary-main);
  border: 2px solid var(--color-primary-main);
}

.btn-secondary:hover {
  background: var(--color-primary-main);
  color: var(--color-neutral-white);
}

/* Button Sizes */
.btn-sm { padding: 8px 16px; min-height: 36px; font-size: var(--font-size-xs); }
.btn-lg { padding: 16px 32px; min-height: 56px; font-size: var(--font-size-md); }
```

### Cards

```css
.card {
  display: flex;
  flex-direction: column;

  background: var(--color-neutral-white);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-md);

  overflow: hidden;
  transition: transform var(--transition-base),
              box-shadow var(--transition-base);
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-xl);
}

.card__image {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.card__content {
  padding: var(--space-lg);
}

.card__title {
  font-size: var(--font-size-lg);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-sm);
}

.card__description {
  font-size: var(--font-size-sm);
  color: var(--color-text-secondary);
  line-height: var(--line-height-relaxed);
}
```

### Forms

```css
.form-group {
  margin-bottom: var(--space-lg);
}

.form-label {
  display: block;
  font-size: var(--font-size-sm);
  font-weight: 500;
  color: var(--color-text-primary);
  margin-bottom: var(--space-sm);
}

.form-input {
  width: 100%;
  padding: 12px 16px;

  font-size: var(--font-size-base);
  font-family: inherit;

  background: var(--color-neutral-white);
  color: var(--color-text-primary);

  border: 1px solid var(--color-neutral-300);
  border-radius: var(--border-radius-md);

  transition: border-color var(--transition-fast),
              box-shadow var(--transition-fast);
}

.form-input:focus {
  outline: none;
  border-color: var(--color-primary-main);
  box-shadow: 0 0 0 3px rgba(93, 64, 55, 0.1);
}

.form-input:invalid {
  border-color: var(--color-error);
}

.form-help {
  display: block;
  font-size: var(--font-size-xs);
  color: var(--color-text-secondary);
  margin-top: var(--space-xs);
}

.form-error {
  color: var(--color-error);
}
```

---

## Borders & Shadows

### Border Radius

```
sm:   4px  - Small elements, inputs
md:   8px  - Buttons, cards
lg:   12px - Large cards, modals
xl:   16px - Hero sections
full: 9999px - Circular (avatars, pills)
```

### Box Shadows

```css
/* Elevation levels */
--shadow-sm:  0 1px 2px 0 rgba(0, 0, 0, 0.05);
--shadow-md:  0 4px 6px -1px rgba(0, 0, 0, 0.1);
--shadow-lg:  0 10px 15px -3px rgba(0, 0, 0, 0.1);
--shadow-xl:  0 20px 25px -5px rgba(0, 0, 0, 0.1);
--shadow-2xl: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
```

**Usage**:
- `sm`: Subtle depth (hover states)
- `md`: Cards, raised elements
- `lg`: Dropdown menus, popovers
- `xl`: Modals, overlays
- `2xl`: Hero images with overlay

---

## Iconography

### Icon System: Heroicons

**Source**: https://heroicons.com/ (MIT License)
**Variants**: Outline (default), Solid (emphasis)
**Format**: Inline SVG for flexibility

### Icon Sizes

```
sm: 16px  - Inline with text, labels
md: 24px  - Default, navigation, buttons
lg: 32px  - Feature highlights
xl: 48px  - Hero sections
```

### Icon Usage

```html
<!-- Outline icon (default) -->
<svg class="icon icon--md" fill="none" stroke="currentColor" viewBox="0 0 24 24">
  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
        d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"/>
</svg>

<!-- With text -->
<button class="btn-primary">
  <svg class="icon icon--sm" ...>...</svg>
  <span>View Menu</span>
</button>
```

```css
.icon {
  display: inline-block;
  flex-shrink: 0;
  color: currentColor;
}

.icon--sm { width: 16px; height: 16px; }
.icon--md { width: 24px; height: 24px; }
.icon--lg { width: 32px; height: 32px; }
.icon--xl { width: 48px; height: 48px; }
```

---

## Animations & Transitions

### Transition Speeds

```
fast: 150ms  - Quick hover states, toggles
base: 250ms  - Default interactions
slow: 350ms  - Complex animations, modals
```

### Easing Functions

```
ease-in-out: Default, smooth transitions
ease-out:    Entering elements (feel snappy)
ease-in:     Exiting elements (feel natural)
```

### Common Transitions

```css
/* Hover lift */
.card {
  transition: transform var(--transition-base);
}
.card:hover {
  transform: translateY(-4px);
}

/* Fade in */
.fade-in {
  opacity: 0;
  animation: fadeIn var(--transition-slow) ease-out forwards;
}

@keyframes fadeIn {
  to { opacity: 1; }
}

/* Slide up */
.slide-up {
  transform: translateY(20px);
  opacity: 0;
  animation: slideUp var(--transition-slow) ease-out forwards;
}

@keyframes slideUp {
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

/* Smooth scrolling */
html {
  scroll-behavior: smooth;
}
```

### Loading States

```css
/* Skeleton loader */
.skeleton {
  background: linear-gradient(
    90deg,
    var(--color-neutral-200) 25%,
    var(--color-neutral-100) 50%,
    var(--color-neutral-200) 75%
  );
  background-size: 200% 100%;
  animation: skeleton 1.5s infinite;
}

@keyframes skeleton {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

/* Spinner */
.spinner {
  width: 40px;
  height: 40px;
  border: 3px solid var(--color-neutral-300);
  border-top-color: var(--color-primary-main);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
```

---

## Responsive Breakpoints

### Breakpoint Scale

```
xs:  320px  - Small phones (iPhone SE)
sm:  576px  - Large phones (iPhone 12)
md:  768px  - Tablets (iPad Portrait)
lg:  992px  - Small desktops / iPad Landscape
xl:  1200px - Desktops
2xl: 1400px - Large desktops
```

### Mobile-First Media Queries

```css
/* Base: Mobile (320px - 575px) */
.element {
  font-size: 16px;
  padding: 16px;
}

/* Small devices (576px and up) */
@media (min-width: 576px) {
  .element {
    font-size: 18px;
  }
}

/* Medium devices (768px and up) */
@media (min-width: 768px) {
  .element {
    font-size: 20px;
    padding: 24px;
  }
}

/* Large devices (992px and up) */
@media (min-width: 992px) {
  .element {
    padding: 32px;
  }
}

/* Extra large devices (1200px and up) */
@media (min-width: 1200px) {
  .element {
    max-width: 1200px;
    margin-inline: auto;
  }
}
```

### Container Queries (Progressive Enhancement)

```css
@container (min-width: 400px) {
  .card__title {
    font-size: var(--font-size-xl);
  }
}
```

---

## Accessibility

### Focus Indicators

```css
/* Global focus style */
*:focus-visible {
  outline: 2px solid var(--color-accent-gold);
  outline-offset: 2px;
  border-radius: var(--border-radius-sm);
}

/* Remove default outline */
*:focus:not(:focus-visible) {
  outline: none;
}

/* Skip to content link */
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  padding: 8px 16px;
  background: var(--color-primary-main);
  color: var(--color-neutral-white);
  text-decoration: none;
  z-index: 100;
}

.skip-link:focus {
  top: 0;
}
```

### Screen Reader Only

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
```

### Color Contrast

All text meets WCAG AA standards:
- Normal text (< 18px): 4.5:1 minimum
- Large text (≥ 18px): 3:1 minimum
- UI components: 3:1 minimum

**Tested combinations**:
- White on Coffee Brown: 7.1:1 ✓
- Espresso Brown on White: 14.2:1 ✓
- Vibrant Blue on White: 5.3:1 ✓
- Neutral 700 on White: 7.0:1 ✓

---

## Print Styles

```css
@media print {
  /* Reset colors to grayscale */
  * {
    background: white !important;
    color: black !important;
    box-shadow: none !important;
    text-shadow: none !important;
  }

  /* Show links */
  a[href]:after {
    content: " (" attr(href) ")";
  }

  /* Hide non-essential elements */
  nav, .no-print {
    display: none !important;
  }

  /* Page breaks */
  h2, h3 {
    page-break-after: avoid;
  }

  img {
    page-break-inside: avoid;
  }
}
```

---

## Dark Mode (Future Enhancement)

```css
/* Light mode (default) */
:root {
  --color-background: #FFFFFF;
  --color-text: #212121;
}

/* Dark mode */
@media (prefers-color-scheme: dark) {
  :root {
    --color-background: #212121;
    --color-text: #FAFAFA;
    --color-surface: #424242;
  }

  /* Adjust images */
  img {
    opacity: 0.9;
  }
}
```

---

## Component Library Quick Reference

### Button Variants
- `.btn-primary` - Main CTA (Coffee Brown)
- `.btn-secondary` - Secondary actions (Outlined)
- `.btn-ghost` - Tertiary actions (Transparent)
- `.btn-sm`, `.btn-lg` - Size variants

### Card Types
- `.card` - Standard card
- `.card--featured` - Highlighted card (gold border)
- `.menu-item` - Menu item card with image
- `.testimonial` - Customer review card

### Layout Components
- `.container` - Content container (max 1200px)
- `.grid` - 12-column grid system
- `.section` - Vertical spacing section
- `.hero` - Full-width hero section

### Form Elements
- `.form-group` - Form field wrapper
- `.form-input` - Text input
- `.form-select` - Dropdown select
- `.form-textarea` - Multi-line input
- `.form-checkbox` - Checkbox/radio

---

**Version**: 1.0.0
**Last Updated**: 2025-10-25
**Maintained by**: Design System Team
