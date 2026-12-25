---
title: "Embedding Gemma 2 for local & browser apps"
date: 2027-02-01
tags:
  - AI
  - local AI
  - browser AI
admonition: true
---

Local browser applications can use embeddings for semantic search, retrieval-augmented generation (RAG), and personal knowledge tools without sending each query to an embedding service. The trade-off is that the browser must download and run the model on the user's device.

[EmbeddingGemma 2](https://huggingface.co/google/embeddinggemma-2) (`google/embeddinggemma-2`) is a multimodal embedding model that can also run in local desktop and CLI applications. Its [quantized ONNX export](https://huggingface.co/onnx-community/embeddinggemma-2-ONNX) (`onnx-community/embeddinggemma-2-ONNX`) runs in the browser with `transformers.js`. The text-only `q4` model files are approximately 175 MB, and the tokenizer adds approximately 32 MB, for roughly 200 MB of uncompressed assets. The full transfer size can vary with compression, caching, and additional runtime files.

This guide covers the model's trade-offs, browser requirements, and storage options, including a comparison with [`all-MiniLM-L6-v2`](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2). The browser example loads the text encoder in a Web Worker and produces a query embedding locally. A Python example shows the corresponding workflow for a local application outside the browser.

## Why it works well (and where the trade-offs sit)

[EmbeddingGemma 2](https://huggingface.co/google/embeddinggemma-2) pairs a 270M-parameter [Gemma 4](https://huggingface.co/google/gemma-4-E4B) text backbone with detachable vision (170M) and audio (300M) encoders (740M parameters total), mapping text, code, images, video, and audio into one shared 768-dimensional vector space with an 8,192-token context window.

* **Modular footprint:** You only load the encoders your app uses (270M for text/code, 440M for text + image/video, 570M for text + audio, or 740M for all modalities).

* **Matryoshka Representation Learning (MRL):** [MRL](https://arxiv.org/abs/2205.13147) trains the model to front-load its most important semantic information into the earliest vector dimensions, letting you slice 768d outputs down to 512d, 256d, or 128d at runtime without retraining. At 256d (3x smaller storage), it retains nearly all text/code quality and ~95% of multimodal retrieval quality.

* **Browser-ready ONNX & WebGPU support:** The `onnx-community/embeddinggemma-2-ONNX` export runs in `transformers.js` (v4.3.1+) with `q4`, `q8`, `fp16`, and `fp32` weights. With `q4`, the text model files are ~175 MB, excluding the tokenizer and other assets.

* **Model size trade-off in the browser:** Compared to `all-MiniLM-L6-v2` (~23 MB model files), EmbeddingGemma 2 (`q4`) has ~7.5x larger model files.

| Use case | Recommendation | Why |
| ----- | ----- | ----- |
| **Local desktop / CLI / server** | **Strong yes** | Modular loading, 8K context, Apache 2.0 license, and strong code + multimodal search. |
| **Browser (offline-first / privacy apps)** | **Yes (with `q4`)** | The model and tokenizer total roughly 200 MB of uncompressed assets; query latency depends on the device and workload. |
| **Browser (instant-load landing pages)** | **Use a smaller model** | The initial download hurts first-load UX; `all-MiniLM-L6-v2` (23 MB model files) or [`gte-small`](https://huggingface.co/thenlper/gte-small) (34 MB) is lighter. |

> **Two implementation gotchas:**
>
> 1. **Task prefixes are required:** EmbeddingGemma 2 expects prefixes (such as `task: search result | query:` and `title: ... | text:`) or search quality drops noticeably.
>
> 2. **Avoid `float16` in native Python/PyTorch:** Internal activations can overflow IEEE 754 `float16`; use `bfloat16` or `float32` instead.

## Minimum browser requirements (quantized `q4`)

**What is quantized `q4`?** In ONNX and `transformers.js`, `q4` refers to **4-bit weight quantization**. Instead of storing each model parameter as a full 32-bit floating-point number (`fp32`, 4 bytes) or 16-bit float (`fp16`, 2 bytes), `q4` compresses the model's weights down to 4 bits (0.5 bytes) per parameter using small per-block scaling factors. For the 270M text-only EmbeddingGemma 2 model, this shrinks the model files from over 1 GB (`fp32`) down to **~175 MB** and cuts runtime memory usage dramatically, making in-browser execution practical with only a minimal dip in retrieval accuracy.

Running `onnx-community/embeddinggemma-2-ONNX` (`q4`) in the browser requires `@huggingface/transformers` **v4.3.1+** and a runtime backend that supports either WebGPU or 128-bit WebAssembly SIMD.

| Execution Backend | Minimum Browser Versions | Hardware / Runtime Notes |
| ----- | ----- | ----- |
| **WebGPU (Recommended)** | Chrome/Edge 113+, Firefox 141+ (Windows) / 147+ (macOS on Apple Silicon), Safari 26+ (macOS 26+) / iOS 26+ | Fastest inference and bulk indexing. Falls back to WASM when a GPU adapter is unavailable or blocked. |
| **WASM + SIMD (Fallback)** | Chrome/Edge 91+ (May 2021), Firefox 89+ (June 2021), Safari/iOS 16.4+ (March 2023) | **Hard WASM SIMD requirement:** ONNX Runtime Web dropped non-SIMD scalar builds in v1.19. Browsers older than these cutoffs (especially iOS $\le$ 16.3) will fail to initialize rather than running slowly. |

On desktop, [Safari enables WebGPU by default on macOS 26 Tahoe or later](https://caniuse.com/webgpu). On earlier macOS versions, Safari may require the WebGPU feature flag. WebGPU also requires a secure context, such as HTTPS or localhost, and an available GPU adapter.

### Practical client-side ceilings

* **Memory (RAM/VRAM):** Budget roughly **500 MB to 1 GB** of active tab memory for the text-only `q4` model (~175 MB weights plus ONNX runtime buffers and activations). On mobile browsers with tight per-tab memory limits, loading the full multimodal encoders inside a tab risks an out-of-memory tab crash.
* **Use a Web Worker for embeddings:** Initialize the embedding model and run inference inside a dedicated worker to keep long-running work off the browser's main thread. The browser example below shows how to send a query to the worker.
* **Storage & Incognito mode:** Private/Incognito windows sharply restrict origin storage quotas and discard cached model assets when the session closes, requiring another download in a new session.

## Head-to-head comparison: EmbeddingGemma 2 (`q4`) vs. `all-MiniLM-L6-v2`

For years, `all-MiniLM-L6-v2` has been the default choice for browser-based semantic search. Here is how the two compare side by side.

| Metric | `all-MiniLM-L6-v2` (ONNX `q8`) | `embeddinggemma-2` (ONNX `q4`, text) |
| ----- | ----- | ----- |
| **Parameters** | 22.7M | 270M (text-only) / up to 740M (multimodal) |
| **Model File Size** | ~23 MB | ~175 MB |
| **Context Window** | 256 tokens (512 max) | **8,192 tokens** |
| **Vector Dimensions** | 384d (fixed) | 768d native $\rightarrow$ **256d / 128d (MRL)** |
| **Modalities & Code** | English-focused text | 100+ languages, code, + optional vision/audio |

The [ONNX model card](https://huggingface.co/onnx-community/embeddinggemma-2-ONNX#4-choosing-a-dtype) reports the ~175 MB `q4` text-model size.

### Three practical trade-offs to weigh

1. **A longer context reduces chunking:** `all-MiniLM-L6-v2` truncates after 256 tokens (~180 words), forcing aggressive chunking that can split ideas in half. EmbeddingGemma 2 can accept up to 8,192 tokens per input, which can fit entire markdown notes, emails, or source files, subject to the backend limitation below.

   **WebGPU batch limit:** A batch is one or more inputs processed together in a single inference call. The [ONNX model card](https://huggingface.co/onnx-community/embeddinggemma-2-ONNX#context-limits) recommends keeping each WebGPU batch below about 2,700 tokens in total, including tokens used by images, video, and audio. Above that, some ONNX Runtime WebGPU operations can exceed a GPU dispatch limit, a limit on the work a GPU operation can schedule, and fail. A single long input can exceed this budget even when the batch contains only one item.
   **How this differs from truncation:** The 8,192-token context window is a per-input model limit. Input truncation discards tokens beyond a chosen limit, potentially losing content. The WebGPU batch limit is a separate execution constraint; exceeding it can cause an error rather than automatically shortening the input. For WebGPU, use smaller batches and split a single oversized input into chunks; alternatively, use WASM or CPU for longer inputs within the model's context window. Chunking produces separate embeddings, not one embedding of the entire document. The 256d MRL truncation below is different again: it shortens the *output vector* after inference, not the input or the WebGPU workload.

2. **The 256d MRL storage paradox:** Even though EmbeddingGemma 2's *model weights* are 7.5x larger than MiniLM's, its *index* can be **smaller**. Truncating EmbeddingGemma 2 to 256d (`Float32Array`, 1 KB per vector) uses **33% less vector storage** than MiniLM's fixed 384d (1.5 KB per vector). Test retrieval accuracy on your own corpus before choosing a dimension.
3. **Indexing vs. querying:** Bulk client-side indexing can take much longer than a single query. Measure performance on your target devices and workloads. If you need to index 5,000 documents in the browser on first load, consider pre-computing embeddings on a server/build step, using WebGPU, or evaluating MiniLM.

### Quick decision checklist

* Choose **`all-MiniLM-L6-v2`** if first-load speed is critical, your corpus is short English snippets, or you must index thousands of documents client-side on CPU-only devices.

* Choose **`EmbeddingGemma 2 (q4)`** if you are building a local-first workspace, personal knowledge base, code search tool, or multilingual app where retrieval quality matters more than the initial download. Its model and tokenizer assets total roughly 200 MB uncompressed.

## Browser caching and storage

Keep model weights separate from the vectors and metadata your application generates:

* **Cache API:** `transformers.js` caches downloaded model files by default (`env.useBrowserCache = true`), including the approximately 175 MB text-only `q4` model.
* **IndexedDB:** Store vectors and document metadata as structured records. SQLite on the Origin Private File System (OPFS) is another option.
* **OPFS:** Consider file-based storage for larger weights or custom databases. Using OPFS for model files requires a custom cache implementation, such as one supplied through `env.customCache`.

These storage APIs generally count toward the same origin quota, and browsers can evict stored data. `navigator.storage.persist()` requests, but does not guarantee, protection from eviction. Safari can remove script-writable storage after seven days without user interaction, with exceptions for installed web apps.

## Using EmbeddingGemma 2 in custom AI apps: assistants and a "Network Navigator"

A **Network Navigator**, inspired by Apple's *Knowledge Navigator* concept, connects notes, documents, screenshots, and voice memos. With the appropriate encoders loaded, EmbeddingGemma 2 can place those inputs in a shared vector index for semantic retrieval or help route queries. Its 8K context window can accommodate long inputs, subject to the WebGPU batch limit described above.

Embeddings identify semantic similarity, but a complete assistant also needs:

* **Lexical search** for exact identifiers, using an index such as MiniSearch or SQLite FTS5 alongside vector search.
* **An explicit link graph** for known relationships that similarity alone cannot establish.
* **A generative LLM** to write answers from retrieved context. See [Client-side Web AI runtimes and execution paradigms](/client-side-web-ai-runtimes) for browser deployment options.

EmbeddingGemma 2 cannot generate speech. That requires a separate text-to-speech model or browser speech API; see [Browser voice output with Kokoro.js](/browser-voice-output-kokoro) for an example.

## Run embeddings in the browser

The following example embeds a text query locally. It downloads the model files on first use and can reuse cached files later; local inference alone does not make the entire application available offline.

### TypeScript: text embeddings with `transformers.js`

Install the package with `npm install @huggingface/transformers` (v4.3.1+). Save this module as `embeddings.ts`. It disables the vision and audio encoders before loading the text model, detects WebGPU automatically with a WASM fallback, applies the required task prefixes, and truncates vectors to 256 dimensions with L2 normalization. Concurrent requests share one model initialization; if loading fails, a later request can retry. In a browser, use the worker example that follows rather than calling this module on the main thread.

```ts
import { AutoConfig, AutoModel, AutoTokenizer } from '@huggingface/transformers';

const MODEL_ID = 'onnx-community/embeddinggemma-2-ONNX';

let extractorPromise: ReturnType<typeof loadTextEncoder> | null = null;

async function detectDevice(): Promise<'webgpu' | 'wasm'> {
  if (typeof navigator !== 'undefined' && 'gpu' in navigator) {
    try {
      const adapter = await navigator.gpu.requestAdapter();
      if (adapter) return 'webgpu';
    } catch {
      // Fall through to WASM
    }
  }
  return 'wasm';
}

async function loadTextEncoder() {
  const config = await AutoConfig.from_pretrained(MODEL_ID);
  Object.assign(config, { vision_config: null, audio_config: null });
  const device = await detectDevice();
  const [model, tokenizer] = await Promise.all([
    AutoModel.from_pretrained(MODEL_ID, {
      config,
      dtype: 'q4', // ~175 MB model files; use 'q8' (~314 MB) for slightly higher accuracy
      device,
    }),
    AutoTokenizer.from_pretrained(MODEL_ID),
  ]);
  return { model, tokenizer };
}

function getExtractor() {
  if (!extractorPromise) {
    extractorPromise = loadTextEncoder().catch((error: unknown) => {
      extractorPromise = null;
      throw error;
    });
  }
  return extractorPromise;
}

function truncateAndNormalize(
  vector: Float32Array,
  dim: 128 | 256 | 512 | 768 = 256,
): number[] {
  const sliced = vector.slice(0, dim);
  let norm = 0;
  for (let i = 0; i < sliced.length; i++) {
    norm += sliced[i] * sliced[i];
  }
  const magnitude = Math.sqrt(norm) || 1;
  return Array.from(sliced, (v) => v / magnitude);
}

async function embedText(formatted: string): Promise<number[]> {
  const { model, tokenizer } = await getExtractor();
  const { sentence_embedding } = await model(await tokenizer([formatted]));
  if (!(sentence_embedding.data instanceof Float32Array)) {
    throw new Error('Expected a float32 sentence embedding.');
  }
  return truncateAndNormalize(sentence_embedding.data, 256);
}

export async function embedQuery(query: string): Promise<number[]> {
  return embedText(`task: search result | query: ${query}`);
}

export async function embedDocument(title: string, text: string): Promise<number[]> {
  return embedText(`title: ${title || 'none'} | text: ${text}`);
}
```

For a browser app using a bundler such as Vite, place this JavaScript worker alongside `embeddings.ts` as `embedding-worker.js`. The model loads inside the worker when it receives its first query:

```js
import { embedQuery } from './embeddings.ts';

self.addEventListener('message', async (event) => {
  try {
    const embedding = await embedQuery(event.data);
    self.postMessage({ ok: true, embedding });
  } catch (error) {
    self.postMessage({
      ok: false,
      error: error instanceof Error ? error.message : String(error),
    });
  }
});
```

In the browser's main TypeScript module, create the worker and send it a query:

```ts
type EmbeddingResponse =
  | { ok: true; embedding: number[] }
  | { ok: false; error: string };

const worker = new Worker(new URL('./embedding-worker.js', import.meta.url), {
  type: 'module',
});

worker.addEventListener('message', (event: MessageEvent<EmbeddingResponse>) => {
  if (event.data.ok) {
    console.log('Embedding dimensions:', event.data.embedding.length); // 256
  } else {
    console.error('Embedding failed:', event.data.error);
  }
});
worker.addEventListener('error', (event) => {
  console.error('Embedding worker failed:', event.message);
});
worker.postMessage('How does browser caching work?');
```

Keep the worker alive for subsequent queries so it can reuse the loaded model, and call `worker.terminate()` when it is no longer needed. This caller logs the query vector's dimensions; it does not build a search index. The module also exports `embedDocument`, which an application can use to create document vectors.

## Run embeddings in a local Python application

For applications outside the browser, install with `pip install -U torch sentence-transformers transformers`. This example uses EmbeddingGemma 2, but you can replace `MODEL_ID` with another compatible model for a specific text, image, audio, or video workload. It checks for native `bfloat16` support on NVIDIA CUDA devices and, when PyTorch exposes CPU capability information, CPUs. Otherwise, including on MPS and ROCm, it conservatively uses `float32`; select `bfloat16` for those backends only after verifying native support for your hardware and PyTorch installation.

```python
import torch
from sentence_transformers import SentenceTransformer

MODEL_ID = "google/embeddinggemma-2"

if torch.cuda.is_available():
    device = "cuda"
elif torch.backends.mps.is_available():
    device = "mps"
else:
    device = "cpu"

native_bfloat16 = False
if device == "cuda" and torch.version.hip is None:
    native_bfloat16 = torch.cuda.is_bf16_supported(including_emulation=False)
elif device == "cpu" and hasattr(torch.cpu, "get_capabilities"):
    capabilities = torch.cpu.get_capabilities()
    native_bfloat16 = any(
        capabilities.get(feature, False)
        for feature in ("avx512_bf16", "amx_bf16", "bf16", "sve_bf16")
    )

dtype = torch.bfloat16 if native_bfloat16 else torch.float32

# Load EmbeddingGemma 2 text-only (270M params) to minimize memory.
# Omit config_kwargs for the full 740M multimodal model. Adapt these settings for another model.
model = SentenceTransformer(
    MODEL_ID,
    device=device,
    model_kwargs={"torch_dtype": dtype},
    config_kwargs={"vision_config": None, "audio_config": None},
)

query = "How does Matryoshka truncation reduce vector storage?"
documents = [
    "Matryoshka Representation Learning lets you slice 768d vectors down to 256d or 128d.",
    "WebGPU accelerates ONNX model inference directly inside modern browsers.",
]

# Use built-in prompt_name aliases and truncate to 256d
query_emb = model.encode(
    query,
    prompt_name="SearchQuery",
    truncate_dim=256,
    normalize_embeddings=True,
)
doc_embs = model.encode(
    documents,
    prompt_name="Document",
    truncate_dim=256,
    normalize_embeddings=True,
)

scores = model.similarity(query_emb, doc_embs)
print(scores)
```

## Conclusion

EmbeddingGemma 2 can bring local embeddings to a browser application, with a larger initial download than `all-MiniLM-L6-v2`. Its modular encoders, 8,192-token context window, and 256d Matryoshka truncation offer flexibility for retrieval applications. Evaluate accuracy and performance on your own workload and devices before choosing a model.

Building reliably around it comes down to three engineering rules:

1. **Match the model to the delivery budget:** Use EmbeddingGemma 2 (`q4`, roughly 200 MB of uncompressed model and tokenizer assets) for desktop apps and offline-first web workspaces where users return often; keep `all-MiniLM-L6-v2` (~23 MB model files) for instant-load pages or heavy CPU-only client indexing.
2. **Respect browser runtime cutoffs:** Run embedding inference in a Web Worker, prefer WebGPU with a WASM fallback, and remember that modern ONNX Runtime Web requires 128-bit WASM SIMD with no scalar fallback.
3. **Separate weight caching from vector storage:** Let `transformers.js` cache text-only weights in the Cache API (or move to OPFS for 500 MB+ multimodal weights), and keep your 256d vectors, BM25 index, and link graph in IndexedDB or SQLite-on-OPFS.
