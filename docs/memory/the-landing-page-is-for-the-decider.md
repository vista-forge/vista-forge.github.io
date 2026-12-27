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

1. **Hero** (`#vista`): VistA today as four cards (one platform, one common core,
   one database technology, one cloud), the line that Forge builds on that
   foundation, then three short columns (the same
   foundations as Epic; built by VA for veteran care; what Forge adds), then ONE
   button, the toolkit download.
2. **The three words as three cards**, each with its claim in a line: *safe,
   tested, reversible change* · *current tools for a proven language* · *the same
   checks for people and AI*.
3. **One section per claim**: a figure, then three columns: **what it is · how
   it works · what it is worth**.
4. **`#evidence`**: the latest dated run on the two live demonstration systems.
5. **`#technical`**: ONE fold, shut, holding everything else.

## What the operator settled for the text (2026-12-27)

* Compare VistA with **Epic only**: same M language and database, both on IRIS.
  Name no other record system, and keep every kind of VA politics off the page.
* **Exactly 130** VistA systems, never "about". **99.62%** is our own count by
  line between two systems (foia and vehu), so the page says "two systems";
  for all 130 it says "nearly identical", VA's own published words.
* The **common core** (about 4 million lines) is the centerpiece of the story.
  The page says Forge provides the tools for it, never that Forge manages VA's
  systems: it has run on demonstration systems only.
* Say **one database technology**, not "one database": each of the 130 systems
  has its own. "The same as Epic" is said of the database platform.
* Positive, forward-looking wording for technical readers; no next steps, no
  proposals to VA. Source code is "available on request"; the toolkit is the
  public download.

⚠️ **"How does it work" is a technical detail and belongs in the fold.** The
temptation on every future edit is to move a good technical fact up because it
is impressive. That is the state this replaced.

## The figures are HTML, and that is a decision too

Not one drawn image and not a generated one: HTML figures reflow on a phone
(three columns → one at 390px) and stay correct by construction, because the
labels are the page's own text. The operator considered generated infographics
on 2026-09-20 and **chose to keep the HTML ones**.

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
