# vista-forge.github.io

The VistA Forge org site — <https://vista-forge.github.io/>

A **plain static page**: no Jekyll, no Ruby, no Node, no build step. GitHub Pages
serves this repo's `main` branch at root, so a push to `main` is a deploy. The
`.nojekyll` file keeps Pages from running the content through Jekyll.

```
index.html            the banner, the landing content, the Explore and Docs pages, and the frame shell
assets/css/site.css   all styling; no framework, no CDN
assets/img/logo.png   the org mark (see "The logo" below)
.nojekyll             serve files as-is  ⚠️ load-bearing: Astro's _astro/ dies without it
forge-docs/           DEPLOYED ARTIFACT — do not hand-edit
cprsweb/              DEPLOYED ARTIFACT — the CPRS web mock, from the cprs-web-mock repo's
                      `make site-publish`; do not hand-edit
artifacts/            standalone pages, one folder each; index.html GENERATED
prototypes/           guides to the project's prototypes, the same shape; index.html GENERATED
proposals/            designs for work not yet built, the same shape; index.html GENERATED
research/             evidence reviews and proposals with references, the same shape; index.html GENERATED
vdocs-library/        VistA Docs' orientation page ("VistA Documentation"); hand-written, its figures
                      measured from the published index.db (2026-11-08) and ungated
scripts/artifacts_index.py  generates the four index.html pages from their folders
```

## /cprsweb — the CPRS web mock

<https://vista-forge.github.io/cprsweb/> is a clickable mock of CPRS's main window, its ten chart
tabs and the windows their code can open, laid out from CPRS's Delphi source. It is one
self-contained page at its own address, and the Explore page's card frames it at
`#/explore/cprs-web-mock` (same origin, like Docs). The
`cprs-web-mock` repo builds it (`make site-publish` writes `cprsweb/index.html` here) from the docs
repo's CPRS Navigation Design reference; to update it, rebuild there and commit the new copy here.
Nothing in this repo's gate reads that repo; if it went away, the page would stay and stop updating
(CN-D8, the docs repo's cprs-navigation tracker, 2026-10-14).

## One address, two views

The banner is permanent. Everything under it is one of two views, chosen by the
**hash route** — never by navigating away, so the address bar always reads
`vista-forge.github.io`, the back button steps one view at a time, and any view
can be linked to:

| Route | What shows |
|---|---|
| `#/architecture` (the default) | the landing content, in the page itself |
| `#/architecture/<section>` | the same, scrolled to that section, fold opened |
| `#/explore` | the Explore page, in the page itself: one card per application, each with a small drawing and the link that frames it |
| `#/docs` | the Docs page, in the page itself: one card per library — VistA Forge Docs and VistA Docs — saying what it is, with its figures, its parts and the link that opens it |
| `#/explore/vdb-explorer` | the dd-bundle browser, in a frame |
| `#/explore/cprs-configuration` | the CPRS configuration dashboard, in a frame |
| `#/explore/cprs-web-mock` | the CPRS web mock, this site's own `/cprsweb/`, in a frame |
| `#/docs/forge-reference` | the generated `m`/`v` surface reference, in a frame, opened on its stack map (`/forge-docs/map/`): the whole stack drawn as layers, each part a link into its chapter |
| `#/docs/forge-reference/<book>` | the same, opened at one of its five books: `v`, `vsl`, `m`, `msl`, `products` (VSCode) |
| `#/docs/vdocs` | VistA Docs' orientation page, titled *VistA Documentation*, this site's own `/vdocs-library/`, in a frame (same origin): what the Inventory and the Library hold, and how the web app and the MCP server read one index; its two links open the next two routes |
| `#/docs/vdocs/library` | the Library — the VA's own manuals, full-text searchable — this site's own `/vista-docs/`, in a frame |
| `#/docs/vdocs/inventory` | the same app opened on its Inventory (`/vista-docs/#inventory`): every file the VA Software Document Library lists |
| `#<section>` | a bare legacy anchor — read as `#/architecture/<section>` |

That last row is load-bearing: the published reference's own nav links back here
with bare anchors (`#stack`), and so do older links. They keep working; one naming
a section that is gone (`#repos`, dropped 2026-10-07) opens the page at the top.

**The landing content is still in `index.html`, not in a frame**, and so are the
Explore and Docs pages, a second and third `<main>` hidden until their routes show them. Only the five
applications are framed, and that is the point: the page a crawler and a reader
get at the root URL is the same document it always was.

**A menu opens on hover, and only on hover** (operator, 2026-10-14): the mouse
entering a menu opens its panel, leaving shuts it. The shut waits 200 ms,
because the panel hangs a few pixels below its button and the pointer crosses
that gap on the way down. **A click on the button loads that menu's main page**
— Home `#/architecture`, Explore `#/explore`, Docs `#/docs`
(the Docs page), each named by the menu's `data-home` — and nothing else; the
menu stays open while the pointer is still on it. A touch is not a hover, so on
a phone a tap only loads the main page, whose own links reach everything the
panel lists. A keyboard opens a menu by tabbing onto its button, and Escape
shuts it. The banner marks the menu whose area you are in, its main page
included. A click inside a frame never reaches this page, so a menu also shuts
when focus leaves the window.

The Explore page's drawing of VistA Explorer uses real files, read from the
dd-bundle that application is built from (the source comment in `index.html`
names the fields); like everything else on the page, nothing re-checks it.

### The frames

VistA Explorer and CPRS Explorer are served from the project's own machine over
a public Tailscale Funnel (`minty.warg-torino.ts.net`). **VistA Docs' app is
`/vista-docs/`**, on this same origin: the public repo `vista-docs`, published by
its own GitHub Pages site under this address. It is plain files, searched in the
reader's browser, so it does not depend on the project's machine; `vista-atlas`
builds it from the public manuals release (`npm run site` there). **The CPRS Web Mock is
this site's own `/cprsweb/`**, framed from the same origin like Docs. **Docs frames this
site's own `/forge-docs/`** — the copy in this repo, refreshed from the same
build the publish host serves, so it is the same bytes without an origin
boundary. That is worth three things: it loads from inside the project's own
network, where a public page may not embed the publish host; it does not
depend on the home server being up; and a choice the reference keeps in
`localStorage` reaches it, because `localStorage` is per-origin and this is
now the same origin.

All five are shown under this banner rather than linked away to theirs. Consequences worth knowing before changing
anything here:

* **A new frame is built for every view, never `iframe.src = …` on a live one.**
  Re-pointing a frame that has already loaded pushes a session-history entry, so
  the reader's next Back press undoes the *frame's* navigation instead of
  returning to the view they came from. The first load of a freshly inserted
  frame replaces instead of pushing. Measured here; it is not the obvious
  one-liner.
* **Nothing sits between the banner and the application.** The framed view has
  no strip of its own: the banner already says which view this is and the
  application says its own name, so a bar repeating both was chrome charged
  against the thing it framed. A word appears over the empty frame while it
  loads, and a notice appears only when something is wrong.
* **The wait is bounded, and names WHICH failure.** A cross-origin frame reports
  neither success nor failure to the page around it, so the two are told apart
  by asking the frame whether it ever navigated: a frame that has not is still
  this page's own `about:blank` and its location reads back; once the
  cross-origin document commits, the same read throws. Still same-origin after
  6 s means the browser refused to send the request (see below); navigated but
  unfinished after 20 s means the host is slow or down. Both carry the direct
  link. A timeout alone blames the wrong party — it did, on the first day.
* ⚠️ **From inside the tailnet, the frames do not load, and nothing here can fix
  that.** `minty.warg-torino.ts.net` resolves to a tailnet address on this
  network and to Tailscale's public ingress everywhere else, and a page served
  from the public internet may not embed a host that resolves to a private
  address. The operator is the only reader affected — which also means a result
  from this box is not evidence about the published site. Measured, with the
  four alternatives ruled out, in
  `docs/memory/a-tailnet-published-origin-cannot-be-embedded.md`.
* **A cross-origin frame cannot be styled or read from here**, so anything the
  framed page must do differently is the framed page's own job. The reference
  used to render its own copy of this banner directly under it; since
  2026-09-19 it detects being framed (`window.self !== window.top`, pre-paint)
  and hides its banner entirely, having first moved its search box and its
  theme control into a left rail that also carries the page's headings and the
  site tree. (Since 2026-09-21 it has no banner and no theme control at all;
  the rail holds the search box and the tree.) Under this banner it is two panes and nothing else. That is a
  change in the `forge-docs` repo and a republish, never an edit to the
  deployed copy here.
* **This site has one theme, light** (operator, 2026-10-05): the banner's
  light/dark toggle, its pre-paint script on every page and the dark tokens
  were removed. The reference has no theme control of its own; its pre-paint
  script still applies a choice saved under `starlight-theme` or `theme`,
  light when there is none, and nothing writes either any more. The two
  Explore views, on the publish host, follow their own default.
* **Nothing here sets `X-Frame-Options` or a `frame-ancestors` policy**, on
  either side. If the publish origin ever grows one, these views go blank.

Without JavaScript the landing page is unchanged, the menus fall back to
hover/focus, and a `<noscript>` note links the five applications directly.

## `forge-docs/` — a deployed copy, not source

That directory is the built `v` surface reference, served at
<https://vista-forge.github.io/forge-docs/>. It is **generated in the
`forge-docs` repo and copied here**; nothing in this repo produces it and
no gate here grades it. To refresh it, follow that repo's
`docs/guides/publishing.md` — never edit these files in place.

## `artifacts/` — standalone pages, one folder each

Pages first made as Claude artifacts and published here so anyone can read
them without signing in. Each folder is self-contained: its own `index.html`,
with a `<title>` and a `<meta name="description">`, and the files it loads.
The copy here is the one to edit; the artifact on claude.ai is a draft that
does not update this one, nor this one it.

`artifacts/index.html`, the collection at
<https://vista-forge.github.io/artifacts/>, is generated from the folders by
`scripts/artifacts_index.py`, and `make check` reds when it is stale or when a
folder lacks its page, title or description. **Nothing on the landing page
links here**: where the collection belongs on the site is still to be decided
(operator, 2026-09-29).

To add one: put the page in `artifacts/<name>/index.html` with its files
beside it, run `make artifacts`, then `make check`, and push. The collection
page is the list of what is published; this README keeps none.

## `prototypes/` — guides to the project's prototypes

The same shape as `artifacts/`, for pages about a prototype someone can try:
what it is, how to reach it, and pictures of the current build (operator,
2026-10-05). `prototypes/index.html`, at
<https://vista-forge.github.io/prototypes/>, is generated by the same script
and red-gated by the same `make check`, and nothing on the landing page links
to it either. A page moves between the two by `git mv` of its folder; its
links to pages in the other collection are written `../../artifacts/<name>/`,
and its old address is left to 404, since a redirect page would be a page
that describes nothing.

## `proposals/` — designs for work not yet built

The same shape again, for a proposal or specification whose subject does not
exist yet (operator, 2026-10-09; the first was Certo Chat). Each page
says on its face that what it describes is not built. `proposals/index.html`,
at <https://vista-forge.github.io/proposals/>, is generated by the same script
and red-gated by the same `make check`, and nothing on the landing page links
to it. When the thing is built, the page is rewritten for what was built and
moved by `git mv` into the collection that fits.

## `research/` — evidence reviews and design proposals, with their references

The same shape again (operator, 2026-10-23; the first was the composite care
table from the `certo-connect` repo). A page here is a review or a proposal
written for the operator, carrying the references it was drafted from, and
says on its face whether what it describes is built. The source of truth is
the Markdown proposal in its own repo; the page here is a rendering of it made
once and edited here if at all. `research/index.html`, at
<https://vista-forge.github.io/research/>, is generated by the same script and
red-gated by the same `make check`, and nothing on the landing page links to
it.

## Gates

```
make check           the gate — reaches no network; run before every push
make artifacts        regenerate artifacts/, prototypes/, proposals/ and research/ index.html from their folders
```

## Editing

Open `index.html` and edit. To preview, open the file in a browser directly, or
serve the directory (`python3 -m http.server`) if you want paths to resolve the
same way they do in production.

The palette is **semantic, not decorative** — keep the mapping intact when adding
sections:

| Token | Means |
|---|---|
| `--ember` | the `v` layer — VistA-specific |
| `--cyan` | the `m` layer — engine-neutral |

**One theme, light** (operator, 2026-10-05). The tokens live on bare `:root`;
there is no dark block, no toggle, and nothing reads `prefers-color-scheme`,
so every reader sees the same page. (Dark was an opt-in from 2026-08-30, and
the default from 2026-08-14 before that.)

### The palette is restated in `forge-docs`

The reference site is a wing of this one and wears the same chrome, but it is a
separate deployment built by Starlight — there is no shared stylesheet, and a
`<link>` across origins would be an off-host load its `offline-check` forbids.
So the same token values are restated in `forge-docs/site/src/styles/forge.css`
(in the `forge-docs` repo), mapped onto Starlight's own `--sl-color-*` names.

**Nothing gates the agreement.** A change to a token here is a change there as
well, and the only way to see a drift is to look at the two pages side by side.
The same goes for the header: that repo's `src/components/OrgNav.astro` mirrors
this one's. The reference has no theme control; it still applies a saved
`starlight-theme` or `theme` value, and since 2026-10-05 nothing writes either.

**The Docs menu is two entries** (operator, 2026-11-08): *VistA Forge Docs*, the reference's stack
map, and *VistA Docs*, whose orientation page (`/vdocs-library/`) is titled *VistA Documentation*. Both
keep plain generic names: the VA Software Document Library (VDL) is named once, as the source, and
called the catalog after that. The reference's five books are reached from its own map and sidebar; their routes
(`#/docs/forge-reference/<book>`) stay, so older links keep working.

⚠️ **The two navs no longer agree, and the drift is now hidden rather than
reconciled.** This banner is three menus (Home / Explore / Docs), each with its icon;
`OrgNav.astro` is still the five flat links it mirrored before. Inside the Docs
view that nav is not rendered at all — the whole banner it sits in is hidden
(see the frames section above) — so a reader never sees the two disagree. They
still disagree for anyone who opens the reference directly, and its links still
point at bare anchors this router happens to accept. Reconciling them is a
change in the `forge-docs` repo; not rendering one of them is not the same
thing.

## Nothing on the page is generated

The `m` and `v` repo tables, generated from the org registry by
`scripts/site-gen.py`, left with their section ("Every repo in the org",
operator, 2026-10-07), and the generator, its `data/repos.json` snapshot and
its two gates went with them. Everything on the page is now hand-written, and
nothing checks it: the prose, the by-the-numbers figures and the tables that
remain. Keep them honest yourself; the counting method is in
`docs/memory/site-content-is-unguarded.md`.

**Link a repo only when it is public.** Most of the org is private, and a link
to a private repo is a public 404. Public today: `tree-sitter-m`,
`vista-atlas`, `vista-compass`, and the `ghcr.io/vista-forge/vista-iris`
container image (the image is public even though its build repo is not).

## The logo

`assets/img/logo.png` is the org avatar, used **unmodified, on its white plate** —
rounded and ringed by CSS (`.logo-tile`, `.brand__mark`) so it reads as a product
mark.

It is deliberately **not** background-removed. The mark is a 3D render whose
brightest chrome facets are the same pure white as its backdrop and connect to it,
so every automated knockout either leaves the drop shadow behind or eats notches
out of the V's bevels. If a transparent version is ever wanted, re-export it from
the original render with an alpha channel rather than post-processing this PNG.
See `docs/memory/org-logo-treatment.md`.

## Licensing

The page makes **no licensing claim**, by decision: the open-core split (`m-*`
Apache / `v-*` AGPL + commercial, decided 2026-07-08) is still pending attorney
review, and each repo's `LICENSE` is the source of truth in the meantime. Revisit
once `docs/licensing/open-core-relicense-rollout-tracker.md` lands in the `docs`
repo.
