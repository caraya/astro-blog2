---
title: "Getting started with Datasette"
date: 2027-01-08
tags:
  - datasette
  - sqlite
  - tutorial
admonition: true
---

**Datasette** is an open-source multi-tool for exploring and publishing data. It takes a SQLite database file and instantly turns it into an interactive, searchable website complete with a built-in JSON API.

This guide is organized into two parts:

1. **Core workflow** walks through the essentials, including setting up your environment, importing JSON data, updating records, and publishing your site to the web.
2. **Extending & customizing Datasette** explores optional capabilities like plugins, custom web interfaces, and integrating AI/ML workloads with `llm`.

## Core workflow

### Creating a new Datasette project

A "Datasette project" doesn't require a rigid boilerplate or folder structure. At its core, it consists of a **SQLite database file (`.db`)** and an optional **metadata/configuration file (`metadata.json` or `metadata.yaml`)**.

#### Set up your workspace

Create a new directory for your project:

```bash
mkdir my-datasette-project
cd my-datasette-project
```

#### Install Datasette and `sqlite-utils`

You can install Datasette and `sqlite-utils` (a companion CLI tool created by the same author, Simon Willison, for easily creating and manipulating SQLite databases) using either **Homebrew** or **pip**.

##### Using Homebrew (macOS and Linux)

If you use Homebrew on macOS or Linux, you can install both tools globally without managing a Python virtual environment:

```bash
brew install datasette sqlite-utils
```

##### Using Python & `pip`

If you prefer isolating dependencies per project, create a Python virtual environment and install via `pip`:

```bash
python3 -m venv venv
source venv/bin/activate
pip install datasette sqlite-utils
```

These commands work on macOS, Linux, and Windows Subsystem for Linux (WSL). For native Windows PowerShell, use:

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install datasette sqlite-utils
```

#### Verify the installation

You can test that everything works by running Datasette on an empty, in-memory database:

```bash
datasette --memory
```

Open `http://127.0.0.1:8001` in your browser to see the Datasette interface. Press `Ctrl+C` in your terminal to stop the server.

### Importing JSON into a Datasette database

Datasette reads from **SQLite**. To get your JSON data into Datasette, you first convert it into a SQLite table using `sqlite-utils`.

#### Example JSON data

Suppose you have a file named `books.json` containing an array of JSON objects:

```json
[
  {
    "id": 1,
    "title": "The Left Hand of Darkness",
    "author": "Ursula K. Le Guin",
    "year": 1969,
    "genres": ["Sci-Fi", "Fantasy"],
    "summary": "A **groundbreaking** novel set on the wintry planet *Gethen*."
  },
  {
    "id": 2,
    "title": "Dune",
    "author": "Frank Herbert",
    "year": 1965,
    "genres": ["Sci-Fi"],
    "summary": "An epic tale of politics, religion, and ecology on **Arrakis**."
  }
]
```

#### Import the JSON file

Run the following `sqlite-utils insert` command to create `library.db` and insert the JSON objects into a table named `books`:

```bash
sqlite-utils insert library.db books books.json --pk=id
```

* `library.db`: The SQLite database file that will be created.
* `books`: The name of the table inside the database.
* `books.json`: Your source JSON file.
* `--pk=id`: *(Optional)* Sets the `id` field as the table's Primary Key.

#### Extract records from nested JSON

If your records are inside a nested object or array, extract them before importing. For example, save this data as `nested-books.json`:

```json
{
  "data": {
    "items": [
      {
        "id": 1,
        "title": "Dune",
        "author": { "name": "Frank Herbert" },
        "editions": [
          { "id": 101, "format": "Hardcover", "year": 1965 },
          { "id": 102, "format": "Paperback", "year": 1966 }
        ]
      }
    ]
  }
}
```

Use `sqlite-utils insert` with `--text` to read the whole file and `--convert` to reshape it with Python. The `--import json` option makes Python's built-in `json` module available to the conversion code. The following command selects the `items` array and extracts each nested author name:

```bash
sqlite-utils insert nested-library.db books nested-books.json \
  --text --import json --pk=id --convert '
return [
  {
    "id": book["id"],
    "title": book["title"],
    "author": book["author"]["name"]
  }
  for book in json.loads(text)["data"]["items"]
]
'
```

To import the nested editions as separate records, iterate over each book's `editions` array and include the parent book's ID:

```bash
sqlite-utils insert nested-library.db editions nested-books.json \
  --text --import json --pk=id --convert '
return [
    {
      "id": edition["id"],
      "book_id": book["id"],
      "format": edition["format"],
      "year": edition["year"]
    }
    for book in json.loads(text)["data"]["items"]
    for edition in book["editions"]
]
'
```

These commands use shell quoting for macOS, Linux, and WSL. They create a separate `nested-library.db` so they don't change the `library.db` used in the rest of this guide. Adapt the paths and selected fields to the structure of your own JSON. Values left as nested objects or arrays are stored as JSON rather than separate records.

#### Enable full-text search (optional)

Datasette automatically provides a search bar for any table that has SQLite Full-Text Search (FTS) configured. You can enable it on specific columns using `sqlite-utils`:

```bash
sqlite-utils enable-fts library.db books title author summary --create-triggers
```

The `--create-triggers` option keeps the search index current when records change.

#### Add metadata (optional)

Create a `metadata.json` file in your project folder to give your site a custom title, description, and source attribution:

```json
{
  "title": "My Sci-Fi Library",
  "description": "A searchable catalog of classic science fiction novels.",
  "source": "Personal Collection",
  "databases": {
    "library": {
      "tables": {
        "books": {
          "sort_desc": "year"
        }
      }
    }
  }
}
```

#### Run your project locally

Launch Datasette pointing to your newly created database and metadata file:

```bash
datasette serve library.db -m metadata.json
```

The `-m metadata.json` option is optional. Omit it if you didn't create a metadata file; include it when you want to use your metadata or plugin configuration.

Visit `http://127.0.0.1:8001` to explore your searchable database, filter by columns, run custom SQL queries, or append `.json` to any URL to access the automatic JSON API.

### Adding and updating records

#### Why Datasette is read-only by default

Out of the box, Datasette treats your SQLite database as **read-only** when serving it on the web. **This is a deliberate architectural choice:**

* **Safety for Arbitrary SQL:** Datasette allows visitors to run custom `SELECT` SQL queries directly against your database. Opening SQLite in read-only mode guarantees at the database-driver level that malicious or malformed queries cannot accidentally modify or delete your data.
* **Effortless Scaling & Caching:** Because the data isn't changing on every web request, Datasette can aggressively cache responses and scale horizontally across serverless containers or static CDN hosts without worrying about SQLite write-locks.

Write-capable plugins use separate, permission-checked write connections, so you can enable specific write workflows without making arbitrary SQL queries writable.

However, when you *do* want to add or update records, you have three options depending on your workflow:

#### Option A: From the command line (`sqlite-utils`)

For local updates or batch imports before publishing, append new records directly to your `.db` file using `sqlite-utils insert`:

```bash
# Append records from another JSON file
sqlite-utils insert library.db books more_books.json --pk=id

# Or insert a single JSON record from standard input
echo '{"id": 3, "title": "Neuromancer", "author": "William Gibson", "year": 1984}' | sqlite-utils insert library.db books - --pk=id
```

<custom-admonition type="tip">
  <p>Use <code>sqlite-utils upsert</code> instead of <code>insert</code> if you want to update existing records that share the same primary key rather than throwing an error.</p>
</custom-admonition>

#### Option B: Through a JSON API plugin

By default, Datasette 0.65.6's JSON API is read-only. To insert or upsert rows by sending structured JSON, install the [`datasette-insert` plugin](https://datasette.io/plugins/datasette-insert) and [`datasette-auth-tokens`](https://datasette.io/plugins/datasette-auth-tokens) in the same environment as Datasette:

```bash
datasette install datasette-insert
datasette install datasette-auth-tokens
```

Add this plugin configuration to `metadata.json`, merging it with any existing configuration:

```json
{
  "plugins": {
    "datasette-insert": {
      "allow": {
        "bot": "insert-bot"
      }
    },
    "datasette-auth-tokens": {
      "tokens": [
        {
          "token": {
            "$env": "INSERT_TOKEN"
          },
          "actor": {
            "bot": "insert-bot"
          }
        }
      ]
    }
  }
}
```

Choose a long, unique secret for `INSERT_TOKEN`. Set it to the same value in every terminal where you run the server or send requests. Ensure the database file is writable by the Datasette process. If Datasette is already running, stop it by pressing Ctrl+C in its terminal before restarting it with this metadata file. In macOS, Linux, and WSL:

```bash
export INSERT_TOKEN='<YOUR_RANDOM_TOKEN>'
datasette serve library.db -m metadata.json
```

In PowerShell:

```powershell
$env:INSERT_TOKEN = '<YOUR_RANDOM_TOKEN>'
datasette serve library.db -m metadata.json
```

To insert a row, send an authenticated `POST` request with a JSON object or array of objects to `/-/insert/library/books`. In another terminal on macOS, Linux, or WSL, set `INSERT_TOKEN` to the same secret used by the server, then send one object:

```bash
export INSERT_TOKEN='<YOUR_RANDOM_TOKEN>'
curl --request POST \
  --header "Authorization: Bearer $INSERT_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{"id": 4, "title": "Kindred", "author": "Octavia Butler", "year": 1979}' \
  'http://127.0.0.1:8001/-/insert/library/books'
```

Use `/-/upsert/library/books?pk=id` to insert or update rows by primary key. This simple `allow` example grants the token actor broad access to the plugin API, including inserting and updating rows, creating tables, and adding columns across writable databases. Keep the token secret and scope write access to the required database and table before exposing the API. Do not use `datasette-insert-unsafe` in production.

This is similar to `datasette-write` in that both are optional plugins that enable authorized writes, but they provide different interfaces: `datasette-insert` accepts structured JSON over HTTP and uses its own `insert:*` permissions, while `datasette-write` provides a browser interface for running SQL and uses the `datasette-write` permission. Configuring one does not authorize the other.

#### Option C: Through a web UI (plugins)

For a browser-based interface to run `INSERT` or `UPDATE` SQL statements, install [`datasette-write`](https://datasette.io/plugins/datasette-write). For editing database schemas in the browser, use [`datasette-edit-schema`](https://datasette.io/plugins/datasette-edit-schema), which restricts editing access to authenticated administrators.

<custom-admonition type="note">
  <p>If you host your database on a stateless serverless platform or via Datasette Lite, web-based writes will be lost when the container restarts or the browser refreshes. For persistent web writes in production, deploy Datasette on a server with a persistent disk volume.</p>
</custom-admonition>

### Publishing Datasette to the web

**Is Datasette exclusively published through Docker?**
**No.** While Docker is supported and popular, Datasette has built-in deployment commands and plugins for serverless platforms, PaaS providers, and even **100% static site hosting** (using WebAssembly).

Here are the main ways to publish your Datasette project:

#### One-command cloud publishing (no Docker knowledge required)

Datasette includes a `datasette publish` command that deploys your database and metadata directly to cloud providers. Under the hood, some of these build a container for you automatically without you needing to write a `Dockerfile`.

The examples install `datasette-render-markdown` in the deployment using `--install`. Replace it with a plugin you need, repeat `--install` for additional plugins, or omit it if you do not need any. Plugins installed locally are not automatically included in the deployment. The Fly.io and Vercel publishing plugins must also be installed locally to provide their respective commands.

* **Google Cloud Run** (Built-in):

  [Install and initialize the Google Cloud CLI](https://docs.cloud.google.com/sdk/docs/install-sdk), and enable billing for your project.

  ```bash
  datasette publish cloudrun library.db -m metadata.json --service=my-library --install=datasette-render-markdown
  ```

* **Fly.io** (via plugin):

  [Install `flyctl` and sign in to Fly.io](https://docs.fly.io/getting-started/launch-demo).

  ```bash
  datasette install datasette-publish-fly
  datasette publish fly library.db -m metadata.json --app=my-library --install=datasette-render-markdown
  ```

* **Vercel** (via plugin):

  [Install the Vercel CLI and sign in](https://vercel.com/docs/cli).

  ```bash
  datasette install datasette-publish-vercel
  datasette publish vercel library.db -m metadata.json --project=my-library --install=datasette-render-markdown
  ```

* **Heroku** (Built-in):

  [Install the Heroku CLI and sign in](https://devcenter.heroku.com/articles/heroku-cli).

  ```bash
  datasette publish heroku library.db -m metadata.json -n my-library --install=datasette-render-markdown
  ```

#### Publishing as a static site (zero backend server)

Because standard Datasette executes live SQL queries on the backend, it traditionally required a Python server. However, you can host a Datasette project on static hosts like **GitHub Pages, Netlify, Cloudflare Pages, or S3** using **Datasette Lite**:

* **How it works:** **Datasette Lite** is a port of Datasette that runs entirely inside the user's web browser using **WebAssembly (Pyodide)**. It downloads your `.db` file directly into the browser's memory and runs Python + SQLite client-side.

* **How to deploy it:**

  1. Upload your `library.db` (and optional `metadata.json`) to any static host, GitHub repository, or S3 bucket (ensure CORS headers are enabled if loading across domains).

  2. Point Datasette Lite to your file URLs and any compatible plugins via query parameters:

     ```text
     https://lite.datasette.io/?ref=0.65.6&url=https://example.com/path/to/library.db&metadata=https://example.com/path/to/metadata.json&install=datasette-render-markdown
     ```

  3. Alternatively, you can download the static HTML/JS bundle from the `datasette-lite` repository and host both the viewer and your `.db` file together on your own static site.

      <custom-admonition type="tip">
        <p>If you simply want to crawl a local Datasette instance and save the rendered pages as plain static HTML files without client-side SQL querying, you can also use tools like <code>wget --mirror</code> or <code>datasette-scrape</code>.</p>
      </custom-admonition>

#### Custom Docker container

If you prefer to self-host on your own VPS, Kubernetes cluster, or container registry, Datasette can generate a ready-to-run Docker image for you using `datasette package`. As with `datasette publish`, use `--install` for each plugin you want in the image:

```bash
datasette package library.db -m metadata.json --install=datasette-render-markdown -t my-datasette-image:latest
```

You can then run it anywhere Docker is supported:

```bash
docker run -p 8001:8001 my-datasette-image:latest
```

## Extending & customizing Datasette

Once you have mastered the core workflow of creating, populating, and publishing a Datasette project, you can tailor the interface and add advanced capabilities.

### Extending functionality with plugins

Datasette has a rich ecosystem of plugins that customize how data is displayed, visualized, queried, and authenticated, including interactive maps (`datasette-cluster-map`), charts (`datasette-vega`), and custom authentication (`datasette-auth-passwords`).

You can browse the full list of official and community plugins in the [Datasette Plugins Directory](https://datasette.io/plugins).

#### Install a plugin

How you install plugins depends on how you originally installed Datasette:

* **Universal method (Homebrew or `pip`):**
  Datasette provides a built-in `install` command that automatically installs plugins into the exact Python environment Datasette is using. This is the recommended method if you installed Datasette via **Homebrew**:

  ```bash
  datasette install <plugin-name>
  ```

* **Using `pip` directly (Virtual Environments):**
  If you installed Datasette inside a Python virtual environment, activate that environment and use `pip` directly. The following commands work on macOS, Linux, and WSL:

  ```bash
  source venv/bin/activate
  pip install <plugin-name>
  ```

  In native Windows PowerShell, use:

  ```powershell
  .\venv\Scripts\Activate.ps1
  python -m pip install <plugin-name>
  ```

<custom-admonition type="tip">
  <p>You can verify which plugins are currently installed in your environment at any time by running <code>datasette plugins</code>.</p>
</custom-admonition>

#### Example: Rendering Markdown to HTML

Many plugins work out-of-the-box once installed, while others are configured inside `metadata.json`. For example, if your imported JSON fields contain Markdown text, Datasette displays them as raw strings by default, but you can render them as formatted HTML using **`datasette-render-markdown`**.

<custom-admonition type="note">
  <p>If a column stores a nested JSON object rather than a plain Markdown string, you can first extract the Markdown string into a SQL view using SQLite's <code>json_extract()</code> function, and then apply the plugin to that view.</p>
</custom-admonition>

1. **Install the plugin:**

   ```bash
   datasette install datasette-render-markdown
   ```

2. **Configure `metadata.json`:**
   Add the Markdown plugin configuration under `databases.library.tables.books.plugins`, keeping the existing metadata. If you also configured the JSON API plugin, the complete file looks like this:

   ```json
   {
     "title": "My Sci-Fi Library",
     "description": "A searchable catalog of classic science fiction novels.",
     "source": "Personal Collection",
     "plugins": {
       "datasette-insert": {
         "allow": {
           "bot": "insert-bot"
         }
       },
       "datasette-auth-tokens": {
         "tokens": [
           {
             "token": {
               "$env": "INSERT_TOKEN"
             },
             "actor": {
               "bot": "insert-bot"
             }
           }
         ]
       }
     },
     "databases": {
       "library": {
         "tables": {
           "books": {
             "sort_desc": "year",
             "plugins": {
               "datasette-render-markdown": {
                 "columns": ["summary"]
               }
             }
           }
         }
       }
     }
   }
   ```

   If you didn't configure the JSON API plugin, omit the top-level `plugins` block.

3. **Optional: Extra Markdown extensions and HTML tags:**
   By default, `datasette-render-markdown` strips raw HTML tags for security. If your Markdown includes tables, fenced code blocks, or specific HTML tags, you can enable them in the same configuration block:

   ```json
   "datasette-render-markdown": {
     "columns": ["summary"],
     "extensions": ["tables", "fenced_code"],
     "extra_tags": ["img", "hr", "table", "thead", "tbody", "tr", "th", "td"]
   }
   ```

Restart Datasette (`datasette serve library.db -m metadata.json`) to see your plugin changes take effect.

### Building custom web interfaces

While Datasette's default interface is ideal for data exploration, you can customize or completely replace the web UI depending on your needs:

* **Custom CSS & JavaScript:** Inject custom stylesheets or scripts globally via `metadata.json` (`"extra_css_urls"` and `"extra_js_urls"`) alongside `--static static:path/to/static` for quick branding and layout tweaks.

* **Custom Jinja2 Templates:** Pass `--template-dir=templates` when starting Datasette to override specific views, such as the homepage (`index.html`), a database (`database-library.html`), or a table (`table-library-books.html`), and turn a standard table into a card grid or gallery.

* **Custom SQL-Backed Pages:** Install the **`datasette-template-sql`** plugin to create standalone pages (such as `/dashboard` or `/about`) inside `templates/pages/` that execute live SQL queries directly inside HTML templates.

* **Headless Frontend (React, Vue, Svelte, etc.):** Datasette's built-in `.json` endpoints provide read access to tables and custom SQL queries (for example, `/library/books.json?_shape=array`). Add the `datasette-insert` plugin to accept structured JSON writes, and Datasette can provide a read/write JSON backend for a custom single-page application.

### Integrating AI & ML workloads with `llm`

You can pair Datasette with **`llm`**, a companion CLI tool and Python library built by the same creator that also stores and operates around SQLite.

Through `llm`'s plugin ecosystem, you are not limited to commercial APIs. You can download and run **open-source / open-weights models locally** (via plugins like **`llm-gpt4all`**, `llm-ollama`, `llm-gguf`, `llm-mlx`, or `llm-sentence-transformers`) as well as use commercial API providers. For example, installing `llm-gpt4all` (`llm install llm-gpt4all`) gives `llm` access to a curated catalog of open-source models and weights that download and run directly on your CPU/GPU, with no separate inference server or API key required.

#### Pre-computing AI enrichments & embeddings via the CLI

You can install `llm` (`brew install llm` or `pip install llm`) along with open-weights or API plugins to process rows in your SQLite database completely offline or via API before publishing:

* **Compute vector embeddings for semantic search:** Use `llm embed-multi` with a local open-weights embedding model (such as `sentence-transformers/all-MiniLM-L6-v2` via `llm-sentence-transformers` or `nomic-embed-text` via `llm-ollama`) or a hosted model to store embeddings directly inside your `.db` file:

  ```bash
  # Example using a local open-weights model via llm-sentence-transformers
  llm install llm-sentence-transformers
  llm embed-multi books -d library.db \
    --sql "SELECT id, title, summary FROM books" \
    --model sentence-transformers/all-MiniLM-L6-v2 \
    --store
  ```

* **Explore your `llm` prompt history in Datasette:** A logged prompt is a model request and its response saved to `llm`'s SQLite database. By default, `llm` logs prompts and responses from both local and remote models, along with token counts when available. Before opening the logs in Datasette, run a prompt with a configured model, for example `llm prompt --log "Hello"`. The `--log` option saves the prompt even if default logging is disabled. Then launch Datasette on the log database:

  ```bash
  datasette "$(llm logs path)"
  ```

#### Running live AI workloads on the web

When serving Datasette on a Python-backed host (such as a VPS, Docker container, Cloud Run, or Fly.io), the **`datasette-llm-embed`** plugin exposes a custom SQL function (`llm_embed('model', 'search phrase')`) inside Datasette's SQL editor, enabling visitors or API clients to run live semantic similarity searches against pre-computed embeddings.

<custom-admonition type="note" title="Running live AI inferences">
  <p>Live AI inference requires a Python backend, with enough CPU/GPU/RAM if running open-weights models directly on the server. If you publish statically via <strong>Datasette Lite</strong>, run <code>llm</code> locally with open-weights or hosted models to pre-compute AI summaries, tags, or embeddings into your <code>.db</code> file beforehand so visitors can browse and search the results client-side.</p>
</custom-admonition>
