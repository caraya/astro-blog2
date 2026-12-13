---
title: "Mastering the CSSOM API in TypeScript & JavaScript"
date: 2027-01-18
tags:
  - css
  - javascript
  - typescript
  - CSSOM
mermaid: true
admonition: true
---

When a browser loads a web page, it parses HTML into the [DOM (Document Object Model)](https://dom.spec.whatwg.org/). Simultaneously, it parses CSS into a parallel, less-talked-about structure: the [CSSOM (CSS Object Model)](https://drafts.csswg.org/cssom/).

This tutorial explains what the CSSOM is, why it matters for modern web development, and how to interact with it using TypeScript and JavaScript, from reading computed styles and injecting dynamic rules to using the CSS Typed OM and bridging styles with the Web Animations API (WAAPI).

## What is the CSSOM?

The **CSSOM** is a set of browser APIs that represent CSS stylesheets, rules, and declarations as a tree of JavaScript objects. Just as the DOM allows JavaScript to read and manipulate HTML, the CSSOM allows JavaScript to read and manipulate CSS.

### The critical rendering path

The browser cannot paint a single pixel until it has built both the DOM and the CSSOM. It combines them into the **Render Tree**, which contains only the visible nodes and their computed styles:

```mermaid
flowchart LR
  HTML --> DOM[DOM Tree]
  CSS --> CSSOM[CSSOM Tree]
  DOM --> Render[Render Tree]
  CSSOM --> Render
  Render --> Layout --> Paint --> Composite
```

Applicable stylesheets in the document's `<head>` are render-blocking by default. Waiting for them before painting can prevent a **flash of unstyled content (FOUC)**. Alternatively, loading styles later can show content sooner, though its appearance or layout may change when those styles apply. This trade-off has implications for:

* **Visual stability & performance (CLS):** On real-world networks where external CSS arrives tens or hundreds of milliseconds after the HTML, painting unstyled markup first causes the page to violently snap into place once styles load. This degrades **Cumulative Layout Shift (CLS)** and wastes work by forcing the browser to lay out and paint the page twice.
* **Accessibility:** The browser exposes its accessibility tree to assistive technologies like screen readers, as described by the proposed [Accessibility Object Model](https://wicg.github.io/aom/explainer.html). If an element relies solely on external CSS (`display: none` or `visibility: hidden`) to remain hidden, it can briefly surface in the accessibility tree before the stylesheet applies. (For accessibility-critical hiding, prefer the HTML `hidden` attribute, `aria-hidden="true"`, or inline styles so it doesn't depend on external CSS loading.)

## Why does the CSSOM matter?

Understanding the CSSOM is essential for building fast, dynamic web applications:

1. **Performance & Avoiding Layout Thrashing:** Reading certain CSSOM properties (like `getComputedStyle`) after writing to the DOM forces the browser to synchronously recalculate styles and layout, causing jank.
2. **Dynamic Theming & Design Systems:** Updating CSS Custom Properties (`--primary-color`) via the CSSOM lets you re-theme an entire application instantly without re-rendering DOM components.
3. **CSS-in-JS Engines:** Libraries like Emotion and Styled Components rely heavily on CSSOM APIs (like `CSSStyleSheet.insertRule()`) to inject styles at runtime far faster than appending `<style>` text nodes.
4. **Web Components & Shadow DOM:** Modern CSSOM features like **Constructable Stylesheets** allow you to share a single parsed stylesheet across hundreds of Shadow DOM instances with minimal memory overhead.

## Interacting with existing CSS directly

There are two primary ways to interact with styles that are already loaded on the page: inspecting **computed styles** on an element, or directly modifying **stylesheets and rules**.

### Reading resolved styles with `getComputedStyle()`

An element's `element.style` property only reflects styles in inline `style` attributes. To find out the *actual* rendered style of an element after the cascade, inheritance, and media queries have run, use `window.getComputedStyle()`.

```typescript
const card = document.querySelector<HTMLElement>('.card');

if (card) {
  // Returns a read-only CSSStyleDeclaration
  const computed: CSSStyleDeclaration = window.getComputedStyle(card);

  console.log(computed.backgroundColor); // e.g., "rgb(255, 255, 255)"
  console.log(computed.getPropertyValue('margin-top')); // e.g., "16px"

  // You can also inspect pseudo-elements!
  const beforeStyles = window.getComputedStyle(card, '::before');
  console.log(beforeStyles.content);
}
```

### Traversing and modifying `document.styleSheets`

Every `<link rel="stylesheet">` and `<style>` tag on the page is exposed in `document.styleSheets` as a `CSSStyleSheet` object. Each stylesheet contains a list of `CSSRule` objects (`cssRules`).

CSSOM rules belong to individual stylesheets, and the CSSOM does not provide a single global rule collection. Finding a rule can become more difficult when a page loads many local and third-party stylesheets, especially because cross-origin restrictions can prevent access to some of them.

In TypeScript, `CSSRule` is a base interface. You should use `instanceof` type narrowing to safely access specific rule types like `CSSStyleRule` or `CSSMediaRule`.

You can collect rules from `document.styleSheets` into a single array, including grouping rules and their nested rules:

```typescript
function getAllAccessibleRules(): CSSRule[] {
  const rules: CSSRule[] = [];

  function collect(cssRules: CSSRuleList): void {
    for (const rule of Array.from(cssRules)) {
      rules.push(rule);

      if (rule instanceof CSSGroupingRule) {
        collect(rule.cssRules);
      }
    }
  }

  for (const sheet of Array.from(document.styleSheets)) {
    try {
      collect(sheet.cssRules);
    } catch (err) {
      if (err instanceof DOMException && err.name === 'SecurityError') {
        console.warn(`Blocked by CORS: ${sheet.href}`);
      } else {
        throw err;
      }
    }
  }

  return rules;
}
```

The array is a snapshot of rules from accessible stylesheets, including cross-origin stylesheets loaded with appropriate CORS settings. Its entries still reference the original rule objects, so changing a rule's declarations changes the stylesheet. The helper can also collect nested style rules exposed through `CSSGroupingRule`. It does not follow `@import` rules or search adopted stylesheets and shadow roots.

For example, the following function uses the collected rules to update every style rule whose selector is exactly `.btn-primary` and logs the media queries it finds. It updates matching rules even inside media queries that do not currently match. Run it on a page with the helper defined and a matching stylesheet rule:

```typescript
function updateButtonBackground(newColor: string): void {
  for (const rule of getAllAccessibleRules()) {
    if (rule instanceof CSSStyleRule && rule.selectorText === '.btn-primary') {
      rule.style.backgroundColor = newColor;
    }

    if (rule instanceof CSSMediaRule) {
      console.log(`Found media query: ${rule.conditionText}`);
    }
  }
}

updateButtonBackground('royalblue');
```

This approach cannot update rules it cannot access. For ways to handle cross-origin stylesheets, see [How to mitigate CORS limitations](#how-to-mitigate-cors-limitations).

### Dynamically inserting and deleting rules

Instead of modifying text inside a `<style>` tag (which forces the browser to re-parse the entire stylesheet), use `insertRule()` and `deleteRule()` to mutate the CSSOM directly.

```typescript
const sheet = document.styleSheets[0];

if (sheet) {
  try {
    // Insert a new rule at the end of the stylesheet
    const newRuleIndex: number = sheet.insertRule(
      '.highlight { background-color: gold; font-weight: bold; }',
      sheet.cssRules.length
    );

    // Later, remove that exact rule by index
    sheet.deleteRule(newRuleIndex);
  } catch (err) {
    if (err instanceof DOMException && err.name === 'SecurityError') {
      console.warn(`Cannot access stylesheet: ${sheet.href}`);
    } else {
      throw err;
    }
  }
}
```

The saved index is valid in this example because no other rules change before deletion. If rules are inserted or deleted before that index, it can shift. For a later deletion, keep a reference to the rule and find its current index, checking that it still exists before deleting it.

## CORS limitations with external stylesheets

One of the sharpest edges of the CSSOM is how it handles **cross-origin stylesheets**, CSS files loaded via `<link rel="stylesheet">` from a different domain, subdomain, or port.

### What happens

Even though the browser has already downloaded and parsed an external stylesheet into memory to render the page, the **Same-Origin Policy (SOP)** blocks JavaScript from reading or mutating it by default. Attempting to access `sheet.cssRules`, `sheet.insertRule()`, or `sheet.deleteRule()` on a cross-origin stylesheet throws a `DOMException` (`SecurityError`):

```text
Uncaught DOMException: Failed to read the 'cssRules' property from 'CSSStyleSheet':
Cannot access rules
```

Browsers enforce this restriction because `<link>` requests can be sent to authenticated or private intranet endpoints; treating cross-origin stylesheets as opaque prevents scripts from inspecting potentially sensitive response text.

Because a single cross-origin `<link>` in `document.styleSheets` can crash an unguarded loop, it's good practice to wrap `sheet.cssRules` access in a defensive helper:

```typescript
function getAccessibleRules(sheet: CSSStyleSheet): CSSRule[] {
  try {
    return Array.from(sheet.cssRules);
  } catch (err) {
    if (err instanceof DOMException && err.name === 'SecurityError') {
      console.warn(`Blocked by CORS: ${sheet.href}`);
      return [];
    }
    throw err;
  }
}
```

### Why this matters in practice

Because most web servers do **not** send `Access-Control-Allow-Origin` headers for CSS files by default, CSSOM rule inspection simply does not work out of the box for most third-party stylesheets. This directly affects real-world use cases such as:

* **Dynamic theming & rule rewriting:** Modifying third-party component styles at runtime via `CSSStyleRule`.

* **Shadow DOM & iframe style cloning:** Copying loaded page styles into an isolated Shadow Root or iframe (for print previews, widgets, or editors).

* **CSS polyfills & dev tooling:** Inspecting authored selectors, `@media` queries, or `@keyframes` across all active stylesheets.

### How to mitigate CORS limitations

Depending on whether you control the stylesheet host and what you need to accomplish, there are four main mitigation strategies, each with trade-offs:

#### Self-host the stylesheet (most reliable)

If you need full read/write CSSOM access to a third-party stylesheet, serve it from your own origin by bundling it at build time (e.g., via npm/Vite/Webpack).

* **Pros:** Full, unrestricted access to `cssRules`, `insertRule()`, and `deleteRule()`. Eliminates third-party uptime and header dependencies.
* **Cons:** You are responsible for updating the stylesheet when upstream versions change.

#### Enable CORS (when you control the asset server or CDN)

If the stylesheet lives on a separate asset domain or CDN that you control, **both** sides must opt in: the server must return an `Access-Control-Allow-Origin` response header, **and** your `<link>` tag must include `crossorigin="anonymous"`.

```http
# HTTP response headers from https://cdn.example.com/styles/theme.css
HTTP/2 200 OK
Content-Type: text/css; charset=utf-8
Access-Control-Allow-Origin: https://app.example.com
Vary: Origin
```

<custom-admonition type="note">
  <p>For public stylesheets shared across any domain, the server can send <code>Access-Control-Allow-Origin: *</code> instead.</p>
</custom-admonition>

```html
<!-- Request the stylesheet in CORS mode -->
<link
  rel="stylesheet"
  href="https://cdn.example.com/styles/theme.css"
  crossorigin="anonymous"
/>
```

* **Pros:** Keeps CDN caching and separation of origins while unlocking full CSSOM access.

* **Cons:** Only viable if you control the server headers (or the host explicitly supports CORS). Note that adding `crossorigin="anonymous"` to a `<link>` pointing at a server *without* CORS headers will cause the browser to reject the stylesheet completely.

#### Use `getComputedStyle()` for read-only values

If you only need to inspect the final resolved values on specific elements (rather than raw selectors or `@media` rules), `window.getComputedStyle(element)` works regardless of where the CSS originated.

* **Pros:** Never throws CORS errors; reflects the true cascaded result.

* **Cons:** Read-only and returns resolved values (e.g., `rgb(0, 0, 0)` instead of `var(--text-color)` or authored rules).

#### Layer local overrides or constructable stylesheets

When you cannot modify an external stylesheet directly, you can load your own same-origin stylesheet or adopt a `CSSStyleSheet` via `document.adoptedStyleSheets` to override specific rules, or override exposed CSS Custom Properties if the third-party library provides them.

* **Pros:** No server changes required; works cleanly when the external CSS exposes custom properties.
* **Cons:** Overriding third-party selectors directly is fragile, it can lead to specificity battles (`!important`), tight coupling to internal class names, and the burden of maintaining fallbacks if the upstream stylesheet changes or fails to load.

## Script-generated styles

When generating styles purely from JavaScript/TypeScript, you have two main string-based approaches depending on your scope and performance needs, plus the modern typed alternative covered in the next section.

### Inline styles & CSS custom properties

Modifying `element.style` directly updates the element's inline `CSSStyleDeclaration`. This is ideal for updating CSS Custom Properties (variables) at the root or component level.

```typescript
const root = document.documentElement;

// Standard CSS properties (camelCase)
root.style.scrollBehavior = 'smooth';

// CSS Custom Properties (must use setProperty / getPropertyValue)
root.style.setProperty('--brand-accent', '#3b82f6');

// Note: priority is 'important' WITHOUT the '!' (see "Common CSSOM gotchas & subtle pitfalls")
root.style.setProperty('--spacing-unit', '8px', 'important');

// Removing a property
root.style.removeProperty('--spacing-unit');
```

### Constructable stylesheets (modern best practice)

**Constructable Stylesheets** allow you to create a `CSSStyleSheet` object directly in JavaScript and adopt it into the document or multiple Shadow DOM roots. The browser parses the CSS once and shares it across every root that adopts it.

```typescript
// 1. Construct a new stylesheet in memory
const themeSheet = new CSSStyleSheet();

// 2. Populate it synchronously
themeSheet.replaceSync(`
  .dynamic-card {
    padding: 1.5rem;
    border-radius: 12px;
    background: var(--card-bg, #ffffff);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  }
`);

// 3. Apply it to the main document
document.adoptedStyleSheets = [...document.adoptedStyleSheets, themeSheet];

// 4. Or share the exact same parsed stylesheet inside a Web Component's Shadow DOM
class CustomCard extends HTMLElement {
  constructor() {
    super();
    const shadow = this.attachShadow({ mode: 'open' });
    shadow.adoptedStyleSheets = [themeSheet];
    shadow.innerHTML = `<div class="dynamic-card"><slot></slot></div>`;
  }
}
customElements.define('custom-card', CustomCard);
```

## The CSS Typed Object Model (Typed OM)

Traditional CSSOM is entirely string-based (`"16px"`, `"translateX(40px) rotate(45deg)"`), which forces you to concatenate strings on write, run `parseFloat()` hacks on read, and contend with silent failures on invalid values.

The **CSS Typed Object Model (Typed OM)** is the modern, structured counterpart to the classic CSSOM. It exposes CSS values as typed JavaScript objects, such as `CSSUnitValue`, `CSSKeywordValue`, `CSSMathValue`, and `CSSTransformValue`, and throws real `TypeError`s when you pass invalid types or incompatible units.

### How Typed OM maps to classic CSSOM

Typed OM mirrors every major entry point of the string-based CSSOM:

| Use case | Classic CSSOM (string-based) | CSS Typed OM (object-based) |
| :--- | :--- | :--- |
| **Inline styles (read/write)** | `element.style` (`CSSStyleDeclaration`) | `element.attributeStyleMap` (`StylePropertyMap`) |
| **Stylesheet rules (read/write)** | `rule.style` (`CSSStyleDeclaration`) | `rule.styleMap` (`StylePropertyMap`) |
| **Computed styles (read-only)** | `window.getComputedStyle(element)` | `element.computedStyleMap()` (`StylePropertyMapReadOnly`) |

<custom-admonition type="note" title="Note">
  <p><code>CSSStyleRule.styleMap</code> is subject to the exact same CORS restrictions as <code>sheet.cssRules</code> (you can only access it on same-origin or CORS-enabled stylesheets).</p>
</custom-admonition>

### Working with typed values, math, and transforms

Typed OM provides numeric factory functions on the global `CSS` namespace (`CSS.px()`, `CSS.rem()`, `CSS.deg()`, `CSS.number()`, etc.), built-in unit arithmetic, and structured transform objects.

```typescript
const box = document.querySelector<HTMLElement>('.box');

if (box && 'attributeStyleMap' in box) {
  // 1. Set typed inline values without string concatenation
  box.attributeStyleMap.set('opacity', CSS.number(0.85));
  box.attributeStyleMap.set('width', CSS.px(250));

  // 2. Build typed transforms (no template-literal parsing)
  const transform = new CSSTransformValue([
    new CSSTranslate(CSS.px(40), CSS.px(12)),
    new CSSRotate(CSS.deg(15)),
    new CSSScale(CSS.number(1.1), CSS.number(1.1)),
  ]);
  box.attributeStyleMap.set('transform', transform);

  // 3. Perform typed arithmetic & unit conversions
  const combined = CSS.px(16).add(CSS.rem(1)); // CSSMathSum -> calc(16px + 1rem)
  box.attributeStyleMap.set('padding-top', combined);

  const radians = CSS.deg(180).to('rad'); // CSSUnitValue { value: 3.14159..., unit: "rad" }
  console.log(radians.value, radians.unit);

  // 4. Invalid types throw a real TypeError instead of failing silently
  try {
    box.attributeStyleMap.set('z-index', CSS.px(10));
  } catch (err) {
    console.error('Caught invalid unit:', err); // TypeError
  }
}
```

You can also update stylesheet rules directly via `CSSStyleRule.styleMap`:

```typescript
const sheet = document.styleSheets[0];

if (sheet) {
  try {
    for (const rule of Array.from(sheet.cssRules)) {
      if (rule instanceof CSSStyleRule && rule.selectorText === '.card') {
        rule.styleMap.set('border-radius', CSS.px(12));
      }
    }
  } catch (err) {
    if (err instanceof DOMException && err.name === 'SecurityError') {
      console.warn(`Cannot access stylesheet: ${sheet.href}`);
    } else {
      throw err;
    }
  }
}
```

### `computedStyleMap()` vs. `getComputedStyle()`

Although `element.computedStyleMap()` parallels `window.getComputedStyle(element)`, they do **not** return the same stage of the CSS value pipeline:

* `getComputedStyle()` returns **resolved values** (often the *used* layout pixel value after layout runs, e.g., `"320px"` for `width: 50%` or `width: auto`).
* `computedStyleMap()` returns **computed values** directly from the cascade, so `width: 50%` comes back as `CSSUnitValue(50, 'percent')`, and an unset `width` comes back as `CSSKeywordValue('auto')`.

Always narrow the returned `CSSStyleValue` with `instanceof` before accessing `.value`, and keep using `getComputedStyle()` or `getBoundingClientRect()` when you need final painted pixel geometry.

```typescript
const panel = document.querySelector<HTMLElement>('.panel');

if (panel && 'computedStyleMap' in panel) {
  const width = panel.computedStyleMap().get('width');

  if (width instanceof CSSUnitValue) {
    console.log(`Computed width: ${width.value}${width.unit}`); // e.g., 50percent or 250px
  } else if (width instanceof CSSKeywordValue) {
    console.log(`Computed width keyword: ${width.value}`); // e.g., "auto"
  }
}
```

### Browser support and what is not supported yet

Core **CSS Typed OM Level 1** became **Baseline Newly Available** on **November 24, 2026** when Firefox 161 added support, joining Chrome (66+) and Safari (16.4+). If you still support older Firefox builds (such as ESR) or older mobile devices, feature-detect with `'attributeStyleMap' in HTMLElement.prototype` and fall back to string-based CSSOM.

Individual interfaces and constructors may have different browser support, so check the [compatibility information](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Typed_OM_API) for the APIs you use.

<custom-admonition type="note" title="TypeScript note">
  <p>Depending on your <code>tsconfig.json</code> <code>lib</code> target, you may need <code>@types/w3c-css-typed-object-model-level-1</code> for full type definitions.</p>
</custom-admonition>

Even though the core API is now cross-browser, **several parts of the Typed OM ecosystem are still not supported or have sharp limits**:

* **Typed color interfaces (`CSSColorValue`, `CSSRGB`, `CSSHSL`, `CSSHWB`, `CSSLab`, `CSSLCH`, `CSSOKLab`, `CSSOKLCH`):** Not shipped in **any** browser yet (at most gated behind experimental flags). Reading a color property through `computedStyleMap()` returns a generic `CSSStyleValue` rather than a structured color object. Keep color inspection and manipulation string-based via `getComputedStyle(el).color` / `el.style.color` for now.
* **`CSSPositionValue` (deprecated & non-standard):** Only ever implemented in Chromium; never shipped in Firefox or Safari and deprecated on MDN. Avoid using it in new code.
* **Unmodeled properties, shorthands, and custom properties:** Properties without a dedicated Typed OM subclass, and many shorthands, fall back to a generic opaque `CSSStyleValue`. Custom properties (`--foo`) return a `CSSUnparsedValue` containing raw token segments rather than parsed numbers or lengths.
* **Context-dependent unit conversions:** `CSSUnitValue.to()` only converts between compatible absolute units (`px` ↔ `in`/`cm`, `deg` ↔ `rad`, `s` ↔ `ms`). Calling `CSS.rem(1).to('px')` or `CSS.percent(50).to('px')` throws a `TypeError` because those units depend on element/layout context.

## The CSSOM and the Web Animations API (WAAPI)

The **Web Animations API (WAAPI)** is the JavaScript counterpart to CSS `@keyframes` and `transition`. Rather than manipulating `element.style` on every `requestAnimationFrame` (which runs on the main thread), WAAPI uses the browser's animation engine. Depending on the browser and the animated properties, an animation can run on the compositor.

### Creating animations with `element.animate()`

WAAPI uses CSSOM-style camelCase property objects to define keyframes.

```typescript
const modal = document.querySelector<HTMLElement>('.modal');

if (modal) {
  const keyframes: Keyframe[] = [
    { transform: 'translateY(20px) scale(0.95)', opacity: 0 },
    { transform: 'translateY(0) scale(1)', opacity: 1 }
  ];

  const options: KeyframeAnimationOptions = {
    duration: 300,
    easing: 'cubic-bezier(0.16, 1, 0.3, 1)',
    fill: 'forwards'
  };

  // Returns an Animation object
  const animation: Animation = modal.animate(keyframes, options);

  // Full playback control
  animation.pause();
  animation.playbackRate = 1.5;
  animation.play();

  // Promise-based completion
  animation.finished.then(() => {
    console.log('Modal entrance complete!');
  });
}
```

### Inspecting pure CSS animations via WAAPI

A powerful, and often overlooked, bridge between CSSOM and WAAPI is `element.getAnimations()` (and `document.getAnimations()`). It returns **all active animations**, including those created purely in CSS via `@keyframes` (`CSSAnimation`) and `transition` (`CSSTransition`).

```typescript
const spinner = document.querySelector<HTMLElement>('.spinner');

if (spinner) {
  const activeAnimations: Animation[] = spinner.getAnimations();

  for (const anim of activeAnimations) {
    if (anim instanceof CSSAnimation) {
      console.log(`CSS @keyframes animation running: ${anim.animationName}`);
      // You can pause or reverse a pure CSS animation from JS!
      anim.reverse();
    } else if (anim instanceof CSSTransition) {
      console.log(`CSS transition running on property: ${anim.transitionProperty}`);
    }
  }
}
```

### WAAPI, the CSS cascade, and `commitStyles()`

Where do WAAPI animations sit in the CSS cascade?

* Active animations override normal CSS rules and inline styles (`element.style`).
* However, `!important` rules in CSS will override WAAPI animations.

#### The `fill: 'forwards'` memory pitfall

Using `fill: 'forwards'` keeps an animation's final styles applied after it finishes. If newer filling animations completely replace its effects, the browser can [automatically remove the older animation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API/Using_the_Web_Animations_API#automatically_removing_filling_animations), unless you call `animation.persist()`. Otherwise, the filling animation can remain active.

To persist the final animated state in the element's inline CSSOM (`element.style`) and stop the animation from affecting it, use `commitStyles()` followed by `cancel()`. Canceling the animation does not guarantee immediate garbage collection of the `Animation` object.

```typescript
async function slideAndPersist(el: HTMLElement): Promise<void> {
  const anim = el.animate(
    [{ transform: 'translateX(0)' }, { transform: 'translateX(200px)' }],
    { duration: 400, fill: 'forwards' }
  );

  // Wait for the animation to finish
  await anim.finished;

  // Write the final computed values directly to el.style (CSSOM)
  anim.commitStyles();

  // Stop the animation from affecting the element
  anim.cancel();
}
```

## Common CSSOM gotchas & subtle pitfalls

The CSSOM API has several counter-intuitive behaviors rooted in its spec history. Knowing these ahead of time will save you hours of debugging silent failures.

### `setProperty()` requires `'important'`, not `'!important'`

Per the [W3C CSSOM spec](https://drafts.csswg.org/cssom/#dom-cssstyledeclaration-setproperty), the third parameter (`priority`) must be `'important'` (without the `!`) or `''`. Passing `'!important'`, or including `!important` inside the value string, causes the call to **fail silently**.

```typescript
// ❌ Both fail silently!
el.style.setProperty('color', 'red', '!important');
el.style.setProperty('color', 'red !important');
el.style.color = 'red !important';

// ✅ Works as expected
el.style.setProperty('color', 'red', 'important');
```

### `insertRule()` defaults to index `0` and only accepts one rule

Two common traps with `CSSStyleSheet.insertRule()`:

* If you omit the second argument (`index`), it defaults to **`0`** (the *top* of the stylesheet), not the end, meaning existing rules below it may override it in the cascade **if they have equal or higher specificity**.
* It parses **strictly one CSS rule** per call. Passing multiple rules throws a `SyntaxError`.

```typescript
// ❌ Inserts at the TOP of the sheet (index 0), easily overridden
sheet.insertRule('.alert { color: red; }');

// ❌ Throws SyntaxError: cannot insert multiple rules at once
sheet.insertRule('.a { color: red; } .b { color: blue; }', sheet.cssRules.length);

// ✅ Append one rule at a time to the end
sheet.insertRule('.a { color: red; }', sheet.cssRules.length);
sheet.insertRule('.b { color: blue; }', sheet.cssRules.length);
```

### CamelCase vs. kebab-case (and custom properties)

Direct property access on `element.style` uses **camelCase** (`backgroundColor`), while `getPropertyValue()` / `setProperty()` / `removeProperty()` require **kebab-case** (`background-color`). Mixing them fails silently. Additionally, CSS Custom Properties (`--foo`) **cannot** be read or written via property/bracket notation.

```typescript
// ❌ Fails silently — returns "" or does nothing
el.style.getPropertyValue('backgroundColor');
el.style.setProperty('backgroundColor', 'blue');
(el.style as any)['--theme-color'] = 'blue';

// ✅ Use camelCase for direct properties, kebab-case for methods
el.style.backgroundColor = 'blue';
el.style.getPropertyValue('background-color');
el.style.setProperty('--theme-color', 'blue');
```

<custom-admonition type="note" title="Legacy quirk">
  <p>Because <code>float</code> was a reserved keyword in older JavaScript, the standard CSSOM property name is <code>el.style.cssFloat</code> (though modern browsers also alias <code>el.style.float</code>).</p>
</custom-admonition>

### Invalid values fail silently & shorthands can return `""`

Assigning an invalid CSS value (such as forgetting units like `'200'` instead of `'200px'`) does **not** throw an error, and the browser simply ignores the assignment.

Similarly, reading **shorthand properties** (like `border`, `margin`, or `background`) from `getComputedStyle()` or `el.style` can return an empty string (`""`) if the constituent longhand properties have differing values or cannot be cleanly serialized.

```typescript
// ❌ Silently ignored (missing unit)
el.style.width = '200';

// ⚠️ May return "" if sides differ (e.g., border-top vs border-bottom)
const border = window.getComputedStyle(el).border;

// ✅ Always prefer longhand properties when reading computed styles
const borderTopWidth = window.getComputedStyle(el).borderTopWidth;
```

### `getComputedStyle()` is *live* and preserves custom property whitespace

`window.getComputedStyle(el)` does **not** return a static snapshot, but a **live** `CSSStyleDeclaration`. If you store it in a variable, mutate the DOM, and read it again, it will reflect the *new* styles.

Also, unlike standard CSS properties, CSS Custom Properties preserve leading/trailing whitespace from how they were authored in CSS:

```typescript
const styles = window.getComputedStyle(el);
const beforeWidth = styles.width; // Read the string value now, not later!

el.style.width = '500px';
console.log(styles.width); // "500px" — the live object updated!

// Always .trim() custom properties read from CSSOM
const accent = styles.getPropertyValue('--brand-accent').trim();
```

### Constructable stylesheets ignore `@import` rules

Both `sheet.replaceSync(cssText)` and the asynchronous [`sheet.replace(cssText)`](https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleSheet/replace) remove `@import` rules. Bundle the CSS first, or load a regular stylesheet with `<link rel="stylesheet">` if you need its `@import` rules to work.

For example, if `styles.css` imports a local `base.css`, use [esbuild](https://esbuild.github.io/content-types/#css) to inline the import into a bundled stylesheet:

```shell
npm install --save-dev esbuild
npx esbuild styles.css --bundle --outfile=dist/styles.css
```

Then load the output as a [CSS module script](https://web.dev/articles/css-module-scripts) from a JavaScript module in the same `dist` directory:

```javascript
import sheet from './styles.css' with { type: 'css' };

document.adoptedStyleSheets = [...document.adoptedStyleSheets, sheet];
```

CSS module scripts also ignore `@import` rules, so check that the bundle contains no remaining imports. External imports may need to be downloaded and bundled locally or loaded separately. Check browser support before using CSS modules, and serve the CSS file with a `text/css` MIME type.

If the project already uses Vite or Rollup, using its existing build pipeline may be preferable.

### `cssRules` is a live, array-like collection

`sheet.cssRules` is a `CSSRuleList`, and `document.styleSheets` is a `StyleSheetList`. These are array-like DOM collections: they have a `length` and support indexed access, but they are not JavaScript arrays and lack methods such as `.map()`, `.filter()`, and `.find()`. Use `Array.from()` if you need those methods.

The `cssRules` collection is **live**: calling `sheet.deleteRule(i)` inside a forward `for` loop shifts all subsequent indices down by one, causing you to skip rules. Likewise, `sheet.insertRule(rule, i)` shifts the rule at index `i` and subsequent rules up by one, so a loop can revisit rules or process newly inserted ones.

```typescript
// ✅ Iterate backwards when deleting rules from a live CSSRuleList
for (let i = sheet.cssRules.length - 1; i >= 0; i--) {
  const rule = sheet.cssRules[i];
  if (rule instanceof CSSStyleRule && rule.selectorText.startsWith('.temp-')) {
    sheet.deleteRule(i);
  }
}
```

## Best practices & performance pitfalls

### Avoid layout thrashing (forced synchronous layout)

Interleaving layout-dependent reads (`getComputedStyle`, `offsetHeight`) and writes (`element.style.height = ...`) inside a loop can force the browser to recalculate styles and layout repeatedly. Each recalculation takes time on the main thread, delaying rendering and potentially causing visible jank. Batching reads before writes lets the browser avoid repeated recalculations.

Both examples select elements with the `box` class.

**Bad (Thrashing):**

```typescript
const elements = Array.from(document.querySelectorAll<HTMLElement>('.box'));

for (const el of elements) {
  const width = window.getComputedStyle(el).width; // Read (may force layout)
  el.style.height = width;                         // Write (invalidates layout)
}
```

**Good (Batched Reads, then Writes):**

```typescript
const elements = Array.from(document.querySelectorAll<HTMLElement>('.box'));

// 1. Batch all CSSOM reads
const widths = elements.map((el) => window.getComputedStyle(el).width);

// 2. Batch all CSSOM writes
elements.forEach((el, index) => {
  el.style.height = widths[index];
});
```

### Prefer animations that can run on the compositor

When using CSS transitions or WAAPI, prefer `transform` and `opacity` where practical. Browsers can often animate these on the compositor without repeating layout and paint, but this depends on the browser and the animation. Animating properties such as `top`, `left`, `width`, or `margin` can require layout and paint on each frame. Animations of `clip-path` and `filter` may also require additional rendering work.

Use your browser's performance tools to record the animation and check for layout and paint work. For example, Chrome DevTools provides a Performance panel and a Paint Flashing option in its Rendering panel. See [How to create high-performance CSS animations](https://web.dev/articles/animations-guide/) for profiling guidance.

### Prefer CSS custom properties for broad updates

If you need to change the styling of 500 elements at once, don't loop through all 500 DOM nodes and set `el.style`. Instead, have those elements reference a CSS variable (`var(--item-opacity)`) and update that single variable once on a shared parent via `parent.style.setProperty('--item-opacity', '0.5')`.

## Conclusion

The CSSOM bridges CSS and JavaScript: it lets you inspect computed styles, update rules and custom properties, and work with typed values and animations. Use it when dynamic styling is useful, while accounting for same-origin restrictions, browser support, and the cost of forced style and layout recalculation. For performance, batch reads before writes and prefer shared custom properties for broad updates; keep static styling declarative in CSS.
