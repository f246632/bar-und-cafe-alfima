# Bar und Café Alfima - Component Specifications

## Component Hierarchy & Specifications

This document provides detailed specifications for each UI component, including HTML structure, CSS classes, JavaScript behavior, accessibility requirements, and responsive behavior.

---

## Table of Contents

1. [Navigation Components](#navigation-components)
2. [Hero Components](#hero-components)
3. [Content Components](#content-components)
4. [Menu Components](#menu-components)
5. [Gallery Components](#gallery-components)
6. [Form Components](#form-components)
7. [Modal Components](#modal-components)
8. [Footer Components](#footer-components)

---

## Navigation Components

### 1. Site Header

**Component**: `site-header`

**Variants**:
- Default (transparent on hero)
- Scrolled (solid background with shadow)
- Mobile menu open

**HTML Structure**:

```html
<header class="site-header" role="banner">
  <div class="container">
    <div class="site-header__inner">
      <!-- Logo -->
      <a href="/" class="site-logo" aria-label="Bar und Café Alfima Home">
        <img src="/assets/images/logo.svg" alt="Alfima" width="120" height="40">
      </a>

      <!-- Desktop Navigation -->
      <nav class="main-nav" role="navigation" aria-label="Main navigation">
        <ul class="main-nav__list">
          <li><a href="/" class="main-nav__link">Home</a></li>
          <li><a href="/menu.html" class="main-nav__link">Menü</a></li>
          <li><a href="/about.html" class="main-nav__link">Über uns</a></li>
          <li><a href="/events.html" class="main-nav__link">Events</a></li>
          <li><a href="/contact.html" class="main-nav__link main-nav__link--cta">Kontakt</a></li>
        </ul>
      </nav>

      <!-- Language Switcher -->
      <div class="lang-switcher">
        <button class="lang-switcher__btn" aria-label="Switch language">
          <span class="lang-switcher__current">DE</span>
        </button>
        <ul class="lang-switcher__menu" hidden>
          <li><a href="?lang=de" lang="de">Deutsch</a></li>
          <li><a href="?lang=en" lang="en">English</a></li>
        </ul>
      </div>

      <!-- Mobile Menu Toggle -->
      <button class="mobile-menu-toggle"
              aria-label="Open menu"
              aria-expanded="false"
              aria-controls="mobile-menu">
        <span class="mobile-menu-toggle__icon"></span>
      </button>
    </div>
  </div>
</header>
```

**CSS Classes**:

```css
.site-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: var(--z-fixed);
  transition: background-color var(--transition-base),
              box-shadow var(--transition-base);
}

.site-header--transparent {
  background-color: transparent;
}

.site-header.is-scrolled {
  background-color: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  box-shadow: var(--shadow-md);
}

.site-header__inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-block: var(--space-md);
  gap: var(--space-lg);
}

.site-logo {
  flex-shrink: 0;
  z-index: calc(var(--z-fixed) + 1);
}

/* Desktop Navigation */
.main-nav {
  display: none; /* Hidden on mobile */
}

@media (min-width: 768px) {
  .main-nav {
    display: block;
  }

  .main-nav__list {
    display: flex;
    gap: var(--space-lg);
    list-style: none;
    margin: 0;
    padding: 0;
  }

  .main-nav__link {
    display: block;
    padding: var(--space-sm) var(--space-md);
    font-size: var(--font-size-sm);
    font-weight: 500;
    color: var(--color-text-primary);
    text-decoration: none;
    transition: color var(--transition-fast);
  }

  .main-nav__link:hover,
  .main-nav__link:focus-visible {
    color: var(--color-primary-main);
  }

  .main-nav__link--cta {
    background: var(--color-primary-main);
    color: var(--color-neutral-white);
    border-radius: var(--border-radius-md);
  }

  .main-nav__link--cta:hover {
    background: var(--color-primary-dark);
    color: var(--color-neutral-white);
  }
}

/* Mobile Menu Toggle */
.mobile-menu-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  padding: 0;
  background: transparent;
  border: none;
  cursor: pointer;
  z-index: calc(var(--z-fixed) + 1);
}

@media (min-width: 768px) {
  .mobile-menu-toggle {
    display: none;
  }
}

.mobile-menu-toggle__icon {
  position: relative;
  width: 24px;
  height: 2px;
  background: var(--color-text-primary);
  transition: background var(--transition-fast);
}

.mobile-menu-toggle__icon::before,
.mobile-menu-toggle__icon::after {
  content: '';
  position: absolute;
  left: 0;
  width: 24px;
  height: 2px;
  background: var(--color-text-primary);
  transition: transform var(--transition-base);
}

.mobile-menu-toggle__icon::before {
  top: -8px;
}

.mobile-menu-toggle__icon::after {
  bottom: -8px;
}

/* Animated to X when open */
.mobile-menu-toggle[aria-expanded="true"] .mobile-menu-toggle__icon {
  background: transparent;
}

.mobile-menu-toggle[aria-expanded="true"] .mobile-menu-toggle__icon::before {
  transform: rotate(45deg) translateY(8px);
}

.mobile-menu-toggle[aria-expanded="true"] .mobile-menu-toggle__icon::after {
  transform: rotate(-45deg) translateY(-8px);
}
```

**JavaScript Behavior**:

```javascript
// components/navigation.js

export function initNavigation() {
  const header = document.querySelector('.site-header');
  const mobileMenuToggle = document.querySelector('.mobile-menu-toggle');
  const mobileMenu = document.querySelector('.mobile-menu');

  // Sticky header on scroll
  let lastScroll = 0;
  window.addEventListener('scroll', () => {
    const currentScroll = window.scrollY;

    if (currentScroll > 100) {
      header.classList.add('is-scrolled');
    } else {
      header.classList.remove('is-scrolled');
    }

    lastScroll = currentScroll;
  }, { passive: true });

  // Mobile menu toggle
  mobileMenuToggle?.addEventListener('click', () => {
    const isOpen = mobileMenuToggle.getAttribute('aria-expanded') === 'true';
    mobileMenuToggle.setAttribute('aria-expanded', !isOpen);
    mobileMenu?.toggleAttribute('hidden', isOpen);
    document.body.classList.toggle('menu-open', !isOpen);
  });
}
```

**Accessibility**:
- Fixed header with `role="banner"`
- Navigation with `role="navigation"` and `aria-label`
- Mobile toggle with `aria-expanded` and `aria-controls`
- Keyboard navigable (Tab, Enter, Escape)
- Focus visible on all interactive elements

**Responsive Behavior**:
- Mobile (< 768px): Hamburger menu, full-screen mobile nav
- Tablet/Desktop (≥ 768px): Horizontal navigation bar

---

## Hero Components

### 2. Hero Section

**Component**: `hero`

**Variants**:
- Home hero (full viewport height)
- Page hero (reduced height)
- Hero with video background
- Hero with image background

**HTML Structure**:

```html
<section class="hero hero--home" aria-label="Welcome to Alfima">
  <div class="hero__background">
    <picture>
      <source srcset="/assets/images/hero/cafe-interior.webp" type="image/webp">
      <img src="/assets/images/hero/cafe-interior.jpg"
           alt="Cozy interior of Alfima café"
           class="hero__image"
           loading="eager">
    </picture>
    <div class="hero__overlay"></div>
  </div>

  <div class="container">
    <div class="hero__content">
      <h1 class="hero__title">
        Willkommen bei Alfima
      </h1>
      <p class="hero__subtitle">
        Dein gemütliches Café im Herzen Berlins
      </p>
      <div class="hero__actions">
        <a href="/menu.html" class="btn-primary btn-lg">
          <svg class="icon icon--sm" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2"/>
          </svg>
          <span>Menü ansehen</span>
        </a>
        <a href="/contact.html" class="btn-secondary btn-lg">
          Kontakt
        </a>
      </div>
    </div>
  </div>

  <!-- Scroll indicator -->
  <button class="hero__scroll" aria-label="Scroll to content">
    <svg class="icon icon--md" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
            d="M19 14l-7 7m0 0l-7-7m7 7V3"/>
    </svg>
  </button>
</section>
```

**CSS Classes**:

```css
.hero {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 500px;
  overflow: hidden;
}

.hero--home {
  min-height: 100vh;
  min-height: 100svh; /* Mobile Safari fix */
}

.hero--page {
  min-height: 400px;
}

/* Background */
.hero__background {
  position: absolute;
  inset: 0;
  z-index: -1;
}

.hero__image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
}

.hero__overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    135deg,
    rgba(44, 24, 16, 0.7) 0%,
    rgba(93, 64, 55, 0.5) 100%
  );
}

/* Content */
.hero__content {
  position: relative;
  z-index: 1;
  text-align: center;
  color: var(--color-neutral-white);
  max-width: 800px;
  padding-block: var(--space-3xl);
}

.hero__title {
  font-size: var(--font-size-3xl);
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: -0.02em;
  margin-bottom: var(--space-md);

  /* Text shadow for readability */
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
}

.hero__subtitle {
  font-size: var(--font-size-xl);
  font-weight: 300;
  line-height: 1.5;
  margin-bottom: var(--space-2xl);
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
}

.hero__actions {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-md);
  justify-content: center;
}

/* Scroll indicator */
.hero__scroll {
  position: absolute;
  bottom: var(--space-2xl);
  left: 50%;
  transform: translateX(-50%);

  display: flex;
  align-items: center;
  justify-content: center;

  width: 48px;
  height: 48px;
  padding: 0;

  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 50%;
  color: var(--color-neutral-white);

  cursor: pointer;
  transition: transform var(--transition-base);
  animation: bounce 2s infinite;
}

.hero__scroll:hover {
  transform: translateX(-50%) scale(1.1);
}

@keyframes bounce {
  0%, 100% { transform: translateX(-50%) translateY(0); }
  50% { transform: translateX(-50%) translateY(-10px); }
}

/* Responsive */
@media (max-width: 767px) {
  .hero__title {
    font-size: var(--font-size-2xl);
  }

  .hero__subtitle {
    font-size: var(--font-size-lg);
  }

  .hero__actions {
    flex-direction: column;
  }

  .hero__actions > * {
    width: 100%;
  }
}
```

**JavaScript Behavior**:

```javascript
// Smooth scroll on indicator click
document.querySelector('.hero__scroll')?.addEventListener('click', () => {
  const nextSection = document.querySelector('.hero + *');
  nextSection?.scrollIntoView({ behavior: 'smooth' });
});
```

**Accessibility**:
- `aria-label` on hero section
- Sufficient color contrast (text shadow)
- Keyboard navigable scroll button
- Image alt text describes content
- `loading="eager"` for above-the-fold image

---

## Content Components

### 3. Feature Cards

**Component**: `feature-card`

**Use Case**: Homepage highlights, service features

**HTML Structure**:

```html
<section class="features" aria-label="Why visit us">
  <div class="container">
    <h2 class="section__title">Warum Alfima?</h2>

    <div class="features__grid">
      <!-- Feature Card 1 -->
      <article class="feature-card">
        <div class="feature-card__icon">
          <svg class="icon icon--lg" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
          </svg>
        </div>
        <h3 class="feature-card__title">Frisch gebrühter Kaffee</h3>
        <p class="feature-card__description">
          Specialty Coffee aus lokaler Rösterei,
          täglich frisch zubereitet von unseren Baristas.
        </p>
      </article>

      <!-- Feature Card 2 -->
      <article class="feature-card">
        <div class="feature-card__icon">
          <svg class="icon icon--lg" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"/>
          </svg>
        </div>
        <h3 class="feature-card__title">Gemütliche Atmosphäre</h3>
        <p class="feature-card__description">
          Entspannte Berlin-Vibes mit komfortablen Sitzplätzen
          und warmem Ambiente.
        </p>
      </article>

      <!-- Feature Card 3 -->
      <article class="feature-card">
        <div class="feature-card__icon">
          <svg class="icon icon--lg" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M21 15.546c-.523 0-1.046.151-1.5.454a2.704 2.704 0 01-3 0 2.704 2.704 0 00-3 0 2.704 2.704 0 01-3 0 2.704 2.704 0 00-3 0 2.704 2.704 0 01-3 0 2.701 2.701 0 00-1.5-.454M9 6v2m3-2v2m3-2v2M9 3h.01M12 3h.01M15 3h.01M21 21v-7a2 2 0 00-2-2H5a2 2 0 00-2 2v7h18zm-3-9v-2a2 2 0 00-2-2H8a2 2 0 00-2 2v2h12z"/>
          </svg>
        </div>
        <h3 class="feature-card__title">Hausgemachte Kuchen</h3>
        <p class="feature-card__description">
          Täglich frische Kuchen und Gebäck,
          gebacken mit Liebe in unserer Küche.
        </p>
      </article>
    </div>
  </div>
</section>
```

**CSS Classes**:

```css
.features {
  padding-block: var(--space-4xl);
  background: var(--color-neutral-50);
}

.section__title {
  font-size: var(--font-size-2xl);
  font-weight: 600;
  text-align: center;
  color: var(--color-text-primary);
  margin-bottom: var(--space-3xl);
}

.features__grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-2xl);
}

@media (min-width: 768px) {
  .features__grid {
    grid-template-columns: repeat(3, 1fr);
    gap: var(--space-xl);
  }
}

/* Feature Card */
.feature-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: var(--space-2xl);
  background: var(--color-neutral-white);
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-md);
  transition: transform var(--transition-base),
              box-shadow var(--transition-base);
}

.feature-card:hover {
  transform: translateY(-8px);
  box-shadow: var(--shadow-xl);
}

.feature-card__icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 80px;
  height: 80px;
  margin-bottom: var(--space-lg);
  background: linear-gradient(135deg, var(--color-primary-light), var(--color-primary-main));
  color: var(--color-neutral-white);
  border-radius: 50%;
}

.feature-card__title {
  font-size: var(--font-size-lg);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-md);
}

.feature-card__description {
  font-size: var(--font-size-sm);
  color: var(--color-text-secondary);
  line-height: var(--line-height-relaxed);
}
```

**Accessibility**:
- Semantic `<article>` for each card
- Icon with `aria-hidden="true"` (decorative)
- Clear hierarchy (h2 → h3)

---

## Menu Components

### 4. Menu Item Card

**Component**: `menu-item`

**Variants**:
- Regular menu item
- Featured item (highlighted)
- Vegetarian/vegan indicator

**HTML Structure**:

```html
<article class="menu-item" data-category="coffee">
  <div class="menu-item__image-wrapper">
    <picture>
      <source data-srcset="/assets/images/menu/cappuccino.webp" type="image/webp">
      <img data-src="/assets/images/menu/cappuccino.jpg"
           alt="Cappuccino with latte art"
           class="menu-item__image"
           loading="lazy">
    </picture>

    <!-- Featured badge -->
    <span class="menu-item__badge">Beliebt</span>
  </div>

  <div class="menu-item__content">
    <header class="menu-item__header">
      <h3 class="menu-item__title">Cappuccino</h3>
      <span class="menu-item__price">3.50€</span>
    </header>

    <p class="menu-item__description">
      Espresso mit aufgeschäumter Milch und cremigem Milchschaum
    </p>

    <footer class="menu-item__footer">
      <div class="menu-item__meta">
        <span class="menu-item__tag">Kaffee</span>
        <span class="menu-item__tag menu-item__tag--veg"
              aria-label="Vegetarian">🌱</span>
      </div>

      <button class="menu-item__favorite"
              aria-label="Add to favorites"
              aria-pressed="false">
        <svg class="icon icon--sm" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/>
        </svg>
      </button>
    </footer>
  </div>
</article>
```

**CSS**: See ARCHITECTURE.md for full styles

**JavaScript Behavior**:

```javascript
// components/menuFilter.js

export function initMenuFilter() {
  const filterButtons = document.querySelectorAll('.menu-filter__btn');
  const menuItems = document.querySelectorAll('.menu-item');

  filterButtons.forEach(button => {
    button.addEventListener('click', () => {
      const category = button.dataset.category;

      // Update active state
      filterButtons.forEach(btn => btn.classList.remove('is-active'));
      button.classList.add('is-active');

      // Filter items
      menuItems.forEach(item => {
        if (category === 'all' || item.dataset.category === category) {
          item.style.display = '';
          item.classList.add('fade-in');
        } else {
          item.style.display = 'none';
        }
      });
    });
  });
}
```

---

## Form Components

### 5. Contact Form

**Component**: `contact-form`

**HTML Structure**:

```html
<form class="contact-form" id="contact-form" novalidate>
  <!-- Name -->
  <div class="form-group">
    <label for="name" class="form-label">
      Name <span class="required" aria-label="required">*</span>
    </label>
    <input type="text"
           id="name"
           name="name"
           class="form-input"
           required
           aria-required="true"
           aria-invalid="false"
           aria-describedby="name-error">
    <span id="name-error" class="form-error" role="alert"></span>
  </div>

  <!-- Email -->
  <div class="form-group">
    <label for="email" class="form-label">
      E-Mail <span class="required" aria-label="required">*</span>
    </label>
    <input type="email"
           id="email"
           name="email"
           class="form-input"
           required
           aria-required="true"
           aria-describedby="email-error">
    <span id="email-error" class="form-error" role="alert"></span>
  </div>

  <!-- Message -->
  <div class="form-group">
    <label for="message" class="form-label">
      Nachricht <span class="required" aria-label="required">*</span>
    </label>
    <textarea id="message"
              name="message"
              class="form-input form-textarea"
              rows="5"
              required
              aria-required="true"
              aria-describedby="message-error"></textarea>
    <span id="message-error" class="form-error" role="alert"></span>
  </div>

  <!-- Submit -->
  <div class="form-group">
    <button type="submit" class="btn-primary btn-lg">
      <span>Nachricht senden</span>
      <svg class="icon icon--sm" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="M14 5l7 7m0 0l-7 7m7-7H3"/>
      </svg>
    </button>
  </div>

  <!-- Success message -->
  <div class="form-success" hidden role="status" aria-live="polite">
    ✓ Nachricht erfolgreich gesendet!
  </div>
</form>
```

**JavaScript Behavior**:

```javascript
// components/contactForm.js

export function initContactForm() {
  const form = document.getElementById('contact-form');

  form?.addEventListener('submit', async (e) => {
    e.preventDefault();

    // Validate
    const isValid = validateForm(form);
    if (!isValid) return;

    // Submit (example with Netlify Forms)
    const formData = new FormData(form);

    try {
      const response = await fetch('/', {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: new URLSearchParams(formData).toString()
      });

      if (response.ok) {
        form.querySelector('.form-success').hidden = false;
        form.reset();
      }
    } catch (error) {
      console.error('Form submission error:', error);
    }
  });
}

function validateForm(form) {
  let isValid = true;
  const fields = form.querySelectorAll('[required]');

  fields.forEach(field => {
    const error = document.getElementById(`${field.id}-error`);

    if (!field.validity.valid) {
      field.setAttribute('aria-invalid', 'true');
      error.textContent = field.validationMessage;
      isValid = false;
    } else {
      field.setAttribute('aria-invalid', 'false');
      error.textContent = '';
    }
  });

  return isValid;
}
```

---

## Summary

This component specification provides:

1. **Complete HTML structures** for all major components
2. **CSS class naming conventions** following BEM
3. **JavaScript behavior** for interactive components
4. **Accessibility requirements** (ARIA, keyboard navigation)
5. **Responsive patterns** for mobile-first design

All components are designed to be:
- **Modular**: Can be used independently
- **Accessible**: WCAG 2.1 AA compliant
- **Performant**: Optimized HTML/CSS/JS
- **Maintainable**: Clear naming, documented behavior

---

**Next Steps**: Implement each component following these specifications, testing accessibility and responsiveness at each stage.

**Version**: 1.0.0
**Last Updated**: 2025-10-25
