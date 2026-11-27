# Rheumatology Digest — Project Context

A Hugo + PaperMod static site by Dr. Sree Hari Reddy MD (consultant rheumatologist, Kurnool). Educational rheumatology content — daily clinical write-ups built around an infographic + concise summary, expanded over years into a permanent searchable archive. Currently distributed via WhatsApp; this site is the canonical web home.

## Stack

- **Generator:** Hugo extended **v0.161.1** (pinned in `.github/workflows/hugo.yml` via `HUGO_VERSION`)
- **Theme:** [PaperMod](https://github.com/adityatelange/hugo-PaperMod), installed as a **git submodule** at `themes/PaperMod`
- **Source:** [`sreeharidr/rheumatology-digest`](https://github.com/sreeharidr/rheumatology-digest) (public)
- **Build & host:** **GitHub Pages** via GitHub Actions workflow (`.github/workflows/hugo.yml`). Cloudflare Pages was tried first and abandoned due to build issues; migration back is trivial if needed.
- **DNS:** Cloudflare (DNS-only / gray cloud — not proxied). Four `A` records on the apex pointing at GitHub Pages IPs (`185.199.108–111.153`) + a `CNAME` for `www` → `sreeharidr.github.io`.
- **Live URL:** **https://rheumatologydigest.org/** (apex, HTTPS-enforced, Let's Encrypt cert via GitHub Pages). `www.` redirects to apex; old `sreeharidr.github.io/rheumatology-digest/` also redirects.
- **Search Console:** verified for `rheumatologydigest.org` (domain property) via Cloudflare↔Google OAuth integration. Sitemap submitted at `/sitemap.xml`.
- **Analytics:** GoatCounter (`rheumatology-digest.goatcounter.com`), JS pixel injected in `layouts/partials/extend_head.html`, **production builds only** (so `hugo server` doesn't pollute stats).

## Repo layout

```
.
├── .claude/skills/
│   └── run-rheumatology-digest/    # Skill: build/serve/screenshot/validate the site
│       ├── SKILL.md                # Agent-facing man page (auto-loads on "run/build/screenshot the site")
│       └── driver.mjs              # Zero-dep Node driver — see "Automated pre-push check"
├── .github/workflows/hugo.yml      # Build + deploy on push to main
├── archetypes/
│   ├── default.md                  # Default Hugo template — only used for content outside posts/, cases/ and videos/
│   ├── posts.md                    # IMPORTANT — used by every `hugo new content posts/...`
│   ├── cases.md                    # IMPORTANT — used by every `hugo new content cases/...`. Case schema: tags only (NO categories), no cover block, + a first gated section with a filled-in {{< case-mcq >}} skeleton.
│   └── videos.md                   # IMPORTANT — used by every `hugo new content videos/...`. Video schema: tags only (NO categories), cover = thumbnail.jpg (`hiddenInSingle: true` so it is not shown twice, still used for og:image), a `video:` block (id/series/episode/seconds/uploaded), and a `{{< video >}}` + TL;DR skeleton.
├── content/
│   ├── about.md                    # About & Disclaimer — educational/non-commercial framing, copyright statement, medical disclaimer, takedown contact. Linked from nav + every page footer.
│   ├── archives.md                 # Stub for PaperMod's archives layout
│   ├── search.md                   # Stub for PaperMod's search layout
│   ├── posts/                      # Daily clinical write-ups (page bundles)
│   │   ├── welcome.md              # Legacy single-file post
│   │   └── YYYY-MM-DD-<slug>/      # Date-prefixed convention for new posts
│   │       ├── index.md
│   │       └── infographic.png
│   ├── cases/                      # Interactive case-based learning (page bundles)
│   │   ├── _index.md               # Section landing page front matter
│   │   └── YYYY-MM-DD-<slug>/      # One folder per case
│   │       └── index.md            # Markdown body with {{< case-mcq >}} shortcodes
│   └── videos/                     # Video episodes with a written summary to read (page bundles)
│       ├── _index.md               # Section landing page front matter
│       └── YYYY-MM-DD-<slug>/      # One folder per episode
│           ├── index.md            # {{< video >}} + TL;DR + written summary
│           └── thumbnail.jpg|png   # The user's own YouTube thumbnail — facade image AND og:image (cover.image must name the real extension)
├── layouts/
│   ├── cases/
│   │   └── single.html             # Custom layout for interactive cases — wraps each H2 in a gated <section>, hides all but the first, reveals next on MCQ Continue. Inlines the gating + MCQ JS.
│   ├── list.html                   # Override of PaperMod's list.html — single change: injects an eyebrow badge ("Interactive case" / "Video") for entries from the `cases` / `videos` sections. Used by homepage (mixed feed) and the section lists.
│   ├── partials/
│   │   ├── extend_head.html        # Meta-description length guard + GoatCounter (prod only) + ALL site-wide CSS (share row, case UI, home hero/cards, mobile WhatsApp bar)
│   │   ├── extend_footer.html      # Site-wide disclaimer line + includes whatsapp-bar.html
│   │   ├── home_info.html          # Override — homepage hero (eyebrow, title, tagline) + 4 colour-coded section cards (Reviews/Guidelines/Cases/Research). Tagline text still comes from [params.homeInfoParams] in hugo.toml.
│   │   ├── video-schema.html       # schema.org VideoObject JSON-LD for videos/ pages, called from extend_head.html. Safe to condition per page there: head.html is NOT partialCached (the footer is).
│   │   ├── whatsapp-bar.html       # Mobile-only sticky WhatsApp bar (posts/cases/videos only). See "Theme & layout gotchas" — the page gate is in JS, not Hugo, and that is deliberate.
│   │   ├── whatsapp-qr.html        # Desktop-only WhatsApp QR block (posts and videos only). Rendered in the footer, MOVED into the article after the TL;DR by JS. Same JS page-gate rationale as the bar.
│   │   └── share_icons.html        # Override of PaperMod's share row — WhatsApp channel CTA + single native-share button (Web Share API → clipboard fallback). Used by posts AND cases.
│   └── shortcodes/
│       ├── gallery.html            # {{< gallery layout="side|carousel" captions="true" >}} — several bundle images as a responsive side-by-side grid (default) or a CSS scroll-snap carousel. Inner content = markdown image lines. Each image links to its full-size file ("click to enlarge"). Not for the cover image.
│       ├── video.html              # {{< video >}} — click-to-load YouTube facade driven by the page's `video:` front matter. Local thumbnail; the youtube-nocookie.com iframe is created only on click.
│       ├── source.html             # {{< source >}} — citation block from front matter
│       └── case-mcq.html           # {{< case-mcq >}} — interactive MCQ widget; parses YAML inner content (question + 3-4 options, each with optional `correct: true` + per-option rationale). On click, reveals ONLY the selected option's rationale; marks correct option with green border if user picked wrong.
├── static/
│   ├── CNAME                       # Tells GitHub Pages the custom domain is rheumatologydigest.org
│   └── whatsapp-qr.svg             # Committed static QR for the WhatsApp channel — generated offline, never fetched from a QR API. INLINED into the page by `readFile`, not linked as <img src>. Regeneration command in "Tooling notes".
├── themes/PaperMod/                # Git submodule — do not edit directly
├── hugo.toml                       # Site config (baseURL is authoritative — workflow does NOT override it)
└── README.md
```

## Local development

```sh
hugo server -D                       # serve at http://localhost:1313 with drafts
```

The dev server hot-reloads on save (config + content + layouts). If `-D` is set, posts with `draft: true` are visible locally but excluded from the production build.

## Theme & layout gotchas

Hard-won during the Aug 2026 work. Each of these looks like it works and then doesn't.

- **`footer.html` is `partialCached`, so you cannot make `extend_footer.html` page-conditional.** PaperMod calls it as `partialCached "footer.html" . .Layout .Kind ...` — the cache key has **no page identity**, so *every* `kind=page` page (all posts, all cases, `/about/`, `/archives/`, `/search/`) shares **one** cached footer render. A `{{ if .Type }}` guard inside silently bakes in whichever page rendered first. This is why `whatsapp-bar.html` gates on `location.pathname` in JS. Same trap applies to anything else added to the footer.
- **Dark mode is `:root[data-theme="dark"]`, not a `.dark` class.** `defaultTheme = 'auto'`, so `.dark` selectors never match and your styles will silently render light-on-dark. Prefer PaperMod's CSS variables (`--entry`, `--primary`, `--border`, `--secondary`) — they follow the theme for free.
- **`.Type` on a single page is `page`, not the section.** Use `.Section` if you need "posts"/"cases" (but see the caching trap above).
- **Hugo's `len` on a string counts bytes, not characters.** Em-dashes are 3 bytes, so a 155-character description reports as ~158+. Use `strings.RuneCount` — the meta-description guard in `extend_head.html` does.
- **`requestAnimationFrame` is throttled to zero in hidden/background tabs.** Don't gate anything user-visible on it — a forced reflow (`void el.offsetHeight`) achieves the same transition kick reliably.
- **The dev server goes stale.** If CSS or a partial appears to vanish, kill and restart `hugo server` before debugging the code — this cost time twice (three times: the VideoObject JSON-LD partial silently did not render until the server was restarted). **`driver.mjs stop` only stops a server the driver started itself** — it prints "no pidfile; nothing to stop" for any other `hugo server`, and `driver.mjs serve` then happily reuses it ("already up"). When that happens, `pkill -f "hugo server"` first, then `driver.mjs serve`. Always confirm against a real `hugo --gc --minify` build, which is the source of truth.
- **Case gating does not exist in Hugo's output — it is built by runtime JS.** `layouts/cases/single.html` emits bare `<h2>`s and its inline script wraps them into `<section class="case-section">` in the browser, locking all but the first with **`data-locked="true"`** (not the `hidden` attribute — probing `hasAttribute('hidden')` gives a confidently wrong answer). `curl` on a case page finds 6 mentions of `case-section` (the inline CSS/JS), not 13 sections. Any check of gating must use a real browser; `driver.mjs case` does it with `chrome --headless --dump-dom`.
- **`grep -c` lies about Hugo's minified HTML.** Minified output is one long line and `grep -c` counts *lines*, so a page with 7 tables reports `1`. Count occurrences in Python instead. The same trap bit the reading-time check: `grep -oE '[0-9]+ min' | head -1` matched a stray `2` on a 17-minute post.
- **Minification also strips the quotes around attribute *values*.** `<meta name="description">` is emitted as `<meta name=description content="…">` in `public/`, so grepping the built site for `name="description"` returns **zero matches on a page that has one**. This produced a confident false "the theme doesn't emit a meta description at all" before the raw byte was actually inspected. Match `name=description` (unquoted) against built output, or check the source template instead.
- **`absURL` bakes in the production `baseURL`, so local previews of built output request the live domain.** `{{ "whatsapp-qr.svg" | absURL }}` emits `https://rheumatologydigest.org/whatsapp-qr.svg` — correct in production, but any local view of `public/` then fetches the *live* site, and an asset that has not been deployed yet 404s and renders as a broken image. This is doubly confusing because `hugo server` rewrites `baseURL` to localhost, so the same page looks fine on the dev server and broken the moment you check the built output (or the dev server stops and something else serves `:1313`). It cost a "why is the QR broken?" round-trip. Use `relURL` for site assets, or — better for small assets — inline them with `readFile` and skip URL resolution entirely.
- **A shortcode's once-per-page `<script>` must not rely on `Page.Scratch` or on "the first instance sees all".** `gallery.html` first emitted its script only after the first carousel, gated by `$.Page.Scratch`. Two bugs followed: (1) the script ran right after carousel #1, so `querySelectorAll` could not see carousel #2 — it stayed inert, and a "1 / 2" counter that *looked* alive was only server-rendered text; (2) `Page.Scratch` keeps its value across `hugo server` rebuilds, so after a template edit the script vanished from the page entirely. Fix: emit the script after every instance, guard it in JS (`window.__rdGallery`), and wait for `DOMContentLoaded` so one run initialises everything. Also: don't use `requestAnimationFrame` for UI updates here (see the rAF gotcha) — and note that **a hidden browser-pane tab neither animates smooth scrolling nor fires scroll events**, so test carousel logic by setting `scrollLeft` with `behavior:'instant'`, waiting, then dispatching a `scroll` event.
- **`cover.hidden: true` does not hide the cover on a single page — use `cover.hiddenInSingle: true`.** PaperMod's `single.html` computes `.Param "cover.hiddenInSingle" | default (.Param "cover.hidden")`, and `hugo.toml` sets the site-level `hiddenInSingle = false`, so the page-level `hidden` is never consulted. The cover then renders as well as whatever you put in the body: the Episode 1 video page showed its thumbnail twice (cover above the player, and the player itself) from launch until Oct 2026, and the HIV post would have shown infographic 1 above a carousel that also contained it. `og:image` is unaffected either way — it reads `cover.image` regardless of the hidden flags — so a page can look wrong while its link preview is fine. `driver.mjs` now fails any page with `cover.hidden: true`. Verify with `curl … | grep -c 'figure class=entry-cover'` (0 = hidden); if a normal post briefly reports 0 right after an edit, that is the dev server mid-rebuild — retry.
- **In archetypes, `replace` cannot be piped into — use `replaceRE`.** Hugo's two string-substitution functions take their arguments in *opposite* orders: `replace INPUT OLD NEW` (input **first**) vs `replaceRE PATTERN REPLACEMENT INPUT` (input **last**). A Go-template pipe appends the piped value as the *last* argument, so `... | replace "-" " "` silently evaluates as `replace "-" " " <piped>` — it substitutes into the literal string `"-"` and returns `-`. This is why `archetypes/posts.md` emitted `title: "-"` on every post from launch until Aug 2026, while the `slug:` line beside it worked fine (it uses `replaceRE`). Fixed in both archetypes by switching the dash→space step to `replaceRE`. The failure is invisible unless you look at the generated title, because step 2 of the workflow overwrites it by hand anyway.

## Per-post workflow

User's offline workflow: select published paper → make a portrait HTML infographic → previously shared to WhatsApp. The user supplies the paper; **Claude writes the summary** (Sep 2026 change — see step 4) and **builds both infographic versions for every post** (24 Oct 2026 — see "Infographic workflow" below). The site adds a permanent record; WhatsApp now shares the post URL (infographic appears as link preview).

**Per post:**

1. **Create the post folder + scaffold** (the archetype fills in slug + title from folder name):
   ```sh
   hugo new content posts/YYYY-MM-DD-<topic-slug>/index.md
   ```
   Use today's date and a URL-friendly slug. Example: `2026-05-13-jak-inhibitors-cv-risk`.
   **Date gotcha:** `buildFuture = false` in `hugo.toml`. The `date:` in front matter must be in the past relative to current local time, or the post will 404 in dev AND be excluded from the production build. Default safe pattern: set `date:` to a couple of hours BEFORE the current local clock time — e.g. if it's 08:24 IST, use `T06:00:00+05:30`. Don't fix it to `T10:00:00` blindly — that's bitten us before, when scaffolding in the morning.

2. **Edit front matter** — title (real clinical title), `summary`, `description` (≤155 chars — see voice rules in step 4), `tags`, `categories` (`research` or `reviews`), `source` block (authors / journal / year / DOI). Leave `slug` alone — auto-derived from folder name minus date prefix. **DOI:** just put the bare DOI (e.g. `10.1056/NEJMra2415426`) into the `doi` field — the `source.html` shortcode auto-wraps it in a `https://doi.org/...` link. Leave `url` empty unless the article is open-access at a non-DOI URL.

3. **Drop the infographic** into the same folder as `infographic.png`. The archetype already references this filename in `cover.image`. Since Aug 2026 the user's infographic template burns a **`rheumatologydigest.org` footer strip** into every image, so a forwarded WhatsApp image still points back to the site — don't crop or regenerate images in a way that loses it.
   - **The user compresses infographics with `pngquant`, and the compressed file is the one to ship.** Two consequences, both of which have caused problems. (a) The export sometimes lands with pngquant's default suffix — `infographic-fs8.png` — which does **not** match `cover.image`, so `og:image` 404s and every WhatsApp/LinkedIn preview silently breaks. Rename it to `infographic.png`. (b) The file often changes **after** you copy it into the bundle, because compression happens as a separate step: the Sep 2026 lung-disease post went 1.9 MB → 3.9 MB between the copy and the commit. **Re-check the bundle image immediately before `git add`** — don't trust a hash you verified earlier in the turn. A larger uncompressed file sitting in the archive folder is usually the *pre*-pngquant original and is not what should be pushed.

   - **Claude builds the infographic for every post** — follow the "Infographic workflow" section below rather than waiting for a file; the outputs land in the same places (`infographic.png` in the bundle, `infographic-wa.png` in the archive folder). A user-supplied `infographic.png` always takes precedence.
   - **Extra images (optional).** `cover.image` is the *only* image used for `og:image` / link previews — extra images never change the WhatsApp/LinkedIn card. Put them in the same folder under **different names** (never `infographic.png`) and reference them in the body: plain `![alt](second.png)` for one, or for several `{{< gallery >}}` (side-by-side, wraps to one column on a phone) / `{{< gallery layout="carousel" >}}` (swipe + prev/next + counter), with one markdown image per line inside. Compress them like the infographic. Every image on the page is bound by the same copyright rules as the cover. **For a two-page infographic, use the stacked layout, not a carousel** (the user's decision after trying both on the HIV post, Oct 2026 — readers can miss a carousel, and stacked pages render larger): page 1 is the normal cover (`infographic.png`, `cover.image`, link preview); put page 2 (`infographic-2.png`) inside a `{{< gallery >}}` block lower down, next to the text it summarises, so it gets tap-to-enlarge. The carousel remains available for other uses. `driver.mjs` fails the page if a body image points at a file that is not in the bundle.

4. **Write the body** — TL;DR blockquote at top, then the clinical summary, ending with `{{< source >}}`. Voice rules:
   - **Claude writes the summary** (standing instruction, Sep 2026 — supersedes the earlier "the user writes their own summary" rule). Claude reads the source PDF from the archive folder and drafts the full clinical write-up. **The user reviews and edits before push** — that review is now the quality gate, so never push a Claude-drafted body without the user having seen it.
   - **No length target, and no editorial cutting** (standing instruction, Aug 2026 — still in force, and it now governs Claude's own drafting). Cover what the paper covers. Mirror its structure, keep its enumerations as enumerations, and do not "compress" sections to save the reader time. A 3,500-word, 17-minute post is a correct outcome. Do not spend any time on the reading-time figure.
     - History, so it isn't re-litigated: posts up to Aug 2026 ran 2,500–3,000 words, which the user briefly judged too long; guidance became "~800–1000 words / 4–5 min", which got over-applied and cost real substance; it was then relaxed to "cut boring, not long"; the user then removed the editorial discretion entirely. **Do not reintroduce a length target.**
   - **Register: clinical teacher, third person.** Write for a practising rheumatologist who has not read the paper. State what the source says and what follows clinically from it. **Do not write first-person clinical experience** — no "in my practice", no "I've found", no invented case anecdotes. The site carries no byline, so the voice is the site's, not a claimed personal one.
   - **Attribute, don't assert beyond the source.** Every clinical claim in the body must be traceable to the paper being summarised. If something is worth saying but the paper does not support it, leave it out rather than reaching for background knowledge — an unsourced claim in a post with a DOI at the bottom reads as though the paper said it.
   - **Old source papers: add current guidance, clearly separated** (user request, 27 Nov 2026, on the 2018 herpes zoster review). If the paper is old enough that its recommendations have moved, say so before drafting. The addition is the one exception to the rule above: (a) a dated note after the TL;DR; (b) its own section saying it is **not** from the source and when it was checked, built from **primary guideline documents** read in full where possible (not search summaries), with links; (c) note any source that could only be seen second-hand, and the Indian product label where it differs; (d) keep the paper's original advice in a section labelled with its year. If the source itself contains a factual error, correct it in a labelled note with the primary study, and tell the user.
   - **Copyright rules bind Claude's drafting exactly as they bound the user's** (see the copyright posture under "Conventions"). Own-words summaries of facts only: **never copy the paper's sentences**, and never reproduce its figures or tables — including as the basis for an infographic. Open access is not permission; several sources are CC BY-NC-ND.
   - **TL;DR:** one sentence (max two), capturing the paper's thesis.
   - **Structure for the web:** real `## ` headings so PaperMod builds a table of contents, markdown tables that actually render, and no pasted "ARTICLE INFORMATION" citation block — front matter plus `{{< source >}}` already renders that.
   - **If the user does paste their own summary instead**, that text is the post: reproduce it in full, do not trim it, and apply only the web formatting above. The one thing still removed is **meta-commentary addressed to the user rather than to readers** — "teaching notes", "ask your fellows to…", discussion prompts, offers to build flowcharts/decks, or references to "this series" (meaning the Claude conversation). **Omit these silently; do not adapt them into reader-facing prose.** Adding one to the ADVANCE OUTCOMES/ralinepag post was wrong and had to be removed. Where the framing is second-person but the content is reader-facing (e.g. "a caution the fellow should register"), reword the framing and keep the content.
   - **Front-matter `summary`:** Claude drafts a 1–2 sentence extract. This is the **homepage/list card text** and can be long (~300–400 chars) — that's fine and intended.
   - **Front-matter `description`:** Claude drafts this too — a **separate, ≤155-character** meta description. This is what Google shows in search results and what WhatsApp/LinkedIn show in link previews. Write it as *what changed / what the catch is*, judgement in the first 150 characters, numbers left in the post. Not "TRIALNAME was a phase 3 study of…". A build-time warning fires if it exceeds 155 runes (see `extend_head.html`).

5. **Preview locally** at http://localhost:1313/posts/<slug>/. When ready, set `draft: false`.

6. **Pre-push checklist — now automated. Run this instead of checking by hand:**
   ```sh
   node .claude/skills/run-rheumatology-digest/driver.mjs all
   ```
   Exit 0 means safe to push (~9s). It gates changed content against every rule below, runs `hugo --gc --minify`, confirms every page serves with a **resolving `og:image`** (i.e. the infographic is actually in the bundle), and asserts case MCQ gating still works. `driver.mjs check <slug>` checks one post without a server. See `.claude/skills/run-rheumatology-digest/SKILL.md`. The rules it enforces, and why each one matters:
   - `draft: false` is set. Hugo silently excludes `draft: true` posts from production builds — the page 404s with no build error. This has burned us before.
   - The body is not empty. There must be actual content between the TL;DR blockquote and `{{< source >}}`. If the user says "done, push it", read the file first and confirm body content exists before proceeding. If the body is empty, ask the user to paste their summary rather than pushing an empty post.
   - **`description` is set and ≤155 characters.** Without it the meta description silently falls back to the long `summary`, which Google truncates mid-sentence. `hugo --gc --minify` prints a `WARN meta description is N chars` line if any page is over — check the build output is clean.
   - **`cover.relative: true` is present.** Without it `og:image`/`twitter:image` resolve to `/infographic.png` at the site root — a 404 — and every WhatsApp/LinkedIn link preview breaks. The archetype includes it; only an issue if the cover block is hand-written.
   - **No taxonomy-term collisions.** A term must NOT appear in both `tags` and `categories`. In particular `guidelines` is a **category only** — never put it in `tags`. A term in two taxonomies breaks PaperMod's nav with a fatal `page reference "<term>" is ambiguous` build error (happened with `guidelines` once). Same rule applies to `research`/`reviews` — keep them out of tags.

7. **Commit + push:**
   ```sh
   git add content/posts/YYYY-MM-DD-<topic-slug>
   git commit -m "Post: <topic title>"
   git push
   ```
   GitHub Actions deploys in ~30 seconds. **Push and stop — do not wait for the deploy** (see "Working with this user").

8. **WhatsApp channel teaser** (standing instruction, 12 Nov 2026; changed from text to a square image the same day, then widened from posts to **every post, case and video** — drafted with the content; the per-case and per-video workflows below point back here). A small **square image** for the WhatsApp channel whose only job is to send readers to the full page. **Content: one headline (ideally the question or finding the post answers, with the key phrase in red italics) and one summary point (one sentence, at most two, key numbers in bold), nothing more.** No emoji, no first-person voice, no byline, nothing the post itself does not say. Keep the honest caveat when the result is negative or post hoc (AFFINITY's says "a post hoc finding"). It is a teaser, not a second summary: do not add more points.
   - **Canvas and look:** 1080×1080, same navy/red/Inter/Source Serif 4 look as the infographics: top colour bar, small kicker ("New post" + the disease area) top-left, logo mark and wordmark top-right, 80 px serif headline, the summary point in a tinted box with a red left rule, and a deep-navy footer strip reading "Read the *full post*" (cases: "Work through the *full case*"; videos: "Watch the *full video*") and `rheumatologydigest.org`. **No QR code** — the site QR is the channel-join code and readers of a channel post are already in the channel.
   - **Build:** `teaser.html` in the paper's `_source/` folder (reuse `mark.svg`; copy `AFFINITY`'s `teaser.html` as the template), rendered at scale 1: `chrome --headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=1 --window-size=1080,1080 --virtual-time-budget=9000 --screenshot=teaser.png file://.../teaser.html`. Read the PNG before delivering: headline and point must not clip, and the content should fill the square without a dead gap above the footer. No pngquant step (it is not shipped on the site).
   - **Outputs:** `teaser.png` and `teaser.txt` in the paper's archive folder (next to `infographic-wa.png`, never in the repo). **`teaser.txt` is the WhatsApp caption and holds only the link line** `Full post: https://rheumatologydigest.org/posts/<slug>/` (cases: `Full case: …/cases/<slug>/`; videos: `Full video: …/videos/<slug>/`), because an image's own text is not clickable. Show the image in chat so the user can see it.
   - **Per content type.** The kicker says **"New post"**, **"New case"** or **"New video"** plus the topic. **Posts:** headline and point come from the TL;DR, as above. **Cases: never leak the diagnosis.** The headline is the clinical puzzle (for example the patient and presenting problem, ending in a question) and the one point is the hook that makes a reader want to work the case; the diagnosis stays hidden exactly as the case itself hides it until about three-quarters through. **Videos:** the headline is the question the episode answers, and the point is its single main takeaway, taken from the written summary. The archive folder is the paper's folder under `~/Documents/Rheumatology Digest/` for posts, the folder that holds the case PDF for cases (`~/Documents/NEJM Case Records/`, or — since Nov 2026 — the monthly folder, e.g. `26.11 November/10. NEJM Case/`, where the user now drops the PDF), and next to the thumbnail or script for videos (ask if unsure). The caption link is `.../posts/<slug>/`, `.../cases/<slug>/` or `.../videos/<slug>/`.
   - The page is not live until the deploy finishes (~30 s after the push), so tell the user to post the teaser after the push.

## Infographic workflow

Added Oct 2026. **Standing instruction (24 Oct 2026): for every post Claude builds the infographic itself, in both versions, without asking** — `infographic.png` (1024 px, compressed) into the post bundle and `infographic-wa.png` (2048 px) into the paper's archive folder, as part of drafting the post. First use: the ARF/PSRA post (2026-10-22). If the user drops in their own `infographic.png`, theirs wins and must not be overwritten.

**Route: one HTML page rendered by headless Chrome.** The user chose this over the `/design` skill, which publishes an editable canvas as an Artifact and cannot write a PNG to disk — the file would still have to be exported by hand. The Chrome route puts the files in the right folders with no hand-off, and edits are a text change plus a re-render.

1. **Build from the finished post, not the other way round.** The graphic summarises the post Claude wrote, and every number in it must be traceable to the paper. Skimmable depth: headline numbers, one comparison, one "read with care" box, one take-home — not a data dump.
2. **Language: simple, complete sentences (standing instruction, 24 Oct 2026).** Write every caption, note, box and take-home as a full, plain sentence for a clinician who has not read the trial. No telegraphic fragments and no private shorthand ("N-1 monthly", "≥5 pts", "CIs touch zero"). Table row labels read in words under a header such as "Percentage of patients whose…"; column headers say "Trial 1 ianalumab". Define scores on the page (a short "What is the ESSDAI?" box) and spell out abbreviations in a "Terms" line. The first ianalumab draft was rejected for being written in shorthand. Complete sentences cost space, so **cut secondary content before cutting clarity, and keep type at about 10 px or larger.** (The ARF/PSRA graphic, built before this rule, still uses some shorthand.)
3. **Colours stay navy and red on purpose (user decision, 2 Nov 2026).** The user considered rotating palettes and chose brand consistency instead. Do not vary the colour scheme from post to post, and do not re-propose it. **Canvas and look.** The November 2026 graphics in the archive use the **9:16 canvas (1080×1920)** described in item 10, with render scales 0.948148 and 1.896296; copy the latest one's `_source/infographic.html`. The older A4 form was **794×1123 CSS px**, one self-contained `infographic.html`. Palette navy `#15397A` (deep `#0E2A5E`), red `#E0443B`, tints `#EEF2FA` / `#FDECEA`; Inter for body, Source Serif 4 for headlines (Google Fonts, so rendering needs network). This matches the recent graphics. The established panel flow: top colour bar → kicker + two-tone headline + one-line subtitle, logo top-right → source line → rule → four-figure dark stat strip → two-column row (features / comparison table) → full-width treatment row → full-width table → "Read with care" box beside a navy take-home box → footer with abbreviations, wordmark and QR. Fill the page without dead space or clipped panels: the first ARF render overflowed the bottom, and the fix was tightening padding and type, not cutting content.
4. **Logo.** `~/Documents/Rheumatology Digest/Logos/White-1024.svg` is a *traced* vector. Take the mark alone: drop its first `<path>` (the full-canvas background) and set `viewBox="235 205 560 505"` (this excludes the wordmark below it); put the "RHEUMATOLOGY DIGEST" wordmark in live text. Edges are slightly soft at very small sizes. The `Dark.png` / `White*.png` files are raster and were not used.
5. **QR.** Copy `static/whatsapp-qr.svg` into the render folder as is. **It is settled and verified — do not decode or re-check it** (standing instruction, Oct 2026).
6. **Render both sizes from the same HTML** (never upscale a PNG). Scale = target width ÷ 794:
   ```sh
   CH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
   "$CH" --headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=1.2897 \
     --window-size=794,1123 --virtual-time-budget=9000 --screenshot=out.png "file://$PWD/infographic.html"
   ```
   Use `1.2897` for **1024 px** wide (→ 1024×1448) and `2.5793` for **2048 px** wide (→ 2048×2897). `--virtual-time-budget` is what lets the web fonts load before the shot. Chrome prints harmless allocator / install-app errors on stderr; the "bytes written" line is the success signal.
7. **Outputs and where they go.**
   - `infographic.png` — **1024 px, compressed** with `pngquant --quality=80-95 --speed 1` (≈100 KB) → the post bundle. This is what ships and what `og:image` uses.
   - `infographic-wa.png` — **2048 px, uncompressed** (≈800 KB) → the **paper's archive folder**, for the user to share on WhatsApp. Never into the repo.
   - `_source/` (HTML, mark, QR) → the paper's archive folder, so a later edit is a re-render.
8. **Look at it before delivering** (Read the PNG): no clipped or overlapping panels, no wrapped bar labels, the logo and QR present. **No dead white band above the footer** (user complaint, Nov 2026: "not looking professional"). Don't rely on hand-tuned margins; put the panels in a flex column that fills the page (`.wrap{height:<canvas − bar − footer>;display:flex;flex-direction:column}` and a `.body{flex:1;display:flex;flex-direction:column;justify-content:space-between}` around the panels) so spare space is shared evenly between panels, and bump body type a little if the gaps still look wide. Then **check every figure against the paper** — extract the text with `pdftotext` and grep each number or phrase; investigate any miss directly (a miss is usually extraction wording, but confirm). The ARF graphic had 36 checks, 3 initial misses, all confirmed as wording only.
9. **Copyright.** Same rule as everywhere: draw our own layout from facts. Do not redraw the paper's figures, flowcharts or tables (a table re-typed in a different arrangement is fine; the same grid restyled is not). If Claude notices a graphic is close to a source figure it should say so and let the user decide — the user has chosen to publish close adaptations before (the SSc and HIV graphics), and removal is easy (delete `infographic.png`, set `draft: true`).
10. **`_Styles/` in the archive is the user's earlier design-system library** (ten content types; `monoline-accent`, `concept-map-sketch`, `journal-doodle`). It uses a **randomised accent hue and a fixed 1080×1920 canvas**, which differs from the navy/red A4 look above, so it is **not used by default** — ask before using it, **unless the user asks for "a different style"** (Oct 2026), which counts as the ask. **Tried once, rejected:** the rhinologic-manifestations post (2026-10-26) was first built in `journal-doodle` (pastel bullet-journal, Rough.js borders). The user's verdict: *"the design is good, but not professional"*. The playful systems (`journal-doodle`, `concept-map-sketch`) are therefore a poor default for clinical posts; if asked for a different look again, offer a professional alternative first. **What shipped instead — the "clean clinical poster" on a 9:16 canvas** (1080×1920): the same navy/red/Inter/Source Serif 4 palette and header/stat-strip/footer as the A4 graphics, with a **five-column comparison matrix** (disease × what the nose shows / blood tests / biopsy / main treatment) as the body, then a three-card "in the clinic" row. Rules learned: (a) the render scales for 1080 px-wide canvases are **0.948148** (→ 1024×1820, site copy) and **1.896296** (→ 2048×3641, `-wa` copy), not the A4 values above; (b) use `grid-template-columns` with `minmax(0,Nfr)` so matrix columns align across rows, and keep body type ≥19.5px; (c) soft hyphens (`&shy;`) on long words (`immuno&shy;suppression`) stop mid-word breaks in narrow cells, whereas `hyphens:auto` produced ugly breaks ("biop-sies"); (d) budget vertical space first — every extra wrapped line in a matrix row pushes the last row under the footer; (e) a 9:16 page fits a header, stat strip, flag box, five-row matrix and three cards, and not much more.

## Per-case workflow

Interactive case-based learning lives under `content/cases/`. Each case is a single markdown file built around `{{< case-mcq >}}` shortcodes — the page renders as a series of **gated sections** revealed one MCQ at a time.

**Design philosophy (set with the first case, locked in for all future ones):**

- **Drip-feed reveal.** Each `## ` H2 starts a new section. Sections after the first are hidden by JS until the prior MCQ is answered and Continue is clicked. The diagnosis stays hidden until ~3/4 through the case.
- **Short body, MCQ-heavy.** Target ~12–14 sections per case. Each body block stays under ~80 words so it fits on one mobile screen. The teaching lives in the per-option rationales, NOT the body — keep the body just to "what does the reader have in front of them now".
- **Selected-option feedback only.** When a reader picks an option, only THAT option's rationale appears. If they picked wrong, the correct option still gets a subtle green border on its answer button so they learn what was right.
- **No scoring.** Purely educational; no tally, no test framing.
- **Categories not used.** Cases use `tags` only (no `categories` field — research/reviews are a posts-only split).
- **Keep the diagnosis out of everything visible before the reveal** — title, `summary`, `description` and **tags** (the disease tag is what normally goes on a post; on a case it would give the answer away, so use the presenting problem instead, e.g. `lymphadenopathy`, `leukopenia`). The same applies to the teaser image. Check with a quick search that the diagnosis first appears at the intended section.

**Per case:**

1. **Create the folder + scaffold** (`archetypes/cases.md` fills in slug + title from the folder name, and lays down a first gated section with a `{{< case-mcq >}}` skeleton):
   ```sh
   hugo new content cases/YYYY-MM-DD-<topic-slug>/index.md
   ```
   Same date-gotcha as posts: keep the `date:` in the past relative to local clock time.

2. **Edit front matter** — `title` (real clinical title, e.g. "A 7-Year-Old Girl with a Limp and Leg Pain"), `summary` (SEO; Claude drafts), `description` (short page subtitle, optional), `tags`, `source` block (authors / journal / year / DOI). Leave `slug` alone — the archetype derives it from the folder name minus the date prefix. **Do NOT** set `categories:`, and **do not** add a `cover:` block — cases have no infographic.

3. **Source PDF** lives in `~/Documents/NEJM Case Records/` or, since Nov 2026, in a numbered folder inside the month's archive folder (e.g. `~/Documents/Rheumatology Digest/26.11 November/10. NEJM Case/`) — separate from the repo, like the posts archive. User provides the PDF; Claude reads it with the Read tool (poppler installed).

4. **Write the body** as a sequence of `## ` sections, each ending with a `{{< case-mcq >}}` shortcode (except the final summary section, which has no MCQ — it auto-reveals when the last MCQ's Continue is clicked). End with `{{< source >}}`.

5. **MCQ shortcode YAML schema:**
   ```
   {{< case-mcq >}}
   question: |
     Markdown question text.
   options:
     - text: Distractor A
       rationale: |
         Explain why this is wrong. Markdown supported (bold, italics, links).
     - text: Correct answer
       correct: true
       rationale: |
         Explain why this is right. Carry the teaching here.
     - text: Distractor C
       rationale: |
         ...
     - text: Distractor D
       rationale: |
         ...
   {{< /case-mcq >}}
   ```
   3–4 options is typical (the letter labels A–F are auto-generated). Mark exactly one with `correct: true`.

6. **Voice rules for case content:**
   - Body of each section: clinical narrative only — what the team would have in front of them at that moment. **Don't leak the answer into the body** — that's the most common authoring mistake.
   - **TL;DR / intro paragraph: do NOT add one.** Cases drop the reader straight into Section 1.
   - **Rationales: Claude drafts these** in clinical-teacher voice; user edits if needed. Each rationale should be self-contained — the correct one explains the reasoning, distractors explain *why specifically that option is wrong* (and briefly point at the right answer).

7. **Preview locally** at `http://localhost:1313/cases/<slug>/`. Verify gating (each MCQ unlocks the next section), selected-only feedback (your option's rationale appears; correct option gets a green border if you picked wrong).

8. **Hugo dev-server gotcha:** when you change a shortcode or layout file, Hugo's Fast Render Mode can serve a stale render. If something looks broken (CSS missing, partial empty), kill the server and restart with `--disableFastRender`, or just restart it cleanly.

9. **Pre-push checklist — automated, same driver as posts:**
   ```sh
   node .claude/skills/run-rheumatology-digest/driver.mjs all
   ```
   For cases it additionally enforces: `draft: false`; at least one `## ` section and one `{{< case-mcq >}}` shortcode; **no `categories:`**; and — via headless Chrome — that the runtime gating still locks every section but the first. That last check cannot be done against Hugo's output; see the gotcha below.

10. **Teaser:** build the WhatsApp teaser image for the case (see per-post step 8; the headline must not give away the diagnosis).

11. **Commit + push:**
    ```sh
    git add content/cases/YYYY-MM-DD-<topic-slug>
    git commit -m "Case: <topic>"
    git push
    ```

## Per-video workflow

Video episodes (the user's YouTube immunology series, launched Oct 2026) live under `content/videos/`. **Each video gets its own page with a written summary — not a bare embed in a list.** A video is invisible to Google (it cannot read it), so a list of embeds is one thin page, while one page per video is one indexable, shareable URL per episode with real text. This is the same constraint as open follow-up 4: reach, not click-through, is the problem. The section landing page `/videos/` is the "list" view.

1. **Get the transcript or script first.** Claude cannot watch a video. The YouTube *description* is not enough — it lists topics, not what was said. If the user has not supplied the narration, ask for it. Everything on the page must be traceable to it, as with a paper.

2. **Scaffold:**
   ```sh
   hugo new content videos/YYYY-MM-DD-<topic-slug>/index.md
   ```
   The folder date is the date the **page** is published; the real upload time goes in `video.uploaded` (it feeds the VideoObject `uploadDate`). Same date gotcha as posts: keep `date:` in the past or the page 404s.

3. **Front matter** — `title` (≤50 chars, drop the "1." episode prefix YouTube uses), `summary`, `description` (≤155), `tags` (**no `categories:`** — research/reviews/guidelines is posts-only), and the `video:` block: `id` (the 11-character ID from `youtu.be/<id>`), `series`, `episode`, `seconds` (runtime, e.g. 4:42 = 282), `uploaded` (ISO 8601 with offset). `WebFetch` returns only the title of a YouTube page; `curl -sL -A "Mozilla/5.0" https://www.youtube.com/watch?v=<id>` returns the full HTML, from which `og:title`, `datePublished`, `"lengthSeconds"`, `"ownerChannelName"` and `"shortDescription"` (the description, with line breaks) can be extracted.

4. **Thumbnail:** the user drops their own YouTube thumbnail into the folder as `thumbnail.jpg` or `thumbnail.png` (like `infographic.png`; set `cover.image` to the real filename — the player and schema match `thumbnail.*`, but `og:image` uses `cover.image`). Episode 1 shipped as a 2560×1440, 1.8 MB PNG; a ~1280×720 compressed copy would load faster as the player background. It is the facade image and the `og:image`. **It is committed, not hotlinked from `i.ytimg.com`** — hotlinking would tell Google about every page view before anyone clicks play (same principle as the QR code). Set `cover.hiddenInSingle: true` (NOT `hidden: true` — see the gotcha) so the thumbnail is not also rendered as a page cover above the player. Without the file `og:image` is missing and the VideoObject has no `thumbnailUrl`, which Google needs for video results; `driver.mjs` fails the page.

5. **Body:** `{{< video >}}` first, then the TL;DR, then a written summary **from the transcript, in the same order**, with `## ` headings (the chapter list in the YouTube description is a good heading skeleton). The standing rules for posts apply: no length target, own words, nothing beyond the source. Specific to videos:
   - **Do not paste the transcript as the page.** It is thin and repetitive. A structured write-up is the point.
   - **Strip the spoken sign-on and sign-off.** The narration introduces the speaker by name; **the site carries no visible byline**, so do not carry that onto the page. Also drop subscribe/WhatsApp plugs and production notes.
   - End with a one-line `*Based on …*` note if the episode names a source (Episode 1: Janeway's Immunobiology). Do not invent edition/year/DOI details that the script does not give.
   - `{{< source >}}` is for papers; do not use it here.

6. **Preview** at `http://localhost:1313/videos/<slug>/`. Check the thumbnail shows, the play button loads the video, and the QR block (desktop) / WhatsApp bar (mobile) appear.

7. **Pre-push:** `driver.mjs all` — it enforces `draft: false`, the thumbnail on disk, `cover.relative: true`, a valid 11-character `video.id`, the `{{< video >}}` shortcode, no `categories:`, and a resolving `og:image`. Then commit and push as for posts (`git add content/videos/<folder>`, `git commit -m "Video: <title>"`).

8. **Teaser:** build the WhatsApp teaser image for the episode (see per-post step 8) and post it after the push.

**Constraints worth knowing:**
- **Do not use `weight:` to order episodes.** Hugo sorts weighted pages *before* unweighted ones, and the homepage feed pulls from `site.RegularPages`, so every weighted episode jumps above all newer posts regardless of date. **Tested, not assumed:** an episode back-dated to August dropped down the feed; adding `weight: 1` put it back at the top. Section lists are date-descending (newest episode first); if series ordering is ever wanted, sort by `video.episode` in a dedicated `layouts/videos/list.html`, not with `weight`.
- **The embed is a facade on purpose.** A plain `<iframe>` loads YouTube's player and sets cookies on every page view; this loads nothing until clicked, then uses `youtube-nocookie.com`.
- **Videos get the WhatsApp bar (mobile) and QR block (desktop)** — unlike cases they have a TL;DR to anchor the QR after.

## Conventions

- **Folder naming:** `YYYY-MM-DD-<slug>/` for posts. Date prefix is for chronological sorting in Finder; the archetype strips it from the URL slug automatically.
- **Slug:** must be set via the `slug:` field for stability — never derived from title, since title changes would break URLs.
- **Tags — two-axis system** (see `memory/project_post_workflow.md` for the full taxonomy):
  - Disease: `sle`, `myositis`, `scleroderma`, `rheumatoid-arthritis`, `gout`, `axial-spondyloarthritis`, `vasculitis`, etc.
  - Theme: `treatment`, `diagnosis`, `pathophysiology`, `safety`, `imaging` (note: **do not** use `guidelines` as a tag — it is a category now, and a term that exists in both taxonomies breaks PaperMod's nav with an "ambiguous page reference" build error)
  - Optional: drug name (`methotrexate`, `jak-inhibitors`, `car-t`), topic (`ana`, `liver-disease`)
- **Categories — `research` vs `reviews` vs `guidelines`:** every post must set `categories:` in front matter to one of:
  - `["research"]` — original studies (RCTs, observational, EMR analyses, case series, basic science with clinical relevance)
  - `["reviews"]` — review articles (narrative, systematic, Current Opinion-type)
  - `["guidelines"]` — formal society recommendations / consensus statements / management guidelines (e.g. EULAR/ACR recommendations). Durable reference material, distinct from one-off review articles.
  Top nav splits these at `/categories/research/`, `/categories/reviews/` and `/categories/guidelines/` so visitors can browse by article type.
- **`summary` vs `description` — two different fields, deliberately.** PaperMod's list template renders `.Summary` on homepage/section cards, while `head.html` uses `.Description` for `<meta name="description">`, falling back to `.Summary` only if `description` is unset. `og:description` and `twitter:description` follow the same `or .Description .Summary` rule. So: **long `summary` = good cards; short `description` = good Google snippets and link previews.** Setting both is what keeps them from fighting. No template override is needed — this is stock PaperMod behaviour that was simply going unused.
- **Image filename:** always `infographic.png` (or `.jpg`) for the hero image. Avoids re-editing `cover.image` per post.
- **Cover behavior:** hidden on list pages (`params.cover.hiddenInList = true`), shown at top of the post itself. **`cover.relative: true` is required** — see the pre-push checklist for why.
- **Permalinks:** `/posts/:slug/` and `/cases/:slug/` — `:slug` comes from the explicit `slug` field set in front matter.
- **Published posts are an archive — do not retroactively edit them as the evidence moves** (standing instruction, Sep 2026). A post records what was written on its date, and it stays that way. **Do not** go back to add cross-references to newer posts, soften a conclusion a later paper undercut, or note that a drug's standing has since changed. Claude has twice offered to do exactly this and been told no; the answer is no by default. *Example:* the Aug 2026 IgA vasculitis post describes avacopan without the Sep 2026 news that its approval is being withdrawn — that post is not wrong, it accurately reported its source, and it was deliberately left alone. **The only exception is a genuine blunder**: a factual error that could mislead clinically (a wrong dose, a misstated result, a reversed conclusion). Evolving evidence is not a blunder. Note this rule is about *body content* — the Aug 2026 backfill of `description` and `title` across the archive was metadata for SEO and remains entirely fine to do.
- **Copyright posture (reviewed Aug 2026).** The model is: **own-words summaries of facts** (findings, numbers and recommendations are facts and aren't copyrightable) + **our own infographics** + citation with DOI + **non-commercial**. Three rules follow. (1) **Never reproduce figures, tables, images or radiology from the source** — and don't build an infographic by tracing one. (2) **Never copy sentences**; citing a source is not permission to quote it. Several sources are CC BY-NC-ND, and paywalled ones (NEJM, Nature Rev Rheumatol) are all-rights-reserved. (3) **The non-commercial status is load-bearing** — NC licences and fair-use arguments both weaken the moment the site earns revenue, so **revisit licensing before adding ads, sponsorship or paid tiers**. `content/about.md` carries the public statement and a takedown contact.
- **No visible byline anywhere.** `hideAuthor = true` is set site-wide (the user asked for their name off the homepage; a per-post byline was the main "blogger" tell). Authorship is preserved in `content/about.md`, the `<meta name="author">` tag and the `Person` node in PaperMod's `schema_json.html`. **Don't reintroduce a byline without asking** — an E-E-A-T byline scoped to post pages only is an open follow-up, not a settled decision.
- **Homepage is a custom hero, not the stock PaperMod blurb.** `layouts/partials/home_info.html` renders an eyebrow, large title, tagline and four colour-coded cards (Reviews blue / Guidelines green / Cases violet / Research amber), then a "Latest" label above the normal feed. Tagline wording still lives in `[params.homeInfoParams]` in `hugo.toml`.
- **Mobile WhatsApp bar** (`whatsapp-bar.html`): always visible on posts/cases/videos at ≤767px, ~57px tall, appears 800ms after load, dismissible. Memory is an **expiry timestamp** in `localStorage` (`rd-wa-bar-until`), not a boolean — **30 days** after a dismiss, **180 days** after a Follow tap. It is deliberately a bar and not a modal: Google penalises intrusive mobile interstitials, but exempts small dismissible banners. **That exemption lapses if it grows much taller or loses the dismiss button.**
- **Desktop WhatsApp QR block** (`whatsapp-qr.html`), added Sep 2026 — the desktop half of the same job. Shown only at **≥768px**, so it and the mobile bar are mutually exclusive by CSS and can never both appear. Rationale: ~89% of traffic is desktop, where a bare `whatsapp.com/channel/…` link is functionally dead (it needs an existing WhatsApp Web session or a phone handoff nobody performs mid-article); a QR is the only handoff that works off a desktop screen. Four things about it are deliberate:
  - **It is rendered in the footer and *moved* into the article by JS**, anchored after the first `blockquote` (the TL;DR), falling back to the first `<p>` for posts that have none. This is what lets it appear inside 50+ published posts **without editing a single one** — the archive rule stays intact.
  - **Posts and videos only, gated on `location.pathname`** (videos were added Oct 2026 — they have a TL;DR to anchor to). Cases are excluded on purpose: they have no TL;DR to anchor to, and their sections are JS-gated, so injecting a node mid-page risks fighting the reveal logic. The gate is in JS rather than Hugo for the `partialCached` reason documented under "Theme & layout gotchas".
  - **The QR keeps a forced white background in both themes.** A QR inverted by dark mode does not scan. Don't "fix" this to use `--entry` for consistency.
  - **The SVG is inlined with `readFile`, not linked as `<img src>`.** See the `absURL` gotcha above — an `<img>` src resolved through `absURL` renders broken in every local preview of built output. Inlining also removes the request and the broken-image state. The white frame is an explicit `128px` square with `box-sizing: border-box`, so it cannot stretch into a rectangle if the code inside ever fails to render.
  - Styled as a quiet resource note, not a subscribe banner — it sits inside the article body, so it has to read as page furniture.
- **Homepage feed = `mainSections`.** `[params] mainSections = ['posts', 'cases', 'videos']` in `hugo.toml` controls what the homepage list (and home RSS) pulls in. Add any new content section here when launching it (e.g. quizzes, modules). Section landing pages (`/posts/`, `/cases/`) stay filtered to their own section regardless.

## Working with this user

- **Keep this file current — update `CLAUDE.md` as part of every important task** (standing instruction, Aug 2026). Treat the doc update as part of the task, not a follow-up: if the task is not finished until the code works, it is not finished until the doc matches. What counts as important: anything that changes the workflow, the file layout, a convention, or the site's behaviour; any gotcha discovered the hard way (add it to "Theme & layout gotchas" with *why* it bit us, not just the fix); anything that closes or opens an item under "Open follow-ups". What does *not* count: routine content posts and cases — those follow the documented workflow and need no doc change. Edit the section that already owns the topic rather than appending a changelog; this file is a current-state reference, not a history.
- **Push and stop — do not babysit the deploy** (standing instruction, Aug 2026). After `git push`, say it's pushed and move on. Do **not** poll `gh run list`, wait on the GitHub Action, or fetch the live URL to confirm. The deploy takes ~30 seconds and effectively always succeeds; the user will say if something is broken. Waiting on it just burns a turn. (This is the one exception to the "state a verification action" habit below — the verification here happens *before* the push, via the pre-push checklist.)
- **Code-aware but not a software engineer.** Comfortable with terminal, markdown, basic git. Treat unfamiliar tooling as new ground — explain what commands do, don't assume framework knowledge.
- **One step at a time.** After each change: state a verification action (URL to open, command to run), wait for confirmation before proceeding. Flag destructive actions before running.
- **Claude drafts, the user signs off.** Since Sep 2026 Claude writes the clinical summary itself from the source PDF (see step 4 of the per-post workflow). Clinical accuracy is still the value of this site, so the user's review before push is the gate that replaces their authorship — present the draft, wait for their edits, and do not treat "draft written" as "ready to push".
- **External archive:** `~/Documents/Rheumatology Digest/` (separate from this repo, NOT in git). Each paper lives in a dated subfolder containing the source PDF, the user's `infographic-wa.png` (the WhatsApp copy) and, when Claude built the graphic, a `_source/` folder with the editable HTML. Claude reads the PDF from there and drafts the summary → posts go in this repo. The archive also holds `Logos/` (brand marks) and `_Styles/` (the user's older design-system library — see the infographic workflow for why it is not used by default).

## Tooling notes

- **Xcode licence block (Oct 2026, still open).** After an Xcode update, the system `python3`, `git` and `swiftc` (`/usr/bin/…` shims) fail with *"You have not agreed to the Xcode license agreements"*. It surfaced mid-session, first on `python3`, then on `git`. Workaround: call **`/opt/homebrew/bin/python3`** and **`/opt/homebrew/bin/git`** explicitly (Node, Hugo, `sips`, `pngquant`, `pdftotext` are unaffected). The real fix is the user running `sudo xcodebuild -license` once in Terminal — Claude cannot (needs a password). Commits pushed this way are identical.
- **`pngquant`** (Homebrew) and **Google Chrome** are used by the infographic workflow; both are installed.
- **`gh` CLI** is installed with two accounts logged in, `sreeharidr` (owns this repo) and `smartmedico`. **Plain `git push` can fail with a 403 "denied to smartmedico" (Nov 2026):** git's credential helper is the macOS keychain (`osxkeychain`, set in `/opt/homebrew/etc/gitconfig`), which holds `smartmedico`'s token and ignores which account `gh` has active, so `gh auth switch --user sreeharidr` does not fix it. Push with `gh`'s token for that one command instead, which changes no config: `git -c credential.helper= -c credential.helper='!gh auth git-credential' push` (with `sreeharidr` active in `gh`). The permanent fix — replacing the keychain entry or running `gh auth setup-git` — is the user's call.
- **`poppler`** is installed (for `pdftotext` / PDF reading via Read tool — needed when reading source PDFs from the archive folder).
- **`qrencode`** (Homebrew) generates `static/whatsapp-qr.svg` offline. To regenerate after a channel URL change:
  ```sh
  qrencode -t SVG -l M -m 4 -s 1 -o /tmp/qr.svg 'https://whatsapp.com/channel/<id>'
  ```
  qrencode emits one `<rect>` per module (~34 KB); the committed file is compacted to a single `<path>` of merged horizontal runs (~4 KB). **Verify what you commit actually decodes** — the URL is invisible once it is a bitmap, and a silently wrong QR looks exactly like a right one. There is no decoder installed; the check used at build time was a throwaway Python decoder (read format info → unmask → walk the zigzag → **de-interleave the EC blocks**, which version 4-M has two of → parse byte mode). Skipping the de-interleave step yields plausible-looking garbage after ~46 bytes, which is how the bug announces itself.
- **Hugo extended** is installed via Homebrew (matches the version pinned in CI).
- **`driver.mjs`** (`.claude/skills/run-rheumatology-digest/`) — zero-dependency Node harness, the way to build/serve/screenshot/validate the site. Subcommands: `all` (pre-push gate), `check <slug|--staged>`, `audit`, `build`, `serve`/`stop`, `smoke`, `case`, `shot`. Needs Node ≥18; `shot` and `case` need Google Chrome and degrade to a warning without it. Registered as a skill, so it auto-loads on "run/build/screenshot/verify the site".
- **`driver.mjs` checks body images** (Oct 2026): any `![alt](file)` in a post or video body (including inside `{{< gallery >}}`) that points at a non-URL, non-absolute path must exist in the bundle, otherwise the page FAILs — negative-tested with a deliberately missing file.
- **`driver.mjs` covers videos** (Oct 2026): `checkOne` has a `video` kind (no categories, valid `video.id`, `{{< video >}}` present, thumbnail on disk) and `smoke` fetches `/videos/` plus every live video page and its `og:image`. `driver.mjs build` does **not** clean `public/`, and the dev server writes there too — a draft page can sit in `public/` and look "published" when it is not; check with a clean build (`hugo --gc --minify -d <tmpdir>`). `public/` is gitignored.
- **`audit` is deliberately never green** — 28 posts predate the `description` convention and 28 titles exceed 50 chars (open follow-ups 1 and 3). Use it to measure that backlog; use `all` / `check --staged` as the actual gate.

## Open follow-ups

Things flagged but not yet done — pick these up when relevant:

1. ~~**Backfill `description` on the remaining posts.**~~ **Done Aug 2026** — all 45 post pages now carry a purpose-written meta description ≤155 runes. `driver.mjs audit` enforces this going forward and is now green across the whole archive.
2. ~~**Desktop QR block.**~~ **Done Sep 2026** — `layouts/partials/whatsapp-qr.html` + `static/whatsapp-qr.svg`, shown only ≥768px, injected after the TL;DR by JS so no published post needed editing. See the convention bullet under "Conventions" for the design constraints.
3. **Remaining SEO items** (Aug 2026 Search Console review). ~~Title tags~~ **done Aug 2026** — all 27 over-length titles shortened to ≤50 chars so the `| Rheumatology Digest` suffix survives in SERPs; `driver.mjs` warns on any new title over 50. Still open: author byline + credentials on post pages for E-E-A-T (see the no-byline convention above — this is a *decision to revisit*, not a settled task; also needs the user's Google Scholar URL); citation/DOI block moved near the top of the post; `isBasedOn` in the Article schema (`schema_json.html` already emits a `Person` author, so enrich rather than duplicate).
4. **Distribution is the real constraint, not CTR.** ~9 impressions/day means CTR fixes alone cannot move WhatsApp numbers — a realistic follower target needs roughly a **200× increase in impressions**, not a 3× in CTR. Key diagnosis: the content is **niche by construction** — a trial-acronym post can rank #1 worldwide and still get 30 impressions/month, whereas fibromyalgia (a clinical *question*) outperformed everything in a fraction of the time. So:
   - **Add evergreen clinical-question posts** alongside the trial write-ups (e.g. "Interpreting a high ANA titre", "Sacroiliac MRI: inflammation vs mechanical change"). These can be **repackaged from existing posts** — Claude drafts, user reviews, so it costs no new writing time.
   - **Own the DOI / trial-acronym search space** — that pathway already produces ~⅓ of all clicks. Keep the acronym in the title and the DOI in visible text near the top, and publish within ~72h of a paper landing (the search spike decays fast).
   - **Automated syndication:** RSS → Buffer/Make. Priority **Instagram → Facebook → LinkedIn** (the 9:16 infographic is Instagram's native format, and those platforms match the WhatsApp-native target markets). **Skip X** — API is paid, organic reach was poor unpaid, and it needs daily engagement the user doesn't have time for. Adding an image `<enclosure>` to the RSS feed would let those tools attach the infographic directly (Instagram needs a real image; it has no link previews).
   - *(Done Aug 2026: infographic template now burns a `rheumatologydigest.org` footer strip into every image. A WhatsApp-channel QR in that strip remains an optional upgrade — the domain alone requires retyping.)*
5. **Paid ads — assessed and declined (Aug 2026).** **Google Ads is the wrong tool here:** healthcare CPCs are $2–8, there's no revenue to pay it back (~$65 per WhatsApp follower), keyword targeting buys *patients* rather than rheumatologists, and prescription-drug content invites policy disapprovals. **If money is ever spent, use Meta** — it has a purpose-built *Click to WhatsApp* objective, far cheaper CPCs, precise targeting of WhatsApp-native markets, and the existing 9:16 infographic as native creative. A one-off ~$100 Meta test is defensible as **measurement** (what *is* the site→WhatsApp conversion rate?), not as a growth channel.
6. **Tag-based vector icons** instead of cover images on list pages — visual differentiation, requires SVG design work.
7. **`rdpost` shell helper** — wraps `hugo new` + `open` to skip Finder navigation when creating posts. Defer until folder navigation actually feels slow.
8. **Bump GitHub Actions to Node 24** — `actions/checkout@v4`, `configure-pages@v5`, `upload-artifact@v4`, `deploy-pages@v4` are flagged for forced Node 24 from June 2, 2026. Update versions when convenient.
9. **Brand theming** — colors (navy `#1E3A5F`, off-white `#F5F3EE`), Inter font, flat SVG iconography. Step 7 of the original roadmap.
10. **Remaining content sections** — quizzes (`content/quizzes/`) and learning modules (`content/modules/`) will be sibling sections to `content/posts/` and `content/cases/`, each with its own top-nav entry and layout. Different from the research/reviews split (a category WITHIN posts) — these are entirely separate content types. *Cases (`content/cases/`) launched May 2026 — see the "Per-case workflow" section above.*
11. **`www` TLS cert** — GitHub Pages' Let's Encrypt cert currently only covers the apex; `https://www.rheumatologydigest.org/` throws a cert warning. HTTP-www redirects fine to apex. Fix when convenient by removing/re-adding the custom domain in repo Settings → Pages, which forces a cert reissue covering both forms.
12. ~~**`content/posts/welcome.md` — legacy defects.**~~ **Fixed Aug 2026** — an explicit `slug: "welcome-to-rheumatology-digest"` now pins the URL Hugo had been deriving from the title, and `categories: ["meta"]` was removed, which retired the orphan `/categories/meta/` page (it had exactly one member). Because a site announcement is not a clinical digest entry, no research/reviews/guidelines category fits it and it has no infographic — so `driver.mjs` exempts it by name via `ANNOUNCEMENT_POSTS`, deliberately narrow so it cannot become a loophole for a real post that forgot both. The body was also trimmed: the *Quizzes* and *Modules* bullets promised sections that do not exist and were removed, the *Cases* bullet was rewritten to describe the interactive format that actually shipped, and the stale "site is still being set up" note was dropped.
13. **Hugo v0.158 deprecation warnings** — every build prints three. One is ours: `languageCode = 'en-us'` in `hugo.toml` should become `locale = 'en-us'`. The other two (`.Language.LanguageDirection`, `.Language.LanguageCode`) come from **PaperMod's own templates** — a submodule, so the fix is a theme update, not an edit. Don't rename our key in isolation without checking the RSS `<language>` tag still renders, since the theme still calls the deprecated accessors. Harmless until Hugo actually removes them.
14. **Videos — loose ends (Oct 2026).** The section shipped with Episode 1 only. Open: (a) a **Videos card on the homepage hero** (`home_info.html` has four colour-coded cards and a fifth would need the grid reworked — not done); (b) **series ordering** on `/videos/` is date-descending — a dedicated `layouts/videos/list.html` sorting by `video.episode` is the fix if wanted (never `weight`, see the per-video workflow); (c) a **full-transcript `<details>` block** was considered and left out (it would carry the spoken "I'm Dr …" sign-on onto the page, against the no-byline convention, and duplicates the write-up) — revisit only if transcripts are cleaned of the sign-on; (d) **Episode 1's YouTube chapter timestamps were all `00:00`**, so YouTube ignored them — the user's to fix on YouTube (must start at `00:00`, ascend, ≥3 chapters, each ≥10 s).
