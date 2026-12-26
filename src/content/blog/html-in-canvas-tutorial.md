---
title: "Rendering live HTML inside a canvas with the HTML-in-Canvas API"
date: 2027-02-03
tags:
  - HTML-in-Canvas
  - web development
  - canvas
mermaid: true
admonition: true
---

Web developers have long faced a frustrating architectural divide between the DOM and `<canvas>`. The DOM provides rich text layout, internationalization, form controls, screen reader support, find-in-page, and CSS styling out of the box. A `<canvas>` element provides low-level pixel control, custom shaders, and GPU-accelerated 2D and 3D graphics, but it lacks these built-in browser capabilities. Traditional workarounds, such as drawing text with `fillText()`, synchronizing floating HTML overlays on every frame, or snapshotting the DOM with libraries like `html2canvas`, force compromises on accessibility, visual layering, or interactivity.

The HTML-in-Canvas API, enabled by default in Chrome 157, bridges this gap. It lets you render live, styled, accessible DOM subtrees directly into 2D, WebGL, and WebGPU canvas contexts while preserving pointer hit-testing, keyboard focus, text selection, and the accessibility tree.

This tutorial walks through the core concepts of HTML-in-Canvas, shows how to implement it in TypeScript across 2D, WebGL, and WebGPU contexts, and covers the current browser support landscape for Chromium, Safari, and Firefox.

## Core concepts

Regardless of whether you target a 2D, WebGL, or WebGPU context, HTML-in-Canvas relies on four foundational mechanisms: declarative opt-in attributes, the `paint` event lifecycle, geometry synchronization, and pixel-grid alignment.

### Preparing the canvas and drawable subtrees

By default, browsers treat HTML placed inside a `<canvas>` tag as hidden fallback content and do not lay it out for rendering. To opt into HTML-in-Canvas, you need two HTML attributes:

* **`content="drawable"` on `<canvas>`:** Instructs the browser to lay out descendant DOM nodes so they can be rasterized into the canvas.
* **`drawable` on target child elements:** Marks an element as an independent paint root eligible for canvas rendering.

Each `drawable` element defines its own **drawable subtree**, which includes that element and all of its descendants, stopping at any nested descendant that also carries the `drawable` attribute.

```html
<canvas id="scene" content="drawable" width="800" height="450">
  <div id="parent-card" drawable>
    <h2>Parent card heading</h2>
    <p>Card body text content.</p>
    <button id="nested-action" type="button" drawable>
      Clickable button
    </button>
  </div>
</canvas>
```

Because `#nested-action` has its own `drawable` attribute, it is excluded from `#parent-card` when you draw the card:

| Element | Paint boundary | Rendering behavior |
| --- | --- | --- |
| `#parent-card` | Background panel, heading, and paragraph | Drawn when calling `drawElementImage(parentCard, ...)` |
| `#nested-action` | Button surface and text | Excluded from `#parent-card`; drawn with its own `drawElementImage(nestedAction, ...)` call |

Nesting `drawable` elements preserves semantic DOM relationships (such as a button inside a card or a form) while letting your rendering code position, layer, or animate each piece independently.

<custom-admonition type="note" title="Note">
  <p>Failing to add <code>drawable</code> to an element passed to a canvas drawing method throws an <code>InvalidStateError</code> inside the <code>paint</code> handler, which often results in a blank canvas.</p>
</custom-admonition>

### The paint event and frame lifecycle

HTML-in-Canvas introduces the `paint` event, dispatched on the `<canvas>` element whenever layout, text, focus state, or CSS styles change on any drawable descendant. The event object is an instance of `CanvasPaintEvent`, which exposes a `changedElements` array containing only the drawable descendants that visually changed since the previous paint.

```mermaid
flowchart TB
  A[DOM or CSS change / requestPaint] --> B[requestAnimationFrame callbacks]
  B --> C[Layout and style recalculation]
  C --> D[paint event fires on canvas]
  D --> E[Draw HTML to 2D, WebGL, or WebGPU]
  E --> F[Synchronize element geometry]
  F --> G[Browser hit-testing and accessibility tree updated]
```

Keep three lifecycle rules in mind when working with `paint`:

1. **Current frame versus next frame:** Canvas drawing calls inside a `paint` listener appear in the current rendering update. However, modifying DOM styles or attributes inside `paint` schedules a new layout cycle that appears on the *next* frame (and triggers another `paint` event). To apply DOM updates that take effect in the current frame, run them inside `requestAnimationFrame()`, which executes before `paint`.
2. **Continuous animation with `requestPaint()`:** The browser only fires `paint` automatically when drawable DOM content changes. If you are animating element positions, rotating a 3D mesh, or running shaders while the DOM itself is static, call `canvas.requestPaint()` to schedule a single `paint` event on the next frame.
3. **Nested canvases fire in reverse tree order:** When one `<canvas>` is nested inside another, the browser dispatches `paint` on descendant canvases before ancestor canvases. This guarantees that child buffers are up to date before the parent canvas composites them.

### Geometry synchronization and hit testing

Because your drawing code decides where a DOM element appears on the canvas, the browser cannot infer its on-screen position from CSS alone. The browser requires accurate geometry to route pointer events (hit testing), return correct coordinates from `getBoundingClientRect()`, and report bounds to assistive technologies like screen magnifiers.

* **In 2D contexts**, `drawElementImage()` updates element geometry automatically by default using the coordinates you pass and the context's current transform matrix.
* **In WebGL and WebGPU contexts**, the browser only sees an element copied into a GPU texture; your shaders decide where those pixels land. You must construct a `DOMMatrix` and call `canvas.updateElementGeometry()` manually.

By default, updating an element's geometry moves it to the top of the interaction stack (last drawn wins hit-testing). If you update a background layer after a foreground control, pass `preserveHitTestOrder: true` so the background does not steal clicks:

```ts
canvas.updateElementGeometry(backgroundElement, {
  canvasTransform: customTransform,
  preserveHitTestOrder: true,
});
```

If you stop drawing an element without removing it from the DOM, call `canvas.clearElementGeometry(element)` to clear its transform, remove it from canvas hit-testing, and mark it as offscreen in the accessibility tree.

### Sizing, pixel grids, and crisp text

Drawing HTML into a canvas involves three coordinate systems: **CSS pixels** (used for DOM layout), **canvas grid pixels** (set by `canvas.width` and `canvas.height`), and **physical device pixels** (scaled by `devicePixelRatio`).

If the canvas bitmap grid does not align 1:1 with the physical device pixel grid, the browser resamples the content twice (CSS pixels to canvas grid, then canvas grid to physical pixels), which causes blurry text and soft borders. Use a `ResizeObserver` observing `device-pixel-content-box` to match the canvas backing store to physical pixels, and track the CSS-to-canvas scale factors (`scaleX` and `scaleY`) for geometry transforms:

Set the canvas's displayed size in CSS independently from its bitmap dimensions. Otherwise, changing `canvas.width` and `canvas.height` can change the displayed size and cause the resize observer to keep resizing the canvas:

```css
canvas {
  width: min(100%, 800px);
  aspect-ratio: 16 / 9;
}
```

```ts
interface CanvasScale {
  scaleX: number;
  scaleY: number;
}

const canvasScale: CanvasScale = {
  scaleX: window.devicePixelRatio,
  scaleY: window.devicePixelRatio,
};

function observeCanvasSize(canvas: HTMLCanvasElement): ResizeObserver {
  const observer = new ResizeObserver((entries) => {
    for (const entry of entries) {
      let width: number;
      let height: number;

      if (entry.devicePixelContentBoxSize) {
        width = entry.devicePixelContentBoxSize[0].inlineSize;
        height = entry.devicePixelContentBoxSize[0].blockSize;
      } else {
        const dpr = window.devicePixelRatio;
        width = Math.round(entry.contentRect.width * dpr);
        height = Math.round(entry.contentRect.height * dpr);
      }

      canvas.width = width;
      canvas.height = height;

      if (canvas.clientWidth > 0 && canvas.clientHeight > 0) {
        canvasScale.scaleX = width / canvas.clientWidth;
        canvasScale.scaleY = height / canvas.clientHeight;
      }

      canvas.requestPaint();
    }
  });

  try {
    observer.observe(canvas, { box: "device-pixel-content-box" });
  } catch {
    observer.observe(canvas, { box: "content-box" });
  }

  return observer;
}
```

## TypeScript declarations

The declarations below add the HTML-in-Canvas APIs that TypeScript's DOM library might not yet include. Because the WICG IDL is a living proposal, confirm each signature against your target browser's implementation documentation or by testing it in that browser before adding it to your declarations. The declarations use standard WebGPU types, such as `GPUTexture` and `GPUExtent3D`, which are included in modern TypeScript DOM libraries. If your TypeScript version does not provide WebGPU types, add a compatible WebGPU declaration package instead of defining those types yourself.

```ts
interface CanvasPaintEvent extends Event {
  readonly changedElements: ReadonlyArray<Element>;
}

interface ElementGeometryOptions {
  canvasTransform?: DOMMatrixInit;
  preserveHitTestOrder?: boolean;
}

interface DrawElementImageOptions {
  preserveElementGeometry?: boolean;
}

interface ElementImage {
  readonly width: number;
  readonly height: number;
  close(): void;
}

type DrawElementImageToTextureSource = {
  source: Element | ElementImage;
} & (
  | {
      sourceX?: never;
      sourceY?: never;
      sourceWidth?: never;
      sourceHeight?: never;
    }
  | {
      sourceX: number;
      sourceY: number;
      sourceWidth: number;
      sourceHeight: number;
    }
);

interface DrawElementImageToTextureDestination {
  texture: GPUTexture;
  size?: GPUExtent3D;
  origin?: GPUOrigin3D;
  mipLevel?: GPUIntegerCoordinate;
  aspect?: GPUTextureAspect;
  colorSpace?: PredefinedColorSpace;
  premultipliedAlpha?: boolean;
}

interface HTMLCanvasElement {
  content: string;
  onpaint: ((this: GlobalEventHandlers, ev: CanvasPaintEvent) => unknown) | null;
  requestPaint(): void;
  captureElementImage(element: Element): ElementImage;
  getElementImageDefaultSize(element: Element): { width: number; height: number };
  updateElementGeometry(element: Element, options?: ElementGeometryOptions): void;
  clearElementGeometry(element: Element): void;
}

interface CanvasRenderingContext2D {
  drawElementImage(
    element: Element | ElementImage,
    dx: number,
    dy: number,
    options?: DrawElementImageOptions
  ): void;
  drawElementImage(
    element: Element | ElementImage,
    dx: number,
    dy: number,
    dWidth: number,
    dHeight: number,
    options?: DrawElementImageOptions
  ): void;
  drawElementImage(
    element: Element | ElementImage,
    sx: number,
    sy: number,
    sWidth: number,
    sHeight: number,
    dx: number,
    dy: number,
    options?: DrawElementImageOptions
  ): void;
  drawElementImage(
    element: Element | ElementImage,
    sx: number,
    sy: number,
    sWidth: number,
    sHeight: number,
    dx: number,
    dy: number,
    dWidth: number,
    dHeight: number,
    options?: DrawElementImageOptions
  ): void;
}

interface WebGLCopyElementImageConfig {
  sx?: number;
  sy?: number;
  swidth?: number;
  sheight?: number;
  width?: number;
  height?: number;
}

interface WebGL2RenderingContext {
  texElementSubImage2D(
    target: GLenum,
    level: GLint,
    xoffset: GLint,
    yoffset: GLint,
    element: Element | ElementImage,
    config?: WebGLCopyElementImageConfig
  ): void;
}

interface GPUQueue {
  drawElementImageToTexture(
    source: DrawElementImageToTextureSource,
    destination: DrawElementImageToTextureDestination
  ): void;
}
```

## Rendering HTML in a 2D canvas

In a 2D context, you render drawable elements using `ctx.drawElementImage()`. The method mirrors `drawImage()` and supports four overload forms, each accepting an optional trailing options object:

| Overload form | Parameters | Layout effect |
| --- | --- | --- |
| Default size | `(element, dx, dy, options?)` | Draws the full element at its default size with the top-left corner at `(dx, dy)`. |
| Custom destination box | `(element, dx, dy, dWidth, dHeight, options?)` | Scales the full element into a `dWidth` by `dHeight` rectangle on the canvas. |
| Cropped, default size | `(element, sx, sy, sWidth, sHeight, dx, dy, options?)` | Crops a source region starting at `(sx, sy)` and draws it at default scale at `(dx, dy)`. |
| Source slice to destination | `(element, sx, sy, sWidth, sHeight, dx, dy, dWidth, dHeight, options?)` | Crops the source slice and scales it into the destination rectangle. |

The following TypeScript example draws a card and a nested button into a 2D canvas whenever the `paint` event fires:

```ts
const canvas = document.getElementById("scene") as HTMLCanvasElement | null;
const parentCard = document.getElementById("parent-card");
const nestedAction = document.getElementById("nested-action");

if (!canvas || !parentCard || !nestedAction) {
  throw new Error("Required canvas or drawable elements are missing.");
}

const ctx = canvas.getContext("2d");
if (!ctx) {
  throw new Error("Unable to initialize 2D context.");
}

canvas.addEventListener("paint", (event) => {
  const paintEvent = event as CanvasPaintEvent;
  for (const changed of paintEvent.changedElements) {
    console.debug(`Repainting changed element: #${changed.id}`);
  }

  ctx.reset();
  ctx.drawElementImage(parentCard, 20, 20);
  ctx.drawElementImage(nestedAction, 40, 120);
});

observeCanvasSize(canvas);
```

### Opting out of automatic geometry synchronization

For advanced 2D effects (such as drawing a reflection or trailing ghost copies of a button), you may not want every `drawElementImage()` call to move the interactive hit-test target. In the `paint` handler, pass `{ preserveElementGeometry: true }` to keep the existing hit-test bounds, then apply a custom transform explicitly with `updateElementGeometry()`. Use the same horizontal scale for the drawing and its geometry:

```ts
const drawX = 200;
const drawY = 160;
const scale = 1.5;

ctx.save();
ctx.translate(drawX, drawY);
ctx.scale(scale, 1);
ctx.drawElementImage(nestedAction, 0, 0, {
  preserveElementGeometry: true,
});
ctx.restore();

const customTransform = new DOMMatrix();
customTransform.a = scale;
customTransform.e = drawX / canvasScale.scaleX;
customTransform.f = drawY / canvasScale.scaleY;

canvas.updateElementGeometry(nestedAction, {
  canvasTransform: customTransform,
});
```

## Rendering HTML in a WebGL canvas

In WebGL, HTML elements become dynamic 2D textures that you can map onto 3D meshes or process with fragment shaders. Unlike 2D canvas, WebGL requires explicit GPU texture allocation and manual geometry synchronization.

1. **Pre-allocate GPU texture storage** using `gl.texImage2D()` with `null` as the source data. Query `canvas.getElementImageDefaultSize(element)` to match the element's natural rasterized size in canvas grid pixels.
2. **Upload the DOM snapshot** inside the `paint` listener with `gl.texElementSubImage2D()`.
3. **Synchronize geometry** with `canvas.updateElementGeometry()` so clicks and focus rings track the element's projected position on screen.

The [complete WebGL and WebGPU examples](https://github.com/caraya/html-in-canvas) draw a live HTML panel across the canvas using a textured triangle. To run them, use a browser that supports HTML-in-Canvas, clone the examples repository, then install its dependencies and start its local server:

```sh
git clone https://github.com/caraya/html-in-canvas.git
cd html-in-canvas
npm install
npm run dev
```

Open the local URL printed by Vite and select the panel's button. The count changes in the DOM and the next `paint` event uploads its updated pixels. The example sizes the canvas independently of its backing store and updates the panel's geometry to match the canvas.

## Rendering HTML in a WebGPU canvas

WebGPU follows the same three-step pattern as WebGL (pre-allocate VRAM, upload DOM pixels on `paint`, and synchronize geometry), but uses `device.createTexture()` and `device.queue.drawElementImageToTexture()`.

The `drawElementImageToTexture()` method accepts two dictionaries: `source` and `destination`.

### Source dictionary options

| Property | Type | Description |
| --- | --- | --- |
| `source` (required) | `Element` or `ElementImage` | A drawable DOM element to rasterize, or a captured `ElementImage` snapshot. |
| `sourceX`, `sourceY`, `sourceWidth`, `sourceHeight` (optional, all four or none) | `number` | Sub-rectangle crop coordinates in CSS pixels. |

Capture a snapshot from an element in the canvas, then close it after its last use to release its resources:

```ts
const snapshot = canvas.captureElementImage(element);
// Use snapshot with drawElementImage() or drawElementImageToTexture().
snapshot.close();
```

### Destination dictionary options

| Property | Type | Description |
| --- | --- | --- |
| `texture` (required) | `GPUTexture` | Pre-allocated destination WebGPU texture. |
| `size` (optional) | `GPUExtent3D` | Width and height in physical texture pixels for scaling. |
| `origin` (optional) | `GPUOrigin3D` | 3D offset `[x, y, z]` within the destination texture (defaults to `[0, 0, 0]`). |
| `mipLevel` (optional) | `GPUIntegerCoordinate` | Destination mipmap level (defaults to `0`). |
| `aspect` (optional) | `GPUTextureAspect` | Texture aspect: `"all"`, `"stencil-only"`, or `"depth-only"` (defaults to `"all"`). |
| `colorSpace` (optional) | `PredefinedColorSpace` | Target color space such as `"srgb"` or `"display-p3"` (defaults to `"srgb"`). |
| `premultipliedAlpha` (optional) | `boolean` | Whether to premultiply alpha during upload (defaults to `false`). |

The [WebGPU example](https://github.com/caraya/html-in-canvas/blob/main/webgpu.ts) uses the same full-canvas layout as the WebGL example. Its render pipeline samples the HTML texture, and its `paint` handler recreates that texture when the drawable element's size changes. Open the WebGPU page from the WebGL example and select its button to see the DOM update rendered in the canvas.

The examples share the sizing and geometry helpers in [`shared.ts`](https://github.com/caraya/html-in-canvas/blob/main/shared.ts). Their declaration file supplements TypeScript's WebGPU types where needed.

## Library and framework support

Manually computing 3D projection matrices for `updateElementGeometry()` adds boilerplate in complex scenes. Several graphics libraries have started adding built-in abstractions for HTML-in-Canvas:

* **Three.js:** Experimental support via `THREE.HTMLTexture(uiElement)` for binding live DOM nodes directly to material maps.
* **Babylon.js:** Supports HTML textures through `BABYLON.HtmlTexture`.
* **PlayCanvas:** Integrates HTML-in-Canvas via `htmlTexture.setSource(htmlElement)` inside the canvas `paint` listener.
* **PixiJS:** Shipped support in v8.19.0 through `HTMLSource` from `pixi.js/html-source`.
* **CanvasUI:** An open-source library of UI components built specifically on HTML-in-Canvas.

Check each library's current release notes before adopting these APIs in production, as texture wrappers and matrix synchronization hooks are still maturing.

## Feature detection and fallback strategies

Because HTML-in-Canvas is currently Chromium-only, feature detection and a clean fallback path are mandatory. Always check for the API capability rather than sniffing the user agent string:

```ts
export function supportsHtmlInCanvas(): boolean {
  if (typeof document === "undefined") {
    return false;
  }

  const testCanvas = document.createElement("canvas");
  testCanvas.setAttribute("content", "drawable");
  return testCanvas.content === "drawable";
}
```

<custom-admonition type="note" title="Note on earlier Chromium flags">
  <p>Chromium 147 through 156 used the <code>layoutsubtree</code> attribute behind <code>chrome://flags/#canvas-draw-element</code> before Chrome 157 standardized on <code>content="drawable"</code> and the per-element <code>drawable</code> attribute. Checking <code>testCanvas.content === "drawable"</code> guarantees you are targeting the final stable attribute surface.</p>
</custom-admonition>

In browsers that do not support HTML-in-Canvas, HTML inside `<canvas>` remains hidden fallback content. It is present in the accessibility tree but is never painted on screen. Your fallback branch should handle this explicitly:

* **For a canvas used only to display the UI:** Replace it with the fallback element (for example, `canvas.replaceWith(uiPanel)`) so the HTML interface appears in the same place without leaving a blank canvas. This is the approach used by the linked examples. If the canvas also displays meaningful graphics, keep it and provide the fallback UI as an HTML overlay or use the existing canvas fallback instead.
* **For existing WebGL or WebGPU scenes:** Keep your existing `fillText()` labels or CSS-positioned HTML overlay code in the `else` branch, and treat HTML-in-Canvas as a progressive enhancement for supported browsers.

## Browser support

HTML-in-Canvas is not yet cross-browser. As of late 2026, only Chromium-based browsers ship native support.

| Browser / Engine | Status | Details |
| --- | --- | --- |
| **Chrome / Edge (Blink)** | Supported (157+) | Enabled by default starting in Chrome 157 and Edge 157. Chromium 147 to 156 and Brave Stable builds require enabling `#canvas-draw-element`. |
| **Safari (WebKit)** | Not supported | No shipped release or flag yet. WebKit's standards position is positive, and early IDL implementation work has started. |
| **Firefox (Gecko)** | Not supported | No implementation and no flag. Mozilla's standards position remains open and undecided, with engineering concerns raised in review. |

### Safari and WebKit status

Safari does not currently support HTML-in-Canvas, and Apple has not announced a release version. However, WebKit's stance on the specification is encouraging. On Chrome Platform Status, WebKit's view is listed as **Positive** (`WebKit/standards-positions#630`), and a WebKit engineer indicated support for the proposal in August 2026, pending objections. Early implementation groundwork has also appeared in the WebKit repository, including a pull request for HTML-in-Canvas IDL changes (`WebKit/WebKit#70542`). Even with positive momentum, plan for Safari on macOS and iOS to require a fallback in the near term.

### Firefox and Gecko status

Firefox has no implementation, no experimental flag, and no announced timeline for HTML-in-Canvas. Mozilla's formal review (`mozilla/standards-positions#1076`, opened in September 2024) remains open and marked as needing a proposed position.

In that standards thread, Mozilla graphics engineers have raised substantive technical objections to the design:

* **Rendering engine lock-in and web compatibility:** Exposing rasterized DOM pixels turns platform-specific details (such as font fallback, text shaping, line breaking, scrollbars, and form controls) into a de facto API surface, increasing pressure on non-Chromium engines to emulate Chromium's rendering quirks.
* **Security and side-channel hardening:** Even when restricted to same-origin content and "read-back allowed rendering" (which strips cross-origin data and sensitive CSS states like `:visited`), graphics engineers remain cautious about blurring UI boundaries and exposing pixel-level inspection of user-entered or visually redacted content.

### Bridging non-Chromium browsers

If you are building a canvas-heavy app and want to experiment across engines today, community polyfills such as [`html-in-canvas-polyfill`](https://github.com/GiuseppeScottoLavina/html-in-canvas-polyfill) emulate the `drawElementImage()`, `texElementSubImage2D()`, and `drawElementImageToTexture()` APIs in desktop Firefox and Safari. For production applications, however, testing your fallback path in Safari and Firefox first remains the safest strategy. Use HTML-in-Canvas to upgrade canvas scenes you already need, rather than moving standard document or dashboard UIs into a `<canvas>`.

## Conclusion

HTML-in-Canvas combines the browser's DOM layout and accessibility capabilities with 2D, WebGL, and WebGPU rendering. Start with the drawable opt-in attributes, respond to the `paint` event, and synchronize element geometry so pointer and assistive-technology interactions match the rendered pixels. The same `paint` lifecycle applies across rendering contexts; 2D canvas uses `drawElementImage()`, while WebGL and WebGPU require texture allocation and explicit uploads.

Libraries and frameworks are beginning to integrate these APIs, but native HTML-in-Canvas remains Chromium-only. For a production application, keep the HTML interface or existing canvas rendering as the fallback, detect support explicitly, and use HTML-in-Canvas as a progressive enhancement. This approach lets you adopt the API for qualifying canvas scenes without sacrificing the experience for Safari and Firefox users.

## References

* Espinheira, G. (2026, November 16). *HTML-in-Canvas is for canvas you already have*. https://www.gabs.app/blog/html-in-canvas-chrome-157
* Markoborodova, N. (2026, October 23). *HTML-in-Canvas overview*. Chrome for Developers. https://developer.chrome.com/docs/web-platform/html-in-canvas
* Markoborodova, N. (2026, October 23). *HTML-in-Canvas: Technical concepts*. Chrome for Developers. https://developer.chrome.com/docs/web-platform/html-in-canvas/concepts
* Markoborodova, N. (2026, October 23). *Render HTML into 2D canvas*. Chrome for Developers. https://developer.chrome.com/docs/web-platform/html-in-canvas/2d
* Markoborodova, N. (2026, October 23). *HTML in WebGL canvas*. Chrome for Developers. https://developer.chrome.com/docs/web-platform/html-in-canvas/webgl
* Markoborodova, N. (2026, October 23). *HTML in WebGPU canvas*. Chrome for Developers. https://developer.chrome.com/docs/web-platform/html-in-canvas/webgpu
* Markoborodova, N. (2026, October 26). *HTML-in-Canvas in Chrome 157: Interactive DOM inside 2D, WebGL, and WebGPU*. Chrome for Developers. https://developer.chrome.com/blog/html-in-canvas
* Mozilla Standards Positions. (2024). *HTML-in-Canvas (Issue #1076)*. GitHub. https://github.com/mozilla/standards-positions/issues/1076
* WebKit Standards Positions. (2026). *[HTML] html-in-canvas (Issue #630)*. GitHub. https://github.com/WebKit/standards-positions/issues/630
