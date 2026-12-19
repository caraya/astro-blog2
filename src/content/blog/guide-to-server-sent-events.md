---
title: "Complete guide to Server-Sent Events (SSE)"
date: 2027-01-25
tags:
  - sse
  - server-sent-events
  - streaming
---

**Server-Sent Events (SSE)** are a web standard (part of the HTML Living Standard) that lets a server push real-time, unidirectional text updates to a client over a single, long-lived HTTP connection. On the client, you consume standard streams using the native `EventSource` API, or with the Fetch API when you need `POST` requests and custom headers.

Because SSE runs over standard HTTP rather than a separate protocol, it works with existing HTTP infrastructure, subject to proxy buffering and timeout configuration. This makes it a go-to choice for live feeds, build logs, notifications, and streaming LLM responses.

## 1. How Server-Sent Events work

SSE operates as a standard HTTP request whose response never finishes until either the client or server explicitly closes it.

1. **The handshake:** The browser sends a standard HTTP `GET` request with the header `Accept: text/event-stream`.
2. **The stream:** The server responds with `Content-Type: text/event-stream` and `Cache-Control: no-cache`, keeping the connection open and flushing chunks of UTF-8 text as events occur.
3. **The wire format:** Messages are plain text blocks separated by two newlines (`\n\n`). Each block uses a small set of reserved fields:
   * `data:` The message payload. Consecutive `data:` lines are concatenated with `\n`.
   * `event:` An optional custom event name (defaults to `message` if omitted).
   * `id:` An event identifier or replay cursor.
   * `retry:` Reconnection delay in milliseconds if the connection drops.
   * `:` A leading colon denotes a comment, commonly used to send periodic keep-alive heartbeats so proxies do not drop idle connections.

```text
: heartbeat

id: 42
event: statusUpdate
data: {"jobId": "abc", "progress": 75}

```

4. **Automatic reconnection:** If the network drops, `EventSource` automatically reconnects after the `retry` interval and sends a `Last-Event-ID` HTTP header containing the last received `id`. The server can use this header to replay missed events.

### Basic native client (`EventSource`)

For simple `GET`-based streams without custom authorization headers, the built-in `EventSource` API is all you need:

```ts
const source = new EventSource('/api/events', { withCredentials: true });

// Listens for unnamed events (default "message" type)
source.onmessage = (event: MessageEvent<string>) => {
  console.log('Default message:', event.data);
};

// Listens for custom "event: statusUpdate" frames
source.addEventListener('statusUpdate', (event: MessageEvent<string>) => {
  const payload = JSON.parse(event.data) as { jobId: string; progress: number };
  console.log(`Job ${payload.jobId}: ${payload.progress}%`);
});

source.onerror = () => {
  if (source.readyState === EventSource.CLOSED) {
    console.error('Connection permanently closed.');
  }
};
```

## 2. Browser support and key constraints

* **Browsers:** `EventSource` is **Baseline Widely Available**, supported across all modern versions of Chrome, Edge, Firefox, and Safari on both desktop and mobile.
* **Servers and runtimes:** Because SSE is just HTTP with a specific MIME type, any runtime that can stream HTTP responses supports it natively, including Node.js, Deno, Bun, Go, Python, and edge runtimes like Cloudflare Workers.

### Constraints to keep in mind

* **HTTP `GET` only (native `EventSource`):** Native `EventSource` cannot send `POST` bodies or custom request headers (such as `Authorization: Bearer ...`).
* **UTF-8 text only:** SSE does not support raw binary frames; encode binary payloads as text, with Base64 as one option.
* **HTTP/1.1 connection limits:** Over HTTP/1.1, browsers cap concurrent connections to roughly 6 per origin, shared across all open tabs. Opening multiple tabs with SSE can exhaust the connection pool.

## 3. How SSE interacts with other web APIs

* **HTTP/2 and HTTP/3:** Upgrading from HTTP/1.1 to HTTP/2 or HTTP/3 solves the 6-connection-per-origin limit. Both protocols multiplex multiple SSE streams over a single underlying TCP or QUIC connection. Stream limits are negotiated, and HTTP/2 recommends at least 100 concurrent streams, but either protocol can impose lower limits.
* **Fetch API and Streams API (`ReadableStream`):** When you need `POST` requests or custom `Authorization` headers (the standard pattern for streaming AI completions), you bypass `EventSource` and use `fetch()`. You read `response.body` via `ReadableStream` and parse the `text/event-stream` framing yourself.
* **CORS:** `EventSource` and `fetch()` respect standard Cross-Origin Resource Sharing rules. Cross-origin streams require an appropriate `Access-Control-Allow-Origin` value. Use `*` for a public resource that does not use credentials, or specify the trusted origin to restrict access. Sending cookies also requires `{ withCredentials: true }` (`EventSource`) or `{ credentials: 'include' }` (`fetch`) alongside `Access-Control-Allow-Credentials: true` on the server.
* **Web Workers and SharedWorkers:** `EventSource` is available inside worker contexts. Placing a single `EventSource` inside a `SharedWorker` and broadcasting messages to open tabs via `MessagePort` is a reliable way to conserve connections on HTTP/1.1.
* **Service Workers:** A Service Worker can intercept `EventSource` requests in its `fetch` handler. However, opening a long-lived `EventSource` *inside* a Service Worker is unreliable because browsers terminate idle Service Workers aggressively; use the **Push API** for background server-to-client delivery instead.

## 4. Choosing between SSE, WebSockets, and WebTransport

SSE, WebSockets, and WebTransport all keep a long-lived channel open between client and server, but they optimize for different traffic patterns and infrastructure tradeoffs.

| Feature | Server-Sent Events (SSE) | WebSockets | WebTransport |
| :--- | :--- | :--- | :--- |
| **Direction** | Unidirectional (Server → Client) | Bidirectional (Full-duplex) | Bidirectional (Full-duplex) |
| **Transport** | HTTP/1.1, HTTP/2, HTTP/3 | TCP (`ws://`, `wss://`) | HTTP/3 over QUIC (UDP) |
| **Delivery model** | Single ordered, reliable stream | Single ordered, reliable stream | Multiple independent reliable streams + unreliable datagrams |
| **Head-of-line blocking** | Yes (within a stream) | Yes (single TCP stream) | No (across independent streams) |
| **Data format** | UTF-8 text only | Text and binary | Binary streams and datagrams |
| **Auto-reconnect** | Built-in (`Last-Event-ID`) | Manual | Manual |
| **Browser & infra maturity** | Baseline Widely Available; works with standard HTTP stacks | Baseline Widely Available; widely supported across backend frameworks, proxies, and enterprise networks | Baseline Newly Available (since March 2026); server and proxy ecosystem still maturing |

### Choose Server-Sent Events (SSE) when&hellip;

* **Data flows primarily from server to client:** Live dashboards, stock tickers, build logs, notification feeds, and streaming AI token responses are textbook SSE workloads.
* **You only need occasional client-to-server messages:** Pairing an SSE stream with standard `POST` requests (the pattern used by most AI chat interfaces) gives you the simplicity of stateless HTTP APIs without managing a stateful bidirectional socket.
* **Operational simplicity matters:** Because SSE uses plain HTTP, it can integrate with existing auth middleware, corporate firewalls, CDNs, serverless or edge functions, and observability tools. Verify proxy buffering, idle timeouts, and streaming support in each environment.
* **Automatic resumption is useful:** `EventSource` handles reconnection and tracks and sends `Last-Event-ID`. Replaying missed events still requires server-side replay logic based on that identifier.

### Choose WebSockets when&hellip;

* **You need frequent, low-latency bidirectional messaging:** Chat apps, collaborative document editing (CRDTs/OT), live whiteboards, and turn-based multiplayer games benefit from a single persistent full-duplex channel without per-message HTTP header overhead.
* **Every message must arrive reliably and in order:** WebSockets run over a single TCP stream, which guarantees ordered delivery while the connection remains active. They do not guarantee application-level delivery across reconnects, so use replay or acknowledgments when you need to recover missed messages for chat, financial state transitions, and document operations.
* **You need raw binary payloads:** Unlike SSE, WebSockets natively frame binary `ArrayBuffer` / `Blob` data.

### Choose WebTransport when&hellip;

* **TCP head-of-line blocking is hurting your app:** Over a single WebSocket, one dropped packet stalls every message behind it until TCP retransmits it. WebTransport runs over HTTP/3 and QUIC, letting you open multiple independent streams over one connection so packet loss on one stream does not stall the others.
* **You want unreliable, fire-and-forget datagrams:** WebTransport exposes UDP-like datagrams with no retransmission or ordering guarantees. For real-time multiplayer physics, cursor positions, or live telemetry, dropping a stale packet is far better than delaying a newer update to retransmit an old one.
* **You are building custom low-latency media or AI pipelines:** Combined with WebCodecs or Media over QUIC (MoQ), WebTransport is well suited for client-to-server live audio/video streaming when you want direct control over the media pipeline without WebRTC's peer-to-peer signaling complexity.
* **You control the server and network stack:** While WebTransport reached **Baseline Newly Available** across major browsers in March 2026, server libraries, runtimes, and reverse proxies (especially HTTP/3 upstream support) are still catching up. Plan for a fallback (such as WebSockets) if you need to support older devices or restrictive networks that block UDP.

### Rule of thumb

Start with **SSE** (paired with standard HTTP `POST` requests) if your updates are text-based and mostly server-to-client. Move to **WebSockets** when you need high-frequency, ordered bidirectional messaging or binary frames with broad infrastructure compatibility. Reach for **WebTransport** when you specifically need QUIC's primitives (unreliable datagrams or multiple independent streams without head-of-line blocking).

## 5. Production checklist

* **Disable proxy buffering:** Reverse proxies like Nginx buffer responses by default, which delays SSE frames until the buffer fills. Set `X-Accel-Buffering: no` and `Cache-Control: no-cache, no-transform` on your server responses.
* **Send periodic heartbeats:** Emit a comment line (e.g., `: keep-alive\n\n`) every 15–30 seconds to keep load balancers and firewalls from closing idle connections.
* **Serve over HTTP/2 or HTTP/3:** Prevents hitting the 6-connection-per-origin limit when users open your app across multiple tabs.
* **Clean up on disconnect:** On the client, call `controller.abort()` (or `source.close()`) when components unmount; on the server, listen for response close events (`reply.raw.on('close', ...)`) to clear timers and unsubscribe from pub/sub channels.

## 6. Companion reference implementations

For complete runnable TypeScript examples covering authenticated `POST` streams, spec-compliant parsing, heartbeats, and disconnect cleanup, see the companion files:

* **Client (Fetch API + `ReadableStream`):** [`sse-fetch-client.ts`](https://github.com/caraya/sse-examples/blob/main/fetch_sse_client_typescript.ts). Consumes `POST` SSE streams with custom headers, multi-byte UTF-8 decoding, `AbortController` cancellation, and optional `Last-Event-ID` reconnection.
* **Server (Node.js + Fastify):** [`sse-fastify-server.ts`](https://github.com/caraya/sse-examples/blob/main/fastify_sse_server_typescript.ts). Implements a matching `POST /v1/chat/stream` endpoint using `reply.hijack()`, CORS header preservation, keep-alive comments, and backpressure handling.
