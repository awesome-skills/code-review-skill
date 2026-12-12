# CSS / Less / Sass Review Guide

A review guide for CSS and preprocessors, covering performance, maintainability, responsive design, and browser compatibility.

## CSS Variables vs. Hard-Coded Values

### When to Use Variables

```css
/* ❌ Hard-coded - hard to maintain */
.button {
  background: #3b82f6;
  border-radius: 8px;
}
.card {
  border: 1px solid #3b82f6;
  border-radius: 8px;
}

/* ✅ Use CSS variables */
:root {
  --color-primary: #3b82f6;
  --radius-md: 8px;
}
.button {
  background: var(--color-primary);
  border-radius: var(--radius-md);
}
.card {
  border: 1px solid var(--color-primary);
  border-radius: var(--radius-md);
}
```

### Variable Naming Conventions

```css
/* Recommended variable categories */
:root {
  /* Colors */
  --color-primary: #3b82f6;
  --color-primary-hover: #2563eb;
  --color-text: #1f2937;
  --color-text-muted: #6b7280;
  --color-bg: #ffffff;
  --color-border: #e5e7eb;

  /* Spacing */
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;
  --spacing-xl: 32px;

  /* Typography */
  --font-size-sm: 14px;
  --font-size-base: 16px;
  --font-size-lg: 18px;
  --font-weight-normal: 400;
  --font-weight-bold: 700;

  /* Border radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-normal: 300ms ease;
}
```

### Variable Scope Recommendations

```css
/* ✅ Component-scoped variables - reduce global pollution */
.card {
  --card-padding: var(--spacing-md);
  --card-radius: var(--radius-md);

  padding: var(--card-padding);
  border-radius: var(--card-radius);
}

/* ⚠️ Avoid updating variables frequently with JS - it can hurt performance */
```

### Review Checklist

- [ ] Are color values using variables?
- [ ] Does spacing come from the design system?
- [ ] Are repeated values extracted into variables?
- [ ] Are variable names semantic?

---

## `!important` Usage Guidelines

### When It Is Acceptable

```css
/* ✅ Utility classes - clearly intended to override */
.hidden { display: none !important; }
.sr-only { position: absolute !important; }

/* ✅ Overriding third-party library styles (when source cannot be changed) */
.third-party-modal {
  z-index: 9999 !important;
}

/* ✅ Print styles */
@media print {
  .no-print { display: none !important; }
}
```

### When It Is Not Acceptable

```css
/* ❌ Solving specificity problems - refactor the selector instead */
.button {
  background: blue !important;  /* Why is !important needed? */
}

/* ❌ Overriding your own styles */
.card { padding: 20px; }
.card { padding: 30px !important; }  /* Just change the original rule */

/* ❌ Inside component styles */
.my-component .title {
  font-size: 24px !important;  /* Breaks component encapsulation */
}
```

### Alternatives

```css
/* Problem: need to override .btn styles */

/* ❌ Using !important */
.my-btn {
  background: red !important;
}

/* ✅ Increase specificity */
button.my-btn {
  background: red;
}

/* ✅ Use a more specific selector */
.container .my-btn {
  background: red;
}

/* ✅ Use :where() to lower the specificity of the base style */
:where(.btn) {
  background: blue;  /* Specificity is 0 */
}
.my-btn {
  background: red;   /* Can override normally */
}
```

### Review Questions

```markdown
🔴 [blocking] "Found 15 uses of !important. Please explain why each one is necessary."
🟡 [important] "This !important can be removed by adjusting selector specificity."
💡 [suggestion] "Consider using CSS Layers (@layer) to manage style priority."
```

---

## Performance Considerations

### 🔴 High-Risk Performance Issues

#### 1. The `transition: all` Problem

```css
/* ❌ Performance killer - the browser checks every animatable property */
.button {
  transition: all 0.3s ease;
}

/* ✅ Specify properties explicitly */
.button {
  transition: background-color 0.3s ease, transform 0.3s ease;
}

/* ✅ Use variables when transitioning multiple properties */
.button {
  --transition-duration: 0.3s;
  transition:
    background-color var(--transition-duration) ease,
    box-shadow var(--transition-duration) ease,
    transform var(--transition-duration) ease;
}
```

#### 2. Animating `box-shadow`

```css
/* ❌ Triggers repaint on every frame - serious performance impact */
.card {
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  transition: box-shadow 0.3s ease;
}
.card:hover {
  box-shadow: 0 8px 16px rgba(0,0,0,0.2);
}

/* ✅ Use a pseudo-element + opacity */
.card {
  position: relative;
}
.card::after {
  content: '';
  position: absolute;
  inset: 0;
  box-shadow: 0 8px 16px rgba(0,0,0,0.2);
  opacity: 0;
  transition: opacity 0.3s ease;
  pointer-events: none;
  border-radius: inherit;
}
.card:hover::after {
  opacity: 1;
}
```

#### 3. Properties That Trigger Layout (Reflow)

```css
/* ❌ Animating these properties triggers layout recalculation */
.bad-animation {
  transition: width 0.3s, height 0.3s, top 0.3s, left 0.3s, margin 0.3s;
}

/* ✅ Animate only transform and opacity (compositor-only) */
.good-animation {
  transition: transform 0.3s, opacity 0.3s;
}

/* Use translate instead of top/left for movement */
.move {
  transform: translateX(100px);  /* ✅ */
  /* left: 100px; */             /* ❌ */
}

/* Use scale instead of width/height for resizing */
.grow {
  transform: scale(1.1);  /* ✅ */
  /* width: 110%; */      /* ❌ */
}
```

### 🟡 Medium-Risk Performance Issues

#### Complex Selectors

```css
/* ❌ Deep nesting - slow selector matching */
.page .container .content .article .section .paragraph span {
  color: red;
}

/* ✅ Flatten the structure */
.article-text {
  color: red;
}

/* ❌ Universal selector */
* { box-sizing: border-box; }           /* Affects every element */
[class*="icon-"] { display: inline; }   /* Attribute selectors are slower */

/* ✅ Limit the scope */
.icon-box * { box-sizing: border-box; }
```

#### Heavy Shadows and Filters

```css
/* ⚠️ Complex shadows affect rendering performance */
.heavy-shadow {
  box-shadow:
    0 1px 2px rgba(0,0,0,0.1),
    0 2px 4px rgba(0,0,0,0.1),
    0 4px 8px rgba(0,0,0,0.1),
    0 8px 16px rgba(0,0,0,0.1),
    0 16px 32px rgba(0,0,0,0.1);  /* 5 shadow layers */
}

/* ⚠️ Filters consume GPU resources */
.blur-heavy {
  filter: blur(20px) brightness(1.2) contrast(1.1);
  backdrop-filter: blur(10px);  /* Even more expensive */
}
```

### Performance Optimization Tips

```css
/* Use will-change to hint the browser (use sparingly) */
.animated-element {
  will-change: transform, opacity;
}

/* Remove will-change after the animation completes */
.animated-element.idle {
  will-change: auto;
}

/* Use contain to limit repaint scope */
.card {
  contain: layout paint;  /* Tells the browser internal changes do not affect outside layout */
}
```

### Review Checklist

- [ ] Is `transition: all` used?
- [ ] Are width/height/top/left being animated?
- [ ] Is `box-shadow` being animated?
- [ ] Are selectors nested more than 3 levels deep?
- [ ] Is there unnecessary `will-change`?

---

## Responsive Design Checkpoints

### Mobile-First Principle

```css
/* ✅ Mobile First - base styles target mobile devices */
.container {
  padding: 16px;
  display: flex;
  flex-direction: column;
}

/* Progressive enhancement */
@media (min-width: 768px) {
  .container {
    padding: 24px;
    flex-direction: row;
  }
}

@media (min-width: 1024px) {
  .container {
    padding: 32px;
    max-width: 1200px;
    margin: 0 auto;
  }
}

/* ❌ Desktop First - requires overriding more styles */
.container {
  max-width: 1200px;
  padding: 32px;
  flex-direction: row;
}

@media (max-width: 1023px) {
  .container {
    padding: 24px;
  }
}

@media (max-width: 767px) {
  .container {
    padding: 16px;
    flex-direction: column;
    max-width: none;
  }
}
```

### Breakpoint Recommendations

```css
/* Recommended breakpoints (based on content, not devices) */
:root {
  --breakpoint-sm: 640px;   /* Large phones */
  --breakpoint-md: 768px;   /* Portrait tablets */
  --breakpoint-lg: 1024px;  /* Landscape tablets / small laptops */
  --breakpoint-xl: 1280px;  /* Desktops */
  --breakpoint-2xl: 1536px; /* Large desktops */
}

/* Usage examples */
@media (min-width: 768px) { /* md */ }
@media (min-width: 1024px) { /* lg */ }
```

### Responsive Review Checklist

- [ ] Is a mobile-first approach used?
- [ ] Are breakpoints based on content breakpoints rather than specific devices?
- [ ] Are overlapping breakpoints avoided?
- [ ] Are relative units (rem/em) used for text?
- [ ] Are touch targets large enough (>= 44px)?
- [ ] Has portrait/landscape switching been tested?

### Common Issues

```css
/* ❌ Fixed width */
.container {
  width: 1200px;
}

/* ✅ Max width + fluid layout */
.container {
  width: 100%;
  max-width: 1200px;
  padding-inline: 16px;
}

/* ❌ Fixed-height text container */
.text-box {
  height: 100px;  /* Text may overflow */
}

/* ✅ Minimum height */
.text-box {
  min-height: 100px;
}

/* ❌ Small touch target */
.small-button {
  padding: 4px 8px;  /* Too small to tap easily */
}

/* ✅ Sufficient touch area */
.touch-button {
  min-height: 44px;
  min-width: 44px;
  padding: 12px 16px;
}
```

---

## Browser Compatibility

### Features to Check

| Feature | Compatibility | Recommendation |
|------|--------|------|
| CSS Grid | Modern browsers ✅ | For IE, use Autoprefixer and test carefully |
| Flexbox | Widely supported ✅ | Older browsers may need prefixes |
| CSS Variables | Modern browsers ✅ | Not supported in IE; provide fallbacks |
| `gap` (flexbox) | Relatively new ⚠️ | Safari 14.1+ |
| `:has()` | Relatively new ⚠️ | Firefox 121+ |
| Container queries | Relatively new ⚠️ | Browsers from 2023 onward |
| `@layer` | Relatively new ⚠️ | Check target browsers |

### Fallback Strategies

```css
/* CSS variable fallback */
.button {
  background: #3b82f6;              /* Fallback value */
  background: var(--color-primary); /* Modern browsers */
}

/* Flexbox gap fallback */
.flex-container {
  display: flex;
  gap: 16px;
}
/* Fallback for older browsers */
.flex-container > * + * {
  margin-left: 16px;
}

/* Grid fallback */
.grid {
  display: flex;
  flex-wrap: wrap;
}
@supports (display: grid) {
  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  }
}
```

### Autoprefixer Configuration

```javascript
// postcss.config.js
module.exports = {
  plugins: [
    require('autoprefixer')({
      // Based on browserslist configuration
      grid: 'autoplace',  // Enable Grid prefixing (IE support)
      flexbox: 'no-2009', // Use modern flexbox syntax only
    }),
  ],
};

// package.json
{
  "browserslist": [
    "> 1%",
    "last 2 versions",
    "not dead",
    "not ie 11"  // Adjust based on project requirements
  ]
}
```

### Review Checklist

- [ ] Has [Can I Use](https://caniuse.com) been checked?
- [ ] Do new features have fallback strategies?
- [ ] Is Autoprefixer configured?
- [ ] Does browserslist match project requirements?
- [ ] Has it been tested in target browsers?

---

## Less / Sass Specific Issues

### Nesting Depth

```scss
/* ❌ Excessive nesting - produces long selectors after compilation */
.page {
  .container {
    .content {
      .article {
        .title {
          color: red;  // Compiles to .page .container .content .article .title
        }
      }
    }
  }
}

/* ✅ No more than 3 levels */
.article {
  &__title {
    color: red;
  }

  &__content {
    p { margin-bottom: 1em; }
  }
}
```

### Mixin vs. Extend vs. Variables

```scss
@use 'sass:color';

/* Variables - for single values */
$primary-color: #3b82f6;

/* Mixins - for configurable blocks of styles */
@mixin button-variant($bg, $text) {
  background: $bg;
  color: $text;
  &:hover {
    // Global darken()/lighten() are deprecated in Dart Sass; use the color module instead
    background: color.adjust($bg, $lightness: -10%);
    // color.scale($bg, $lightness: -10%) adjusts proportionally for a more natural transition
  }
}

/* Extend - for shared identical styles (use with caution) */
%visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);  /* clip: rect() is deprecated; use clip-path instead */
  white-space: nowrap;    /* Prevent content from wrapping into a column and expanding layout */
}

.sr-only {
  @extend %visually-hidden;
}

/* ⚠️ Problems with @extend */
// Can produce unexpected selector combinations
// Cannot be used inside @media
// Prefer mixins
```

### Review Checklist

- [ ] Is nesting limited to 3 levels or fewer?
- [ ] Is `@extend` overused?
- [ ] Are mixins overly complex?
- [ ] Is the compiled CSS size reasonable?

---

## Quick Review Checklist

### 🔴 Must Fix

```markdown
□ transition: all
□ Animating width/height/top/left/margin
□ Excessive !important
□ Hard-coded colors/spacing repeated more than 3 times
□ Selector nesting deeper than 4 levels
```

### 🟡 Should Fix

```markdown
□ Missing responsive handling
□ Using desktop-first approach
□ Complex box-shadow being animated
□ Missing browser compatibility fallbacks
□ CSS variable scope is too broad
```

### 🟢 Suggested Improvements

```markdown
□ Layout can be simplified with CSS Grid
□ Repeated values can be extracted into CSS variables
□ @layer can be used to manage priority
□ contain can be added to optimize performance
```

---

## Recommended Tools

| Tool | Purpose |
|------|------|
| [Stylelint](https://stylelint.io/) | CSS linting |
| [PurgeCSS](https://purgecss.com/) | Remove unused CSS |
| [Autoprefixer](https://autoprefixer.github.io/) | Automatically add vendor prefixes |
| [CSS Stats](https://cssstats.com/) | Analyze CSS statistics |
| [Can I Use](https://caniuse.com/) | Browser compatibility lookup |

---

## References

- [CSS Performance Optimization - MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Performance/CSS)
- [What a CSS Code Review Might Look Like - CSS-Tricks](https://css-tricks.com/what-a-css-code-review-might-look-like/)
- [How to Animate Box-Shadow - Tobias Ahlin](https://tobiasahlin.com/blog/how-to-animate-box-shadow/)
- [Media Query Fundamentals - MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Media_queries)
- [Autoprefixer - GitHub](https://github.com/postcss/autoprefixer)
