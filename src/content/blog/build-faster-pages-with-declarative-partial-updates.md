---
title: "Build faster pages with declarative partial updates"
date: 2027-01-27
tags:
  - html
  - web development
  - performance
admonition: true
---

HTML streams top-to-bottom in document order. When a slow database query blocks a middle section of a page, you traditionally have to choose between delaying the entire response or shipping a JavaScript framework to fetch and patch the DOM on the client. **Declarative partial updates** solve this at the platform level with two complementary toolsets:

1. **Out-of-order HTML streaming** using processing instructions and `<template for="...">` to patch placeholders directly in the HTML stream without client-side JavaScript.
2. **Revamped dynamic markup APIs** that standardize safe, unsafe, positional, and streaming HTML insertion in the DOM.

This post shows how to mark and stream page regions, insert and stream markup with the DOM APIs, and combine the two for server-driven updates after the initial page load. It also covers browser support, security considerations, and polyfill limitations.

## Browser support at a glance

Because these APIs are actively rolling out across engines, check support before deploying to production.

| Feature | Chrome / Edge | Firefox | Safari | Polyfill / fallback |
| ----- | ----- | ----- | ----- | ----- |
| **Out-of-order streaming** (`<template for>`, processing instructions) | 150+ (default) | Not supported | Not supported | `template-for-polyfill` (npm) |
| **`setHTML()` and Sanitizer API** | 146+ | 148+ | Not supported | Sanitize with DOMPurify + `innerHTML` |
| **Positional & streaming HTML methods** (`appendHTML`, `streamHTML`, etc.) | 157+ | Not supported | Not supported | `html-setters-polyfill` (safe streaming requires native `setHTML()`) |
| **`Response.textStream()`** (also `Request`, `Blob`) | 151+ | Not supported | Not supported | `response.body.pipeThrough(new TextDecoderStream())` |
| **Trusted Types `createParserOptions()`** | 157+ | Not supported | Not supported | Buffer and sanitize for non-streaming insertion |

<custom-admonition type="tip" title="Local testing tip">
  <p>To test streaming methods in older Chromium versions where they are experimental, enable <code>chrome://flags/#enable-experimental-web-platform-features</code>.</p>
</custom-admonition>

## Part 1: Stream HTML out of order without JavaScript

**Support:** Chrome 150+, Edge 150+. Not supported in Firefox or Safari.

Out-of-order streaming lets your server send the fast layout shell, including headers, sidebars, and footers, immediately, then append slow data patches at the bottom of the same HTTP response.

### Step 1: Place markers in your HTML shell

You mark patchable locations with HTML **processing instructions**. The `name` attribute identifies the target, and each instruction closes with `>`, not `?>`:

* **Point marker (`<?marker name="orders">`):** Inserts content at a single empty spot.
* **Range marker (`<?start name="profile">` ... `<?end>`):** Renders fallback UI (such as a skeleton or loading message) immediately, then replaces everything between the markers when the patch arrives.

Processing instructions work in places where standard HTML elements break parsing, such as inside `<head>` to update a `<title>` or inside `<tbody>` to stream table rows.

### Step 2: Stream `<template for="...">` patches

Later in the same HTML response, emit a `<template>` element whose `for` attribute matches the marker name. When the HTML parser encounters the template, it moves the template's contents into the matching marker and discards the template wrapper.

The timing comments below illustrate when the server could send each patch; the comments do not delay or stream the HTML themselves. To achieve this behavior, the server must send and flush the shell first, then write and flush each patch as it becomes available, keeping the response open. Check that middleware, proxies, and compression do not buffer the response, or the browser may receive the chunks together.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Account dashboard</title>
  </head>
  <body>
    <header>
      <h1>Account dashboard</h1>
    </header>

    <main>
      <section aria-label="User profile">
        <?start name="profile">
          <p>Loading profile…</p>
        <?end>
      </section>

      <section aria-label="Recent orders">
        <?marker name="orders">
      </section>
    </main>

    <footer>
      <p>Fast static footer, renders before slow data arrives.</p>
    </footer>

    <!-- Sent 800 ms later in the same HTTP response -->
    <template for="profile">
      <h2>Alex Rivera</h2>
      <p>Plan: Enterprise</p>
    </template>

    <!-- Sent 1,500 ms later in the same HTTP response -->
    <template for="orders">
      <ul>
        <li>Order #4821, Delivered</li>
        <li>Order #4822, In transit</li>
      </ul>
    </template>
  </body>
</html>
```

### Rules and gotchas to keep in mind

* **Same-parent scoping:** For security, a `<template for="...">` can only patch markers within its parent scope. Placing templates as direct children of `<body>` or the shared container keeps scoping predictable.
* **Do not move markers mid-stream:** Markers are live `ProcessingInstruction` nodes (subclasses of `Node`), so standard DOM methods like `append()`, `insertBefore()`, or `after()` can relocate them, either indirectly by moving a parent element that contains them or directly after grabbing them via `childNodes`, `nextSibling`, or a `TreeWalker` with `NodeFilter.SHOW_PROCESSING_INSTRUCTION` (since `querySelector` only matches elements). Avoid relocating markers or their parent containers while the response is still streaming:
  * **Locked target parent:** Once a `<template for="...">` begins patching, the parser stays bound to the marker's original parent, so moving the marker mid-stream will not redirect incoming chunks.
  * **Separate sibling nodes:** `<?start name="profile">` and `<?end>` are independent sibling nodes rather than a wrapper element, so moving one without the other breaks the range.
* **Escape untrusted input:** The browser parses `<template for="...">` content as raw HTML. Always escape user-generated data on the server before writing it to the stream.
* **Single response window:** Native out-of-order streaming applies while the document's HTTP response remains open. To patch content *after* the initial page load, use the JavaScript APIs in Part 2.
* **XML, PHP, and HTML minifier compatibility:** The markers resemble XML processing instructions but use HTML syntax. They do not conflict with standard XML processing instructions (such as `<?xml-stylesheet ...?>`), which use distinct target names. However, server-side **PHP** with `short_open_tag` enabled will intercept `<?` (requiring you to disable short tags or echo the marker strings), and older HTML minifiers or sanitizers that strip bogus comments may inadvertently remove `<?start name="profile">`, `<?end>`, and `<?marker name="orders">` instructions unless configured to preserve them.

## Part 2: Insert and stream markup with the revamped DOM APIs

**Support:** `setHTML()` works in Chrome 146+, Edge 146+, and Firefox 148+ (not Safari). Positional and streaming methods (`appendHTML`, `streamHTML`, etc.) work in Chrome 157+ and Edge 157+, but are not supported in Firefox or Safari.

Legacy APIs like `innerHTML`, `outerHTML`, and `insertAdjacentHTML` are synchronous, unsanitized by default, and inconsistent in naming. The revamped dynamic markup specification introduces **24 consistent methods** across six insertion points, split by **static vs. streaming** and **safe vs. unsafe**.

### Method reference

| Insertion action | Legacy equivalent | Safe static | Safe streaming | Unsafe static | Unsafe streaming |
| ----- | ----- | ----- | ----- | ----- | ----- |
| Replace element children | `innerHTML` | `setHTML()` | `streamHTML()` | `setHTMLUnsafe()` | `streamHTMLUnsafe()` |
| Replace entire element | `outerHTML` | `replaceWithHTML()` | `streamReplaceWithHTML()` | `replaceWithHTMLUnsafe()` | `streamReplaceWithHTMLUnsafe()` |
| Insert before element | `insertAdjacentHTML("beforebegin")` | `beforeHTML()` | `streamBeforeHTML()` | `beforeHTMLUnsafe()` | `streamBeforeHTMLUnsafe()` |
| Insert as first child | `insertAdjacentHTML("afterbegin")` | `prependHTML()` | `streamPrependHTML()` | `prependHTMLUnsafe()` | `streamPrependHTMLUnsafe()` |
| Insert as last child | `insertAdjacentHTML("beforeend")` | `appendHTML()` | `streamAppendHTML()` | `appendHTMLUnsafe()` | `streamAppendHTMLUnsafe()` |
| Insert after element | `insertAdjacentHTML("afterend")` | `afterHTML()` | `streamAfterHTML()` | `afterHTMLUnsafe()` | `streamAfterHTMLUnsafe()` |

* **Safe methods** always run the built-in Sanitizer API (`sanitizer: "default"` by default) and never execute scripts.
* **Unsafe methods** skip sanitization by default and accept `{ runScripts: true }` (default `false`) when you explicitly need scripts in trusted markup to execute.

### Step 1: Insert static HTML safely in TypeScript

Use `setHTML()` or positional equivalents (`appendHTML()`, `beforeHTML()`, and so on) with an optional `Sanitizer` or `SanitizerConfig` to prevent XSS attacks without third-party libraries.

This example uses the `SanitizerConfig` type from TypeScript's DOM library, as available in TypeScript 6.0.3.

```ts
interface SetHTMLOptions {
  sanitizer?: Sanitizer | SanitizerConfig | 'default';
}

interface DynamicMarkupElement extends Element {
  setHTML(html: string, options?: SetHTMLOptions): void;
  appendHTML(html: string, options?: SetHTMLOptions): void;
}

const feed = document.querySelector<DynamicMarkupElement>('#activity-feed');

if (feed && 'appendHTML' in feed) {
  const untrustedSnippet = `
    <article>
      <h3>New comment</h3>
      <p>Deployment succeeded.</p>
      <script>alert('blocked')</script>
    </article>
  `;

  // The safe method's XSS-safe baseline removes <script>.
  feed.appendHTML(untrustedSnippet, {
    sanitizer: {
      elements: ['article', 'h3', 'p'],
    },
  });
}
```

### Step 2: Stream HTML from `fetch()` with `textStream()`

**`textStream()` support:** Chrome 151+, Edge 151+. Not supported in Firefox or Safari.

Each `stream*` method returns a `WritableStream<string>` that parses HTML incrementally as chunks arrive over the network. Pair it with `response.textStream()`, with a `TextDecoderStream` fallback for cross-browser compatibility.

```ts
interface StreamableElement extends Element {
  streamHTML(options?: SetHTMLOptions): WritableStream<string>;
}

interface StreamableResponse extends Response {
  textStream?: () => ReadableStream<string>;
}

function getTextStream(response: StreamableResponse): ReadableStream<string> {
  if (typeof response.textStream === 'function') {
    return response.textStream();
  }
  if (!response.body) {
    throw new Error('Response body is empty.');
  }
  return response.body.pipeThrough(new TextDecoderStream());
}

async function loadResultsStream(url: string): Promise<void> {
  const container = document.querySelector<StreamableElement>('#results');
  if (!container || !('streamHTML' in container)) {
    throw new Error('Streaming HTML APIs are not supported in this browser.');
  }

  const response: StreamableResponse = await fetch(url);
  if (!response.ok) {
    throw new Error(`Request failed with status ${response.status}`);
  }

  // Pipe decoded HTML chunks directly into the browser's streaming parser.
  await getTextStream(response).pipeTo(container.streamHTML());
}
```

### Step 3: Execute scripts in trusted streams

When streaming trusted first-party HTML that includes scripts, use an `*Unsafe` method with `{ runScripts: true }`:

* **Synchronous `*Unsafe` methods** run classic scripts after insertion and do not block on external script fetches.
* **Streaming `*Unsafe` methods** behave like the main document parser: classic scripts block further stream parsing until executed, while `defer` and `type="module"` scripts run when the stream closes.

```ts
interface SetHTMLUnsafeOptions {
  sanitizer?: Sanitizer | SanitizerConfig | 'default';
  runScripts?: boolean;
}

interface UnsafeStreamableElement extends Element {
  streamAppendHTMLUnsafe(options?: SetHTMLUnsafeOptions): WritableStream<string>;
}

async function appendTrustedWidget(url: string): Promise<void> {
  const slot = document.querySelector<UnsafeStreamableElement>('#widget-slot');
  if (!slot || !('streamAppendHTMLUnsafe' in slot)) {
    return;
  }

  const response: StreamableResponse = await fetch(url);
  if (!response.ok) {
    throw new Error(`Request failed with status ${response.status}`);
  }

  await getTextStream(response).pipeTo(
    slot.streamAppendHTMLUnsafe({ runScripts: true }),
  );
}
```

### Step 4: Integrate with Trusted Types

**Support:** Chrome 157+, Edge 157+. Not supported in Firefox or Safari. Check current browser support before use.

Existing Trusted Types policies transform complete HTML strings via `createHTML()`, so they cannot sanitize an incoming stream incrementally. The [Trusted Types specification](https://www.w3.org/TR/trusted-types/) defines `createParserOptions()` on `TrustedTypePolicy`. It lets a policy approve parser options, including a sanitizer and whether scripts run, and returns an opaque `TrustedHTMLParserOptions` object.

The following illustrative TypeScript declarations describe the API where it is not yet included in the DOM types. The policy enforces the default sanitizer and disables script execution instead of trusting caller-supplied options:

```ts
declare const parserOptionsBrand: unique symbol;

interface TrustedHTMLParserOptions {
  readonly [parserOptionsBrand]: true;
}

interface ExtendedTrustedTypePolicy {
  createParserOptions(
    options?: SetHTMLUnsafeOptions,
  ): TrustedHTMLParserOptions;
}

declare const trustedTypes: {
  createPolicy(
    name: string,
    rules: {
      createParserOptions?: (
        options?: SetHTMLUnsafeOptions,
      ) => SetHTMLUnsafeOptions;
    },
  ): ExtendedTrustedTypePolicy;
};

const policy = trustedTypes.createPolicy('first-party-stream', {
  createParserOptions() {
    return {
      sanitizer: 'default',
      runScripts: false,
    };
  },
});

const blessedOptions = policy.createParserOptions();
```

The returned options can be passed to a compatible unsafe streaming method. The default sanitizer removes `<template>` elements, so these options are not suitable for the template patches in Part 3. If parser options are unavailable, `createHTML()` can be used with buffered, sanitized HTML and a compatible non-streaming insertion method; it is not a streaming substitute.

## Part 3: Combine both APIs for server-driven navigation

To update an existing page after its initial response has finished, combine the named markers from Part 1 with the streaming DOM APIs from Part 2:

1. The page shell contains a `<?start name="profile">` / `<?end>` range around the current profile content.
2. Application code calls `navigatePartial()` with a URL when it wants to update the page. The function requests a partial HTML response using the example's `Accept` header. The server must recognize that header and return patches rather than a full page.
3. The response is decoded and piped into `document.body.streamAppendHTMLUnsafe()`. It parses the stream into the live document, so a `<template for="profile">` can replace the matching range without a separate `querySelector` call.

When the same URL serves cacheable full-page and partial responses based on `Accept`, include `Vary: Accept` on both responses. This tells caches to keep the representations separate instead of serving a partial response as a full page, or vice versa.

For example, the server could return this partial response:

```html
<template for="profile">
  <?start name="profile">
    <h2>Alex Rivera</h2>
    <p>Plan: Enterprise</p>
  <?end>
</template>
```

The replacement includes a new named range because applying a patch removes its original markers when the template closes. The new range lets a later response replace the profile again. If the initial response already patched the profile as in Part 1, that patch must also include new markers for this navigation example to find.

The function below uses `StreamableResponse` and `getTextStream()` from Part 2, step 2, and `UnsafeStreamableElement` from step 3. It falls back to a full-page load when the method is unavailable or the server returns an error. The URL must also serve a full page for a normal navigation. This function only updates the DOM: the application must wire it to navigation events and manage browser history, loading states, and errors as needed.

<custom-admonition type="warning" title="Security considerations">
  <p>The safe <code>streamAppendHTML()</code> method's default sanitizer removes <code>&lt;template></code> elements, so it cannot apply these patches as written. <code>streamAppendHTMLUnsafe()</code> does not sanitize by default: even with <code>runScripts: false</code>, markup can contain executable event handlers or other unsafe content. Stream only trusted templates, and escape untrusted data for its HTML context on the server. Use a narrower container than <code>&lt;body></code> when possible to limit which markers the response can patch. If your app enforces Trusted Types, a compatible parser-options policy may be required; the policy does not necessarily sanitize the content.</p>
</custom-admonition>

```ts
async function navigatePartial(partialUrl: string): Promise<void> {
  const body = document.body as unknown as UnsafeStreamableElement;
  if (!('streamAppendHTMLUnsafe' in body)) {
    window.location.assign(partialUrl);
    return;
  }

  const response: StreamableResponse = await fetch(partialUrl, {
    headers: { Accept: 'text/html; partial=true' },
  });

  if (!response.ok) {
    window.location.assign(partialUrl);
    return;
  }

  // Each streamed <template for="..."> patches its matching marker in place.
  await getTextStream(response).pipeTo(
    body.streamAppendHTMLUnsafe({ runScripts: false }),
  );
}
```

## Part 4: Use polyfills for cross-browser compatibility

Because Firefox and Safari do not yet support these APIs, the Chrome team publishes two npm polyfills so you can adopt them progressively:

```bash
npm install template-for-polyfill html-setters-polyfill
```

Import them early in your application entry point:

```ts
import 'template-for-polyfill';
import 'html-setters-polyfill';
```

Keep two polyfill limitations in mind when testing across engines:

1. **`template-for-polyfill`** cannot modify the browser's native HTML parser, so edge cases involving invalid element nesting (such as inside `<table>` or `<head>`) require testing in Firefox and Safari.
2. **`html-setters-polyfill`** does not stream incrementally; it buffers incoming chunks and applies the HTML once the stream closes.

The setters polyfill also requires native `setHTML()` for its safe streaming methods, so it cannot provide safe streaming in Safari. As a fallback for untrusted HTML, buffer the complete response, sanitize it with a maintained library such as DOMPurify, and insert the sanitized result with `innerHTML`. This fallback does not render incrementally and does not apply the template patches from Part 3. If you only need text, use `textContent` instead.

## Summary

Declarative partial updates let the server send a page shell first and fill named regions as content becomes available. Processing instructions identify those regions, and matching `<template for="...">` elements patch them during the initial response.

After the page loads, the dynamic markup APIs can stream further updates into the document. For server-driven navigation, the server returns template patches and the client streams them into the page; include new markers in a patch when the region needs to be updated again.

Choose safe insertion methods when they meet your needs. When streaming template patches with an unsafe method, use trusted markup and escape untrusted data, since disabling script execution does not sanitize the response. Check browser support and provide fallbacks, and test polyfills for the parsing and streaming differences described above.

<!--
With code blocks: 2,306 words
Without code blocks: 1,839 words

Counts use whitespace-separated Markdown source, excluding frontmatter and code fences.
-->