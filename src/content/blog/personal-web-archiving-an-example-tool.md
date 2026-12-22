---
title: "Personal web archiving: an example tool"
date: 2027-01-29
tags:
  - web archiving
  - personal archiving
  - otter
  - browsertrix
  - replayweb.page
---

The web often feels permanent until the moment a page you rely on disappears. Articles move to new addresses, site redesigns break old links, platforms shut down, and independent sites quietly go offline.

Public efforts like the Internet Archive's Wayback Machine do invaluable work preserving the web at scale, but relying on them alone is not always enough. You cannot always know whether a specific page will be archived, when a snapshot might happen, or if it will remain available when you need it most.

Personal web archiving puts that control back in your hands. Instead of saving a fragile bookmark and hoping a page stays online, you can create a local, self-contained copy of the web content that matters to you, whether it is research material, technical documentation, a meaningful essay, or a record of your own work. Because those copies live on your own machine, you can revisit them whenever you like, even completely offline.

This guide explains personal web archiving with [**Otter**](https://github.com/caraya/otter), an open-source desktop and command-line tool. It shows you how to capture web pages, check and replay the resulting WACZ archives, and understand the limits and tradeoffs of the workflow.

## What is Otter?

**Otter** is a personal web archiving tool. You give it a web address, and it saves either a single page or a small collection of linked pages into a portable, self-contained archive file called a **WACZ** (short for **Web Archive Collection Zipped**, a standard zip-based format for packaging web archives, [version 1.1.1](https://specs.webrecorder.net/wacz/1.1.1/)). Whenever you want to revisit what you saved, you can open that file in Otter's desktop viewer without needing an internet connection.

Rather than reinventing the wheel, Otter brings together two trusted open-source tools under one roof:

* **Capturing pages:** Otter uses [**Browsertrix Crawler**](https://crawler.docs.browsertrix.com/) (running inside Docker) to open pages in an automated browser and bundle everything it sees into a WACZ file.
* **Viewing archives:** Otter uses [**ReplayWeb.page**](https://replayweb.page/) inside a dedicated desktop window to reconstruct and display your saved pages locally.

You can use Otter in two ways:

1. **The macOS Desktop App**, which gives you familiar file pickers, status notifications, and a built-in offline viewer.
2. **The Command-Line Tool (CLI)**, which is handy if you prefer working in a terminal or running scripted captures and quick archive checks.

Here is what this guide covers:

* **What Otter is** and how it combines existing open-source tools to capture and replay web pages.
* **Desktop app vs. command-line workflows**, along with what you need installed to get started.
* **How capturing works**, including the difference between saving a single page and crawling a small set of linked pages.
* **Checking and viewing archives offline** in an isolated desktop viewer.
* **Practical limitations and safety** so you know what to expect before you start archiving.
* **Cross-platform possibilities**, looking at what it takes (and the tradeoffs involved) to build an Electron app like Otter for Windows, macOS, and Linux.
* **Testing and licensing** considerations for using and distributing Otter.

## Desktop app vs. command line

* **macOS Desktop App:** Designed for everyday use, with standard folder and file pickers, upfront checks for duplicate file names, and helpful toast notifications (progress updates while capturing, persistent alerts for errors, and brief confirmation messages that pause if you hover over them). You can only run one capture at a time, and finished captures stay saved on disk until you choose to open them.

* **Command-Line Tool:** Best if you like working in a terminal or automating your workflow, letting you run captures (with custom crawl limits) and print out an archive's manifest and page list as JSON.

For setup instructions, exact terminal commands, and macOS packaging steps, visit the [Otter repository on GitHub](https://github.com/caraya/otter).

## What you need to get started

* **Operating System:** The desktop app is built for **macOS**. The command-line tool works anywhere running **Node.js 22 or newer**.
* **A Note on Node.js Versions:** Otter's automated tests use Node 26 LTS.
* **Docker Desktop:** You need Docker Desktop running in the background to capture pages, and it must have permission to access the folder where you save your archives.
* **Internet Access:** You need an internet connection to install Otter and capture live pages. Once a page is saved, viewing it works completely offline.
* **App Signing:** While you can package Otter as a standalone macOS app, it is not currently signed, notarized, or available on the Mac App Store. Because of this, macOS Gatekeeper may show a warning or block the packaged app from opening until you allow it.

## Capturing web content

When you start a capture, Otter checks that your web address is a standard `http://` or `https://` link (without embedded usernames or passwords) and that your chosen file name ends in `.wacz`. It then launches a fresh, automated browser via Docker (downloading the `webrecorder/browsertrix-crawler:1.15.0` image the first time you run it) to visit the page and build the archive in a temporary folder.

Once the capture wraps up, Otter verifies that the file contains at least one saved page, moves the finished archive to your chosen location, and cleans up its temporary workspace.

Otter gives you two ways to capture:

| Option | Single-Page Mode (Default) | Crawl Mode |
| ----- | ----- | ----- |
| **What it saves** | Only the exact page you entered. | The starting page plus linked pages it discovers along the way. |
| **Built-in limits** | 1 page. | Up to **50 pages** (including the starting page), **5 links deep**, **30 minutes**, and **10 MiB** of web data by default (all adjustable). |
| **Where it stays** | Just the starting page. | **Origin** (default: stays on the exact same site address) or **Host** (treats HTTP/HTTPS and `www` versions as the same site). |
| **Site rules & errors** | Standard single-page capture. | Respects `robots.txt` page rules, tracks skipped pages, and flags broken pages (HTTP 4xx/5xx errors). |
| **If a limit is reached** | Stops and reports an error if something goes wrong. | If the crawler reports a time or size limit, Otter attempts to save a usable archive as **partial**. If no usable archive is produced, capture fails. Page and depth limits can be reported as completed. |
| **Summary report** | None. | Saves a readable report (`<archive.wacz>.report.json`) next to your archive listing your settings, why the crawl stopped, and any failed, skipped, or uncertain URLs. |

### Capture with the desktop app

On macOS, with Docker Desktop running, download or clone the [Otter repository](https://github.com/caraya/otter). In a terminal, open the repository directory, install its dependencies, and start the app:

```sh
npm install
npm start
```

1. Enter the address of a page you have permission to preserve in **Page URL**.
2. Leave **Capture mode** set to **Single page**, or choose **Crawl linked pages** and adjust the crawl settings.
3. Select **Capture page** (or **Crawl site** for a crawl), then choose a destination folder.
4. Enter a new filename ending in `.wacz` and select **Save archive**. Otter shows a notification when the capture finishes or if it encounters an error.
5. To check the result, select **Choose a WACZ file** and open the saved archive in the viewer.

### Capture from the command line

With Docker Desktop running, download or clone the [Otter repository](https://github.com/caraya/otter), open its directory in a terminal, and run `npm install`. To capture one page, run:

```sh
node bin/otter.js capture https://example.com/ example.wacz
```

Replace the example URL with a page you have permission to preserve. The command saves `example.wacz` in the current directory and reports the saved path and number of archived pages. Choose a new output filename if it already exists.

To crawl linked pages instead, use `--crawl`:

```sh
node bin/otter.js capture https://example.com/ site.wacz --crawl --scope origin --pages 50 --depth 5 --minutes 30 --megabytes 10
```

This example uses the default crawl limits shown above. A completed crawl also writes `site.wacz.report.json` next to the archive. To inspect the archive's manifest and page list, run `node bin/otter.js inspect site.wacz`; use the desktop viewer to check how the pages look.

**A few helpful things to keep in mind:**

* **Limits are gentle guidelines:** The time and size limits tell the crawler when to wrap up, so the final archive size or elapsed time may exceed the configured limits.

* **Scope is not a strict wall:** If your starting link redirects somewhere else, the crawler may follow it before checking the scope, and saved pages can still pull in images, fonts, or scripts hosted on other domains.

* **Your existing files stay safe:** Otter never overwrites an existing `.wacz` file or crawl report. In the desktop app, it checks for name conflicts ahead of time and asks you to pick a new name if needed. In the command-line tool, a name conflict will simply stop the file from being saved at the end.

* **Helpful error summaries:** If something goes wrong during a capture, Otter looks at the recent log output to surface the most relevant error messages so you are not left guessing.

## Checking and viewing your archives

### Quick archive checks

Before Otter saves a new capture, opens a file for viewing, or runs its command-line `inspect` command, it performs a quick sanity check on the `.wacz` file. It makes sure the essential pieces are present (the manifest, the page list, the archived web data, and the index) and that the metadata files are reasonably sized (under 16 MiB each).

This check confirms that the file has the right basic structure, though it is not a deep, formal validator (it does not verify file hashes or inspect every individual resource inside).

### Offline viewing in the desktop app

Viewing archives is built into the macOS desktop app. When you select a `.wacz` file to open:

1. Otter runs its quick check on the archive.
2. It starts a temporary, private local server on your own machine (reachable only on your computer, using a randomized address) so the viewer can efficiently read just the pieces of the archive it needs.
3. A separate, isolated viewer window opens to display the saved site using ReplayWeb.page. You can even open multiple archives at once in different windows.
4. To keep your browsing strictly offline, the viewer blocks outside internet requests and prevents pop-up windows, so missing items cannot quietly load from the live web.
5. As soon as you close the viewer window, Otter shuts down the temporary server and closes the file.

## Good things to know (limitations & safety)

* **Fresh browser, no logins:** Every capture starts in a clean, automated browser with no saved logins, cookies, or browser extensions. Pages that require signing in, scrolling, clicking around, or waiting for delayed content may not capture completely.
* **Complex web features:** Interactive web apps, live APIs, forms, streaming video, DRM-protected media, and sites with strict bot protection may not save or play back as expected.
* **Always review your captures:** A completed capture simply means Otter saved a valid archive with at least one page, not that every image or script made it in. Crawl reports summarize page results rather than individual page assets, so it is always worth opening your archive in the viewer to check how it looks.
* **Features not yet included:** Otter does not currently offer offline capturing, a percentage progress bar, a mid-capture cancel button, multi-URL capture lists, or the ability to pause and resume a crawl.
* **Third-party archives:** ReplayWeb.page can open many WACZ files created by other tools, though not every archive is guaranteed to work (remote archive URLs and very large ZIP64 files have not been verified).
* **Privacy and safety:** Even though Otter isolates the viewer window and blocks outside internet requests, the temporary viewer server is active locally while a window is open. **Do not assume the viewer makes untrusted archives completely safe.** Keep in mind that web archives can also contain private or sensitive information, so store and share them thoughtfully, and only archive sites you have permission to preserve (following `robots.txt` alone does not cover every site's terms of use).

## Cross-platform potential with Electron

Because Otter's desktop app is built with **Electron**, the underlying framework can package desktop apps for **Windows, macOS, and Linux** from a single shared codebase. Right now, Otter is only configured, tested, and packaged for macOS, though extending it to other operating systems is possible with some additional work.

### What it takes to build cross-platform versions

* **Packaging Configuration:** You need to add build targets and installer formats for each operating system (such as `.exe` or `.msi` installers for Windows, `.app` or `.dmg` packages for macOS, and `.AppImage` or `.deb` packages for Linux).

* **Native Build Environments:** While some cross-compiling is possible, packaging Electron apps reliably usually requires building on each target operating system (either on separate machines or through automated cloud build services like GitHub Actions). In particular, macOS packages generally need to be built on macOS.
* **Code signing:** Requirements vary by platform and distribution method. For distribution outside the Mac App Store, current macOS versions generally require a Developer ID signature and Apple notarization; requirements differ on older macOS versions. On Windows, signing identifies the publisher, but SmartScreen may still warn users until the app or publisher establishes a reputation. Linux signing requirements depend on the distribution and package format.
* **Docker on Each Platform:** Anyone capturing pages on Windows or Linux would still need Docker (Docker Desktop on Windows, or Docker Engine on Linux) installed, running, and permitted to share local folders with containers.

### Limitations of the process

* **Operating System Quirks:** File paths, folder permissions, and how Docker shares local directories behave differently across Windows (including WSL2), macOS, and Linux. Launching Docker and passing file paths reliably would need extra testing and adjustments on each platform.

* **App Size and Memory:** Every packaged Electron app bundles its own Chromium browser engine and Node.js runtime. This makes cross-platform apps consistent in appearance, though the installers are relatively large and use more memory than lightweight native apps.

* **Ongoing Maintenance:** Supporting multiple operating systems means testing updates, file dialogs, and installer behavior across every platform, and setting up automatic updates or app store distribution adds extra complexity and cost.

* **Not Built In Today:** Because Otter currently focuses on macOS, Windows and Linux support is not available out of the box and would need to be added and verified separately.

## Testing & licensing

* **Automated Tests:** Otter includes automated tests covering link validation, basic archive checks, file range reading, desktop notifications, and simulated CLI captures. It does not currently run live end-to-end web captures or automated tests on the desktop viewer window.
* **Open-Source Licenses:** Both **ReplayWeb.page** and **Browsertrix Crawler** are licensed under **AGPL-3.0-or-later**. If you plan to redistribute Otter or build a public app on top of it, be sure to review those licenses and their source-sharing requirements first.

## Conclusion

Personal web archiving gives you a practical way to preserve the pages that matter instead of relying on someone else to keep them available. Otter demonstrates how existing open-source tools can be combined into a self-contained desktop and command-line workflow for capturing, checking, and viewing web archives.

Before you start, consider which pages you have permission to preserve, how you will store and protect the resulting archives, and which limitations may affect the content you capture. With clear boundaries and realistic expectations, Otter can help you build a small, useful archive that remains accessible without a live internet connection.
