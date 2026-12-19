---
title: "Native CSS mixins: a comprehensive guide"
date: 2027-01-22
tags:
  - CSS
  - web design
  - frontend development
---

Native CSS Mixins bring one of the most popular features from CSS preprocessors like Sass directly into the browser. Unlike preprocessor mixins, which are statically compiled at build time, native CSS mixins operate live within the browser's cascade, responding dynamically to custom properties, media queries, container queries, and Shadow DOM boundaries without requiring a build step.

This guide explains what native CSS mixins are, how their syntax works in practice, and where they are defined in the W3C specification. It also highlights key insights from Patrick Brosset's November 2026 article on mixin-based theming and outlines the current browser support landscape so you can experiment with them today.

## What are CSS mixins?

A **CSS mixin** is a named, reusable block of CSS declarations and nested rules that you define once and apply across your style sheet.

To understand where mixins fit into modern CSS, it helps to compare them with **Custom Properties** and **Custom Functions**:

| Feature | Syntax | What It Holds / Returns | Scope of Use |
| ----- | ----- | ----- | ----- |
| **Custom Property** | `--color: red;` | A single value (or token sequence) | Inside a property value via `var()` |
| **Custom Function** | `@function --fn()` | A dynamically computed value | Inside a property value via `--fn()` |
| **CSS Mixin** | `@mixin --name` | Multiple declarations, nested rules, and conditional at-rules | Inside a style rule via `@apply` |

Whereas a custom property or custom function can only produce a value for a single CSS property, a mixin can bundle an entire set of styles (such as colors, spacing, hover states, and responsive rules) into one reusable unit.

## How CSS mixins work

### Basic definition and usage

You define a mixin using the `@mixin` at-rule and invoke it inside a style rule using `@apply`. Like custom properties, mixin names must start with two dashes (`--`).

```css
/* Define the mixin */
@mixin --visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
}

/* Apply the mixin */
.skip-link {
  @apply --visually-hidden;
}
```

When the browser evaluates `.skip-link`, it expands the mixin's declarations in place as though they had been written directly inside the rule.

### Applying multiple mixins

You can apply as many mixins as you need to a single element by listing multiple `@apply` rules inside the same style rule. Because each `@apply` expands in place, their declarations follow standard CSS source order: later mixins or regular declarations written after them override earlier ones when they set the same property.

```css
@mixin --card-surface {
  padding: 1rem;
  border-radius: 0.5rem;
  background: white;
}

@mixin --elevated {
  box-shadow: 0 4px 12px rgb(0 0 0 / 0.12);
  background: snow;
}

.alert-card {
  @apply --card-surface;
  @apply --elevated; /* Overrides background from --card-surface */
  padding: 1.5rem;   /* Overrides padding from --card-surface */
}
```

This makes it easy to compose small, single-purpose mixins (such as layout, typography, elevation, and interaction states) into richer components without duplicating code.

### Parameters, types, and default values

Mixins can accept parameters, complete with optional CSS data types (such as `<color>` or `<length>`) and fallback default values. They can also include nested selectors like `&:hover`.

```css
@mixin --button(--bg <color>: royalblue, --fg <color>: white) {
  background: var(--bg);
  color: var(--fg);
  padding: 0.5em 1em;

  &:hover {
    background: color-mix(in oklch, var(--bg), black 20%);
  }
}

/* Uses default values */
.primary {
  @apply --button;
}

/* Overrides the first parameter */
.danger {
  @apply --button(crimson);
}

/* Overrides both parameters */
.custom {
  @apply --button(palegreen, black);
}
```

> **Note:** If a caller passes more arguments than the mixin defines, the `@apply` rule does nothing.

### Conditional rules inside mixins

Mixins can wrap conditional group rules such as `@media`, `@supports`, and `@container`, making them dynamically responsive to the environment:

```css
@mixin --tablet-up {
  background: lightgray;

  @media (width >= 48rem) {
    background: darkgray;
  }
}
```

### Passing style blocks with `@contents`

Beyond parameters, a mixin can accept an entire block of CSS passed from the call site. The `@contents` at-rule marks where that injected block should be placed.

```css
@mixin --card {
  padding: 1rem;
  border: 1px solid;
  @contents;
}

.note {
  @apply --card {
    background: lightyellow;
  }
}
```

`@contents` also supports a fallback block (e.g., `@contents { background: white; }`), which is used if the caller omits a block entirely. Passing an empty block (`@apply --card {}`) suppresses the fallback.

Combining conditional rules with `@contents` unlocks long-requested patterns such as **named responsive breakpoints** and **dark-mode wrappers**:

```css
@mixin --mobile {
  @media (width < 40rem) {
    @contents;
  }
}

@mixin --tablet {
  @media (40rem <= width < 64rem) {
    @contents;
  }
}

@mixin --desktop {
  @media (width >= 64rem) {
    @contents;
  }
}

.sidebar {
  @apply --mobile { display: none; }
  @apply --tablet { inline-size: 12rem; }
  @apply --desktop { inline-size: 20rem; }
}
```

### Scoped private variables with `@private`

If a mixin needs internal variables that shouldn't leak out to the element applying the mixin, they can be declared inside an `@private` block:

```css
@mixin --gradient-text(--from: tomato, --to: gold) {
  @private {
    --angle: 90deg;
  }
  background: linear-gradient(var(--angle), var(--from), var(--to));
  background-clip: text;
  color: transparent;
}
```

## Sass mixins vs. native CSS mixins

Developers familiar with Sass will recognize the core concept immediately, but native CSS mixins are more than just "Sass without a build step." Because the browser evaluates them at runtime, they participate directly in the cascade and respond to live DOM state.

| Aspect | Sass mixins | Native CSS mixins |
| ----- | ----- | ----- |
| **Syntax** | `@mixin name($arg)` / `@include name()` / `@content` | `@mixin --name(--arg)` / `@apply --name()` / `@contents` |
| **Evaluation time** | Statically compiled at build time | Evaluated live by the browser at runtime |
| **Cascade & inheritance** | Unaware of runtime custom properties, DOM state, or container sizes | Fully aware of the cascade, `var()` values, media queries, and container queries |
| **Undefined mixins** | Causes a build-time compilation error | Safely ignored (no-op), enabling optional theming hooks |
| **CSS output size** | Duplicates expanded rules everywhere `@include` is called | Ships the mixin definition once and applies it dynamically |
| **Shadow DOM** | Scoped to compiled style sheets | Document-level mixins can be applied inside Shadow DOM roots when the shadow CSS explicitly opts in via `@apply` |
| **Build step** | Requires a Sass compiler | Runs natively in supporting browsers |

In short, Sass mixins excel at build-time code generation and complex programmatic logic (`@for`, `@each`, `@if` over static data), while native CSS mixins bring live, cascade-aware style reuse directly to the browser without inflating your compiled CSS bundle.

## Where CSS mixins are defined

Native CSS mixins are specified by the **W3C CSS Working Group (CSSWG)** in the **CSS Custom Functions and Mixins Module Level 1** (`css-mixins-1`).

* **W3C Technical Report (Working Draft):** <https://www.w3.org/TR/css-mixins-1/> (First Public Working Draft published May 15, 2025, initially focusing on `@function` with mixins outlined as the next stage).

* **Active Editor's Draft:** <https://drafts.csswg.org/css-mixins/> (Actively maintained and updated through late 2026 to flesh out `@mixin`, `@apply`, `@contents`, and `@private`).

* **Origins & Explainer:** The module grew out of community and CSSWG proposals, most notably Miriam Suzanne's [OddBird explainer on Sass-like functions and mixins](https://css.oddbird.net/sasslike/mixins-functions/), aimed at bringing reusable abstractions natively into the CSS cascade.

## Spotlight: *"The beauty of CSS mixins"* by Patrick Brosset

On **November 25, 2026**, Patrick Brosset (Microsoft Edge team) published [*The beauty of CSS mixins*](https://patrickbrosset.com/articles/2026-11-25-the-beauty-of-css-mixins/), offering an early hands-on look at native CSS mixins as his team at Microsoft works on implementing them in Chromium.

### Core highlights from the article

1. **Why Mixins Matter Now:** Brosset notes that Microsoft's engineering team has made substantial progress implementing mixins in Chromium and is getting close to shipping, signaling that native mixins could significantly reshape how CSS is structured.

2. **A Practical Tour of the Syntax:** The article walks through core capabilities, including basic `@mixin`/`@apply` rules, typed parameters with defaults, conditional rules, `@contents` (highlighting dark mode helpers and named breakpoints), and `@private` variables.

### The white-label theming experiment & *Mixin Zen Garden*

The centerpiece of the article is an architectural experiment exploring how mixins can solve a classic **white-label theming problem**:

* **The Old Extremes:**

  * *Full CSS control (arbitrary customer style sheets):* Letting customers write custom selectors directly against your markup gives them complete creative freedom, but turns your HTML into a fragile public API, because changing the DOM risks breaking customer themes.

  * *Exposing CSS Custom Properties:* Keeps your HTML safe, but restricts customers to overriding individual token values rather than layouts, decorations, or animations.

* **The Mixin Middle Ground:**

  * The platform author writes clean semantic HTML and minimal base CSS, then applies **undefined, role-named mixins** to logical regions of the page (`--page`, `--masthead`, `--site-title`, etc.). Because undefined mixins do nothing, the default look remains intact.

  * Customers supply a theme style sheet that defines those mixins using `@mixin`, gaining full access to declarations, pseudo-elements, media queries, and animations without coupling directly to the HTML structure.

Inspired by the format of Dave Shea's classic [*CSS Zen Garden*](https://csszengarden.com/), which was created as a showcase gallery demonstrating what CSS could achieve on a single, unchanging HTML document, Brosset built the [**Mixin Zen Garden**](https://patrickbrosset.com/lab/mixins-zen-garden/) to test this theming approach across six wildly different mixin-based themes (*Midnight*, *Paper*, *Brutalist*, *Newspaper*, *Sunset*, and *Terminal*).

#### Key takeaways & limitations identified

* **Undefined mixins are harmless:** Themes only need to define the mixins they care about, keeping simple themes concise.

* **Name by role, not appearance:** Naming mixins after semantic roles (e.g., `--sidebar-heading`) decouples themes from HTML refactors.

* **One mixin per logical area is enough:** A single mixin can bundle typography, color, layout, and decoration.

* **Nested selector caveat:** Because mixins allow nested selectors (e.g., `@mixin --masthead { & h2 { ... } }`), a theme author *can* still reach into the DOM and reintroduce markup coupling unless custom themes are validated.

#### Future use cases Brosset highlights

* **Site-wide named breakpoints** maintained in a single location.

* **Styling across Shadow DOM boundaries**, since document-level mixins can be applied inside shadow roots. Importantly, this does not break Shadow DOM encapsulation: document-level mixins do not pierce shadow roots on their own, and the component's shadow style sheet must explicitly opt in by calling `@apply` (much like opting into an outer custom property with `var()`).

* **Centralized accessibility and progressive enhancement**, allowing design system teams to enforce best practices inside shared mixins.

## Mixin libraries and theme packs

Beyond single-app theming, native CSS mixins make it possible to distribute **reusable mixin libraries and swappable theme packs**, similar in spirit to component frameworks like Bootstrap or utility-first libraries like Tailwind, but with a fundamental architectural difference: **a mixin library does not need to make any assumptions about your HTML class names.**

With traditional frameworks or utility-first libraries, you bind your markup to the library's class conventions. With a mixin library, the library publishes a contract of named mixins, and you `@apply` them inside *your own* semantic selectors:

```css
/* Your application CSS, consuming a theme pack's mixin contract */
.checkout-panel {
  @apply --ui-card;
  @apply --ui-stack(1.5rem);
}

.checkout-submit {
  @apply --ui-button(primary);
}
```

This approach opens up several compelling benefits:

* **Markup-agnostic styling:** Your HTML stays clean and semantic, and you can adopt or replace a library without rewriting class attributes across templates.

* **Runtime theme swapping:** Because mixins are evaluated live by the browser, switching themes is as simple as loading a different style sheet that defines the same set of mixin names, with no build step or HTML changes required.

* **Cross-boundary reuse:** Document-level theme packs can style both light DOM elements and Web Components inside Shadow DOM roots using the exact same mixins, while preserving encapsulation because each component's shadow CSS explicitly opts in via `@apply`.

To work well in practice, mixin libraries should follow a couple of conventions:

* **Namespace mixin names** (for example, `--ui-card` or `--acme-button`) to avoid collisions with other libraries or application-level mixins.

* **Treat mixin names and parameters as a public API**, documenting which arguments and `@contents` blocks each mixin expects so theme packs remain interchangeable.

## Browser support (as of December 2026)

Native CSS mixins are currently **experimental** and are **not yet enabled by default in any stable browser**.

| Browser / Engine | Current Status | Notes & Tracking |
| ----- | ----- | ----- |
| **Chromium (Chrome, Edge, Opera, etc.)** | **Experimental (Behind Flag)** | Actively implemented by Microsoft engineers in Blink (*Intent to Prototype* posted July 2026; [Chrome Platform Status #5108022310469632](https://chromestatus.com/feature/5108022310469632)). |
| **Firefox (Gecko)** | **Not Supported** | |
| **Safari (WebKit)** | **Not Supported** | |

> **W3C TAG Review:** A design review for `css-mixins-1` was opened with the W3C Technical Architecture Group in October 2026, and the TAG subsequently decided that the feature did not need their review (see [w3ctag/design-reviews#1290](https://github.com/w3ctag/design-reviews/issues/1290)).

*(Note: While CSS **Custom Functions** (`@function`) live in the same W3C module and began shipping earlier, CSS **Mixins** (`@mixin`, `@apply`, `@contents`, `@private`) are still in the prototyping and standardization phase.)*

### How to try CSS mixins today

To experiment with CSS mixins and view demos like Patrick Brosset's *Mixin Zen Garden*:

1. Open a recent **Chromium-based browser** (such as Chrome or Microsoft Edge).
2. Navigate to `about://flags` (or `chrome://flags` / `edge://flags`).
3. Search for and enable **Experimental Web Platform features**.
4. Relaunch the browser.
