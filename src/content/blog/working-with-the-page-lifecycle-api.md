---
title: "Working with the Page Lifecycle API"
date: 2027-02-05
tags:
  - web development
  - page lifecycle
mermaid: true
status: needs-review
draft: true
---

A browser can suspend, freeze, or discard a background page without direct user interaction. Applications that open network connections, run timers, or maintain unsaved state need to respond to these transitions to preserve work and manage resources reliably.

In this post, you will learn how to track lifecycle state transitions in TypeScript, release and restore resources cleanly, avoid legacy lifecycle pitfalls, test frozen and discarded states locally, and apply a progressive enhancement strategy that works reliably across all browsers.

## Problem statement

Browsers need to reclaim resources from background tabs, but existing events do not provide a consistent cross-browser way to detect every relevant transition. A page may be frozen or discarded without giving application code a reliable chance to save state or release resources.

The Page Lifecycle API fills part of this gap by giving developers predictable hooks to respond when the browser pauses, resumes, or evicts a tab. Core lifecycle events such as `visibilitychange`, `pagehide`, and `pageshow` work across major browsers, but the additions `freeze`, `resume`, and `document.wasDiscarded` are currently Chromium-only. Your implementation therefore needs a cross-browser baseline plus optional Chromium-specific enhancements.

## Page lifecycle states

The base page lifecycle model applies across browsers: pages move among active, passive, hidden, and navigation-related states, tracked through widely supported events such as `focus`, `blur`, `visibilitychange`, `pagehide`, and `pageshow`. Chromium extends this model with the `freeze` and `resume` events and the `document.wasDiscarded` property, exposing additional freeze and discard transitions.

A page can occupy only one lifecycle state at a time. Transitions between most states fire observable DOM events, though some system-initiated transitions (such as discarding a tab under severe memory pressure) occur without running any JavaScript.

```mermaid
stateDiagram-v2
  [*] --> Active: page load (focused)
  [*] --> Passive: page load (unfocused)
  [*] --> Hidden: background tab load

  Active --> Passive: blur
  Passive --> Active: focus

  Passive --> Hidden: visibilitychange
  Hidden --> Passive: visibilitychange

  Hidden --> Frozen: freeze
  Frozen --> Hidden: resume
  Frozen --> Active: resume + pageshow
  Frozen --> Passive: resume + pageshow

  Hidden --> Terminated: pagehide (persisted = false)
  Hidden --> Frozen: pagehide (persisted = true) + freeze

  Hidden --> Discarded: no event
  Frozen --> Discarded: no event

  Terminated --> [*]
  Discarded --> [*]
```

The following table summarizes each state, how a page enters it, and where it can transition next:

| State | Description | Possible previous states | Possible next states |
| ----- | ----- | ----- | ----- |
| **Active** | The page is visible and has input focus. | Passive (`focus`), Frozen (`resume`, then `pageshow`) | Passive (`blur`) |
| **Passive** | The page is visible but does not have input focus. | Active (`blur`), Hidden (`visibilitychange`), Frozen (`resume`, then `pageshow`) | Active (`focus`), Hidden (`visibilitychange`) |
| **Hidden** | The page is not visible, and the browser has not frozen, discarded, or terminated it. | Passive (`visibilitychange`), Frozen (`resume`, then `pageshow`) | Passive (`visibilitychange`), Frozen (`freeze`), Discarded (no event), Terminated (`pagehide`, `persisted = false`) |
| **Frozen** | The browser suspends freezable task queues (such as timers and `fetch` callbacks) to save CPU and battery or to store the page in the bfcache. | Hidden (`freeze`) | Active (`resume`, then `pageshow`), Passive (`resume`, then `pageshow`), Hidden (`resume`), Discarded (no event) |
| **Terminated** | The browser has started unloading the page and clearing it from memory. No new tasks can start. | Hidden (`pagehide`) | None |
| **Discarded** | The browser unloaded the tab to reclaim memory, though the tab title and favicon remain visible in the browser UI. No JavaScript runs during a discard. | Hidden (no event), Frozen (no event) | None |

## Lifecycle events and TypeScript declarations

The Page Lifecycle API combines existing DOM events (`focus`, `blur`, `visibilitychange`, `pageshow`, and `pagehide`) with three additions on `document`:

* **`freeze`**: Fires on `document` when the browser freezes a hidden page. Already-running tasks, including the `freeze` callback itself, can finish within a strict time limit, after which task queues pause.

* **`resume`**: Fires on `document` when the browser unfreezes a page. If the user returns to the page via back/forward navigation, `pageshow` follows `resume`.

* **`document.wasDiscarded`**: A read-only boolean checked at page load time. Because a discarded tab reloads from scratch when the user selects it again, this property tells you whether the browser previously evicted the tab from memory.

Standard TypeScript DOM libraries (`lib.dom.d.ts`) do not always include these Chromium-specific properties and events. Add a declaration file (for example, `src/types/page-lifecycle.d.ts`) to type them safely:

```ts
export {};

declare global {
  interface Document {
    readonly wasDiscarded?: boolean;
    onfreeze: ((this: Document, ev: Event) => unknown) | null;
    onresume: ((this: Document, ev: Event) => unknown) | null;
  }

  interface DocumentEventMap {
    freeze: Event;
    resume: Event;
  }
}
```

## Observing state transitions in TypeScript

Listening to individual events in isolation can lead to subtle bugs because browsers differ in event ordering, and `focus` or `blur` events fire even when focus moves between elements inside the same page. A dedicated state tracker normalizes these events into clean transitions.

Registering listeners with `{ capture: true }` lets your lifecycle tracker run during capture, before bubbling-phase listeners.

```ts
export type LifecycleState =
  | 'active'
  | 'passive'
  | 'hidden'
  | 'frozen'
  | 'terminated';

export interface LifecycleChange {
  previousState: LifecycleState;
  nextState: LifecycleState;
  originalEvent: Event;
}

export type LifecycleListener = (change: LifecycleChange) => void;

export function getCurrentLifecycleState(): LifecycleState {
  if (document.visibilityState === 'hidden') {
    return 'hidden';
  }
  if (document.hasFocus()) {
    return 'active';
  }
  return 'passive';
}

export function observePageLifecycle(listener: LifecycleListener): () => void {
  let state: LifecycleState = getCurrentLifecycleState();

  const logStateChange = (
    nextState: LifecycleState,
    originalEvent: Event
  ): void => {
    if (nextState === state) {
      return;
    }
    const previousState = state;
    state = nextState;
    listener({ previousState, nextState, originalEvent });
  };

  const handleStateEvent = (event: Event): void => {
    logStateChange(getCurrentLifecycleState(), event);
  };

  const handleFreeze = (event: Event): void => {
    logStateChange('frozen', event);
  };

  const handlePageHide = (event: PageTransitionEvent): void => {
    logStateChange(event.persisted ? 'frozen' : 'terminated', event);
  };

  const windowEvents = ['pageshow', 'focus', 'blur'] as const;
  const documentEvents = ['visibilitychange', 'resume'] as const;

  for (const eventName of windowEvents) {
    window.addEventListener(eventName, handleStateEvent, { capture: true });
  }

  for (const eventName of documentEvents) {
    document.addEventListener(eventName, handleStateEvent, { capture: true });
  }

  document.addEventListener('freeze', handleFreeze, { capture: true });
  window.addEventListener('pagehide', handlePageHide, { capture: true });

  return () => {
    for (const eventName of windowEvents) {
      window.removeEventListener(eventName, handleStateEvent, { capture: true });
    }
    for (const eventName of documentEvents) {
      document.removeEventListener(eventName, handleStateEvent, { capture: true });
    }
    document.removeEventListener('freeze', handleFreeze, { capture: true });
    window.removeEventListener('pagehide', handlePageHide, { capture: true });
  };
}
```

### Handling state restoration after a discard

Because a discarded page executes no code before eviction, you must persist critical user state whenever the page becomes `hidden` and restore it during startup if `document.wasDiscarded` is `true`:

```ts
interface DraftState {
  content: string;
  updatedAt: number;
}

function isDraftState(value: unknown): value is DraftState {
  return (
    typeof value === 'object' &&
    value !== null &&
    'content' in value &&
    typeof value.content === 'string' &&
    'updatedAt' in value &&
    typeof value.updatedAt === 'number'
  );
}

const DRAFT_KEY = 'editor-draft';

export function restoreIfDiscarded(
  applyDraft: (draft: DraftState) => void
): void {
  if (!document.wasDiscarded) {
    return;
  }

  const raw = sessionStorage.getItem(DRAFT_KEY);
  if (!raw) {
    return;
  }

  let parsed: unknown;
  try {
    parsed = JSON.parse(raw);
  } catch (error) {
    console.error('Unable to parse the saved draft.', error);
    return;
  }

  if (!isDraftState(parsed)) {
    console.error('The saved draft has an invalid format.');
    return;
  }

  applyDraft(parsed);
}
```

## Developer recommendations for each state

Each lifecycle state carries different expectations for resource usage and persistence:

* **Active**: Prioritize responsiveness. Keep the main thread clear for user input and move heavy computation off the main thread (for example, to a Web Worker).
* **Passive**: The user can still see the page, so keep UI updates and animations smooth, though input latency is less critical than in the active state.
* **Hidden**: Treat `hidden` as the last reliable opportunity to save application state and send analytics beacons (using `navigator.sendBeacon()` or `fetch()` with `keepalive: true`). Pause visual animations and non-essential UI updates.
* **Frozen**: Release shared resources that can block other tabs or prevent the browser from completing the freeze cleanly:

  * Persist any remaining view state before freezing when possible. If saving in a `freeze` handler, use synchronous `sessionStorage` or commit an active IndexedDB transaction with `IDBTransaction.commit()` before closing the connection. Do not rely on ordinary asynchronous writes to finish.
  * Close open `IndexedDB` connections.

  * Close open `BroadcastChannel` connections.
  * Close active WebRTC connections.
  * Stop network polling and close open `WebSocket` connections.
  * Release held Web Locks.

* **Terminated**: Avoid relying on this state for critical work. Any unsaved state should already be persisted when the page transitioned to `hidden`.
* **Discarded**: Check `document.wasDiscarded` on page load and seamlessly restore the user's previous view state without showing error dialogs.

Here is a practical TypeScript pattern combining `observePageLifecycle` with resource cleanup and reconnection:

```ts
import { observePageLifecycle, type LifecycleChange } from './lifecycle.js';

let socket: WebSocket | null = null;
let channel: BroadcastChannel | null = null;

function connectResources(): void {
  if (!socket || socket.readyState === WebSocket.CLOSED) {
    socket = new WebSocket('wss://example.com/live');
  }
  if (!channel) {
    channel = new BroadcastChannel('app-sync');
  }
}

function releaseResources(): void {
  if (socket) {
    socket.close(1000, 'Page frozen');
    socket = null;
  }
  if (channel) {
    channel.close();
    channel = null;
  }
}

function flushAnalyticsAndDraft(draft: string): void {
  sessionStorage.setItem(
    'editor-draft',
    JSON.stringify({ content: draft, updatedAt: Date.now() })
  );
  navigator.sendBeacon('/api/telemetry', JSON.stringify({ event: 'hidden' }));
}

export function initAppLifecycle(getDraft: () => string): () => void {
  connectResources();
  let savedOnHidden = false;

  return observePageLifecycle(({ previousState, nextState, originalEvent }: LifecycleChange) => {
    if (nextState === 'hidden') {
      flushAnalyticsAndDraft(getDraft());
      savedOnHidden = true;
    } else if (nextState === 'active' || nextState === 'passive') {
      savedOnHidden = false;
    }

    if (originalEvent.type === 'pagehide') {
      if (!savedOnHidden) {
        flushAnalyticsAndDraft(getDraft());
      }
      savedOnHidden = false;
    }

    if (nextState === 'frozen') {
      releaseResources();
    }

    if (previousState === 'frozen' && nextState !== 'terminated') {
      connectResources();
    }
  });
}
```

## Legacy lifecycle APIs to avoid

Two older window events remain common in legacy codebases, and both cause reliability and performance problems.

### The `unload` event

Never use the `unload` event. On mobile browsers, `unload` frequently does not fire at all (for example, when a user switches apps and the OS terminates the browser in the background). On desktop and mobile alike, registering an `unload` listener prevents browsers from storing the page in the back/forward cache, slowing down navigation. Chrome has formally deprecated the `unload` event. Use `visibilitychange` and `pagehide` instead.

### The `beforeunload` event

Use `beforeunload` only to warn users about unsaved changes that would be permanently lost if they leave the page. Attach the listener when the form becomes dirty, and remove it as soon as the user saves. Leaving an unconditional `beforeunload` listener attached can degrade performance and disqualify the page from the back/forward cache in some browsers.

```ts
function handleBeforeUnload(event: BeforeUnloadEvent): void {
  event.preventDefault();
  // Legacy browsers require setting returnValue to trigger the prompt.
  event.returnValue = '';
}

export function setUnsavedChanges(hasUnsavedChanges: boolean): void {
  if (hasUnsavedChanges) {
    window.addEventListener('beforeunload', handleBeforeUnload);
  } else {
    window.removeEventListener('beforeunload', handleBeforeUnload);
  }
}
```

## Testing frozen and discarded states

In Chromium-based browsers, you can manually trigger both states without waiting for OS memory pressure:

1. Open your application in a tab.

2. Open a second tab and navigate to `chrome://discards`.

3. Locate your application's tab in the table.

4. Click **Freeze** in the **Actions** column to dispatch the `freeze` event and suspend the tab. Switch back to your tab to verify that `resume` fires and connections reopen cleanly.

5. Click **Urgent Discard** (or **Proactive Discard**) to evict the tab from memory. Switch back to your tab to trigger a reload and verify that `document.wasDiscarded` is `true` and your saved state restores properly.

## Browser support

The Page Lifecycle API extensions (`freeze`, `resume`, and `document.wasDiscarded`) are **Chromium-only** and have **limited availability** across the web platform. Chromium-based browsers have supported them since 2018, while **Firefox and Safari do not support them** on desktop or mobile.

| Feature | Baseline status | Chrome | Edge | Firefox | Safari | Opera |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| [`freeze` and `resume` events](https://developer.chrome.com/docs/web-platform/page-lifecycle-api) ([`freeze` compatibility](https://caniuse.com/mdn-api_document_freeze_event)) | Limited availability | 68+ | 79+ | Not supported | Not supported | 55+ |
| [`document.wasDiscarded`](https://caniuse.com/mdn-api_document_wasdiscarded) | Limited availability | 68+ (Desktop) | 79+ | Not supported | Not supported | 55+ |
| [`visibilitychange`](https://developer.mozilla.org/en-US/docs/Web/API/Document/visibilitychange_event) | Widely available | Supported | Supported | Supported | Supported | Supported |
| [`pagehide`](https://developer.mozilla.org/en-US/docs/Web/API/Window/pagehide_event) and [`pageshow`](https://developer.mozilla.org/en-US/docs/Web/API/Window/pageshow_event) | Widely available | Supported | Supported | Supported | Supported | Supported |

### Progressive enhancement strategy

Because Firefox and Safari do not fire `freeze` or `resume`, design your lifecycle logic around **Baseline (Widely available) events first** and treat the Chromium-only Page Lifecycle API hooks as a progressive enhancement:

1. **Persist state and send telemetry on `visibilitychange` (`document.visibilityState === 'hidden'`) and `pagehide`.** These events work across Chrome, Edge, Firefox, and Safari.

2. **Use `pagehide` with `event.persisted`** to detect when the browser is preserving a page for possible back/forward-cache restoration. This indicates the page may be restored, not that a cache entry is guaranteed. Use `pageshow` with `event.persisted` to restore connections when the user returns to a preserved page.

3. **Feature-detect Page Lifecycle API support** before attaching Chromium-specific enhancements or logging support metrics:

```ts
export function supportsPageLifecycleApi(): boolean {
  return 'onfreeze' in document && 'onresume' in document;
}

export function supportsWasDiscarded(): boolean {
  return 'wasDiscarded' in document;
}
```

The widely supported `visibilitychange` and `pagehide` events let applications respond when a page becomes hidden or is left, including in Firefox and Safari. Because no lifecycle event guarantees a final save, persist important changes during normal operation as well. In Chromium-based browsers, `freeze`, `resume`, and `document.wasDiscarded` add hooks for releasing resources and recovering from background-tab discards.
