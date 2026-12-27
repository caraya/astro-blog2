---
title: "A practical tutorial on W3C Trusted Types and HTML sanitization"
date: 2027-02-08
tags:
  - web security
  - trusted types
  - html sanitization
admonition: true
---

Modern web applications frequently manipulate the DOM using browser code written in TypeScript. However, dangerous DOM APIs, called **injection sinks**, parse raw strings as executable code or HTML. Examples include `element.innerHTML`, `document.write()`, `script.src`, and `eval()`.

If untrusted input reaches an injection sink as a plain string without proper handling, an attacker can execute arbitrary JavaScript in the user's browser. This vulnerability is known as **DOM-based Cross-Site Scripting (DOM XSS)**.

This tutorial explains how W3C Trusted Types prevent untrusted values from reaching dangerous sinks and how to combine Trusted Types with HTML sanitization.

The examples use TypeScript and assume a build step transpiles the code before the browser receives it.

## What are W3C Trusted Types?

**Trusted Types** is a W3C web security standard designed to eliminate DOM XSS at the browser API level. (As of February 2026, Trusted Types is supported across all major browsers: Chrome, Edge, Safari, and Firefox.)

Instead of relying on developers to remember to sanitize data everywhere, Trusted Types **locks down dangerous DOM sinks** so they refuse plain strings. When Trusted Types are enforced, sinks only accept special, immutable, non-spoofable typed objects:

1. **`TrustedHTML`**: For sinks that parse HTML (e.g., `element.innerHTML`).
2. **`TrustedScript`**: For sinks that execute inline script text (e.g., `eval()`, `script.textContent`).
3. **`TrustedScriptURL`**: For sinks that load external scripts (e.g., `script.src`, `Worker()`).

<custom-admonition type="note" title="Key Concept">
  <p>Trusted Types <strong>do not sanitize data by themselves</strong>. Instead, they act as a strict gatekeeper. They guarantee that no raw string can reach a dangerous sink without first passing through a centralized, auditable function called a <strong>Trusted Types Policy</strong>.</p>
</custom-admonition>


## Step-by-step: implementing Trusted Types

### Turn on enforcement with CSP

Trusted Types are activated using two **Content Security Policy (CSP)** directives sent by your server in an HTTP response header:

```http
Content-Security-Policy: require-trusted-types-for 'script'; trusted-types my-html-policy;
```

* **`require-trusted-types-for 'script'`**: Locks down DOM XSS sinks. Passing a plain string to `innerHTML` or `script.src` now throws a `TypeError`.
* **`trusted-types my-html-policy`**: An allowlist of policy names your application is permitted to create. Any attempt to create an unlisted policy is blocked.

<custom-admonition type="tip" title="Rollout Tip">
  <p>When rolling this out to an existing site, start with `Content-Security-Policy-Report-Only` so violations are logged without breaking your application.</p>
</custom-admonition>

#### How to configure the header in your stack

Because CSP is an HTTP response header, how you set it depends on your server, runtime, or hosting platform:

**Express (Node.js with TypeScript)**

Set the header manually in middleware:

```typescript
import express, { NextFunction, Request, Response } from 'express';

const app = express();

app.use((req: Request, res: Response, next: NextFunction) => {
  res.setHeader(
    'Content-Security-Policy',
    "require-trusted-types-for 'script'; trusted-types my-html-policy;"
  );
  next();
});
```

For multiple CSP directives, use `helmet`:

```typescript
import express from 'express';
import helmet from 'helmet';

const app = express();

app.use(
  helmet.contentSecurityPolicy({
    directives: {
      'require-trusted-types-for': ["'script'"],
      'trusted-types': ['my-html-policy'],
    },
  })
);
```

**Fastify (Node.js with TypeScript)**

Set the header with an `onSend` hook:

```typescript
import Fastify from 'fastify';

const fastify = Fastify();

fastify.addHook('onSend', async (request, reply) => {
  reply.header(
    'Content-Security-Policy',
    "require-trusted-types-for 'script'; trusted-types my-html-policy;"
  );
});
```

For multiple CSP directives, use `@fastify/helmet`:

```typescript
import Fastify from 'fastify';
import helmet from '@fastify/helmet';

const fastify = Fastify();

await fastify.register(helmet, {
  contentSecurityPolicy: {
    directives: {
      'require-trusted-types-for': ["'script'"],
      'trusted-types': ['my-html-policy'],
    },
  },
});
```

**Nginx (Reverse Proxy / Static Web Server)**

Add the header inside your `server` or `location` block:

```nginx
add_header Content-Security-Policy "require-trusted-types-for 'script'; trusted-types my-html-policy;" always;
```

**Apache HTTP Server (`httpd`)**
Ensure `mod_headers` is enabled, then add the directive to your `<VirtualHost>`, `<Directory>`, or `.htaccess` file:

```apacheconf
<IfModule mod_headers.c>
  Header always set Content-Security-Policy "require-trusted-types-for 'script'; trusted-types my-html-policy;"
</IfModule>
```

**Static Hosts & Edge Platforms (Vercel, Netlify, Cloudflare Pages)**

Most static hosts let you configure response headers in a config file (e.g., `_headers` for Netlify/Cloudflare Pages or `vercel.json` for Vercel):

```text
# Example: _headers file
/*
  Content-Security-Policy: require-trusted-types-for 'script'; trusted-types my-html-policy;
```

**HTML `<meta>` Tag Fallback (No Server Access)**

If you cannot modify HTTP headers at all, you can enforce Trusted Types in your HTML `<head>`:

```html
<meta
  http-equiv="Content-Security-Policy" content="require-trusted-types-for 'script'; trusted-types my-html-policy;"
/>
```

<custom-admonition type="warning" title="Caveat">
  <p>While <code>&lt;meta&gt;</code> tags support enforcement, browsers <strong>ignore</strong> <code>Content-Security-Policy-Report-Only</code> and violation reporting (<code>report-to</code> / <code>report-uri</code>) in <code>&lt;meta&gt;</code> tags. Always prefer real HTTP headers in production.</p>
</custom-admonition>

### Create a named policy

You create a policy using `trustedTypes.createPolicy()`. A policy defines the transformation rules that convert a raw string into a trusted object. Always include feature detection so older browsers don't break.

```typescript
let myPolicy: TrustedTypePolicy | null = null;

if (window.trustedTypes && trustedTypes.createPolicy) {
  myPolicy = trustedTypes.createPolicy('my-html-policy', {
    createHTML: (input) => {
      // Transform or sanitize the input here before returning it
      return input.replace(/</g, '&lt;').replace(/>/g, '&gt;');
    }
  });
}
```

Notice that this policy **only** implements `createHTML`. If someone tries to use it to create a `TrustedScriptURL`, the browser will throw an error. Only implement the methods you actually need.

### Pass the trusted object to a sink

Once enforced, raw strings are rejected, while objects minted by your policy are accepted:

```typescript
const container = document.getElementById('output');
const userInput = '<img src=x onerror=alert("XSS")>';

// ❌ BLOCKED: Throws a TypeError when Trusted Types are enforced
// container!.innerHTML = userInput;

// ✅ ALLOWED: Returns a TrustedHTML object
if (container) {
  const safeHTML = myPolicy ? myPolicy.createHTML(userInput) : userInput;
  container.innerHTML = safeHTML;
}
```

### What about legacy code? (the `default` policy)

If you have third-party scripts that assign raw strings to `innerHTML` and you cannot modify them immediately, you can define a special policy named `'default'` (and add `default` to your `trusted-types` CSP directive). Whenever a raw string hits a sink, the browser automatically routes it through the `default` policy. Treat this as a temporary migration bridge rather than a permanent solution.

## How Trusted Types relate to sanitizers

A helpful mental model is to think of **Sanitizers as the cleaners** and **Trusted Types as the bouncer**:

* A **sanitizer** takes untrusted HTML and strips out malicious tags (`<script>`) and attributes (`onclick`, `onerror`), leaving safe formatting (`<b>`, `<p>`, `<a href="...">`).
* **Trusted Types** stand at the door of dangerous DOM sinks and ensure that *nothing* gets in unless it has been stamped by an approved policy.

Because they solve complementary problems, how you combine them depends on whether you use a third-party sanitizer like **DOMPurify** or the browser's native **HTML Sanitizer API**.

### Pattern A: Trusted Types + DOMPurify (third-party library)

Install DOMPurify and its included TypeScript definitions before using the examples:

```bash
npm install dompurify
```

Then include `DOMPurify` in a module bundled for the browser.

On its own, **DOMPurify** is great at cleaning HTML strings, but it can't stop a developer from accidentally forgetting to call `DOMPurify.sanitize()` before setting `innerHTML`.

By wrapping DOMPurify inside a Trusted Types policy, you get **both** safe HTML cleaning and browser-enforced guarantees that sanitization can never be bypassed.

#### Wrap DOMPurify in your own policy (recommended)

```typescript
import DOMPurify from 'dompurify';

const sanitizePolicy = trustedTypes.createPolicy('app-sanitizer', {
  createHTML: (dirtyHTML) => DOMPurify.sanitize(dirtyHTML)
});

const untrusted = '<b>Hello!</b> <script>alert("XSS")</script>';
const output = document.getElementById('output');
if (output) {
  output.innerHTML = sanitizePolicy.createHTML(untrusted);
}
// Result in DOM: <b>Hello!</b>
```

Your CSP header would allow this policy:

```http
Content-Security-Policy: require-trusted-types-for 'script'; trusted-types app-sanitizer;
```

#### Use DOMPurify's built-in Trusted Types support

DOMPurify natively supports returning a `TrustedHTML` object directly by passing `{ RETURN_TRUSTED_TYPE: true }`. Under the hood, DOMPurify creates a policy named `dompurify`:

```typescript
// Requires `trusted-types dompurify;` in your CSP header
const untrusted = '<b>Hello!</b> <script>alert("XSS")</script>';
const safeHTML = DOMPurify.sanitize(untrusted, { RETURN_TRUSTED_TYPE: true });
const output = document.getElementById('output');
if (output) {
  output.innerHTML = safeHTML;
}
```

### Pattern B: Trusted Types + the native HTML Sanitizer API

The **HTML Sanitizer API** is a modern browser API that provides built-in, context-aware HTML sanitization without needing an external library. Its primary method is **`Element.setHTML()`**.

#### How `setHTML()` works

```typescript
const untrusted = '<p>Hello!</p><img src="x" onerror="alert(1)">';
const container = document.getElementById('output');

// Parses, sanitizes, and inserts in a single safe step
container?.setHTML(untrusted);
// Result in DOM: <p>Hello!</p><img src="x">
```

You can also further restrict which elements are allowed using a `Sanitizer` configuration:

```typescript
const strictSanitizer = new Sanitizer({
  elements: ['p', 'b', 'i', 'em', 'strong']
});

container?.setHTML(untrusted, { sanitizer: strictSanitizer });
```

#### How does this relate to Trusted Types?

This is a crucial distinction in the W3C specifications:

1. **Safe methods (`Element.setHTML()`, `Document.parseHTML()`) do NOT require Trusted Types.**
   Because `setHTML()` is **XSS-safe by design**, it unconditionally strips all XSS-unsafe elements and attributes (even if a custom `Sanitizer` config tries to allow them). The browser does not consider it a dangerous injection sink. You can pass a plain string directly to `setHTML()` even when `require-trusted-types-for 'script'` is active!
2. **Unsafe methods (`Element.setHTMLUnsafe()`, `Document.parseHTMLUnsafe()`) DO require Trusted Types.**
   These methods allow developers to bypass the built-in XSS safety floor (for example, to insert declarative shadow DOM or custom configurations that permit unsafe attributes). Because they can introduce XSS, they **are** guarded by Trusted Types and require a `TrustedHTML` object when enforcement is enabled.

#### Progressive enhancement pattern (best of both worlds)

If you want to use the native Sanitizer API where supported and fall back cleanly to DOMPurify + Trusted Types in older browsers:

```typescript
import DOMPurify from 'dompurify';

const fallbackPolicy = window.trustedTypes?.createPolicy('dompurify-fallback', {
  createHTML: (html) => DOMPurify.sanitize(html)
});

function renderSafeHTML(element: HTMLElement, untrustedHTML: string): void {
  if (typeof element.setHTML === 'function') {
    // Native Sanitizer API: safe by default, no Trusted Types policy needed
    element.setHTML(untrustedHTML);
  } else {
    // Fallback: DOMPurify wrapped in Trusted Types
    element.innerHTML = fallbackPolicy
      ? fallbackPolicy.createHTML(untrustedHTML)
      : DOMPurify.sanitize(untrustedHTML);
  }
}
```

Use the CSP header configuration from [Turn on enforcement with CSP](#turn-on-enforcement-with-csp), and update the `trusted-types` directive to include `dompurify-fallback`.

## Quick comparison

| Approach | Sanitizes HTML? | Blocks Accidental Raw Strings at Sinks? | Requires Trusted Types Policy? |
| :--- | :---: | :---: | :---: |
| **`element.innerHTML = str`** | No | No | Yes (throws `TypeError` if enforced) |
| **`DOMPurify.sanitize(str)` alone** | Yes | No (easy to forget to call) | Yes (unless returning `TrustedHTML`) |
| **Trusted Types + DOMPurify** | Yes | **Yes** | Yes |
| **`element.setHTML(str)`** | **Yes (Built-in)** | Safe by design (not an unsafe sink) | **No** |
| **`element.setHTMLUnsafe(str)`** | Optional | **Yes** | Yes |

## Conclusion: best practices for getting started

Start with enforcement, create policies for approved transformations, and pass only Trusted Types objects to protected DOM sinks. You can then combine Trusted Types with DOMPurify or the native HTML Sanitizer API, depending on your browser support and sanitization requirements.

Follow this rollout order:

1. Prefer `element.textContent` when you only need to display text.
2. Add `Content-Security-Policy-Report-Only` to identify Trusted Types violations without blocking rendering.
3. Replace unsafe sink assignments with small, auditable policies that sanitize or validate input.
4. Enforce Trusted Types with `Content-Security-Policy` after monitoring and resolving violations.

Keep these operating rules in mind:

* **Keep policies tiny and auditable:** The main security benefit of Trusted Types is shrinking your review surface. Instead of auditing 10,000 lines of UI code, security reviewers only need to audit the few lines inside your `createPolicy()` calls.
* **Never write a "pass-through" policy:** Writing `createHTML: (s) => s` defeats the entire purpose of Trusted Types. Every policy should perform real sanitization, escaping, or strict allowlist validation.
