# Bar und Café Alfima - System Architecture Document

## Executive Summary

This document outlines the complete architectural design for the Bar und Café Alfima website, a modern, responsive, and performance-optimized web presence reflecting Berlin's vibrant café culture.

**Version:** 1.0.0
**Last Updated:** 2025-10-25
**Status:** Architecture Design Phase

---

## Table of Contents

1. [Quality Attributes](#quality-attributes)
2. [System Overview](#system-overview)
3. [Folder Structure](#folder-structure)
4. [HTML Architecture](#html-architecture)
5. [CSS Architecture](#css-architecture)
6. [JavaScript Architecture](#javascript-architecture)
7. [Design System](#design-system)
8. [Performance Strategy](#performance-strategy)
9. [Accessibility Strategy](#accessibility-strategy)
10. [SEO Strategy](#seo-strategy)
11. [Technology Stack](#technology-stack)
12. [Architecture Decision Records](#architecture-decision-records)

---

## 1. Quality Attributes

### Non-Functional Requirements

| Attribute | Requirement | Measurement |
|-----------|-------------|-------------|
| **Performance** | First Contentful Paint < 1.5s | Lighthouse Score > 90 |
| **Performance** | Largest Contentful Paint < 2.5s | Core Web Vitals |
| **Performance** | Time to Interactive < 3.0s | Lighthouse Audit |
| **Accessibility** | WCAG 2.1 Level AA | axe DevTools Scan |
| **SEO** | Semantic HTML, Meta Tags | Lighthouse SEO > 95 |
| **Responsiveness** | Mobile-first, 320px-4K | Browser DevTools |
| **Browser Support** | Last 2 versions + IE11 fallback | Browserstack |
| **Bundle Size** | CSS < 50KB, JS < 100KB (gzipped) | Webpack Bundle Analyzer |
| **Image Optimization** | WebP with fallbacks | < 200KB per image |

### Business Goals Alignment

- **Atmosphere**: Warm, inviting, professional Berlin café aesthetic
- **User Experience**: Intuitive navigation, fast information access
- **Local Focus**: Berlin culture, German/English bilingual support
- **Conversion**: Easy contact, reservations, menu browsing
- **Brand Identity**: Modern yet cozy, professional yet approachable

---

## 2. System Overview

### Architectural Style

**Static Site with Progressive Enhancement**

- **Core**: Vanilla HTML/CSS/JavaScript
- **Strategy**: Mobile-first responsive design
- **Enhancement**: JavaScript for interactivity (non-critical)
- **Deployment**: Static hosting (Netlify/Vercel recommended)

### System Context Diagram (C4 Level 1)

```
┌─────────────────────────────────────────────────────────────┐
│                     Bar und Café Alfima                      │
│                       Website System                         │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Visitor    │  │ Google Maps  │  │ Social Media │      │
│  │  (Browser)   │  │     API      │  │   Platforms  │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                  │               │
│         └─────────────────┴──────────────────┘               │
│                           │                                  │
│         ┌─────────────────▼─────────────────┐               │
│         │   Static Website (HTML/CSS/JS)    │               │
│         │  - Home, Menu, About, Contact     │               │
│         │  - Image Gallery, Events          │               │
│         └───────────────────────────────────┘               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Folder Structure

### Complete Project Organization

```
bar-und-cafe-alfima/
│
├── docs/                           # Architecture & documentation
│   ├── ARCHITECTURE.md             # This file
│   ├── ADR/                        # Architecture Decision Records
│   │   ├── 001-css-methodology.md
│   │   ├── 002-vanilla-js.md
│   │   └── 003-image-optimization.md
│   └── diagrams/                   # Architecture diagrams
│
├── src/                            # Source files
│   ├── index.html                  # Main entry point
│   ├── menu.html                   # Menu page
│   ├── about.html                  # About/Story page
│   ├── events.html                 # Events/News page
│   ├── contact.html                # Contact page
│   │
│   ├── assets/                     # Static assets
│   │   ├── images/                 # Image files
│   │   │   ├── hero/              # Hero images (optimized WebP)
│   │   │   ├── menu/              # Food & drink images
│   │   │   ├── gallery/           # Photo gallery
│   │   │   ├── icons/             # SVG icons
│   │   │   └── favicon/           # Favicon files
│   │   │
│   │   ├── fonts/                  # Web fonts (WOFF2)
│   │   │   └── inter/             # Inter font family
│   │   │
│   │   └── videos/                 # Video content (if needed)
│   │
│   ├── styles/                     # CSS architecture
│   │   ├── main.css               # Main entry point
│   │   │
│   │   ├── abstracts/             # Variables & mixins
│   │   │   ├── _variables.css     # CSS custom properties
│   │   │   └── _breakpoints.css   # Media query definitions
│   │   │
│   │   ├── base/                  # Base styles
│   │   │   ├── _reset.css         # CSS reset
│   │   │   ├── _typography.css    # Typography rules
│   │   │   └── _utilities.css     # Utility classes
│   │   │
│   │   ├── layout/                # Layout components
│   │   │   ├── _header.css        # Header & navigation
│   │   │   ├── _footer.css        # Footer
│   │   │   ├── _grid.css          # Grid system
│   │   │   └── _container.css     # Container wrapper
│   │   │
│   │   ├── components/            # UI components
│   │   │   ├── _buttons.css       # Button styles
│   │   │   ├── _cards.css         # Card components
│   │   │   ├── _menu-item.css     # Menu item cards
│   │   │   ├── _hero.css          # Hero sections
│   │   │   ├── _gallery.css       # Image gallery
│   │   │   ├── _modal.css         # Modal dialogs
│   │   │   └── _forms.css         # Form elements
│   │   │
│   │   └── pages/                 # Page-specific styles
│   │       ├── _home.css          # Homepage
│   │       ├── _menu.css          # Menu page
│   │       ├── _about.css         # About page
│   │       └── _contact.css       # Contact page
│   │
│   └── scripts/                    # JavaScript modules
│       ├── main.js                 # Main entry point
│       │
│       ├── utils/                  # Utility functions
│       │   ├── dom.js             # DOM helpers
│       │   ├── events.js          # Event handling
│       │   └── storage.js         # LocalStorage wrapper
│       │
│       ├── components/             # Component scripts
│       │   ├── navigation.js      # Mobile menu, smooth scroll
│       │   ├── gallery.js         # Image gallery/lightbox
│       │   ├── menuFilter.js      # Menu filtering
│       │   ├── contactForm.js     # Form validation
│       │   └── lazyLoad.js        # Lazy loading images
│       │
│       └── modules/                # Feature modules
│           ├── i18n.js            # Internationalization
│           ├── analytics.js       # Analytics tracking
│           └── mapLoader.js       # Google Maps integration
│
├── tests/                          # Test files
│   ├── unit/                       # Unit tests
│   └── integration/                # Integration tests
│
├── config/                         # Configuration files
│   ├── lighthouse.config.js        # Lighthouse CI config
│   └── browserlist.config.js       # Browser support config
│
├── scripts/                        # Build scripts
│   ├── optimize-images.js          # Image optimization
│   └── generate-sitemap.js         # Sitemap generation
│
├── public/                         # Production build output
│   └── (generated files)
│
├── .gitignore
├── package.json
├── README.md
└── netlify.toml                    # Deployment configuration
```

---

## 4. HTML Architecture

### Semantic Structure Pattern

All HTML pages follow this semantic structure:

```html
<!DOCTYPE html>
<html lang="de">
<head>
    <!-- Meta tags: charset, viewport, description, OG tags -->
    <!-- Preload critical resources -->
    <!-- Stylesheet links -->
</head>
<body>
    <!-- Skip to main content link (accessibility) -->

    <header class="site-header" role="banner">
        <nav class="main-nav" role="navigation" aria-label="Main navigation">
            <!-- Navigation -->
        </nav>
    </header>

    <main id="main-content" role="main">
        <!-- Page-specific semantic sections -->
    </main>

    <footer class="site-footer" role="contentinfo">
        <!-- Footer content -->
    </footer>

    <!-- Scripts (defer/async) -->
</body>
</html>
```

### Component Hierarchy

```
Site
├── Header (Persistent)
│   ├── Logo
│   ├── Main Navigation
│   │   ├── Home Link
│   │   ├── Menu Link
│   │   ├── About Link
│   │   ├── Events Link
│   │   └── Contact Link
│   └── Language Switcher (DE/EN)
│
├── Main Content (Page-specific)
│   ├── Hero Section
│   │   ├── Hero Image
│   │   ├── Heading
│   │   └── CTA Button
│   │
│   ├── Content Sections
│   │   ├── Introduction
│   │   ├── Features/Highlights
│   │   └── Gallery/Menu Items
│   │
│   └── Call-to-Action Section
│
└── Footer (Persistent)
    ├── Contact Info
    ├── Opening Hours
    ├── Social Links
    └── Copyright/Legal
```

### Page-Specific Structures

#### Homepage (index.html)

```html
<main>
    <section class="hero" aria-label="Welcome">
        <!-- Full-width hero image with overlay -->
    </section>

    <section class="intro" aria-label="About Alfima">
        <!-- Brief introduction -->
    </section>

    <section class="highlights" aria-label="Why visit us">
        <!-- 3-column feature cards -->
    </section>

    <section class="featured-menu" aria-label="Featured items">
        <!-- Menu preview with CTA -->
    </section>

    <section class="gallery-preview" aria-label="Photo gallery">
        <!-- Image gallery grid -->
    </section>

    <section class="cta" aria-label="Visit us">
        <!-- Address, map, reservation CTA -->
    </section>
</main>
```

#### Menu Page (menu.html)

```html
<main>
    <section class="page-header">
        <h1>Our Menu</h1>
    </section>

    <section class="menu-filter">
        <!-- Category filters: All, Coffee, Food, Drinks, Desserts -->
    </section>

    <section class="menu-grid">
        <!-- Menu items as cards with images -->
        <article class="menu-item" data-category="coffee">
            <!-- Item details -->
        </article>
    </section>
</main>
```

### HTML Best Practices

1. **Semantic HTML5**: Use `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`
2. **ARIA Labels**: Provide `aria-label` for sections and `aria-labelledby` where needed
3. **Heading Hierarchy**: Maintain proper `h1` → `h6` structure
4. **Alt Text**: Descriptive alt text for all images
5. **Meta Tags**: Complete SEO meta tags on every page
6. **Structured Data**: JSON-LD schema for Restaurant/Cafe

---

## 5. CSS Architecture

### CSS Methodology: Modified BEM + Utility-First

**Decision**: Hybrid approach combining BEM for components and utility classes for spacing/layout.

### CSS Variables (Design Tokens)

```css
/* abstracts/_variables.css */

:root {
    /* ===== Colors ===== */

    /* Primary Palette - Warm Berlin Café */
    --color-primary-dark: #2C1810;      /* Rich espresso brown */
    --color-primary-main: #5D4037;      /* Warm coffee brown */
    --color-primary-light: #8D6E63;     /* Latte brown */
    --color-primary-pale: #D7CCC8;      /* Cream */

    /* Secondary Palette - Berlin Urban */
    --color-secondary-dark: #1A237E;    /* Deep Berlin blue */
    --color-secondary-main: #3F51B5;    /* Vibrant blue */
    --color-secondary-light: #7986CB;   /* Light blue */

    /* Accent Colors */
    --color-accent-gold: #FFB300;       /* Warm gold accent */
    --color-accent-green: #4CAF50;      /* Fresh plant green */

    /* Neutral Palette */
    --color-neutral-white: #FFFFFF;
    --color-neutral-50: #FAFAFA;
    --color-neutral-100: #F5F5F5;
    --color-neutral-200: #EEEEEE;
    --color-neutral-300: #E0E0E0;
    --color-neutral-400: #BDBDBD;
    --color-neutral-500: #9E9E9E;
    --color-neutral-600: #757575;
    --color-neutral-700: #616161;
    --color-neutral-800: #424242;
    --color-neutral-900: #212121;

    /* Semantic Colors */
    --color-text-primary: var(--color-neutral-900);
    --color-text-secondary: var(--color-neutral-700);
    --color-text-disabled: var(--color-neutral-400);
    --color-background: var(--color-neutral-white);
    --color-surface: var(--color-neutral-50);
    --color-error: #D32F2F;
    --color-success: #388E3C;

    /* ===== Typography ===== */

    /* Font Families */
    --font-primary: 'Inter', system-ui, -apple-system, sans-serif;
    --font-heading: 'Inter', system-ui, -apple-system, sans-serif;
    --font-mono: 'Courier New', monospace;

    /* Font Sizes - Fluid Typography */
    --font-size-xs: clamp(0.75rem, 0.7rem + 0.25vw, 0.875rem);      /* 12-14px */
    --font-size-sm: clamp(0.875rem, 0.825rem + 0.25vw, 1rem);       /* 14-16px */
    --font-size-base: clamp(1rem, 0.95rem + 0.25vw, 1.125rem);      /* 16-18px */
    --font-size-md: clamp(1.125rem, 1.05rem + 0.375vw, 1.25rem);    /* 18-20px */
    --font-size-lg: clamp(1.25rem, 1.15rem + 0.5vw, 1.5rem);        /* 20-24px */
    --font-size-xl: clamp(1.5rem, 1.35rem + 0.75vw, 2rem);          /* 24-32px */
    --font-size-2xl: clamp(2rem, 1.75rem + 1.25vw, 3rem);           /* 32-48px */
    --font-size-3xl: clamp(2.5rem, 2rem + 2.5vw, 4rem);             /* 40-64px */

    /* Font Weights */
    --font-weight-light: 300;
    --font-weight-regular: 400;
    --font-weight-medium: 500;
    --font-weight-semibold: 600;
    --font-weight-bold: 700;

    /* Line Heights */
    --line-height-tight: 1.2;
    --line-height-normal: 1.5;
    --line-height-relaxed: 1.75;

    /* ===== Spacing ===== */

    --space-xs: 0.25rem;    /* 4px */
    --space-sm: 0.5rem;     /* 8px */
    --space-md: 1rem;       /* 16px */
    --space-lg: 1.5rem;     /* 24px */
    --space-xl: 2rem;       /* 32px */
    --space-2xl: 3rem;      /* 48px */
    --space-3xl: 4rem;      /* 64px */
    --space-4xl: 6rem;      /* 96px */

    /* ===== Layout ===== */

    --container-max-width: 1200px;
    --container-padding: var(--space-md);

    /* Grid */
    --grid-columns: 12;
    --grid-gap: var(--space-lg);

    /* ===== Borders & Shadows ===== */

    --border-radius-sm: 4px;
    --border-radius-md: 8px;
    --border-radius-lg: 12px;
    --border-radius-xl: 16px;
    --border-radius-full: 9999px;

    --border-width: 1px;
    --border-color: var(--color-neutral-300);

    /* Shadows */
    --shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
    --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
    --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
    --shadow-xl: 0 20px 25px -5px rgba(0, 0, 0, 0.1);

    /* ===== Transitions ===== */

    --transition-fast: 150ms ease-in-out;
    --transition-base: 250ms ease-in-out;
    --transition-slow: 350ms ease-in-out;

    /* ===== Z-Index Scale ===== */

    --z-dropdown: 1000;
    --z-sticky: 1020;
    --z-fixed: 1030;
    --z-modal-backdrop: 1040;
    --z-modal: 1050;
    --z-popover: 1060;
    --z-tooltip: 1070;
}
```

### Responsive Breakpoints

```css
/* abstracts/_breakpoints.css */

:root {
    --breakpoint-xs: 320px;   /* Small phones */
    --breakpoint-sm: 576px;   /* Large phones */
    --breakpoint-md: 768px;   /* Tablets */
    --breakpoint-lg: 992px;   /* Desktops */
    --breakpoint-xl: 1200px;  /* Large desktops */
    --breakpoint-2xl: 1400px; /* Extra large screens */
}

/* Media Query Mixins (via custom properties) */
/* Use in CSS as: @media (min-width: 768px) { ... } */
```

### CSS File Organization Strategy

**Import Order in main.css:**

```css
/* Main entry point: styles/main.css */

/* 1. Abstracts - No output */
@import './abstracts/_variables.css';
@import './abstracts/_breakpoints.css';

/* 2. Base - Foundation */
@import './base/_reset.css';
@import './base/_typography.css';
@import './base/_utilities.css';

/* 3. Layout - Structure */
@import './layout/_container.css';
@import './layout/_grid.css';
@import './layout/_header.css';
@import './layout/_footer.css';

/* 4. Components - UI Building Blocks */
@import './components/_buttons.css';
@import './components/_cards.css';
@import './components/_menu-item.css';
@import './components/_hero.css';
@import './components/_gallery.css';
@import './components/_modal.css';
@import './components/_forms.css';

/* 5. Pages - Page-specific overrides */
@import './pages/_home.css';
@import './pages/_menu.css';
@import './pages/_about.css';
@import './pages/_contact.css';
```

### CSS Component Example (BEM Methodology)

```css
/* components/_menu-item.css */

.menu-item {
    /* Block */
    display: flex;
    flex-direction: column;
    background: var(--color-neutral-white);
    border-radius: var(--border-radius-md);
    box-shadow: var(--shadow-md);
    transition: transform var(--transition-base),
                box-shadow var(--transition-base);
    overflow: hidden;
}

.menu-item:hover {
    transform: translateY(-4px);
    box-shadow: var(--shadow-lg);
}

.menu-item__image {
    /* Element */
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.menu-item__content {
    padding: var(--space-lg);
}

.menu-item__title {
    font-size: var(--font-size-lg);
    font-weight: var(--font-weight-semibold);
    color: var(--color-text-primary);
    margin-bottom: var(--space-sm);
}

.menu-item__description {
    font-size: var(--font-size-sm);
    color: var(--color-text-secondary);
    line-height: var(--line-height-relaxed);
    margin-bottom: var(--space-md);
}

.menu-item__footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.menu-item__price {
    font-size: var(--font-size-md);
    font-weight: var(--font-weight-bold);
    color: var(--color-primary-main);
}

.menu-item--featured {
    /* Modifier */
    border: 2px solid var(--color-accent-gold);
}

.menu-item--vegetarian::after {
    content: '🌱';
    margin-left: var(--space-xs);
}
```

### Utility Classes

```css
/* base/_utilities.css */

/* Spacing utilities */
.mt-sm { margin-top: var(--space-sm); }
.mt-md { margin-top: var(--space-md); }
.mt-lg { margin-top: var(--space-lg); }
/* ... more spacing utilities */

/* Flexbox utilities */
.flex { display: flex; }
.flex-column { flex-direction: column; }
.justify-center { justify-content: center; }
.items-center { align-items: center; }
.gap-md { gap: var(--space-md); }

/* Text utilities */
.text-center { text-align: center; }
.text-primary { color: var(--color-text-primary); }
.font-bold { font-weight: var(--font-weight-bold); }

/* Visibility utilities */
.sr-only {
    /* Screen reader only */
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

/* Responsive utilities */
@media (max-width: 767px) {
    .hide-mobile { display: none; }
}

@media (min-width: 768px) {
    .hide-desktop { display: none; }
}
```

---

## 6. JavaScript Architecture

### Module Pattern & ES6 Modules

**Decision**: Use ES6 modules with defer/async loading, no build step initially (progressive enhancement).

### Module Structure

```javascript
// scripts/main.js - Entry point

import { initNavigation } from './components/navigation.js';
import { initGallery } from './components/gallery.js';
import { initMenuFilter } from './components/menuFilter.js';
import { initContactForm } from './components/contactForm.js';
import { initLazyLoad } from './components/lazyLoad.js';
import { initI18n } from './modules/i18n.js';

// Initialize on DOM ready
document.addEventListener('DOMContentLoaded', () => {
    initI18n();
    initNavigation();
    initLazyLoad();
    initGallery();
    initMenuFilter();
    initContactForm();
});
```

### Component Example: Navigation

```javascript
// components/navigation.js

import { $, $$ } from '../utils/dom.js';
import { debounce } from '../utils/events.js';

export function initNavigation() {
    const header = $('.site-header');
    const mobileMenuToggle = $('.mobile-menu-toggle');
    const mainNav = $('.main-nav');

    // Mobile menu toggle
    mobileMenuToggle?.addEventListener('click', () => {
        const isOpen = mainNav.classList.toggle('is-open');
        mobileMenuToggle.setAttribute('aria-expanded', isOpen);
        document.body.classList.toggle('menu-open', isOpen);
    });

    // Sticky header on scroll
    const handleScroll = debounce(() => {
        const scrolled = window.scrollY > 100;
        header.classList.toggle('is-scrolled', scrolled);
    }, 100);

    window.addEventListener('scroll', handleScroll, { passive: true });

    // Smooth scroll for anchor links
    $$('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', (e) => {
            e.preventDefault();
            const target = $(anchor.getAttribute('href'));
            target?.scrollIntoView({ behavior: 'smooth', block: 'start' });
        });
    });
}
```

### Utility Functions

```javascript
// utils/dom.js

export const $ = (selector, context = document) =>
    context.querySelector(selector);

export const $$ = (selector, context = document) =>
    Array.from(context.querySelectorAll(selector));

export const createElement = (tag, className = '', content = '') => {
    const el = document.createElement(tag);
    if (className) el.className = className;
    if (content) el.textContent = content;
    return el;
};

export const addClass = (el, ...classes) => el?.classList.add(...classes);
export const removeClass = (el, ...classes) => el?.classList.remove(...classes);
export const toggleClass = (el, className) => el?.classList.toggle(className);
```

```javascript
// utils/events.js

export const debounce = (func, wait) => {
    let timeout;
    return function executedFunction(...args) {
        clearTimeout(timeout);
        timeout = setTimeout(() => func.apply(this, args), wait);
    };
};

export const throttle = (func, limit) => {
    let inThrottle;
    return function executedFunction(...args) {
        if (!inThrottle) {
            func.apply(this, args);
            inThrottle = true;
            setTimeout(() => inThrottle = false, limit);
        }
    };
};
```

### Lazy Loading Images

```javascript
// components/lazyLoad.js

export function initLazyLoad() {
    const images = document.querySelectorAll('img[data-src]');

    const imageObserver = new IntersectionObserver((entries, observer) => {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                const img = entry.target;
                img.src = img.dataset.src;
                img.classList.add('loaded');
                img.removeAttribute('data-src');
                observer.unobserve(img);
            }
        });
    }, {
        rootMargin: '50px 0px',
        threshold: 0.01
    });

    images.forEach(img => imageObserver.observe(img));
}
```

### Module Responsibilities

| Module | Responsibility |
|--------|---------------|
| **navigation.js** | Mobile menu, sticky header, smooth scroll |
| **gallery.js** | Image gallery, lightbox modal |
| **menuFilter.js** | Filter menu items by category |
| **contactForm.js** | Form validation, submission handling |
| **lazyLoad.js** | Lazy load images with IntersectionObserver |
| **i18n.js** | Language switching (DE/EN) |
| **analytics.js** | Google Analytics event tracking |
| **mapLoader.js** | Google Maps API initialization |

---

## 7. Design System

### Color Scheme

**Primary Palette: Warm Berlin Café**

```
Espresso Brown: #2C1810 - Headers, emphasis
Coffee Brown:   #5D4037 - Primary brand color
Latte Brown:    #8D6E63 - Hover states, accents
Cream:          #D7CCC8 - Backgrounds, subtle elements
```

**Secondary Palette: Berlin Urban**

```
Deep Blue:      #1A237E - Links, CTAs
Vibrant Blue:   #3F51B5 - Interactive elements
Light Blue:     #7986CB - Highlights
```

**Accent Colors**

```
Warm Gold:      #FFB300 - Special items, badges
Fresh Green:    #4CAF50 - Success states, vegetarian indicators
```

### Typography System

**Font Family**: Inter (Variable Font)

- **Why Inter**: Modern, highly readable, excellent at small sizes, supports German characters
- **Fallback**: System fonts for performance
- **Format**: WOFF2 (best compression)

**Type Scale**

| Name | Size (rem) | Use Case |
|------|-----------|----------|
| xs   | 0.75-0.875 | Captions, labels |
| sm   | 0.875-1    | Body small, navigation |
| base | 1-1.125    | Body text, descriptions |
| md   | 1.125-1.25 | Subheadings, lead text |
| lg   | 1.25-1.5   | Card titles, section headers |
| xl   | 1.5-2      | Page titles |
| 2xl  | 2-3        | Hero headings |
| 3xl  | 2.5-4      | Display headings |

**Font Weights**

- Light (300): Subtle text
- Regular (400): Body text
- Medium (500): Emphasis
- Semibold (600): Subheadings
- Bold (700): Headings, CTAs

### Spacing System

**8px base unit** (0.5rem)

```
xs:  4px   (0.25rem)
sm:  8px   (0.5rem)
md:  16px  (1rem)
lg:  24px  (1.5rem)
xl:  32px  (2rem)
2xl: 48px  (3rem)
3xl: 64px  (4rem)
4xl: 96px  (6rem)
```

### Component States

**Interactive States**

```css
/* Default → Hover → Active → Focus → Disabled */

.button {
    background: var(--color-primary-main);
}

.button:hover {
    background: var(--color-primary-dark);
    transform: translateY(-2px);
}

.button:active {
    transform: translateY(0);
}

.button:focus-visible {
    outline: 2px solid var(--color-accent-gold);
    outline-offset: 2px;
}

.button:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}
```

### Iconography

- **Source**: Heroicons (MIT license, clean design)
- **Format**: Inline SVG for flexibility
- **Size**: 24px default, 16px small, 32px large
- **Usage**: Navigation, feature highlights, social links

---

## 8. Performance Strategy

### Performance Budget

| Metric | Target | Tool |
|--------|--------|------|
| First Contentful Paint | < 1.5s | Lighthouse |
| Largest Contentful Paint | < 2.5s | Web Vitals |
| Time to Interactive | < 3.0s | Lighthouse |
| Total Blocking Time | < 300ms | Lighthouse |
| Cumulative Layout Shift | < 0.1 | Web Vitals |
| Speed Index | < 3.0s | Lighthouse |

### Optimization Techniques

#### 1. Image Optimization

**Strategy**: WebP with JPEG/PNG fallbacks

```html
<picture>
    <source srcset="hero.webp" type="image/webp">
    <source srcset="hero.jpg" type="image/jpeg">
    <img src="hero.jpg" alt="Café interior" loading="lazy">
</picture>
```

**Image Sizing**

| Use Case | Max Width | Quality | Format |
|----------|-----------|---------|--------|
| Hero images | 1920px | 80% | WebP + JPEG |
| Menu items | 800px | 75% | WebP + JPEG |
| Gallery thumbnails | 400px | 70% | WebP + JPEG |
| Icons | Vector | - | SVG |

**Tools**: Sharp.js for automated optimization

#### 2. CSS Optimization

- **Critical CSS**: Inline above-the-fold styles
- **Minification**: Remove whitespace, comments
- **Purge unused**: Remove unused selectors (PurgeCSS)
- **Concatenation**: Single CSS file (HTTP/2 allows multiple)

#### 3. JavaScript Optimization

- **Defer/Async**: Non-critical scripts
- **Code splitting**: Load features on demand
- **Tree shaking**: Remove unused code
- **Minification**: Terser for production

```html
<!-- Critical: defer -->
<script src="main.js" defer></script>

<!-- Non-critical: async -->
<script src="analytics.js" async></script>
```

#### 4. Font Optimization

```css
@font-face {
    font-family: 'Inter';
    font-style: normal;
    font-weight: 300 700;
    font-display: swap; /* Prevent FOIT */
    src: url('../fonts/inter/inter-var.woff2') format('woff2');
}
```

**Preload critical fonts**:

```html
<link rel="preload" href="/fonts/inter/inter-var.woff2" as="font" type="font/woff2" crossorigin>
```

#### 5. Resource Hints

```html
<!-- DNS prefetch for external resources -->
<link rel="dns-prefetch" href="//maps.googleapis.com">
<link rel="dns-prefetch" href="//www.google-analytics.com">

<!-- Preconnect for critical third-parties -->
<link rel="preconnect" href="https://fonts.googleapis.com">

<!-- Prefetch next likely navigation -->
<link rel="prefetch" href="/menu.html">
```

#### 6. Caching Strategy

**HTTP Headers** (Netlify _headers file):

```
/assets/*
  Cache-Control: public, max-age=31536000, immutable

/*.html
  Cache-Control: public, max-age=0, must-revalidate

/*.css
  Cache-Control: public, max-age=31536000, immutable

/*.js
  Cache-Control: public, max-age=31536000, immutable
```

#### 7. Lazy Loading

- **Images**: `loading="lazy"` attribute + IntersectionObserver fallback
- **Iframes**: Lazy load Google Maps
- **Below-fold content**: Load on scroll

### Monitoring & Metrics

**Tools**:
- Lighthouse CI (automated audits)
- WebPageTest (detailed waterfall)
- Chrome DevTools (Performance tab)
- Google Analytics (Real User Monitoring)

---

## 9. Accessibility Strategy

### WCAG 2.1 Level AA Compliance

#### 1. Perceivable

**Color Contrast**

- Text < 18px: 4.5:1 minimum
- Text ≥ 18px or bold: 3:1 minimum
- UI components: 3:1 minimum

**Tool**: WebAIM Contrast Checker

**Alternative Text**

```html
<!-- Informative images -->
<img src="latte.jpg" alt="Cappuccino with latte art heart design">

<!-- Decorative images -->
<img src="pattern.svg" alt="" role="presentation">

<!-- Complex images -->
<figure>
    <img src="seating-plan.jpg" alt="Café seating layout">
    <figcaption>
        Ground floor: 12 tables. Upper floor: 8 tables with view.
    </figcaption>
</figure>
```

#### 2. Operable

**Keyboard Navigation**

- All interactive elements focusable
- Logical tab order (no `tabindex > 0`)
- Visible focus indicators
- Skip to main content link

```html
<a href="#main-content" class="skip-link">Skip to main content</a>
```

```css
.skip-link {
    position: absolute;
    top: -40px;
    left: 0;
    z-index: 100;
}

.skip-link:focus {
    top: 0;
}
```

**Touch Targets**

- Minimum size: 44x44px (iOS) / 48x48px (Android)
- Adequate spacing between targets

#### 3. Understandable

**Language Declaration**

```html
<html lang="de">
<head>
    <meta charset="UTF-8">
    ...
</head>
```

**Form Labels**

```html
<form>
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" required aria-required="true">

    <label for="email">E-Mail:</label>
    <input type="email" id="email" name="email" required
           aria-describedby="email-help">
    <span id="email-help" class="help-text">
        We'll never share your email.
    </span>
</form>
```

**Error Handling**

```html
<input type="email" id="email" aria-invalid="true" aria-describedby="email-error">
<span id="email-error" role="alert" class="error-message">
    Please enter a valid email address.
</span>
```

#### 4. Robust

**Semantic HTML**

- Use native elements (`<button>`, `<a>`, `<input>`)
- ARIA only when necessary
- Valid HTML5 (W3C validator)

**ARIA Landmarks**

```html
<header role="banner">...</header>
<nav role="navigation" aria-label="Main">...</nav>
<main role="main">...</main>
<aside role="complementary">...</aside>
<footer role="contentinfo">...</footer>
```

### Testing Checklist

- [ ] axe DevTools scan (0 violations)
- [ ] Keyboard-only navigation test
- [ ] Screen reader test (NVDA/JAWS/VoiceOver)
- [ ] Color contrast verification
- [ ] Zoom to 200% (no horizontal scroll)
- [ ] HTML validation (W3C)

---

## 10. SEO Strategy

### On-Page SEO

#### Meta Tags Template

```html
<!-- Primary Meta Tags -->
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bar und Café Alfima - Specialty Coffee & Food in Berlin</title>
<meta name="description" content="Visit Bar und Café Alfima in Berlin for specialty coffee, homemade cakes, and a cozy atmosphere. Located in [neighborhood]. Open daily.">
<meta name="keywords" content="Berlin café, specialty coffee, homemade cakes, bar, breakfast Berlin">

<!-- Open Graph / Facebook -->
<meta property="og:type" content="website">
<meta property="og:url" content="https://alfima.de/">
<meta property="og:title" content="Bar und Café Alfima - Specialty Coffee & Food in Berlin">
<meta property="og:description" content="Visit Bar und Café Alfima in Berlin for specialty coffee, homemade cakes, and a cozy atmosphere.">
<meta property="og:image" content="https://alfima.de/assets/images/og-image.jpg">
<meta property="og:locale" content="de_DE">

<!-- Twitter -->
<meta property="twitter:card" content="summary_large_image">
<meta property="twitter:url" content="https://alfima.de/">
<meta property="twitter:title" content="Bar und Café Alfima - Specialty Coffee & Food in Berlin">
<meta property="twitter:description" content="Visit Bar und Café Alfima in Berlin for specialty coffee, homemade cakes, and a cozy atmosphere.">
<meta property="twitter:image" content="https://alfima.de/assets/images/twitter-image.jpg">

<!-- Canonical URL -->
<link rel="canonical" href="https://alfima.de/">

<!-- Favicon -->
<link rel="icon" type="image/png" sizes="32x32" href="/assets/images/favicon/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="/assets/images/favicon/favicon-16x16.png">
<link rel="apple-touch-icon" sizes="180x180" href="/assets/images/favicon/apple-touch-icon.png">
```

#### Structured Data (JSON-LD)

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Cafe",
  "name": "Bar und Café Alfima",
  "image": "https://alfima.de/assets/images/cafe-exterior.jpg",
  "description": "Cozy café and bar in Berlin serving specialty coffee, homemade cakes, and light meals.",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Example Straße 123",
    "addressLocality": "Berlin",
    "postalCode": "10115",
    "addressCountry": "DE"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 52.5200,
    "longitude": 13.4050
  },
  "url": "https://alfima.de",
  "telephone": "+49-30-12345678",
  "priceRange": "€€",
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "08:00",
      "closes": "22:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Saturday", "Sunday"],
      "opens": "09:00",
      "closes": "23:00"
    }
  ],
  "servesCuisine": "European, Café",
  "menu": "https://alfima.de/menu.html",
  "acceptsReservations": "True",
  "sameAs": [
    "https://www.facebook.com/alfima",
    "https://www.instagram.com/alfima"
  ]
}
</script>
```

### Technical SEO

#### Sitemap (sitemap.xml)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://alfima.de/</loc>
    <lastmod>2025-10-25</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://alfima.de/menu.html</loc>
    <lastmod>2025-10-25</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.8</priority>
  </url>
  <!-- Additional pages -->
</urlset>
```

#### Robots.txt

```
User-agent: *
Allow: /

Sitemap: https://alfima.de/sitemap.xml
```

### Content Strategy

1. **Homepage**: Target "Berlin café", "specialty coffee Berlin"
2. **Menu**: Target "café menu Berlin", "breakfast Berlin"
3. **About**: Brand story, local sourcing, Berlin community
4. **Events**: Regular updates, fresh content for crawlers
5. **Blog** (optional): Coffee culture, recipes, local recommendations

### Local SEO

- Google My Business listing
- NAP consistency (Name, Address, Phone)
- Local keywords in content
- Embedded Google Maps
- German and English versions

---

## 11. Technology Stack

### Core Technologies

| Layer | Technology | Version | Rationale |
|-------|-----------|---------|-----------|
| **HTML** | HTML5 | - | Semantic, accessible markup |
| **CSS** | CSS3 + Custom Properties | - | Modern, no preprocessor needed |
| **JavaScript** | ES6+ Modules | - | Native browser support, no build step |
| **Fonts** | Inter (Variable) | Latest | Excellent readability, performance |
| **Icons** | Heroicons | 2.x | Clean, modern, MIT license |

### Optional Enhancements

| Enhancement | Technology | When to Add |
|-------------|-----------|-------------|
| **Build Process** | Vite | If bundling needed |
| **CSS Processing** | PostCSS + Autoprefixer | For older browser support |
| **Image Optimization** | Sharp.js | Automated builds |
| **Analytics** | Google Analytics 4 | Track user behavior |
| **Maps** | Google Maps API | Contact page integration |
| **Forms** | Netlify Forms | Simple contact submissions |

### Development Tools

| Tool | Purpose |
|------|---------|
| **VS Code** | Code editor |
| **Live Server** | Local development server |
| **Lighthouse** | Performance/accessibility audits |
| **axe DevTools** | Accessibility testing |
| **Chrome DevTools** | Debugging, performance profiling |
| **Git** | Version control |

### Deployment

**Recommended: Netlify** (free tier)

- Automatic HTTPS
- CDN distribution
- Form handling
- Automatic deploys from Git
- Edge functions (if needed)

**Alternative: Vercel, GitHub Pages**

---

## 12. Architecture Decision Records

### ADR-001: CSS Methodology (BEM + Utility)

**Status**: Accepted
**Date**: 2025-10-25
**Decision Maker**: System Architect

#### Context

Need to choose a CSS methodology that balances:
- Maintainability
- Scalability
- Learning curve
- Performance

#### Options Considered

1. **Pure BEM**: Block Element Modifier
2. **Utility-first (Tailwind-like)**: Atomic CSS classes
3. **Hybrid BEM + Utilities**: Combination approach

#### Decision

**Hybrid approach**: BEM for components, utilities for spacing/layout.

#### Rationale

- **BEM**: Clear component boundaries, self-documenting
- **Utilities**: Rapid prototyping, consistent spacing
- **No CSS-in-JS**: Keep concerns separated, better caching
- **No preprocessor**: Modern CSS custom properties sufficient

#### Consequences

**Positive**:
- Clear component ownership
- Consistent spacing via utilities
- Easy to understand for new developers
- Good performance (no runtime cost)

**Negative**:
- Two methodologies to learn
- Potential class name verbosity
- Need discipline to maintain consistency

---

### ADR-002: Vanilla JavaScript (No Framework)

**Status**: Accepted
**Date**: 2025-10-25
**Decision Maker**: System Architect

#### Context

Need to choose JavaScript approach for a relatively simple website.

#### Options Considered

1. **React/Vue**: Modern frameworks
2. **Alpine.js**: Lightweight reactive framework
3. **Vanilla JS**: Plain JavaScript with ES6 modules

#### Decision

**Vanilla JavaScript** with ES6 modules.

#### Rationale

- **Simplicity**: Website complexity doesn't justify framework overhead
- **Performance**: Zero framework bytes, faster initial load
- **Learning curve**: Standard JavaScript, no framework-specific knowledge
- **Future-proof**: No dependency updates, deprecations
- **Progressive enhancement**: Works without JavaScript (mostly)

#### Consequences

**Positive**:
- Best performance (no framework bundle)
- No build step required (initially)
- Direct DOM manipulation, full control
- Easy to understand and maintain

**Negative**:
- More verbose code for complex interactions
- Manual state management
- Need to handle browser compatibility manually
- May need refactor if complexity grows significantly

---

### ADR-003: WebP Image Format with Fallbacks

**Status**: Accepted
**Date**: 2025-10-25
**Decision Maker**: System Architect

#### Context

Need to optimize images for performance while maintaining compatibility.

#### Options Considered

1. **JPEG/PNG only**: Universal support, larger files
2. **WebP only**: Best compression, limited support
3. **WebP with JPEG/PNG fallbacks**: Progressive enhancement

#### Decision

**WebP with JPEG/PNG fallbacks** using `<picture>` element.

#### Rationale

- **Performance**: WebP 25-35% smaller than JPEG
- **Quality**: Better compression at same visual quality
- **Compatibility**: Fallback ensures universal support
- **Progressive**: Browsers use best format they support

#### Implementation

```html
<picture>
    <source srcset="image.webp" type="image/webp">
    <img src="image.jpg" alt="Description">
</picture>
```

#### Consequences

**Positive**:
- Significant bandwidth savings (WebP users)
- Better performance metrics
- Universal browser support via fallback

**Negative**:
- Need to generate two image formats
- Slightly more complex HTML markup
- Increased storage (two versions per image)

---

### ADR-004: Mobile-First Responsive Design

**Status**: Accepted
**Date**: 2025-10-25
**Decision Maker**: System Architect

#### Context

Need to decide approach for responsive design.

#### Options Considered

1. **Desktop-first**: Design for desktop, scale down
2. **Mobile-first**: Design for mobile, scale up
3. **Adaptive**: Separate mobile/desktop sites

#### Decision

**Mobile-first responsive design**.

#### Rationale

- **Usage patterns**: >60% mobile traffic expected
- **Performance**: Mobile CSS loaded first (progressive enhancement)
- **Design constraint**: Forces focus on essential content
- **Future-proof**: Easier to scale up than down

#### Implementation

```css
/* Base styles: Mobile (320px+) */
.component { ... }

/* Tablet (768px+) */
@media (min-width: 768px) {
    .component { ... }
}

/* Desktop (1200px+) */
@media (min-width: 1200px) {
    .component { ... }
}
```

#### Consequences

**Positive**:
- Better mobile performance
- Content prioritization
- Simpler media queries (min-width)
- Progressive enhancement philosophy

**Negative**:
- May require rethinking desktop-first designs
- Initial wireframes start with constraints

---

### ADR-005: No Build Step (Initially)

**Status**: Accepted
**Date**: 2025-10-25
**Decision Maker**: System Architect

#### Context

Need to decide if build tooling (Webpack, Vite, etc.) is necessary.

#### Options Considered

1. **Full build pipeline**: Webpack/Vite from start
2. **No build step**: Direct browser loading
3. **Minimal build**: Just minification/optimization

#### Decision

**No build step initially**, add later if needed.

#### Rationale

- **Simplicity**: Direct file editing, instant preview
- **Learning curve**: No tooling knowledge required
- **Development speed**: No compile step
- **Modern browsers**: Native ES6 modules support

#### When to Add Build Step

- Need for TypeScript
- Advanced optimizations (tree-shaking, code splitting)
- CSS preprocessing becomes necessary
- Multiple developers with different environments

#### Consequences

**Positive**:
- Faster development iteration
- Simpler deployment
- No npm dependencies to manage
- Easy to understand for beginners

**Negative**:
- Manual minification for production
- No automatic vendor prefixing
- Limited optimization options
- Harder to use some modern tools

---

## Deployment Checklist

### Pre-Launch

- [ ] Performance audit (Lighthouse > 90)
- [ ] Accessibility audit (axe DevTools, 0 violations)
- [ ] Cross-browser testing (Chrome, Firefox, Safari, Edge)
- [ ] Mobile device testing (iOS, Android)
- [ ] SEO audit (meta tags, structured data, sitemap)
- [ ] HTML validation (W3C validator)
- [ ] Image optimization (all images < 200KB)
- [ ] Security headers (CSP, X-Frame-Options)
- [ ] Analytics integration
- [ ] Google My Business setup
- [ ] SSL certificate (HTTPS)
- [ ] 404 page
- [ ] Favicon set

### Post-Launch

- [ ] Submit sitemap to Google Search Console
- [ ] Monitor Core Web Vitals
- [ ] Set up uptime monitoring
- [ ] Regular content updates
- [ ] Review analytics monthly
- [ ] Test contact forms
- [ ] Backup strategy

---

## Maintenance & Evolution

### Regular Tasks

**Weekly**:
- Check analytics for errors
- Monitor site uptime
- Review contact form submissions

**Monthly**:
- Update content (events, menu changes)
- Review performance metrics
- Check for broken links
- Security updates

**Quarterly**:
- Accessibility audit
- Performance review
- SEO ranking check
- User feedback analysis

### Future Enhancements

**Phase 2** (3-6 months):
- Online reservation system
- Blog section
- Customer testimonials
- Newsletter signup
- Event calendar

**Phase 3** (6-12 months):
- Multi-language support (DE/EN/FR)
- Online ordering (takeaway)
- Loyalty program integration
- Advanced analytics

---

## Conclusion

This architecture provides a solid foundation for the Bar und Café Alfima website, balancing:

- **Performance**: Fast, optimized for Core Web Vitals
- **Accessibility**: WCAG 2.1 AA compliant
- **Maintainability**: Clean code structure, documented decisions
- **Scalability**: Modular architecture, easy to extend
- **User Experience**: Mobile-first, intuitive navigation
- **SEO**: Structured data, semantic HTML, local optimization

The vanilla JavaScript approach and no-build-step philosophy keeps the project simple initially, with clear upgrade paths as needs evolve.

---

**Document Version**: 1.0.0
**Next Review**: 2025-11-25
**Contact**: Architecture Team
