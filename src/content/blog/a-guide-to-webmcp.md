---
title: "A guide to WebMCP"
date: 2027-01-11
tags:
  - webmcp
  - web standards
  - ai
admonition: true
mermaid: true
---

**WebMCP (Web Model Context Protocol)** is an emerging W3C web platform standard (incubated within the Web Machine Learning Community Group) that lets websites expose structured, callable **tools** directly to browser-based AI agents via JavaScript and HTML attributes. Instead of forcing agents to guess how to use a site through screenshots and simulated clicks, WebMCP gives them an explicit, machine-readable contract for triggering actions right inside the user's live browser tab.

This matters because today's approaches to web-based AI automation have major blind spots. Traditional browser automation is slow, token-heavy, and breaks whenever a site's layout or CSS changes, while remote backend MCP servers have no visibility into the user's open tab, active session, or partially completed UI state. WebMCP bridges that gap by making the webpage itself agent-ready, enabling fast, reliable, human-in-the-loop collaboration where both the user and the AI share the same live interface.

Even though WebMCP is still experimental and not yet supported across all modern browsers, understanding its architecture now helps you design cleaner, agent-ready web applications. This guide walks through how WebMCP works under the hood, how browser agents are configured and used, how to expose tools on your site (including React/Vue hooks and a complete end-to-end storefront example), how agents coordinate with third-party tools and backend MCP servers, and how to safeguard security and privacy.

## 1. What is WebMCP (and where does browser support stand)?

Historically, if an AI agent wanted to act on a user's behalf inside a website, it had two flawed options:

1. **Browser Automation (Actuation):** Taking screenshots, parsing raw DOM trees, and simulating mouse clicks and keystrokes. This is slow, expensive in tokens, and breaks whenever a site changes its CSS or layout.
2. **Backend MCP Servers:** Running a separate remote server using the Model Context Protocol (MCP). While great for headless, background, or cross-platform data access, a backend server has no visibility into the user's *live browser tab*, their partially filled form, or their active UI state.

**WebMCP bridges this gap.** Instead of forcing agents to guess how to use a website's interface, the website explicitly declares a catalog of callable tools directly to the browser.

### Current browser support status

WebMCP is **not yet a cross-browser Baseline standard**, and you should not rely on it as the sole interaction path for production users:

* **Chromium (Chrome / Edge):** Available for local testing by enabling the WebMCP testing flag (`chrome://flags/#enable-webmcp-testing` in Chrome), without enrolling in an origin trial.
* **Chrome origin trial:** [Register for the WebMCP origin trial](https://developer.chrome.com/origintrials/#/register_trial/4163014905550602241) and provide the trial token on your site to enable WebMCP for supported Chrome users without requiring them to enable a flag. See [Chrome's origin trial guide](https://developer.chrome.com/docs/web-platform/origin-trials) for instructions.
* **Firefox & Safari:** No production support yet; the specification remains an evolving Community Group draft.

<custom-admonition type="note" title="API Evolution" no-icon>
<p>Early drafts of the specification attached the API to <code>navigator.modelContext</code>. Newer drafts of the W3C specification and Chromium previews expose it on <code>document.modelContext</code> to tie tool lifecycles directly to the active document. Always feature-detect before calling it.</p>
</custom-admonition>

## 2. How WebMCP works under the hood

Despite sharing a name and vocabulary with the backend Model Context Protocol (MCP), **WebMCP is not a backend server running in the browser.** It does not use HTTP, Server-Sent Events (SSE), or `stdio` transports.

Instead, WebMCP is a **browser-mediated, client-side JavaScript API**:

```mermaid
flowchart LR
    subgraph Browser["Web Browser"]
        direction LR
        Page["<b>Web Page</b><br/>(document.modelContext)<br/><br/>• Registers tools<br/>• Runs JS callbacks<br/>• Updates live DOM"]
        Agent["<b>AI Agent</b><br/>(Built-in, Extension, or Platform)<br/><br/>• Discovers tools<br/>• Invokes with JSON<br/>• Receives results"]
        Page <-->|"Browser Mediation"| Agent
    end
```

### Core architectural properties

* **Tools Only:** Unlike backend MCP, which defines *Tools*, *Resources*, and *Prompts*, WebMCP currently focuses exclusively on **Tools**.
* **Ephemeral & Tab-Bound:** Tools only exist while the page is open. When the user navigates away or closes the tab, the tools are automatically unregistered.
* **Shared Session & Live UI:** Tools execute inside the page's JavaScript runtime using the user's existing authenticated session (cookies, tokens, in-memory state). When an agent runs a tool, the page's UI updates in real time so the human and the agent share a single source of truth.
* **The Execution Lifecycle:**
  1. **Registration:** The page registers tools via JavaScript or HTML attributes.
  2. **Discovery:** The browser exposes the active tab's tool definitions (names, descriptions, and JSON Schemas) to the authorized AI agent.
  3. **Invocation:** Based on the user's goal, the agent selects a tool and passes structured JSON arguments to the browser.
  4. **Execution:** The browser invokes the page's callback (or submits the annotated form), optionally pausing for human confirmation if the action is consequential.
  5. **Response:** The tool updates the UI and returns a structured result (or descriptive error) back to the agent.
  6. **Cleanup:** Tools are unregistered dynamically via `AbortSignal` when components unmount or views change.

## 3. Understanding browser agents: configuration & user interaction

In WebMCP, a **browser agent** is an AI assistant (an LLM paired with a tool-calling loop) that operates inside or alongside a web browser and has permission to observe open tabs and take actions on the user's behalf. Rather than a single product, it is a category of software sitting between the user and the web pages they visit.

### A. Types of browser agents

1. **Built-In Browser Assistants:** Native AI sidebars integrated directly into the browser (e.g., Gemini in Chrome, Copilot in Edge, or AI-first browsers).
2. **Browser Extensions:** Third-party AI assistants installed from an extension store that query and invoke a tab's WebMCP tools when granted permission.
3. **External Desktop or CLI Agents:** Local AI agents running outside the browser that connect to a live browser session via a bridge like Chrome DevTools Protocol (CDP) or DevTools MCP.
4. **In-Page Agents:** Assistants embedded *within* a website itself that use WebMCP to orchestrate actions across its own UI or explicitly opted-in cross-origin iframes.

### B. How configuration is split

Configuration is cleanly separated between the **end user** and the **website developer**:

* **End-User Configuration:** Users enable a built-in assistant or install an extension, sign in (or supply an API key / local model endpoint), choose which domains or tabs the agent may access, set confirmation rules (e.g., auto-run read-only searches, always confirm submissions), and optionally connect external backend MCP services (like Google Calendar or Slack) via OAuth.
* **Website Developer Configuration:** Site owners **do not** configure the user's agent or choose their LLM. Instead, developers expose their page's tool contract (`document.modelContext.registerTool()` or declarative `<form>` attributes), provide safety hints (`annotations`), and restrict access via `Permissions-Policy` if desired.
* **Local Developer Testing (Today):** While WebMCP is experimental, developers typically test by enabling the Chromium flag (`chrome://flags/#enable-webmcp-testing`) and installing a developer tool such as Chrome's **Model Context Tool Inspector** extension to inspect and invoke registered tools.

### C. How users interact with a browser agent

WebMCP is built for **human-in-the-loop collaboration**, not invisible background bots:

* **Starting a Task:** While browsing a page, the user opens the browser's AI side panel (or command bar/voice prompt) and gives a natural-language goal (e.g., *"Filter for waterproof trail runners under \$150 and add size 10 to my cart"*).
* **Live, Visible Execution:** As the agent calls WebMCP tools, the webpage updates in real time, with dropdowns shifting, grids re-rendering, and declarative forms visibly populating. Browsers can even highlight agent-filled forms via CSS pseudo-classes such as `:tool-form-active`.
* **Human Checkpoints & Handoffs:** Low-risk, read-only tools typically run without interruption, while consequential actions pause for explicit user approval or leave the final **Submit** button for the human to click. At any point, the user can grab the mouse (for example, to pick a seat on a map or enter a 2FA code) and hand control back to the agent.
* **Supervised Delegation:** In some agentic browsers, users can delegate a multi-step task to one tab while working in another; the tab stays open for inspection, and the agent pings the user whenever confirmation or missing input is required.

## 4. How agents interact with your site

WebMCP provides **two complementary APIs** for exposing site functionality to agents: an **Imperative JavaScript API** for dynamic logic and a **Declarative HTML API** for standard forms.

### A. The imperative API (`document.modelContext.registerTool`)

Use the Imperative API for rich, stateful, or asynchronous actions (e.g., filtering a live dashboard, adding items to a client-side cart, or running multi-step UI workflows).

The following self-contained example filters an in-memory catalog. The form and the WebMCP tool both update the same product list. Save it as an HTML file and open it in a browser; the form works even when WebMCP is unavailable.

```html
<form id="search-form">
  <label>
    Search
    <input name="query" required>
  </label>
  <label>
    Maximum price
    <input name="maxPrice" type="number" min="0" step="0.01">
  </label>
  <button type="submit">Search</button>
</form>
<ul id="products"></ul>

<script type="module">
  const catalog = [
    { id: "stove", name: "Camp stove", price: 65 },
    { id: "tent", name: "Two-person tent", price: 120 },
    { id: "mug", name: "Camp mug", price: 15 },
  ];
  const form = document.querySelector("#search-form");
  const list = document.querySelector("#products");

  function showProducts(products) {
    list.replaceChildren(...products.map((product) => {
      const item = document.createElement("li");
      item.textContent = `${product.name}: $${product.price.toFixed(2)}`;
      return item;
    }));
  }

  function searchProducts(query, maxPrice) {
    const results = catalog.filter((product) =>
      product.name.toLowerCase().includes(query.toLowerCase()) &&
      (maxPrice === undefined || product.price <= maxPrice)
    );
    showProducts(results);
    return results;
  }

  showProducts(catalog);

  form.addEventListener("submit", (event) => {
    event.preventDefault();
    const data = new FormData(form);
    const price = data.get("maxPrice");
    searchProducts(data.get("query"), price === "" ? undefined : Number(price));
  });

  if (document.modelContext) {
    document.modelContext.registerTool({
      name: "search_products",
      description:
        "Searches the store catalog and updates the visible product list.",
      inputSchema: {
        type: "object",
        properties: {
          query: {
            type: "string",
            description: "Keywords to search for (e.g., 'running shoes').",
          },
          maxPrice: {
            type: "number",
            description: "Optional upper price limit in USD.",
          },
        },
        required: ["query"],
      },
      execute: (input) => {
        if (!input || typeof input.query !== "string" ||
            (input.maxPrice !== undefined &&
             (typeof input.maxPrice !== "number" ||
              !Number.isFinite(input.maxPrice) || input.maxPrice < 0))) {
          return { error: "Provide a search query and an optional non-negative price." };
        }
        const results = searchProducts(input.query, input.maxPrice);
        return { count: results.length, items: results };
      },
      annotations: {
        readOnlyHint: true,
      },
    }).catch((error) => console.error("Could not register search_products:", error));
  }
</script>
```

For example, searching for `camp` with a maximum price of `65` displays the camp stove and camp mug. The tool returns the same two products and a count of `2`.

### B. The declarative API (HTML form attributes)

Many web interactions are already modeled as standard HTML `<form>` elements. WebMCP lets you annotate existing forms with attributes so the browser automatically generates the tool definition and JSON Schema from your form controls and `<label>` tags (no extra JavaScript required).

The `/support/ticket` action is a placeholder; replace it with an endpoint that accepts support ticket submissions.

```html
<form
  action="/support/ticket"
  method="POST"
  toolname="submit_support_ticket"
  tooldescription="Creates a new customer support ticket for the logged-in user."
>
  <label for="category">Issue Category</label>
  <select
    id="category"
    name="category"
    toolparamdescription="The department best suited to handle the request."
  >
    <option value="billing">Billing & Refunds</option>
    <option value="shipping">Order & Shipping</option>
    <option value="technical">Technical Support</option>
  </select>

  <label for="summary">Summary</label>
  <input
    id="summary"
    name="summary"
    type="text"
    required
    toolparamdescription="A concise description of the user's problem."
  />

  <button type="submit">Submit Ticket</button>
</form>
```

### C. Lifecycle-aware framework hooks (React & Vue)

In component-based frameworks, never call `document.modelContext.registerTool()` directly inside a render body. Instead, wrap registration in a lifecycle-aware hook or composable that creates an `AbortController` on mount and calls `controller.abort()` on unmount.

#### React (`useWebMCPTool`)

In React, an effect updates the `execute` callback stored in a `useRef` after a commit, without forcing the browser to unregister and re-register the tool on every render. Until that effect runs, the registered tool can still use the previous callback.

```javascript
// useWebMCPTool.js
import { useEffect, useRef } from "react";

export function useWebMCPTool({
  name,
  description,
  inputSchema,
  annotations,
  execute,
  enabled = true,
}) {
  const executeRef = useRef(execute);

  useEffect(() => {
    executeRef.current = execute;
  }, [execute]);

  const schemaKey = JSON.stringify(inputSchema);
  const annotationsKey = JSON.stringify(annotations);

  useEffect(() => {
    if (!enabled || typeof document === "undefined" || !document.modelContext) {
      return;
    }

    const controller = new AbortController();

    document.modelContext.registerTool(
      {
        name,
        description,
        inputSchema,
        annotations,
        execute: (args, context) => executeRef.current(args, context),
      },
      { signal: controller.signal }
    ).catch((error) => {
      console.error("Failed to register WebMCP tool:", name, error);
    });

    // Unregister cleanly when the component unmounts or metadata changes
    return () => {
      controller.abort();
    };
  }, [enabled, name, description, schemaKey, annotationsKey]);
}
```

**Usage in a React Component:**

This component expects an `onApplyFilters` function from its parent. The function updates the product list and returns the number of matches. Both the form and the tool call it.

```jsx
import { useState } from "react";
import { useWebMCPTool } from "./useWebMCPTool.js";

function ProductFilterBar({ onApplyFilters }) {
  const [message, setMessage] = useState("");

  async function applyFilters(filters) {
    const count = await onApplyFilters(filters);
    setMessage(`${count} products matched.`);
    return count;
  }

  useWebMCPTool({
    name: "filter_products",
    description: "Filters the visible product list by category and max price.",
    inputSchema: {
      type: "object",
      properties: {
        category: { type: "string" },
        maxPrice: { type: "number" },
      },
    },
    annotations: { readOnlyHint: true },
    execute: async ({ category, maxPrice }) => {
      const count = await applyFilters({ category, maxPrice });
      return { matchedItems: count };
    },
  });

  async function handleSubmit(event) {
    event.preventDefault();
    const data = new FormData(event.currentTarget);
    const price = data.get("maxPrice");

    try {
      await applyFilters({
        category: data.get("category"),
        maxPrice: price === "" ? undefined : Number(price),
      });
    } catch (error) {
      console.error("Could not apply filters:", error);
      setMessage("Could not apply filters. Try again.");
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <label>
        Category
        <input name="category" type="text" />
      </label>
      <label>
        Maximum price
        <input name="maxPrice" type="number" min="0" step="0.01" />
      </label>
      <button type="submit">Apply filters</button>
      <p role="status">{message}</p>
    </form>
  );
}
```

#### Vue 3 (`useWebMCPTool` composable)

In Vue 3, tying registration to `onMounted` and `onUnmounted` keeps the composable SSR-safe (e.g., for Nuxt) and guarantees cleanup when the component leaves the DOM. Because Vue `ref`s are mutable reactive objects, the `execute` callback naturally reads and updates live state without stale-closure issues.

```javascript
// useWebMCPTool.js
import { onMounted, onUnmounted } from "vue";

export function useWebMCPTool(toolDefinition) {
  let controller = null;

  onMounted(() => {
    if (!document.modelContext) return;

    controller = new AbortController();

    document.modelContext.registerTool(toolDefinition, {
      signal: controller.signal,
    }).catch((error) => {
      console.error("Failed to register WebMCP tool:", toolDefinition.name, error);
    });
  });

  onUnmounted(() => {
    controller?.abort();
    controller = null;
  });
}
```

**Usage in a Vue `<script setup>` Component:**

This example filters a small in-memory catalog. The manual controls and the tool update the same refs.

```vue
<script setup>
import { computed, ref } from "vue";
import { useWebMCPTool } from "./useWebMCPTool";

const catalog = [
  { id: "stove", name: "Camp stove", category: "camp", price: 65 },
  { id: "tent", name: "Two-person tent", category: "shelter", price: 120 },
  { id: "mug", name: "Camp mug", category: "camp", price: 15 },
];
const selectedCategory = ref("all");
const maxPrice = ref(null);
const priceError = ref("");

const filteredProducts = computed(() => catalog.filter((product) =>
  (selectedCategory.value === "all" ||
   product.category === selectedCategory.value) &&
  (maxPrice.value === null || product.price <= maxPrice.value)
));

function updateMaxPrice(event) {
  const input = event.target;
  if (!input.validity.valid) {
    priceError.value = "Enter a non-negative price.";
    return;
  }
  priceError.value = "";
  maxPrice.value = input.value === "" ? null : input.valueAsNumber;
}

useWebMCPTool({
  name: "filter_products",
  description: "Filters the visible product list by category and max price.",
  inputSchema: {
    type: "object",
    properties: {
      category: { type: "string" },
      maxPrice: { type: "number", minimum: 0 },
    },
  },
  annotations: { readOnlyHint: true },
  execute: async (input) => {
    if (!input || typeof input !== "object" || Array.isArray(input)) {
      return { error: "Provide an object with optional category and maxPrice fields." };
    }

    const { category, maxPrice: priceLimit } = input;
    if (category !== undefined && typeof category !== "string") {
      return { error: "Category must be a string." };
    }
    if (priceLimit !== undefined &&
        (typeof priceLimit !== "number" || !Number.isFinite(priceLimit) || priceLimit < 0)) {
      return { error: "Maximum price must be a non-negative number." };
    }

    if (category) selectedCategory.value = category;
    if (priceLimit !== undefined) {
      maxPrice.value = priceLimit;
      priceError.value = "";
    }

    return {
      activeCategory: selectedCategory.value,
      activeMaxPrice: maxPrice.value,
    };
  },
});
</script>

<template>
  <div class="filter-bar">
    <label>
      Category
      <input v-model="selectedCategory" type="text">
    </label>
    <label>
      Maximum price
      <input
        :value="maxPrice ?? ''"
        type="number"
        min="0"
        step="0.01"
        :aria-invalid="priceError ? 'true' : undefined"
        @input="updateMaxPrice"
      >
      <span v-if="priceError" role="alert">{{ priceError }}</span>
    </label>
    <p role="status">{{ filteredProducts.length }} products matched.</p>
    <p v-if="filteredProducts.length === 0">No products match these filters.</p>
    <ul v-else>
      <li v-for="product in filteredProducts" :key="product.id">
        {{ product.name }}: ${{ product.price.toFixed(2) }}
      </li>
    </ul>
  </div>
</template>
```

## 5. How agents interact with third-party tools

Real-world tasks rarely live inside a single website. WebMCP supports third-party tool interactions across **three distinct architectural patterns**:

### Pattern 1: cross-origin embedded widgets (`<iframe>`)

Websites frequently embed third-party widgets, such as booking calendars, payment forms, interactive maps, or customer support chats, inside cross-origin `<iframe>` elements.

By default, WebMCP enforces strict **Same-Origin Isolation** (`Permissions-Policy: tools=(self)`). An embedded iframe cannot silently inject tools into your page's agent session, nor can a malicious parent page silently hijack tools from an embedded iframe.

To allow an agent or host page to interact with a cross-origin widget's tools, WebMCP uses a **two-sided (bi-directional) opt-in model**:

1. **Parent Delegation (Permissions Policy):** The host page explicitly delegates the `tools` policy feature to the trusted iframe:

   ```html
   <iframe
     src="https://booking.thirdparty-widget.example"
     allow="tools"
   ></iframe>
   ```

2. **Tool Owner Grant (`exposedTo`):** Inside the third-party iframe, the tool registration explicitly lists which embedding origins are permitted to see or invoke the tool.
3. **Caller Opt-In (`fromOrigins`):** To discover cross-origin tools, the caller passes the third-party origins to `getTools({ fromOrigins: [...] })`.
4. **Invocation:** The caller passes a discovered tool to `executeTool()` along with its input arguments.

Both sides must agree before the browser allows cross-origin tool discovery or execution.

### Pattern 2: orchestrating WebMCP alongside backend / third-party MCP servers

WebMCP is designed to be a **partner** to traditional backend MCP servers, not a replacement. An AI agent operating in the browser can seamlessly combine:

* **WebMCP tools** (from the open tab) for live UI context and session-bound actions.
* **Third-party MCP servers** (remote, multi-user backends configured in the user's AI client with per-user OAuth) for persistent, external, or cross-application capabilities.

#### Example hybrid workflow: booking a business trip

```mermaid
sequenceDiagram
    actor User
    participant Agent as AI Agent
    participant Site as Airline Web Page (WebMCP)
    participant Cal as Google Calendar (MCP Server)

    User->>Agent: "Book the best afternoon flight to Chicago with no meeting conflicts"
    Agent->>Site: Call get_displayed_flights()
    Site-->>Agent: Visible flight options
    Agent->>Cal: Call list_events(date)
    Cal-->>Agent: Scheduled meetings
    Agent->>Site: Call select_flight(flightId)
    Site-->>User: Updates live tab to checkout summary
    Agent-->>User: Request confirmation for seat & payment
    User->>Site: Approves & completes booking
    Agent->>Cal: Call create_event(flightItinerary)
    Cal-->>Agent: Flight added to calendar
```

1. **Live Page Context (WebMCP):** The user is browsing flights on an airline's website and asks their agent: *"Book the best afternoon flight to Chicago that doesn't conflict with my meetings."* The agent calls the site's `get_displayed_flights` WebMCP tool to read the exact options on screen.
2. **Third-Party Tool (Backend MCP Server):** The agent calls the user's **Google Calendar MCP Server** (`list_events`) to check for scheduling conflicts on that date.
3. **In-Page Action (WebMCP):** The agent selects the non-conflicting flight by calling the airline's `select_flight` WebMCP tool, which updates the browser tab to the checkout summary.
4. **Human Confirmation:** The agent pauses and asks the user to verify the seat and payment details visible on screen before clicking "Confirm."
5. **Calendar Sync (Backend MCP Server):** After confirmation, the agent calls the **Google Calendar MCP Server** (`create_event`) to block off the flight times on the user's schedule.

In this setup, **WebMCP owns what the user sees right now**, while **backend MCP owns persistent external systems**. The user's agent bridges the two without the airline's backend ever needing credentials to the user's calendar.

<custom-admonition type="note" no-icon title="When Not to Chain MCP Servers">

  <p>Avoid routing <strong>authoritative financial, compliance, or accounting records</strong> (such as logging a corporate expense) from an external WebMCP page through an AI agent to another MCP server. Direct server-to-server integrations (corporate card feeds, B2B webhooks, or backend APIs) are strictly safer for two reasons:</p>

  <ul>
    <li><strong>Indirect Prompt Injection:</strong> Data returned by a third-party website's WebMCP tool is untrusted. A compromised page could smuggle instructions that trick the agent into sending altered amounts or unintended parameters to a downstream MCP server.</li>
    <li><strong>Data Integrity & Determinism:</strong> Passing financial figures through an LLM context risks hallucinated totals or dropped tax/currency fields.</li>
  </ul>

  <p>If no direct server-to-server integration exists and an MCP tool <strong>must</strong> be used for ad-hoc record-keeping, restrict it to creating an <strong>unverified draft</strong> that requires explicit human or finance review before committing.</p>
</custom-admonition>

### Pattern 3: page tools acting as safe proxies to third-party APIs

Because a WebMCP `execute` callback is standard client-side JavaScript, your site's tools can communicate with your own backend-for-frontend (BFF) or authorized third-party REST/GraphQL APIs (e.g., Stripe, Shipping Trackers, Inventory APIs).

* **Keep Secrets Server-Side:** Never embed third-party API keys in client-side WebMCP callbacks. Route calls through your authenticated backend endpoints just as you would for normal frontend fetches.
* **Reflect Results in the UI:** Whenever a WebMCP tool fetches third-party data, update the page's visible UI so the user stays in sync with what the agent just learned.

## 6. Best use cases for WebMCP (and when to skip it)

Because WebMCP lives inside an active browser tab and shares the user's live UI and session, it excels at **interactive, visual, human-in-the-loop workflows**, but is a poor fit for headless automation.

### Where WebMCP shines

| Use Case | Why WebMCP Is a Great Fit | Example Tools |
| :--- | :--- | :--- |
| **E-Commerce & Travel Booking** | Users want to visually inspect photos, reviews, seats, and prices while letting an agent handle tedious filtering, comparisons, and cart staging. | `filter_flights`, `compare_items`, `add_to_cart`, `apply_promo_code` |
| **SaaS Analytics & BI Dashboards** | Complex UIs often bury filters behind nested menus. WebMCP lets users speak in natural language while the live charts and tables update on screen. | `set_date_range`, `filter_by_region`, `switch_chart_type`, `export_visible_csv` |
| **Multi-Step Forms & Onboarding** | Insurance quotes, tax filings, HR requests, and support tickets require structured inputs that an agent can pre-fill for the human to review and submit. | Declarative `<form>` tools (`submit_claim`, `request_pto`, `create_ticket`) |
| **Collaborative Workspace Apps** | Project trackers, calendars, and document editors benefit from shared state: the agent reorganizes tasks or schedules blocks right inside the open board. | `move_card`, `assign_sprint`, `bulk_tag_issues`, `find_open_slots` |
| **Authenticated Self-Service Portals** | Banking, healthcare, or enterprise intranets already rely on browser MFA and SSO cookies. WebMCP reuses that session without requiring a separate OAuth server. | `list_recent_statements`, `schedule_appointment`, `update_shipping_address` |

### When to skip WebMCP

* **Headless or Scheduled Background Jobs:** If a task needs to run at 2:00 AM with no browser open (e.g., nightly data syncs, monitoring alerts), build a **Backend MCP Server** or standard webhook instead.
* **Public, Stateless Data Queries:** If an agent just needs weather forecasts, stock prices, or documentation search that doesn't involve an interactive UI, a REST API or Backend MCP server is faster and works outside the browser.
* **Bulk Data Pipelines / ETL:** Moving thousands of rows between databases should use deterministic server-to-server APIs, not an LLM calling client-side browser tools.
* **Authoritative Financial or Compliance Commits:** Never rely on an agent passing untrusted page outputs into a final accounting or payment ledger without direct backend verification.

## 7. Full end-to-end example: building a WebMCP-enabled storefront

To see how all the pieces fit together, the embedded CodePen below contains a complete, self-contained HTML + JavaScript mini gear shop. It demonstrates:

1. **Progressive Enhancement:** Every feature works manually via standard clicks and forms, even in browsers without WebMCP.
2. **Single Source of Truth:** Both human clicks and AI agent tool calls mutate the same `state` object and call the same `render()` function.
3. **Imperative + Declarative Tools Together:** JavaScript tools handle dynamic catalog filtering and cart management, while an HTML `<form>` exposes the final checkout request declaratively.
4. **Validation & Lifecycle Cleanup:** Tools validate inputs, return actionable error messages for self-correction, and unregister cleanly on `pagehide`.

The demo uses hard-coded sample products for simplicity. A real storefront can fetch its catalog as JSON from a backend or external API, then use those records to populate the same application state and UI. See Pattern 3 above for guidance on connecting to external APIs.

<iframe height="800" style="width: 100%;" scrolling="no" title="Testing WebMCP" src="https://codepen.io/editor/caraya/embed/01a24250-d0af-7693-8e10-bd9f00d8e164?default-tab=html" frameborder="no" loading="lazy" allowtransparency="true" allow="tools">
  See the Pen <a href="https://codepen.io/editor/caraya/pen/01a24250-d0af-7693-8e10-bd9f00d8e164">
  Testing WebMCP</a> by Carlos Araya (<a href="https://codepen.io/caraya">@caraya</a>)
  on <a href="https://codepen.io">CodePen</a>.
</iframe>

### How an agent interacts with this page

Suppose the user opens this storefront and tells their browser agent: *"Find me a camp stove under \$100, put one in my cart, and set up an afternoon pickup for Alex Rivera."*

1. **Discovery:** The browser exposes `filter_catalog`, `add_to_cart`, `get_cart_summary`, and the declarative `request_store_pickup` tool to the agent.
2. **Search (`filter_catalog`):** The agent calls `filter_catalog({ category: "camp", maxPrice: 100 })`. The visible grid immediately filters down to the **Titanium Camp Stove** (`camp-02`, \$65), and the tool returns its ID and stock.
3. **Cart Update (`add_to_cart`):** The agent calls `add_to_cart({ productId: "camp-02", quantity: 1 })`. The cart section updates live on screen to show `1 item, $65`.
4. **Human-in-the-Loop Submission (`request_store_pickup`):** The agent prepares the declarative form with `customerName: "Alex Rivera"` and `pickupWindow: "afternoon"`. Because it lacks an email address (which is `required` on the HTML input) and because form submission is a consequential action, the agent asks the user for their email and confirmation before submitting.

```mermaid
flowchart TD
    A["Discover available tools"] --> B["Filter the catalog"]
    B --> C["Add the stove to the cart"]
    C --> D["Prepare the pickup form"]
    D --> E{"Email provided?"}
    E -- No --> F["Ask the user for an email"]
    F --> G["Ask the user to confirm"]
    E -- Yes --> G
    G --> H["Submit the pickup request after confirmation"]
```

## 8. Debugging WebMCP tools

When a tool doesn't appear or behaves unexpectedly, first check whether the browser discovered it, then test the tool independently of an agent. Use test data and a test environment for tools that make changes.

### Inspect and run tools in DevTools

Chrome's [WebMCP panel](https://developer.chrome.com/docs/devtools/application/webmcp) shows available tools and their invocation history:

1. Open the page in a supported Chrome version and open DevTools.
2. Select **Application**, then **WebMCP** in the sidebar. Under **Available tools**, check for the expected tool name and description.
3. Select a tool, enter its parameters, and click **Run tool**. For the `search_products` example above, use `camp` for `query` and `65` for `maxPrice`. The result should contain two products, and the visible list should show the camp stove and camp mug.
4. Inspect **Invoked tools** for the call's status, input, and output. Compare the output and visible page state with what you expected.

Running a tool here tests the tool directly; it does not test whether an agent chooses the right tool or supplies the right arguments.

### Investigate missing or unexpected tools

If the tool is missing, or its result differs from the expected behavior, use the evidence to narrow down the cause:

* **Check the environment:** Confirm that WebMCP is enabled through the testing flag or an origin trial and that the page is in a secure context. Check the Console for registration errors and verify that the relevant component or form has loaded.
* **Inspect registration and lifecycle:** For JavaScript tools, check the `registerTool()` definition and any rejected registration promise. For declarative tools, check the form's `toolname` and `tooldescription`. If a tool disappears after navigation or a UI change, check whether its component unmounted or its registration signal was aborted.
* **Check frames and permissions:** If the tool is in an iframe, inspect the frame that owns it and review the `tools` Permissions Policy and any cross-origin opt-in described in Pattern 1. A page's own tool discovery is subject to origin restrictions, so an absent cross-origin tool in the page's results does not by itself prove the tool failed to register.
* **Trace execution:** Set a breakpoint in the tool's `execute` callback, then run the tool again. Inspect its inputs, application state, return value, and any network errors. Avoid logging sensitive user data.

In the Console, you can also inspect tools available to the selected document if its implementation supports `getTools()`:

```javascript
await document.modelContext.getTools()
```

Select the relevant frame in the Console first. This returns tools available to that document, which may differ from tools available to a browser agent. If the DevTools pane is unavailable, Chrome's [Model Context Tool Inspector extension](https://chromewebstore.google.com/detail/model-context-tool-inspec/gbpdfapgefenggkahomfgkhfehlcenpd) provides another way to inspect and test tools.

## 9. Comparing WebMCP, backend MCP, and browser automation

These approaches give agents access to different parts of a workflow. WebMCP exposes tools from the active page, backend MCP servers expose tools and data outside the browser, and browser automation operates the interface through actions such as clicks and typing. The table compares their typical characteristics to help you choose an approach or combine them.

| Dimension | WebMCP | Backend MCP Server | Browser Automation |
| :--- | :--- | :--- | :--- |
| **Where it runs** | Client-side (browser tab JS) | Remote or local server process | External controller / harness |
| **Transport** | Browser-mediated (in-process) | Streamable HTTP or `stdio` | CDP / WebDriver / Pixels |
| **Lifecycle** | Ephemeral (while tab is open) | Persistent (always reachable) | Session-bound |
| **Authentication** | Reuses user's active browser session | Dedicated OAuth / API credentials | Reuses browser profile |
| **Primitives** | Tools only | Tools, Resources, Prompts | Clicks, typing, screenshots |
| **Reliability** | High (decoupled from CSS/layout) | High (explicit API contract) | Low (breaks on UI drift) |
| **Best Fit** | Live, collaborative in-page actions | Background jobs & external data | Legacy sites without WebMCP/MCP |

## 10. Security, privacy, and guardrails

Because WebMCP tools execute **inside an authenticated user session**, they carry unique security considerations that both website developers and browser vendors must address.

### Opting out via Permissions Policy

If your website does not use WebMCP, or if you want to prevent third-party scripts (such as analytics tags, ad scripts, or A/B testing snippets) from registering rogue tools on your origin, disable the feature at the HTTP header level. The following is the generic response header, not a server configuration directive. How you set it depends on your server or hosting platform:

```http
Permissions-Policy: tools=()
```

Because the browser enforces this header before scripts run, any unauthorized call to `document.modelContext.registerTool()` will immediately reject with a `NotAllowedError`.

### Defending against prompt injection

* **[Tool Poisoning (Metadata Attacks)](https://community.owasp.org/attacks/MCP_Tool_Poisoning):** Malicious pages or compromised third-party scripts could embed hidden instructions inside tool names or descriptions. Agent and application developers can enforce character budgets and strict schema validation to help mitigate this.
* **[Output Injection](https://www.aptible.com/mcp-security/mcp-prompt-injection):** Even on a benign website, a tool that returns user-generated content (like product reviews, emails, or forum comments) can accidentally smuggle prompt-injection payloads into the agent's context. WebMCP supports untrusted-content annotations so agents can treat returned data as untrusted text rather than instructions.

### Preventing privacy leakage (over-parameterization)

Avoid designing overly broad input schemas that encourage an agent to dump sensitive user context (e.g., an open-ended `userNotes` or `fullContext` field) into your tool arguments. Keep schemas minimal, strongly typed, and scoped strictly to what the action requires.

### Secure contexts & third-party script hygiene

* WebMCP requires a **[secure context](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts)**. This typically means serving the page over HTTPS; browsers also treat `localhost` as a secure context for development.
* Any script running directly in your top-level page, including a third-party script loaded from a CDN, shares access to `document.modelContext`. A malicious script could register tools, so use these defenses to reduce the risk:
  * **[Content Security Policy (CSP)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP):** Restrict which scripts the browser can load and execute.
  * **[Subresource Integrity (SRI)](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity):** Verify that a fetched script matches an expected hash before the browser executes it.
  * **[Trusted Types](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API):** Enforce policies for sensitive DOM APIs to help prevent untrusted input from becoming executable code.

These defenses reduce the risk of malicious code running, but they do not restrict access to `document.modelContext` for scripts that the page allows to execute.

## 11. Best practices for designing WebMCP tools

If you are prototyping with WebMCP today, or preparing your web architecture for when browser support matures, follow these guidelines:

1. **Start with Clean, Semantic HTML:** Proper `<form>`, `<label>`, `<button>`, and ARIA structures improve accessibility and SEO today while making Declarative WebMCP adoption nearly effortless.
2. **Treat WebMCP as Progressive Enhancement:** Always feature-detect (`if (document.modelContext)`). Every action exposed as a tool must remain 100% operable by hand in the UI.
3. **Design Atomic, Composable Tools:** Use specific action verbs (`create_event`, `apply_coupon`, `filter_flights`). Avoid encoding rigid workflow scripts in descriptions (e.g., *"Always call B after A"*); let the agent compose tools naturally.
4. **Accept Raw User Input & Validate in Code:** Don't ask the AI to do math or format complex internal IDs. Accept human-friendly inputs, validate constraints in JavaScript, and return clear, actionable error messages so the agent can self-correct.
5. **Use Annotations Accurately:** Mark non-mutating tools with `readOnlyHint: true` and clearly flag consequential, state-changing actions so browsers can present appropriate confirmation prompts.
6. **Clean Up Dynamically:** Register only the tools relevant to the current screen/route, and always pass an `AbortSignal` to unregister them when the user navigates away.

## Summary

WebMCP lets websites expose specific actions to browser agents through JavaScript tools or annotated HTML forms. Because those tools run in the user's active tab, they can work with the page's current interface and session, while backend MCP remains useful for persistent and cross-application operations.

WebMCP is experimental, so keep the regular interface usable and check for browser support. Treat tool inputs and outputs as untrusted, request confirmation for consequential actions, and limit tools to the data and permissions they need. The site's data, including a product catalog, can still come from a backend or external JSON API.
