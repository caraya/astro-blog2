---
title: "Do we need @property everywhere?"
date: 2027-01-15
tags:
  - "css"
  - "web development"
admonition: true
---

CSS Custom Properties, also known as CSS variables, allow you to define reusable values in your stylesheets. They provide a way to store values that can be referenced throughout your CSS, making it easier to maintain and update styles consistently.

This post will explore the differences between standard CSS custom properties and the `@property` at-rule, and discuss when and why to use `@property` in your stylesheets.

## Problem statement

You declare a CSS custom property by assigning it a value, for example, `--property-name: value;`. You can also register that property with `@property` to specify its syntax, inheritance behavior, and initial value. Registration does not replace declarations; it controls how their values are interpreted.

Let's take the following CSS variable using standard variable syntax as an example:

```css
--bg-color: rebeccapurple;
```

The CSS parser treats it as a stream of tokens. In this specific case, `rebeccapurple` is tokenized as an ident (identifier) token, not a string token.

### How CSS parses custom properties

* Tokens, not raw strings: When the CSS parser reads `--bg-color: rebeccapurple;`, it doesn't store "rebeccapurple" as a literal text string (which would require quotes, like "rebeccapurple"). It breaks the value down into standard CSS syntax tokens, in this case, a single `<ident-token>`.
* Deferred type checking: Because custom properties can hold almost anything, the CSS parser doesn't validate whether `rebeccapurple` is a valid color at the time you declare the variable. It simply stores the token sequence.
* Late validation: Type checking happens later when you actually use the variable via `var(--bg-color)`. At that point, the browser substitutes the `<ident-token>` into the target property (`background-color: var(--bg-color)`) and checks if that identifier is valid in that specific context.

### Why the distinction matters

Because it is stored as a token rather than a string:

1. Unquoted keywords work: If it were treated as a literal string, substituting `var(--bg-color)` into `background-color` would evaluate to `background-color: "rebeccapurple"`, which is invalid CSS.
2. You can't concatenate variables like strings directly: In JavaScript, you might combine strings like `"10" + "px"`. In CSS, writing `--size: 10; width: var(--size)px;` fails because `var(--size)` resolves to a `<number-token>` (10) followed by an `<ident-token>` (px), rather than a single `<dimension-token>` (10px). However, you can use the [calc()](https://developer.mozilla.org/en-US/docs/Web/CSS/calc) function to combine values: `calc(var(--size) * 1px)`.

<custom-admonition type="note" title="When working with JavaScript">
  <p>If you interact with the variable through JavaScript's <code>getComputedStyle(element).getPropertyValue('--bg-color')</code>, JavaScript will return it to you as a string, because JS doesn't have a native CSS token data type, even though the underlying CSS engine parsed it as tokens.</p>
</custom-admonition>

## Where `@property` comes in

Now let's define the same background color using the `@property` syntax:

```css
@property --bg-color {
  syntax: "<color>";
  inherits: false;
  initial-value: rebeccapurple;
}
```

`@property` registers the custom property with explicit type information (`syntax: "<color>"`), inheritance behavior (`inherits: false`), and an initial value (`initial-value:rebeccapurple`). The registration gives the browser a syntax to check values against, but it does not make that check happen when the stylesheet is first parsed.

### How CSS parses `@property` declarations

There are two distinct parsing steps for `@property` declarations: parsing the registration itself and parsing values assigned to the registered property.

* **Parsing the registration:** The browser parses the `@property` rule and validates its descriptors. The `syntax` descriptor is a quoted string that describes the allowed value grammar. If the registration is invalid, the browser ignores it.
* **Parsing property values:** Declarations such as `--bg-color: rebeccapurple` still parse as token streams, just like unregistered custom properties. The browser checks those tokens against the registered syntax at computed-value time, before substituting the value into a `var()` reference. If a value does not match, that declaration is invalid at computed-value time; the property's inheritance setting and initial value determine the result.

The following conditions apply:

* The `syntax` and `inherits` descriptors are required. If either is missing, the entire `@property` rule is invalid and ignored.
* The `syntax` may be a data type name (such as `<color>`, `<length>`, or `<number>`, etc.), with multipliers (`+` to accept a space-separated list, or `#` to accept a comma-separated list) and combinators (`|` to accept one data type or another), a custom ident, or the universal syntax definition (`*`), meaning the syntax can be any valid token stream. The value is a `<string>`. As such, it must be in quotes.
* The `initial-value` descriptor is optional if the value of the `syntax` descriptor is the universal syntax definition (`syntax: "*"`). If the `initial-value` descriptor is required but omitted, the entire `@property` rule is invalid and ignored.
* If the value of the `syntax` descriptor is not the universal syntax definition, the `initial-value` descriptor has to match the registered syntax and be a computationally independent value.
* Unknown descriptors are invalid and ignored, but do not invalidate the `@property` rule.

<custom-admonition type="note" title="What's a computationally independent value?">
  <p>This means the value can be converted into a computed value without depending on other values, except for "global" definitions independent of CSS. For example, <code>10px</code> is computationally independent, it doesn't change when converted to a computed value. <code>2in</code> is also valid, because <code>1in</code> is always equivalent to <code>96px</code>. However, <code>3em</code> is not valid, because the value of an <code>em</code> is dependent on the parent's <code>font-size</code>.</p>
</custom-admonition>

Adapted from [MDN's `@property` reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@property), by Mozilla Contributors, licensed under [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/).

## When to use `@property`? Should we use it all the time?

It is tempting to use `@property` for every custom property, but this is not always necessary or beneficial. Overusing it can add unnecessary complexity when a property does not need a syntax constraint, explicit inheritance behavior, or a registered initial value.

Use `@property` when you need to define custom properties with explicit type information, inheritance behavior, and initial values.

Registration is especially useful when the custom property itself needs to interpolate or when its values need strict type checking. Type checking matters even when a property is not animated: it can stop an invalid value from making a consuming declaration unusable.

For example, without registration, `--accent: 12px` is a valid custom-property value because it is stored as tokens. Substituting it into `color: var(--accent)` produces an invalid `color: 12px` declaration. A `var()` fallback would not help here because `--accent` is defined. With a registered syntax, the browser checks the value against `<color>` at computed-value time:

```css
@property --accent {
  syntax: "<color>";
  inherits: false;
  initial-value: rebeccapurple;
}

.card {
  --accent: 12px;
  color: var(--accent);
}
```

Because `12px` does not match `<color>`, the registered property uses its initial value, so `color` receives `rebeccapurple` instead of an invalid value. This makes the property’s contract and failure behavior explicit, independently of animation.

Animation is a reason to register a custom property when the custom property itself needs to be interpolated. If a custom property only supplies a value to a built-in property, transition that built-in property instead; it can animate while the variable remains unregistered. This distinction is also discussed in [Chris Coyier’s article on whether `@property` is a best practice](https://blog.master.dev/is-declaring-types-for-css-custom-properties-with-property-a-best-practice/):

```css
.card {
  --surface: white;
  background-color: var(--surface);
  transition: background-color 300ms ease;
}

.card:hover {
  --surface: rebeccapurple;
}
```

Here, `background-color` transitions between the two computed colors. The custom property itself is not being animated, so it does not need registration for this transition.

The result depends on the property being animated and its animation type. Some values interpolate smoothly, while others change discretely or cannot be animated. Registering a custom property gives it an animation type based on its syntax; it does not make every possible value interpolate smoothly.

By contrast, registering an angle lets a transition interpolate the custom property itself instead of switching discretely between its values:

```css
@property --spin-angle {
  syntax: "<angle>";
  inherits: false;
  initial-value: 0deg;
}

.spinner {
  --spin-angle: 0deg;
  transform: rotate(var(--spin-angle));
  transition: --spin-angle 300ms ease;
}

.spinner:hover {
  --spin-angle: 180deg;
}
```

However, it is not necessary to use `@property` for every custom property. When the project controls the assignments and does not need browser-enforced type guarantees, ordinary design tokens can be enough:

```css
:root {
  --content-gap: 1.5rem;
}

.article-grid {
  display: grid;
  gap: var(--content-gap);
}
```

The same is true for a component-local value that is only used as padding:

```css
.button {
  --button-padding: 0.75rem 1rem;
  padding: var(--button-padding);
}
```

These examples do not enforce that their values stay valid. For instance, a later `--content-gap: rebeccapurple` override is accepted as a custom-property value, but makes `gap: var(--content-gap)` invalid. If values can be overridden by themes, components, or JavaScript and must match a particular syntax, register that syntax with `@property`. This checks the custom property's value against its registered syntax, but the consuming property may impose additional restrictions. If assignments are controlled and invalid overrides are not a concern, an ordinary custom property may be the simpler choice.

### Registration changes behavior, too

`@property` is more than a type annotation. Its descriptors affect how values behave:

* **Inheritance:** Unregistered custom properties inherit by default. A registered property must specify `inherits`; setting it to `false` means a value on `:root` will not flow to descendants. Use `false` only when that local behavior is intended.
* **Initial values and `var()` fallbacks:** When a registration has an `initial-value`, an unset property already has that value, so `var(--name, fallback)` will not use its fallback just because there was no declaration. Put the intended default in `initial-value` when registering.
* **Relative units:** A registered `<length>` value such as `2em` is computed where it is declared, then that computed value is inherited. This can differ from an unregistered token stream whose `em` is resolved where it is used.
* **Syntax and scope:** A registered syntax can be too restrictive for values meant to hold partial declarations or flexible token lists. Registrations also apply across the document, not just to one selector or component, so use distinctive names to avoid collisions.

### How do we decide?

When deciding whether to use `@property`, consider the following factors:

* **Animation requirements:** Register the custom property if it needs to interpolate; if only its consuming built-in property transitions, registration may not be needed.
* **Type validation:** If the property requires strict type checking to ensure valid values, using `@property` helps enforce this.
* **Inheritance behavior:** Using `@property` allows you to explicitly define this behavior.
* **Override control:** Register the property when overrides must stay within a specific syntax.
* **Value flexibility:** Leave intentionally open-ended token streams unregistered unless you can express their full allowed syntax.

## Conclusion

You don’t need `@property` everywhere. Register a custom property when its own type needs validation or interpolation, or when explicit inheritance and defaults are useful. Keep flexible token streams unregistered, and remember that registration changes how inheritance and fallbacks work, not just how values are checked.
