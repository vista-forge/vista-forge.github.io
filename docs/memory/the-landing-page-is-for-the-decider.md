---
name: the-landing-page-is-for-the-decider
description: The landing page is written for someone deciding, not someone building — three claims with figures, and EVERY technical thing folded at the bottom. Do not re-technicalise it.
metadata:
  type: project
---

# The landing page answers three questions, and the mechanism is an appendix

**Operator, 2026-09-20.** The page opened on the toolchain — continuous
integration, test-driven design, coverage floors, driver seams — all true and
unreadable to anyone who is not already a developer. It is now written for the
person **deciding**, with the person **building** served by a fold at the
bottom.

## The shape, which is the decision

1. **What is VistA?** (`#vista`), the ONE section about VistA: the system VA
   uses to deliver medical care and benefits to veterans ("platform, through
   which" was clunky), and **not just an EHR but a comprehensive,
   lifelong, nationwide, integrated veteran care system serving nearly 1,400
   hospitals and clinics** (VA's 1,380, rounded), with functions specific
   to veterans and VA, and no claim about what other systems lack (the operator's
   wording, 2026-12-31; "far more than an EHR" had read as marketing; said
   once, in the opening paragraph: the three cards under it, half EHR, half ERP and
   built by VA, were dropped by the operator on 2026-12-30), then one common
   core, one platform, one cloud. "VistA today" was a section of its own
   for a few hours; the operator merged it (2026-12-27) because both described
   the same system. Epic is compared once, under "One platform".
   Then **Why VistA Forge?** (`#why`): the transition from one core, platform
   and cloud to managing 4 million lines of code with AI, what Forge provides,
   and ONE button, the toolkit download.
2. **The three words as three cards**, closing `#why`, each with its claim in a line: *safe,
   tested, reversible change* · *current tools for a proven language* · *the same
   checks for people and AI*.
3. **One section per claim**: a figure, then three columns: **what it is · how
   it works · what it is worth**.
4. **`#technical`**: ONE fold, shut, holding everything else.

**The section bar** (`#jump`, operator, 2026-12-27) names the five main
sections: What is VistA?, Why VistA Forge?, and one per claim. A section added or
renamed changes the bar, the Home menu and the text artifact together. The test
results have no section of their own: they open *Hardened* (`#evidence`),
because the testing is what lets AI work on VistA.

## What the operator settled for the text (2026-12-27)

* Compare VistA with **Epic only**: same M language and database, both on IRIS.
  Name no other record system, and keep every kind of VA politics off the page.
* **"All VistAs", with no number** (operator, 2026-12-31: 130 was too much
  detail; VA's published count stays in the page's source note). **99.62%** is our own count by
  line between two systems (foia and vehu), so the page says "two systems";
  for all of them it says "nearly identical", VA's own published words.
* The **common core** (about 4 million lines) is the centerpiece of the story.
  The page says Forge provides the tools for it, never that Forge manages VA's
  systems: it has run on demonstration systems only.
* The heading is **one common core, one platform, one cloud** (2026-12-27).
  The operator found "one code base, one database" too geeky; the point is that
  nearly identical code makes all VistAs manageable as one. Do not bring back
  "one database": each VistA has its own, and what they share, with each
  other and with Epic, is the IRIS platform.
* The three "One ..." cards stay short and free of jargon (2026-12-31): no
  "FedRAMP", no "M technology". "Over 200 AI and cloud services" is Amazon's own
  total; those cleared for VA's part of it are fewer. The operator was told so
  and chose the wording that Amazon provides them to all VistA systems.
  They state the current state only, no history ("Since 2024" was dropped).
* Every section has the same whitespace on both sides of its divider
  (`--section-pad`), and its heading is the same size, "What is VistA?" included.
* Positive, forward-looking wording for technical readers; no next steps, no
  proposals to VA. Source code is "available on request"; the toolkit is the
  public download.
* **New text goes into the text artifact first; push only after the operator has
  read it and says so** (2026-12-27: two rewrites had gone live before they
  could read them). Every push to `main` publishes the site.

⚠️ **"How does it work" is a technical detail and belongs in the fold.** The
temptation on every future edit is to move a good technical fact up because it
is impressive. That is the state this replaced.

## The figures are HTML, and that is a decision too

Not one drawn image and not a generated one: HTML figures reflow on a phone
(three columns → one at 390px) and stay correct by construction, because the
labels are the page's own text. The operator considered generated infographics
on 2026-09-20 and **chose to keep the HTML ones**.

**The nationwide picture under "What is VistA?" (operator, 2026-12-30)** is
inline SVG and HTML, for the same reason. What the operator settled:

* The cloud on the left, a horizontal two-way arrow, the US map on the right,
  **in one row at every width, phones included**. Do not stack it.
* **The cloud box is a square, as high as the map** (2026-12-31; before that it
  was as wide as the map too). The two bars are as wide as the grid, which is
  **10 servers wide by 6 deep** at every width.
* **The arrow is at the center of the page.** On a phone the cloud and map fill
  the row instead, so it sits a little to the left.
* The servers, under the label **"VistA cloud grid"**, are an illustration,
  not a count.
* The map says **1,380 VA health care facilities**, VA's published count.
  1,500 was offered first and has no VA source.
* The two bars under the servers are **"IRIS platform"** and "AI and cloud
  services" (2026-12-31). Forge is no longer in the drawing, so the note that it
  has run on demonstration systems only went with it; put that note back if
  Forge ever returns to the cloud box.

## Two things the restructure broke, both fixed — expect them again

* **Nested folds need every ANCESTOR opened**, not just the nearest. The router
  walks up from the target opening each one, and opens the target's own fold
  too. Opening only `closest()` leaves an anchor inside a shut outer fold and
  it scrolls to nothing.
* **An unshrinkable flex item does not wrap — it overhangs.**
  `.strata__line-text` was `flex: none`, and its sentence was exactly the 16px
  of horizontal scroll the page had at 390px. Measure the overflowing element;
  do not guess which one it is ([[site-content-is-unguarded]] is the same
  habit applied to prose).

## What is still ungated here

The prose, the figures and the by-the-numbers figures are hand-written and
**rot silently**. Since 2026-10-07 that is the whole page: the generated
`m`/`v` repo tables, the one gated part, were dropped with their section.
