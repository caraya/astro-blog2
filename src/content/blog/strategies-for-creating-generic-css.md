---
title: "Strategies for creating generic CSS"
date: 2027-01-04
tags:
  - css
  - frontend
  - layout
---

In her November 2026 article, [Making features generic in CSS](https://rachelandrew.co.uk/archives/2026/11/02/making-features-generic-in-css/), Rachel Andrew pulls back the curtain on a recurring challenge faced by the CSS Working Group (CSSWG): deciding when a CSS feature should be tied to a specific layout mode, and when it should be generalized for the whole language.

She highlights a familiar pattern in CSS's evolution. Properties and values often begin life scoped to one layout algorithm, like `grid-gap` for CSS Grid, or `flex-start` and `flex-end` for Flexbox. Later, as new layout modes emerge (such as Flexbox adopting gaps, or the newer *grid lanes* masonry layout needing flow-relative alignment), the CSSWG generalizes them into `gap`, `flow-start`, and `flow-end`, preserving the older names as permanent aliases so existing websites never break.

Generalization is not always the right choice: layout mode can affect misuse, complexity, and feature detection.

This post explores practical strategies for creating generic CSS, from foundational class patterns and custom properties to newer language features such as `if()` and `@function`. It also explains how to decide when a shared abstraction is useful and when a feature should remain specific.

## Problem statement

While Andrew is writing about designing the CSS language itself, frontend developers face the **exact same architectural tension** every day when writing stylesheets. How do you build reusable, generic CSS features that work across a design system without creating brittle abstractions or specificity wars?

The problem is not simply whether a component should reuse a class or be styled independently. It is deciding which behaviors genuinely belong in a shared abstraction, which details should remain component-specific, and how to expose configuration without making the stylesheet difficult to maintain or override. Choosing too narrowly duplicates code across a design system. Choosing too broadly couples unrelated components and turns every local exception into a regression risk.

## Using classes to define generic features

Classes remain the most direct, readable, and composable tool for defining generic CSS features. Rather than styling elements based on *what they are* (`.product-card-footer`, `.sidebar-author-bio`), generic classes describe *what a feature does* structurally or visually.

### Layout primitives (composition classes)

Popularized by methodologies like [Object-Oriented CSS (OOCSS)](https://github.com/stubbornella/oocss/wiki), [Every Layout](https://every-layout.dev/), and [CUBE CSS](https://cube.fyi/), layout primitives encapsulate a single generic spatial behavior (such as stacking vertical items, clustering horizontal elements, or generating responsive grids), completely detached from visual skinning.

```css
/* Generic vertical spacing rhythm */
.flow > * + * {
  margin-block-start: var(--flow-space, 1em);
}

/* Generic wrapping row for tags, buttons, or nav links */
.cluster {
  display: flex;
  flex-wrap: wrap;
  gap: var(--cluster-gap, 1rem);
  justify-content: var(--cluster-justify, flow-start);
  align-items: var(--cluster-align, center);
}

/* Generic responsive grid without media queries */
.auto-grid {
  display: grid;
  gap: var(--grid-gap, 1.5rem);
  grid-template-columns: repeat(
    auto-fit,
    minmax(min(var(--grid-min-item, 16rem), 100%), 1fr)
  );
}
```

With these three generic classes, you can compose entirely different UI sections without writing a single line of component-specific layout CSS:

```html
<!-- A card grid with generic spacing -->
<section class="auto-grid">
  <article class="card flow">
    <h2>Accessible Focus Order</h2>
    <p>Understanding how layout choices impact keyboard navigation.</p>
    <div class="cluster">
      <span class="tag">CSS</span>
      <span class="tag">Accessibility</span>
    </div>
  </article>
</section>
```

Notice how `.flow`, `.cluster`, and `.auto-grid` know nothing about cards, tags, or headings. They define pure, generic layout mechanics that work identically in a header, a modal, or a footer.

### Single-purpose utility classes

Where layout primitives handle multi-property patterns, utility classes expose a single generic CSS capability as a reusable class. This works especially well for layout-agnostic modern CSS features like logical properties, alignment keywords, and `gap`:

```css
/* Generic alignment utilities leveraging modern flow-relative keywords */
.justify-start { justify-content: flow-start; }
.justify-end   { justify-content: flow-end; }
.justify-between { justify-content: space-between; }

/* Generic spacing utilities using logical properties */
.p-md  { padding: 1.5rem; }
.px-md { padding-inline: 1.5rem; }
.py-sm { padding-block: 0.75rem; }

/* Generic accessibility helper */
.visually-hidden {
  position: absolute;
  inline-size: 1px;
  block-size: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}
```

Because `justify-content: flow-end` (aliased to `flex-end` for broader support) and `gap` work across multiple layout modes, a single utility class can serve Flexbox, Grid, and Grid Lanes containers alike:

```css
/* Progressive enhancement with fallback for older engines */
.justify-end {
  justify-content: flex-end;
  justify-content: flow-end;
}
```

### Separating generic structure from visual skins

A classic trap when writing generic classes is bundling visual aesthetics into structural patterns. Keep generic feature classes focused on *one responsibility*:

```css
/* Generic visual surface */
.surface {
  background-color: var(--surface-bg, Canvas);
  color: var(--surface-fg, CanvasText);
  border: 1px solid var(--surface-border, color-mix(in oklch, currentColor 15%, transparent));
  border-radius: var(--surface-radius, 0.5rem);
}

/* Generic interactive focus ring (behavior) */
.focus-ring:focus-visible {
  outline: 2px solid var(--focus-color, currentColor);
  outline-offset: 3px;
}
```

You can now combine `.surface`, `.flow`, and `.p-md` to build an alert box, a sidebar widget, or a pricing tier, with no monolithic `.pricing-card-wrapper` class required.

## Custom properties as a generic styling API

If you rely solely on classes for every variation of a generic feature, you quickly end up with class bloat (`.cluster-gap-sm`, `.cluster-gap-md`, `.cluster-gap-lg`, `.cluster-align-start`, and so on).

CSS custom properties solve this by turning a generic class into a **configurable API**. The class defines the *mechanism*, while custom properties supply the *parameters* (with sensible fallback defaults baked in).

```css
.split-layout {
  display: flex;
  flex-wrap: wrap;
  gap: var(--split-gap, 1.5rem);
  align-items: var(--split-align, stretch);
}

.split-layout > :first-child {
  flex-basis: var(--split-sidebar-width, 18rem);
  flex-grow: 1;
}

.split-layout > :last-child {
  flex-basis: 0;
  flex-grow: 999;
  min-inline-size: var(--split-content-min, 60%);
}
```

Consumers can tweak the layout locally via inline styles, contextual classes, or design tokens without ever overriding the core layout rules:

```html
<div class="split-layout" style="--split-sidebar-width: 14rem; --split-gap: 2rem;">
  <aside>Sidebar navigation</aside>
  <main>Primary article content</main>
</div>
```

### Borrowing the CSSWG's aliasing pattern

Remember how the CSSWG kept `grid-gap` as a permanent alias when generalizing to `gap`? You can apply the exact same backwards-compatible migration strategy to your own CSS custom properties when a component-specific token becomes generic:

```css
.auto-grid {
  /* Prefer the new generic token, fall back to the legacy specific token, then a default */
  gap: var(--layout-gap, var(--grid-gap, 1.5rem));
}
```

This lets teams refactor toward generic naming conventions gradually without breaking older templates across a large codebase.

## Registering typed contracts with `@property`

There are two ways to declare custom properties in CSS, and choosing the right one has a major impact on how predictable and resilient your generic CSS APIs become.

### Standard declarations vs. `@property`

* **Standard (unregistered) declarations** (like `--cluster-gap: 1rem;` inside a rule) are untyped. They accept any arbitrary token value, always inherit down the DOM tree, and have no built-in default unless you repeat a fallback inside every `var()` call.
* **Registered `@property` declarations** let you define a formal contract for a custom property upfront using three descriptors: **`syntax`** (the allowed CSS type or keyword list), **`initial-value`** (the default value when no value is inherited or set), and **`inherits`** (whether children inherit the value: `true` means they do, and `false` means they do not).

```css
/* Local component variant: typed to specific keywords, never leaks to nested surfaces */
@property --surface-style {
  syntax: "default | ghost | strong";
  inherits: false;
  initial-value: default;
}

/* Local layout parameter: validated as a length, resets on nested clusters */
@property --cluster-gap {
  syntax: "<length>";
  inherits: false;
  initial-value: 1rem;
}

/* Regional design token: intentionally inherits across a section */
@property --density {
  syntax: "compact | comfortable | spacious";
  inherits: true;
  initial-value: comfortable;
}
```

### Controlling inheritance across nested generic components

The `inherits` descriptor solves one of the oldest headaches in generic CSS: accidental style leakage. With standard custom properties, nesting a `.cluster` inside another `.cluster` means setting `--cluster-gap: 2.5rem` on the outer container automatically bleeds into every inner `.cluster` unless you manually reset it.

By registering `--cluster-gap` or `--surface-style` with `inherits: false`, any nested instance automatically starts fresh with its `initial-value`. Meanwhile, tokens that *should* cascade across a whole section (like `--density` or theme colors) can explicitly opt into `inherits: true`. This makes the distinction between local parameters and regional design tokens explicit in your stylesheet.

### Type validation, clean defaults, and animations

Registering generic properties with `@property` unlocks three additional advantages that standard custom properties cannot offer:

* **Built-in error recovery:** Because the browser validates values against `syntax`, a typo or wrong unit (such as `--cluster-gap: medium` when `<length>` is expected, or `--surface-style: ghsot`) is rejected and cleanly falls back to the `initial-value` instead of breaking the layout declaration at computed-value time.
* **Single source of truth for defaults:** Once `initial-value` is defined, consumers can write `gap: var(--cluster-gap)` without repeating `1rem` as a fallback across dozens of rules.
* **Smooth transitions and animations:** Browsers cannot interpolate untyped custom properties because they do not know whether the value is a color, a length, or a string. Registering a generic token with a concrete type (`<color>`, `<length>`, `<percentage>`, or `<angle>`) allows you to animate it directly across generic surfaces and interactive states:

```css
@property --surface-accent {
  syntax: "<color>";
  inherits: false;
  initial-value: oklch(62% 0.18 250);
}

.surface-interactive {
  background: linear-gradient(135deg, var(--surface-accent), Canvas);
  transition: --surface-accent 250ms ease;
}

.surface-interactive:hover {
  --surface-accent: oklch(55% 0.22 290);
}
```

Because `@property` has broad Baseline support across modern browsers, you can adopt it today as a foundational layer for any generic custom property system.

## Data attributes for mutually exclusive generic variants

Classes are great for additive behaviors (an element can be `.surface`, `.flow`, *and* `.p-md` simultaneously). However, some generic features have **mutually exclusive states or variants**, such as density (`compact`, `comfortable`, or `spacious`), alignment, or surface elevation.

With classes, someone can accidentally write `class="density-compact density-spacious"`, leaving the result to the whim of stylesheet source order. A `data-*` attribute stores one value for that feature on a given element, avoiding that conflicting combination while clearly separating configuration from structural classes. It does not restrict values to a predefined set, and other elements can have different values:

If a feature requires exactly one active value across a group of elements, `data-*` attributes do not enforce that global state. Use JavaScript to update the group and ensure only one element has the active value.

```css
/* Generic density system usable on tables, lists, or cards */
[data-density="compact"] {
  --space-inner: 0.5rem;
  --flow-space: 0.5em;
  --cluster-gap: 0.5rem;
}

[data-density="comfortable"] {
  --space-inner: 1rem;
  --flow-space: 1em;
  --cluster-gap: 1rem;
}

[data-density="spacious"] {
  --space-inner: 1.75rem;
  --flow-space: 1.5em;
  --cluster-gap: 1.5rem;
}

/* Generic alignment exceptions */
[data-align="start"]  { align-items: start; }
[data-align="center"] { align-items: center; }
[data-align="end"]    { align-items: end; }
```

```html
<div class="cluster surface p-md" data-density="compact" data-align="center">
  <button>Edit</button>
  <button>Duplicate</button>
  <button>Archive</button>
</div>
```

This pattern (a hallmark of CUBE CSS's "Exceptions" layer) also pairs cleanly with JavaScript frameworks and state management, where toggling `element.dataset.density = "spacious"` is cleaner than juggling multiple class names.

## Selector-driven and zero-class generic CSS

Not every generic feature needs a class or attribute in your HTML. Modern CSS selectors let you build low-specificity, self-adapting generic styles directly against document structure.

### Zero-specificity defaults with `:where()`

One of the biggest obstacles to writing generic element or structural selectors is specificity. Within the same cascade layer, a selector like `article > h2 + p` can outweigh a simple utility class. Wrapping generic selectors in `:where()` reduces their specificity to `(0, 0, 0)`, regardless of the selectors inside it:

```css
/* Generic typographic defaults with zero specificity */
:where(h1, h2, h3, h4) {
  text-wrap: balance;
  line-height: 1.2;
}

:where(p, li) {
  text-wrap: pretty;
  max-inline-size: var(--measure, 65ch);
}

:where(img, picture, video, svg) {
  display: block;
  max-inline-size: 100%;
  block-size: auto;
}
```

These zero-specificity defaults are easy to override with a more specific selector in the same layer. Layer order is considered before specificity for normal declarations, however, so put defaults in a lower-priority layer than component styles and utilities when you want those styles to take precedence.

### Context-aware generic behavior with `:has()`

You can also make generic containers automatically adapt to their contents using `:has()`, eliminating the need for manual modifier classes like `.card--with-media` or `.form-field--has-error`:

```css
/* Automatically switch a generic container to a two-column layout if it contains media */
.media-box {
  display: grid;
  gap: var(--media-gap, 1.25rem);
}

.media-box:has(> :is(img, picture, figure)) {
  grid-template-columns: minmax(8rem, 1fr) 2fr;
  align-items: start;
}

/* Generic form field error styling driven by ARIA state */
.field:has([aria-invalid="true"]) {
  --field-border-color: var(--color-danger, crimson);
  --field-label-color: var(--color-danger, crimson);
}
```

Unlike `:where()`, `:has()` does not reduce specificity to zero. It takes the specificity of its most specific argument, in addition to any specificity from the rest of the selector. For example, `.field:has([aria-invalid="true"])` has specificity `(0, 2, 0)`. Wrap the entire selector in `:where()` if you want a content-aware rule with zero specificity: `:where(.field:has([aria-invalid="true"]))`.

### Logical properties for writing-mode genericity

True generic CSS isn't only layout-agnostic, but also direction-agnostic. Replacing physical properties (`margin-left`, `border-top`, `width`) with logical equivalents (`margin-inline-start`, `border-block-start`, `inline-size`) ensures your generic classes and components work seamlessly across left-to-right, right-to-left, and vertical writing modes without separate RTL stylesheets.

## Managing generic vs. specific styles with `@layer` and `@scope`

Even the cleanest generic CSS breaks down if developers have to fight the cascade to override it. Two modern CSS at-rules solve this structurally.

`@layer` controls cascade precedence among groups of rules, while `@scope` limits where selectors apply in the document.

### Predictable hierarchy with `@layer`

Cascade layers let you explicitly declare how generic rules relate to component-specific rules and utility overrides, regardless of selector complexity or import order:

```css
@layer reset, base, primitives, components, utilities;

@layer primitives {
  .flow > * + * {
    margin-block-start: var(--flow-space, 1em);
  }
}

@layer components {
  .hero-banner {
    --flow-space: 2rem;
    padding-block: 4rem;
  }
}

@layer utilities {
  .mt-0 {
    margin-block-start: 0;
  }
}
```

Here, `.mt-0` in the `utilities` layer cleanly wins over `.flow > * + *` in the `primitives` layer (even though `.flow > * + *` has higher selector specificity), without resorting to `!important`.

### Preventing leaky generic styles with `@scope`

Sometimes you want generic element styling *within* a specific region (like rich prose inside a blog post) without letting those generic styles bleed into nested UI widgets (like an interactive demo or callout card embedded inside the post). `@scope` provides "donut scoping" for exactly this scenario:

```css
/* Apply generic prose rules inside .prose, but stop at any .not-prose boundary */
@scope (.prose) to (.not-prose) {
  h2 {
    margin-block-start: 2em;
  }

  p {
    line-height: 1.7;
  }

  ul {
    padding-inline-start: 1.5em;
  }
}
```

Keep in mind that standard custom properties still inherit across DOM boundaries, including right across `@scope` limits. Combining `@scope` (to contain structural element rules or explicitly reset inherited tokens at a `.not-prose` boundary) with `@property` using `inherits: false` (to stop local component variants from leaking into nested widgets automatically) gives you more explicit control over style leakage.

## Moving generic logic into values with `if()` and `@function`

Newer CSS features extend every strategy above by moving reusable **logic** out of selectors and preprocessors and directly into CSS **values**.

Before jumping into examples, it helps to clarify a quick naming detail. Unlike Sass, native CSS does not use an `@if` at-rule. Instead, conditional values are handled by the inline **`if()` function** (which evaluates `style()`, `media()`, and `supports()` queries inside a property value), while reusable value logic is defined with the **`@function` at-rule** (and conditional rule blocks remain a separate, still-emerging `@when` / `@else` proposal).

Use this decision table to choose the right mechanism for a condition or cascade concern:

| Need | Use | Keep in mind |
| --- | --- | --- |
| Choose a value based on a viewport or media feature | `if(media(...))` for a value; `@media` for whole rules or multiple properties | `if()` selects a value without changing the rule or selector. |
| Choose a value based on a custom property on the styled element | `if(style(...))` | `@container style(...)` queries an ancestor container instead. |
| Choose a value based on browser feature support | `if(supports(...))` when `if()` is supported; otherwise, use `@supports` with a fallback | Test the specific declaration or capability you need. |
| Control cascade precedence or selector reach | `@layer` for precedence; `@scope` for selector reach | These control how rules apply, not which value a condition selects. |

### Extracting shared formulas for layout primitives with `@function`

In traditional generic CSS, responsive adjustments inside `.flow`, `.cluster`, and `.auto-grid` require duplicating `@media` blocks or maintaining extra responsive utility classes. With `@function`, you can extract shared formulas (such as responsive spacing scales or intrinsic grid track templates) and reuse them across multiple generic classes:

```css
/* Generic responsive spacing function */
@function --responsive-space(--narrow <length>: 1rem, --wide <length>: 2rem) returns <length> {
  result: var(--narrow);

  @media (width >= 48rem) {
    result: var(--wide);
  }
}

/* Generic track builder for auto-fit grids */
@function --auto-tracks(--min <length>: 16rem) {
  result: repeat(auto-fit, minmax(min(var(--min), 100%), 1fr));
}

.cluster {
  display: flex;
  flex-wrap: wrap;
  gap: 1.5rem; /* Fallback for non-supporting browsers */
  gap: --responsive-space(0.75rem, 1.5rem);
}

.auto-grid {
  display: grid;
  gap: 1.5rem;
  grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr));
}

@supports (gap: --responsive-space(1rem, 2rem)) {
  .auto-grid {
    gap: var(--grid-gap, --responsive-space(1rem, 2rem));
    grid-template-columns: --auto-tracks(var(--grid-min-item, 16rem));
  }
}
```

The layout primitive classes stay concise and delegate value calculation to generic CSS functions.

### Self-contained style queries with `if()` and `@property`

Unlike `@container style(...)`, which can only query a *parent* container, `if(style(...))` evaluates custom properties **directly on the styled element**. When paired with the `@property` contracts registered earlier, a single generic class can accept a validated, non-inheriting semantic token and resolve multiple properties inline without brittle "space toggle" workarounds:

```css
.surface {
  --surface-bg: Canvas;
  --surface-fg: CanvasText;

  background-color: var(--surface-bg);
  color: var(--surface-fg);

  /* Conditionally adjust border based on the registered --surface-style property */
  border: 1px solid color-mix(in oklch, currentColor 15%, transparent);
  border: if(
    style(--surface-style: ghost): 1px solid transparent;
    style(--surface-style: strong): 2px solid currentColor;
    else: 1px solid color-mix(in oklch, currentColor 15%, transparent)
  );
}
```

You can also combine `@function` (with optional type annotations like `<color>` or `<length>` and default parameter values) with `if()` to build strongly typed design-system helpers:

```css
/* Generic contrast-aware tint helper */
@function --tint(--color <color>, --amount <percentage>: 15%) returns <color> {
  result: color-mix(in oklch, var(--color) var(--amount), transparent);
}

/* Generic density lookup function using if() */
@function --density-step(--level: comfortable) returns <length> {
  result: if(
    style(--level: compact): 0.5rem;
    style(--level: spacious): 1.75rem;
    else: 1rem
  );
}

.cluster {
  gap: var(--cluster-gap); /* Guaranteed 1rem default via @property */
  gap: --density-step(var(--density));
}
```

Here, `@property` enforces the contract on the custom properties (`--density` and `--cluster-gap`), while `--density-step()` keeps the spacing scale logic in one canonical place that `.flow`, `.cluster`, `.surface`, or a table component can all share.

### Simplifying data attributes with typed `attr()` and `if()`

Earlier, `data-*` attributes required writing a separate selector block for every variant (`[data-density="compact"]`, `[data-density="comfortable"]`, and so on). When you combine `data-*` attributes with modern typed `attr()` and `if()`, you can read the HTML attribute into a custom property (including a registered `@property`) and compute all dependent values in one central rule:

```css
[data-density] {
  --density: attr(data-density type(<custom-ident>), comfortable);
  --space-inner: if(
    style(--density: compact): 0.5rem;
    style(--density: spacious): 1.75rem;
    else: 1rem
  );
  --cluster-gap: var(--space-inner);
}
```

The second argument to `attr()` is a fallback for a missing attribute or a value that cannot be parsed as the requested type. For non-string types, an empty attribute value also fails to parse. Without a fallback, `attr()` produces the guaranteed-invalid value, making the declaration invalid at computed-value time; an earlier declaration in the same rule does not take over.

This keeps the explicit, per-element configuration of `data-*` attributes while removing repetitive selector blocks. Keep standard `[data-density="compact"]` rules as a baseline for browsers that do not support typed `attr()` or `if()`, and treat this pattern as a progressive enhancement.

### Cascade behavior with `@layer` and `@scope`

One of the best traits of `if()` and `@function` is how gently they interact with the cascade:

* **Zero specificity penalty:** Because `if()` and custom function calls live inside *property values* rather than selectors, adding conditional logic never inflates selector specificity. A generic rule like `.card` stays `(0, 1, 0)` even if it adapts to five different media, support, or style conditions.
* **Layer-friendly overrides:** `@function` definitions participate in `@layer` order. If you place your core generic functions inside `@layer tokens` or `@layer functions`, a theme stylesheet in a higher layer can redefine a function (for example, overriding `--density-step()` for a compact admin dashboard) without touching a single component class.

## Knowing when *not* to make CSS generic

Returning to Rachel Andrew's reflections from W3C TPAC, the hardest part of CSS architecture isn't figuring out *how* to generalize, but recognizing **when staying specific is the smarter design choice**.

1. **Wait for real use cases before generalizing.**
   Just as `grid-gap` didn't become `gap` until multiple layout modes genuinely needed it, avoid abstracting a CSS pattern on its first appearance. Write the specific component CSS first; promote it to a generic primitive, function, or utility once you see the same pattern emerge across two or three distinct contexts.

2. **Beware of leaky complexity and keep logic at the right layer.**
   In the CSSWG's `grid-lanes` discussions, reusing `grid-template-columns` pulled `subgrid` along for the ride, introducing complicated nesting interactions. In your own stylesheets, resist building one mega-generic `.layout` or `.box` class that tries to handle Flexbox, Grid, positioning, and typography all at once. Similarly, reserve `if()` and `@function` for **value-level** decisions (spacing tokens, colors, alignment keywords, track sizes). When a condition needs to change five or six properties at once (like transforming a horizontal navigation bar into a stacked drawer), stick to a standard `@media` or `@container` block, or a dedicated generic class, rather than nesting complex `if()` expressions.

3. **Preserve intentional friction for high-stakes features.**
   The CSSWG purposefully gave `reading-flow` layout-specific values (`grid-lanes-flow`, `grid-lanes-track`, `grid-columns`) so developers wouldn't casually flip focus order across an entire site. Apply the same principle in your design system: don't expose overly convenient generic utility classes for hazardous overrides like `z-index: 9999`, `order` manipulation, or disabling focus outlines. Make those decisions explicit and scoped.

4. **Keep progressive enhancement testable and safe.**
   When authoring generic CSS that spans newer layout modes or functions, remember Andrew's point about `@supports`. Always verify what a `@supports` query actually tests (for instance, testing `@supports (reading-flow: grid-lanes-track)` verifies that specific capability rather than assuming generic `reading-flow` support covers every layout mode). Likewise, while `@property` already has broad Baseline support across modern browsers, `if()` and `@function` are newer and still rolling out across engines (Chromium shipped them first, with WebKit and Gecko catching up). Always pair `if()` and `@function` with a conventional fallback declaration first, include an `else:` clause in `if()` expressions (omitting `else:` when no branch matches makes the property guaranteed-invalid and resets it to its inherited or initial value), and remember that `if(supports(...))` only works in browsers that already understand `if()`.

## Wrapping up

Building great generic CSS is a balancing act. At the language level, the CSS Working Group continuously weighs the elegance of shared features like `gap` and `flow-end` against the clarity and safety of scoped values like `grid-lanes-track`.

In your own stylesheets, combining **generic layout and utility classes**, **custom property APIs backed by `@property`**, **data-attribute variants**, **low-specificity selectors**, **cascade layers**, and **value-level logic with `if()` and `@function`** gives you a flexible toolkit that scales gracefully. Start specific, generalize deliberately when real patterns emerge, and let your abstractions stay small enough to understand at a glance.
