---
title: "The myth of the unique web (and how to break the mold)"
date: 2027-01-20
tags:
  - web design
  - CSS
  - frontend development
---

If you blur your eyes while scrolling through a dozen websites launched this year, you might struggle to tell a fintech startup apart from a specialty coffee roaster or a dry-cleaning service. In his essay [*The Web Is Losing Its Personality*](https://ishadeed.com/article/web-personality/), Ahmad Shadeed demonstrates this exact phenomenon: strip away the logo and swap a couple of brand colors, and the underlying skeleton of the modern web is virtually identical.

It is tempting to blame generative AI for this sudden sea of sameness. Yet if we zoom out and look at the history of web development, a more uncomfortable truth emerges: **websites have almost always converged on a uniform look.** Every major leap in web tooling has traded bespoke friction for speed and predictability, and every era has paid for that convenience with a slice of its personality.

This post briefly traces why our tools have always pulled the web toward the median, looks at why one-shot AI prompting makes that gravity worse, and lays out a **practical builder's playbook** for designers and developers. When anyone can spin up a polished, generic site in seconds, sameness stops feeling "safe" and starts signaling a lack of care. By combining modern CSS, expressive design systems, and knowledge-driven AI agents, we can build sites that actually look like they belong to the people behind them.

## Why the web keeps converging on the same look

The pull toward uniformity isn't a modern bug, but a recurring pattern baked into how the web evolved:

### The browser-default web (1991–1998)

Designed at CERN as a text-first data exchange format ([Berners-Lee, 1989](https://www.w3.org/History/1989/proposal-msw.html)), early HTML had no styling language at all (CSS didn't arrive until December 1996, and even `<img>` was bolted on ad hoc by Mosaic in [1993](http://1997.webhistory.org/www.lists/www-talk.1993q1/0182.html)). Before styling standards existed, browser defaults dictated how early landmarks like [Amazon (1995)](https://www.webdesignmuseum.org/early-websites/amazon-1995) and [Google (1998)](https://www.webdesignmuseum.org/exhibitions/google-1998) looked, while the early-to-mid 1990s browser wars fractured everything else behind "Best viewed with..." badges.

<figure>
  <img src="https://res.cloudinary.com/dfh6ihzvj/image/upload/c_scale,w_500/f_auto,q_auto/amazon-1995?_a=BAMAROX20" alt="Amazon's 1995 homepage uses a dense, left-aligned stack of text and links rather than a designed grid">
  <figcaption>Amazon website, circa 1995. Image from the <a href="https://www.webdesignmuseum.org/early-websites/amazon-1995">Web Design Museum</a>; additional snapshots are available from the <a href="https://web.archive.org/web/19981201000000*/http://amazon.com">Wayback Machine</a>.</figcaption>
</figure>

<figure>
  <img src="https://res.cloudinary.com/dfh6ihzvj/image/upload/c_scale,w_500/f_auto,q_auto/google-1998" alt="Google's 1998 homepage centers a logo, search field, and buttons in a sparse browser-default layout">
  <figcaption>Google website, circa 1998. Image from the <a href="https://www.webdesignmuseum.org/exhibitions/google-1998">Web Design Museum</a>; additional snapshots are available from the <a href="https://web.archive.org/web/19981201000000*/http://google.com">Wayback Machine</a>.</figcaption>
</figure>

Even though there were no 12-column grids yet, early web layouts were still constrained by the limitations of browser defaults and the ad hoc styling techniques designers employed.

The Space Jam website from 1996 used the same basic web technologies available to other early sites, yet its imagery and organization gave it a distinct identity.

<figure>
  <img src="https://res.cloudinary.com/dfh6ihzvj/image/upload/c_scale,w_500/f_auto,q_auto/space-jam-1996?_a=BAMAROX20" alt="Space Jam's 1996 homepage uses a dark star field and scattered image-based links for a distinctive, non-grid composition">
  <figcaption>Space Jam website, 1996. Image from the <a href="https://www.webdesignmuseum.org/all-websites/space-jam-1996">Web Design Museum</a>; additional captures are available from the <a href="https://web.archive.org/web/20210831100436/https://www.spacejam.com/1996/">Wayback Machine</a>.</figcaption>
</figure>

### From golden age chaos to column grids (1997–2008)

Designers briefly broke free with table-sliced graphics and Flash during the early-2000s [Golden Age of Web Design](https://www.webdesignmuseum.org/golden-age-of-web-design) (think [Afterlab](https://www.webdesignmuseum.org/gallery/afterlab-in-2000) or [Cubadust](https://www.webdesignmuseum.org/gallery/cubadust-2004)). When the [CSS Layout Pioneers](https://www.webdesignmuseum.org/css-layout-pioneers), including [Wired News (2002)](https://www.webdesignmuseum.org/css-layout-pioneers/wired-news-2002), [Mezzoblue (2003)](https://www.webdesignmuseum.org/css-layout-pioneers/mezzoblue-in-2003), and [Jeffrey Zeldman Presents (2004)](https://www.webdesignmuseum.org/gallery/jeffrey-zeldman-presents-in-2004), replaced tables with semantic CSS, nearly all of them converged on clean 2- and 3-column layouts. Because CSS floats were fragile across browsers, Blueprint CSS and the 960 Grid System codified those habits into reusable column scaffolds.

<figure>
  <img src="https://res.cloudinary.com/dfh6ihzvj/image/upload/c_scale,w_500/f_auto,q_auto/afterlab-2000?_a=BAMAROX20" alt="Afterlab's 2000 homepage uses experimental image placement and overlapping graphic elements instead of a regular content grid">
  <figcaption>Afterlab website, circa 2000. Image from the <a href="https://www.webdesignmuseum.org/gallery/afterlab-in-2000">Web Design Museum</a>; additional snapshots are available from the <a href="https://web.archive.org/web/20001201000000*/http://www.afterlab.com">Wayback Machine</a>.</figcaption>
</figure>

<figure>
  <img src="https://res.cloudinary.com/dfh6ihzvj/image/upload/c_scale,w_500/f_auto,q_auto/wired-2002" alt="Wired News 2002 homepage organizes navigation, headlines, and stories into a structured multi-column editorial grid">
  <figcaption>Wired News website, circa 2002. Image from the <a href="https://www.webdesignmuseum.org/css-layout-pioneers/wired-news-2002">Web Design Museum</a>; additional snapshots are available from the <a href="https://web.archive.org/web/20021201000000*/http://www.wired.com">Wayback Machine</a>.</figcaption>
</figure>

<figure>
  <img src="https://res.cloudinary.com/dfh6ihzvj/image/upload/c_scale,w_500/f_auto,q_auto/jeffrey-zeldman-2004" alt="Jeffrey Zeldman Presents' 2004 homepage aligns editorial content in clean columns with restrained typography and spacing">
  <figcaption>Jeffrey Zeldman Presents website, circa 2004. Image from the <a href="https://www.webdesignmuseum.org/gallery/jeffrey-zeldman-presents-in-2004">Web Design Museum</a>; additional snapshots are available from the <a href="https://web.archive.org/web/20041201000000*/http://www.zeldman.com">Wayback Machine</a>.</figcaption>
</figure>

### The responsive framework era (2011–2016)

Smartphones killed fixed desktop canvases, while cross-browser quirks remained a daily headache, the exact pain [jQuery](https://jquery.com/) was built to smooth over (collapsing IE vs. Netscape/W3C branching like `attachEvent`/`addEventListener` and `ActiveXObject`/`XMLHttpRequest` into `.on()` and `$.ajax()`). Early versions of [Bootstrap](https://getbootstrap.com/) and [Foundation](https://get.foundation/) depended on jQuery for interactive components and evolved from CSS resets into increasingly standardized, responsive grid systems. Bootstrap began with a fixed-width 16-column layout before moving toward a responsive 12-column grid and later a mobile-first approach, while Foundation launched with responsiveness built in and developed its own 12-column system. Flagship sites on the [Bootstrap Expo](https://expo.getbootstrap.com/) and [Foundation Brands Showcase](https://get.foundation/showcase/brands.html) proved customization was possible, but for most teams, overriding defaults risked regressions, cementing the sticky-nav, hero-banner, 3-column-feature formula.

### Components and the kit economy (2016–present)

[React](https://react.dev/), [Vue](https://vuejs.org/), and [Svelte](https://svelte.dev/) shifted us from pages to reusable components. Component libraries such as [Material UI](https://mui.com/) and [shadcn/ui](https://ui.shadcn.com/) built on that model.

Separately, [Tailwind CSS](https://tailwindcss.com/) provided a system for styling HTML with utility classes, while [Tailwind UI](https://tailwindcss.com/plus) turned those patterns into ready-made components. Taken together, these shared spacing, shadow, and component primitives (often modeled on a handful of admired SaaS brands like Linear) gave the modern web a sleek, unmistakable uniform look.

### Design systems and the assembly-line trap

As Brad Frost argues in [*Atomic Design*](https://atomicdesign.bradfrost.com/chapter-1/), multi-device reality forced us to *"create design systems, not pages."* Modularity is essential, but Frost's own Henry Ford assembly-line analogy (*"more uniform, more reliable, safer cars"*) captures the risk. When teams confuse **consistency** with **uniformity**, their design systems turn into reskinned headless defaults locked inside rigid 12-column wrappers, sanding off brand character in the name of standardization.

## Enter AI: one-shot clichés vs. encoded craft

If Bootstrap and Tailwind made sameness easy, Large Language Models (LLMs) have made it instantaneous, at least when used at their most superficial level.

Because LLM training data is inevitably a snapshot of an earlier web, it can overrepresent design trends that were widespread when the data was collected, including templates, UI kits, shadcn blocks, and SaaS clones. Without current references or specific direction, a vague one-shot prompt can lead a model to reproduce those familiar patterns. As Shadeed catalogs, the output is full of dead giveaways: 🚀 eyebrow pills, left-to-right gradient headlines, floating gradient blobs, blur-in scroll animations, repetitive *"No fluff. No hidden fees."* subcopy, and subtle craft failures like box shadows clipped by `overflow: hidden` or unstyled `<select>` arrows.

Stopping there, however, misses the bigger picture. **The web isn't losing its identity because AI exists, but because teams settle for stale references and unguided, one-shot prompts instead of encoding real design craft into their workflows.**

One-shot prompting is the floor of working with LLMs, not the ceiling. When we move from single prompts to **specialized agents backed by curated collections of design best practices**, the equation flips:

* **Encode domain knowledge** (typographic hierarchy, editorial grids, accessibility standards, and explicit anti-patterns) into persistent agent skills and reference files.
* **Split generation from critique** by pairing implementation agents with an audit agent that checks rendered layouts against your craft bar.
* **Use taste as leverage** so AI accelerates *your* standards rather than reproducing the internet's average.

## The counterpoint: going beyond 12 columns

In [Beyond 12 Columns: Designing Layouts With Personality](https://css-tricks.com/beyond-12-columns/), Andy Clarke offers the clearest counterpoint to web uniformity: **our layouts look the same not because of our tools, but because of our habits.**

Twelve-column grids are useful, but reaching for them automatically narrows what a page can be before you have even asked what a brand stands for. Clarke argues for starting with **content and personality first**, then choosing a grid that serves the story:

* **Modular grids:** Add horizontal rows to your vertical columns so elements can span across intersecting modules, giving a hero image or display headline dramatic scale while tucking metadata into a single module.
* **Compound grids:** Overlay two different grids on the same page (for example, combining a 2-column grid with a 3-column grid, or mixing 4- and 5-column structures). You keep an underlying mathematical rhythm across the site while giving different pages distinct compositions.

As Clarke puts it, *consistency doesn't mean making everything look the same.*

## The builder's playbook: modern CSS, design systems, and AI agents

We have the most expressive layout and styling platform in the history of the web. Working with design systems and LLMs doesn't mean surrendering that platform, but rather codifying expressive patterns so both humans and agents reach for them naturally. Here is how to put that into practice.

### 1. Build modular and compound grids in modern CSS

You don't need a framework (or a 12-column wrapper) to build structured, asymmetric layouts. Consider Clarke's classic **2-column + 3-column compound grid**: when you overlay halves (0%, 50%, 100%) with thirds (0%, 33.3%, 66.7%, 100%), their intersecting lines naturally create four tracks in a `2fr 1fr 1fr 2fr` proportion.

Paired with **container queries** and **subgrid**, that compound layout becomes a self-contained, responsive component that adapts to *where* it is placed, not just the viewport width:

```css
/* The container owns the query; the stage and its items form the inner grid. */
.editorial-container {
  container-type: inline-size;

  .editorial-stage {
    display: grid;
    gap: clamp(1rem, 2.5vw, 2.25rem);

    @container (min-width: 52rem) {
      /* Intersecting 2-col and 3-col tracks: 33.3% | 16.7% | 16.7% | 33.3% */
      grid-template-columns: 2fr 1fr 1fr 2fr;
      grid-auto-rows: minmax(10rem, auto);

      /* Lead story spans two-thirds (3 tracks) and two rows for drama */
      .editorial-lead {
        grid-column: 1 / 4;
        grid-row: 1 / 3;
        display: grid;
        grid-template-rows: subgrid; /* Aligns headline & media to parent tracks */
      }

      /* Pull-quote or metadata tucks neatly into the narrow outer track */
      .editorial-aside {
        grid-column: 4 / 5;
        grid-row: 1 / 2;
      }

      /* Secondary feature flips the balance on the next band */
      .editorial-secondary {
        grid-column: 2 / 5;
        grid-row: 3 / 4;
      }
    }
  }
}
```

In the markup, `.editorial-stage` is inside `.editorial-container`, and the lead, aside, and secondary elements are children of `.editorial-stage`.

```html
<div class="editorial-container">
  <section class="editorial-stage" aria-label="Featured stories">
    <article class="editorial-lead">
      <h2>Lead story</h2>
      <img src="/images/your-lead-story.webp" alt="">
    </article>

    <aside class="editorial-aside">
      <p>Pull quote or related metadata</p>
    </aside>

    <article class="editorial-secondary">
      <h3>Secondary story</h3>
      <p>Supporting summary</p>
    </article>
  </section>
</div>
```

Replace `/images/your-lead-story.webp` with the path to your own lead-story image.

With native CSS, you get an art-directed composition with built-in proportional harmony.

### 2. Bake expressive primitives into your design system

If your design system only ships `<Container>` and `<Grid cols={12}>`, every developer and AI agent using it will produce the same stacked rows. Instead, expose **story-driven layout primitives** and context-aware CSS hooks so distinctiveness is the path of least resistance.

Using custom properties and `:has()`, a single design-system primitive can shift its geometry based on the content placed inside it:

```css
/* Design system primitive: an asymmetric feature band */
.ds-band {
  --band-gap: var(--space-lg, 2rem);
  --band-split: 1.618fr 1fr; /* Golden-ratio default instead of 50/50 */

  display: grid;
  gap: var(--band-gap);
  align-items: start;
}

@media (min-width: 48rem) {
  .ds-band {
    grid-template-columns: var(--band-split);
  }

  /* Context-aware layout: if the band contains a pull-quote, switch to a 3-track modular split */
  .ds-band:has(> [data-slot="pullquote"]) {
    grid-template-columns: 2fr 1fr 1.5fr;
  }

  /* Flip visual rhythm via semantic data attributes, not ad-hoc utility overrides */
  .ds-band[data-rhythm="editorial-reverse"] {
    grid-template-columns: 1fr 1.618fr;
  }
}
```

By encoding proportional ratios (`1.618fr 1fr`, `2fr 1fr 1fr 2fr`), fluid type scales (`clamp()`), and `:has()` content hooks into your tokens and primitives, you preserve readability while giving product teams genuine compositional range. Other accessibility requirements still need their own semantic, keyboard, contrast, and screen-reader checks.

### 3. Ship design skills and critique checklists for your AI agents

When working with coding agents (Claude Code, Cursor, custom MCP workflows, etc.), stop describing aesthetics from scratch in every chat. Instead, keep a version-controlled **design skill** alongside your codebase that tells agents *how* your team builds and *what* clichés to reject:

```markdown
# Skill: brand-first editorial layout (`design-craft.skill.md`)

## Layout and modern CSS rules
- Do NOT default to a centered hero + 3-column icon card grid.
- Start from the content hierarchy: propose either a modular grid (spanning rows & columns) or a compound grid (e.g., `2fr 1fr 1fr 2fr`).
- Use native CSS Grid, `subgrid`, `@container` queries, and fluid `clamp()` typography.
- Use design-system tokens and `.ds-band` primitives before inventing one-off utility classes.

## Explicit anti-patterns (fail audit if present)
- Pill-shaped eyebrow badges with emojis (especially 🚀) above H1s.
- Left-to-right gradient text on headlines or animated floating background blobs.
- Generic "No fluff. No hidden fees." copywriting patterns.
- Clipped box-shadows caused by `overflow: hidden` on card containers.
- Unstyled `<select>` menus with arrows jammed against the right border.
```

Then pair that skill with a **two-agent loop**:

1. **Builder agent:** Reads the content wireframe, brand notes, and `design-craft.skill.md` to implement the semantic HTML and modern CSS.
2. **Critique agent:** Reviews the generated code (and rendered screenshot, if using a browser tool) strictly against the anti-patterns and accessibility rules, flagging clipped shadows, generic tropes, or flat hierarchy before a human even opens the PR.

### 4. Keep human judgment at the center

Tools (whether CSS Grid, design systems, or agent workflows) are multipliers, not substitutes for taste. Start every meaningful page the way both Shadeed and Clarke recommend: **content first, in plain text or rough sketches**, before opening a generator. Ask what the brand actually feels like in the physical world. Decide *why* a coffee roaster's hero should echo the tactile fold of a paper bag, or *why* an editorial brand deserves an asymmetric compound grid. Once a human sets that direction, modern CSS and well-trained agents let you execute it with speed and precision.

## Reclaiming the craft

The real danger isn't using a 12-column grid, a design system, or an AI workflow, but **letting familiarity make choices for us.** None of this means being different for difference's sake (users still rely on clear hierarchy, predictable navigation, and accessible interactions). It means extending deliberate craft beyond layout grids to the colors we choose, the typography we pair, and the imagery we commission.

If you want a concrete place to start on your next project, read Andy Clarke's [*Beyond 12 Columns*](https://css-tricks.com/beyond-12-columns/) and pick a single section to break out of your default stack. Swap one 3-column card row for a modular or compound CSS Grid, add an expressive layout primitive to your design system, or write your first anti-pattern checklist for your coding agent.

Gravity isn't destiny. We no longer have to fight browser quirks with spacer GIFs or float hacks just to build a memorable page, nor do we have to settle for prompt-generated templates. We have everything we need to make deliberate choices and build websites that look and feel like they belong to the people and companies behind them, and no one else.
