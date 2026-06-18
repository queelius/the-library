# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> Also read the parent conventions: `../../CLAUDE.md` (the `literature/` cross-project
> conventions: manuscript format, build patterns, lore-first workflow, license, author
> identity). This file covers what is specific to *this* book, and one thing the parent
> file cannot: this repository is **mid-rename**, and almost every artifact in it still
> identifies itself by a name that now belongs to a different book.

---

## 0. READ THIS FIRST: identity and the rename

This directory is `the-indexing-problem/`. It is **Volume III of the "Indifference of"
nonfiction suite** by Alex Towell. Its subject is Solomonoff induction, the universal
prior, and the computable multiverse.

**Almost everything inside still calls itself something else.** This repo began life as
the draft *"Multitudes: The Indifference of Measure."* That title, subtitle, and the
"Volume II" slot were later split off into a **separate, independent book** at
`~/github/literature/multitudes/` (quantum mechanics / the Born measure). What remained
here, the Solomonoff / algorithmic-information material, became Vol III. The directory,
the main source file, and the top-level identity files (README, `the-library.tex`,
`Makefile`) have now been repositioned. **The `lore/` docs and the drafted chapters have
not**, and that is where the stale identity still lives.

**Files that still say "Multitudes / The Indifference of Measure / Volume II" and must
not be trusted as current identity:**

**The rename is now complete.** As of 2026-06-17 the de-stale pass (§8) has propagated the
current identity through the lore and the drafted chapters; the table below records the
history, not outstanding work.

| Artifact | Status |
|---|---|
| **Every file in `lore/`** | **De-staled** (2026-06-17): now in the Vol III / enumeration voice. Historical note: began in the "Multitudes / measure / Vol II" voice. |
| **`chapters/`** (after the 2026-06-18 split: Ch 9 is *The Limits*, `09_the_limits.tex`; *Indifference of Enumeration* is Ch 10, `10_indifference_of_enumeration.tex`) | **De-staled** (2026-06-17): manuscript prose clean; self-references corrected and renumbered for the split. |
| `README.md`, `the-library.tex` (renamed from `indexing-problem.tex` on 2026-06-18), `Makefile` | **Fixed**: title, PDF metadata, build target, and status all corrected. |

**Current title:** *The Library: The Indifference of Enumeration* (locked 2026-06-17).
Title history: *Multitudes: The Indifference of Measure* (original) → *The Indexing Problem:
The Indifference of Computation* (intermediate) → *The Library: The Indifference of
Enumeration* (final). The directory was **moved to `literature/the-library/`** on 2026-06-18
(out of `drafts/`, alongside the published siblings); the main file was **renamed to
`the-library.tex` on 2026-06-18** to align source with title.
The thesis word is **enumeration**; "the indifference of measure" now belongs to the
sibling `multitudes/` and must not be re-asserted as this book's central claim.

**Naming, as locked:**
- **Title:** *The Library: The Indifference of Enumeration* (2026-06-17). Main title *The Library* (the Borges image), suite subtitle *The Indifference of Enumeration* ("enumeration" chosen over "computation" as the thesis word: sharper, dodges the AI-book misread, embodies the generation-is-trivial inversion). Set in `the-library.tex` (`\title`, `hypersetup`) and `README.md`.
- **Title history:** drafted as *Multitudes* → renamed *The Indexing Problem: The Indifference of Computation* (2026-06-16) → retitled *The Library: The Indifference of Enumeration* (2026-06-17). "Computation" survives only as the genre term ("computational eternalism") and in technical terms ("computable structures/multiverse"), not as the thesis word.
- **Main source file:** **`the-library.tex`** (renamed from `indexing-problem.tex` on 2026-06-18); `Makefile` uses `MAIN = the-library`. Builds produce `the-library.pdf` and `the-library.epub` directly (the earlier `-jobname` workaround is gone). Source, build outputs, metadata, and prose now all carry the display title.
- **Directory:** **`literature/the-library/`** (moved 2026-06-18 from `literature/drafts/the-indexing-problem/`, out of `drafts/` and alongside `worldlines`/`multitudes`/`on-intelligence`). The `.git` and the `origin` remote (`queelius/the-library`) travelled with it.
- **Retired:** *Multitudes: The Indifference of Measure*, now the sibling Vol II at `~/github/literature/multitudes/`.

Do **not** confuse this repo with `~/github/literature/multitudes/`. They are two
different books with a shared ancestry and an adjacent thesis. Getting them mixed up is
the single most likely failure mode in this directory.

---

## 1. Where this book sits: the "Indifference of" suite

Three nonfiction volumes, each taking settled science as bedrock, following it to a cold
structural conclusion (a deeper *eternalism*), and answering that cold with the same
chosen human response (*grace*). Each stands alone; together they descend one level at a
time.

| Vol | Directory | Subtitle | Bedrock | "Eternalism" established | Status |
|---|---|---|---|---|---|
| I | `../../worldlines/` | The Indifference of **Geometry** | relativity (3 physical axioms) | spacetime is a static 4D manifold | Published (~18.5k) |
| II | `../../multitudes/` | The Indifference of **Measure** | quantum mechanics (Everett / Born rule) | every branch is equally real | WIP; Part I drafted |
| **III** | **`.` (here)** | The Indifference of **Computation** *(candidate)* | algorithmic information theory (Bayes, Kraft, Solomonoff) | all computable structures coexist | Parked; Part I drafted, mid-rename |

**The seam this volume is built on.** Vol II *uses* the Born measure but explicitly does
**not** explain it; it postulates the measure as its single unexplained load-bearing fact,
the exact analog of Worldlines' Past Hypothesis. Vol II's lore hands the question forward
in a "philosophical note": the Born measure and Solomonoff's universal prior are *the same
kind of object* (a measure over possibilities), and pushing the measure past confirmed
physics yields the computable multiverse, "the subject of a separate, purely pedagogical
work (*The Indexing Problem*)." **That work is this book** (now titled *The Library*; the sibling Vol II repo still refers to it by the older name). Vol III's mandate, in the
user's words: *"why the Born measure, indeed why any particular system at all?"* The
universal prior is the candidate answer (physical reality as a computable subset of all
possibility), which then pushes the question back one more level: *why a measure structure
at all? why Kolmogorov complexity as the prior?* The existing chapters are "a good start,"
but they were written to *be* the measure book; re-aiming them at the *why-this-measure*
question is the substantive work ahead.

**Sibling resources (consult, don't duplicate):**
- `../../worldlines/lore/`: the suite's template. The cascade method, diagrams-as-arguments, and the grace arc ("Hello, fellow sufferer"; the double-helix braid; rage, then equanimity, then care).
- `../../multitudes/lore/` plus `../../multitudes/HANDOFF.md`: Vol II's framing of the open measure problem (the seam above). `foundations.md`, `outline.md` (Ch 6, "The Measure"), and `themes.md` (the Solomonoff philosophical note) are the relevant docs.
- `../../on-intelligence/chapters/97_philosophical_note.tex`: **the direct ancestor.** Titled "The Library and the Question of Where We Are." Its closing author's note states the philosophical arc was *extracted out of On Intelligence* into exactly this material. It already names the indexing problem, the universal prior as a prior on *reality*, CUH/Tegmark IV, and the self-as-compression. Read it before drafting; this book is its full development.

---

## 2. The core idea (and why the name)

The spine of the book is one inversion, the equivalent of Worldlines' "the speed of light
is the invariant; space and time give":

> **Generation is trivial. Indexing is everything.**

The "generator" for the totality of computable structures is a one-line program
(dovetail / enumerate all programs); the Kolmogorov complexity of "everything" is tiny.
The hard problem is not *what reality is*; it is *where you are in it*. Kolmogorov
complexity `K(x)` is exactly the length of the shortest index that picks out `x`;
Bayesian inference is indexing under uncertainty; the simplicity bias is the natural
prior on indices (forced by Kraft, not chosen for taste). This is the source of the
working title.

`lore/index.md` is essential and easy to miss: the word **"index" carries two senses**
the book must keep distinct: the *verb* (conditioning, `P(·|data)`, "where am I?") and
the *noun* (observer-imposed discrete coordinates: books, shelves, bitstrings). The
deepened thesis: the noun-index is itself an abstraction the observer brings (there is no
canonical computable index of the Library), and this *parallels the dissolution of the
self*. Self and coordinate are the same move (local compression) at two levels. The
bookshelf metaphor is a load-bearing pedagogical tool, named as imposition where it
matters and fully dissolved at the deepest point (the self chapter).

---

## 3. The intellectual architecture: bedrock vs. labeled moves

This is the editorial backbone. `lore/foundations.md` is the canonical statement; internalize it.

**Bedrock (settled mathematics, presented as theorems, non-negotiable):**
1. **Bayes' theorem** (Cox uniqueness): belief revision; says nothing about *which* prior.
2. **Kraft's inequality** `Σ 2^{-ℓ_i} ≤ 1`: the bridge that turns length into probability via prefix-free codes.
3. **The universal prior** `M(x) = Σ_{p:U(p)=x*} 2^{-|p|}` and **Solomonoff's dominance theorem** `M(x) ≥ c_μ·μ(x)`: `M` catches up to any computable distribution.
4. **The invariance theorem**: choice of universal machine is asymptotically irrelevant.

**Labeled speculative moves (interpretive; each flagged at entry; reader may refuse any):**
- **Move I: Church-Turing applied to reality** (physics is computable; the prior applies to the world). Enters Ch 6.
- **Move II: Computable Universe Hypothesis** (Tegmark IV, restricted to computable structures; `M` is a measure on *realities*). Enters Ch 6. The "cut" argument: the unrestricted ontology is *informationally simpler*.
- **Quantum mechanics: corroboration, NOT a move.** (Was "Move III"; demoted 2026-06-16, see `lore/2026-06-16-qm-as-corroboration-design.md`.) The plainest reading of the Schrödinger equation already branches: a familiar physical instance of multiplicity, and the source of the Born measure, which Ch 8 identifies with the universal prior (the bridge to *Multitudes*, Vol II). It carries no argumentative weight; a reader who rejects it loses nothing, because multiplicity rests on Move II. Enters Ch 8. The quantum branches are a special case of the computable multiverse, so QM is an instance of the picture, not an independent route to it.
- **Observer-measure (SSA / SIA / the speed prior): discussed, NOT adopted.** The book refuses to engineer Boltzmann brains away or pick an indexical assumption. With only two moves, this is no longer "a fourth move"; never frame it as one in prose. Discuss SSA/SIA/speed prior by content (Ch 8).

**The discipline (every session must preserve it):**
- **Traceability.** Every Part II conclusion must unwind to *bedrock alone*, *bedrock + Move I*, or *bedrock + Moves I,II*. Keep the source visible.
- **Never console with what is not true**, and never *engineer* a formal solution to a question the framework leaves open.
- **Never project emotional properties onto the Library.** It does not care, prefer, or punish. The measure is not benevolent. (Same discipline Worldlines applied to the manifold.)
- **Keep the math/metaphysics boundary visible at every step.** Worldlines could be uncompromising because relativity is uncontested; here the bedrock is uncontested but the moves are not, and that distinction is the book's integrity.
- **What the bedrock does *not* provide** (state honestly, don't paper over): why something rather than nothing; the hard problem of consciousness (bracketed); first-person indexical probabilities; whether the indexing problem has an accessible solution (the choice function exists; access to it does not, the axiom-of-choice analogy); the coherence of mathematics itself.

---

## 4. The moral spine, and why the closing is the hard part

The user's framing (*"ultimately about eeking out a bit of dignity and grace in a cold
reality"*) is the whole point; the mathematics is the vehicle. Three lore docs carry this
and constrain all of Part II:

- **`lore/apokatastasis.md`: the moral spine. The deepest "why" of the book.** The author writes from the *universalist position*: refuse to abandon **any** configuration to the indifference. "Heaven that requires hell is heaven that fails." This is a constraint, not a topic: it must live in the *structure*, never in the citations (do not name Origen, Hart, Gregory of Nyssa, the bodhisattva vow, or Levinas in the prose). Its consequence: the standard consoling moves used by every other multiverse book ("the other branches aren't your problem," "hellscapes are improbable," "first-person continuation means you survive") are **all foreclosed**, because each abandons some configuration.
- **`lore/grace.md`: the destination.** Same as Worldlines, in a colder room: the structure is indifferent; we are not; the only warmth is the warmth we provide each other; the braid (now between *classes of patterns*) is real at its coordinates whether or not those coordinates are unique. Camus's *il faut imaginer Sisyphe heureux* is the closing move; "Hello, fellow sufferer" is the address.
- **`lore/landing.md`: why the closing resists landing, and the craft fix.** Worldlines worked because indifference was *background* and care was *figure*. Here the indifference *contains* the care, and the symmetric-distribution argument works equally for cruelty, which eats the easy consolation. Recommended landing: **(A) indexical locality** (moral weight is local; other branches are real but morally unreachable) plus **(B) performative** (the book *is* the chosen response, author and reader as two configurations that do not abandon the unreachable) with **(C) honest-darker** as a low harmonic. Open craft problem flagged there: find the **small physical object** that holds the abstract weight (Worldlines had the light cone; this book has no external object yet).

**Information hazards are an active editorial constraint** (`lore/information_hazards.md`).
The most dangerous passages (permanence-of-suffering-across-indices, quantum immortality,
the Boltzmann shadow, self-dissolution) can land badly on vulnerable readers. The book
publishes *with care*: a crisis address near the front, resources in back-matter,
calibrated one-sentence "the framework permits this but does not require you to live in
it" notes at the three sharpest points, and a standing recommendation to demote or cut the
quantum-immortality section. When drafting Part II, treat these as requirements, not
options.

---

## 5. Editorial workflow (lore-first)

Per the `literature/` convention, **the lore bible in `lore/` is authoritative**: when
lore and manuscript conflict, fix the manuscript; when changing a fact, update the lore
doc first, then propagate to prose, then to cross-references. **Caveat unique to this
repo:** the lore is itself written under the retired "Multitudes / measure / Vol II"
identity (see §0), so it is authoritative on *substance and discipline* but *stale on
identity*. Until a repositioning pass is done (§8), read lore for the argument and the
craft, not for the title.

**Lore map** (the README's list is stale; this is what actually exists in `lore/`):

| Doc | Role |
|---|---|
| `foundations.md` | **Canonical.** Bedrock theorems, the inversion, the labeled moves, the cascade, what the bedrock does not provide, the discipline. |
| `themes.md` | Core vision, the seven themes, the two-book argument table, "What This Book Is NOT." |
| `outline.md` | **Canonical chapter structure** (15 chapters, two parts) plus per-chapter epigraph candidates, word targets, pedagogical sequencing. |
| `direction.md` | Format, tone, pedagogy, comparable works, diagrams/formulas-as-arguments, the Worldlines-as-companion-not-prerequisite rule, voice sample. |
| `index.md` | The two senses of "index"; index-as-abstraction; Picture A (object) vs Picture B (situated observer); local inference and hierarchical decomposability as anthropic constraint. |
| `grace.md` | The destination; the chosen response; the braid extended; humility about the framework. |
| `landing.md` | Diagnostic of why the closing is hard plus the recommended A/B/C landing for Part II's final chapters. |
| `apokatastasis.md` | The universalist moral spine underlying everything. |
| `information_hazards.md` | Reader-harm analysis plus required mitigations. |
| `implications.md` | What multiplicity does to each human concept (free will, death, love, self); feeds Part II chapters. |

---

## 6. Structure and current status

Two parts, **15 chapters** (per `outline.md`, the canonical structure). Target length
~20,000 to 25,000 words.

- **Part I, The Discovery** (Ch 1-9): everyday induction, then the Library inversion, then Bayes, then Kraft and the universal prior, then Solomonoff optimality, then the slip into ontology (Moves I, II), then the inhabited Library, then the observer (QM as corroboration, the Born / universal-prior bridge, "where am I?" left open), then **the limits** (no view from the top, what the framework permits, refusing the quantum reading, the Part I close).
- **Part II, The Response** (Ch 10-15): the indifference thesis, then continuation/free will, then the dissolution of death, then love across branches, then the self as a pattern-class, then the closing (the pattern describing itself).

**Drafted: full first draft complete, plus two editorial passes, a full review, and the Ch 8 split.**
All fifteen chapters (`01` through `15`) exist as `.tex`, are `\include`d by the main file, and build
to ~120 pages. Part I = 1-9 (Ch 8 *The Observer*; Ch 9 *The Limits*); Part II = 10 *Indifference of
Enumeration*, 11 *The Question of Continuation*, 12 *The Dissolution of Death*, 13 *Love Across
Branches*, 14 *The Pattern*, 15 *The Pattern Describing Itself*. The closing is a header-less coda;
its address is the single word "Stay.", its object the book in the reader's hands.

> **The 14-chapter structure was split into 15 on 2026-06-18.** Old Ch 8 ("The Observer") was split
> at the "Where am I?" / "No view from the top" seam into Ch 8 (observer, QM corroboration, Born
> bridge, where-am-I) and a new Ch 9 ("The Limits": no view from the top, the hazard catalogue,
> refusing the quantum reading, the Part I close). Part II renumbered +1 (old 9-14 to new 10-15).
> See §8. NOTE: lore docs other than this file, `outline.md`, and `README.md` may still carry the
> old 14-chapter numbers in places; trust the manuscript and these three for current numbering.

---

## 7. Build and conventions

**Build** (`make help` for the list):
```bash
make            # default: full PDF via latexmk -> the-library.pdf (reruns until TOC/refs converge)
make epub       # the-library.epub via pandoc + the kdp/ assets (validates clean with epubcheck)
make check      # quick single-pass pdflatex -> the-library.pdf
make wordcount  # detex | wc -w (falls back to cat chapters/*.tex)
make clean      # remove aux files (outputs preserved)
make distclean  # also remove the-library.pdf and the-library.epub
```
The main file is `the-library.tex` (renamed from `indexing-problem.tex` on 2026-06-18; see §0); it
`\include`s `chapters/NN_name.tex` between `\part{...}` declarations, 6x9 `book` class.
Builds produce `the-library.pdf` and `the-library.epub`.

**KDP build (`kdp/`):** `metadata.yaml` (title/blurb/categories/keywords/license, CC-BY-NC-SA-4.0),
`kindle.css` (EPUB stylesheet), `epub-filter.lua` (pandoc filter: strips LaTeX layout, turns
TikZ figures into `[Diagram: caption]` descriptions while preserving each `\label` id so
cross-reference links resolve, and lays out chapter epigraphs), and `epub-postprocess.py`
(fixes the TOC, Part labels, dedication, and the OCF mimetype entry). Adapted from
`../../worldlines/kdp/`. The one asset still missing is the **cover image** at
`kdp/the-library-cover-ebook.jpg` (1600x2560, 1.6:1); `make epub` builds without it (with a
warning) until it exists. The EPUB passes `epubcheck` cleanly.

**LaTeX / prose conventions** (confirmed against the drafted chapters):
- `\chapter{Title}` then `\section*{...}` (sections are unnumbered).
- **Epigraphs** are hand-built with a right-aligned `minipage` (`\small\itshape` quote plus `\footnotesize` attribution), *not* the `epigraph` command; match the existing pattern.
- **Figures are arguments, never decoration.** Inline TikZ (prefix-free trees, Kraft interval-tiling, the universal-prior step function, branching diagrams), each with `\caption` plus `\label{fig:...}`, referenced as `Figure~\ref{fig:...}`. **`cleveref` is not loaded**: use plain `\ref`, not `\Cref`. Every figure must let the reader *derive or verify* something.
- Theorem environments (`theorem`/`lemma`/`definition`/`proposition`) are defined, but most mathematics is **woven into prose** with display math; reserve formal environments for where precision is genuinely claimed.
- **Math mode for every symbol** (`$K(x)$`, `$\sum$`); no raw Unicode math; no CJK (romanize). Footnotes number continuously across chapters (`chngcntr`).
- **Voice:** second-person, direct, plain, companionate, unflinching, never hype: the Worldlines voice. The care must be present as *tone* from the preface, long before it is argued in Part II.
- **House style: no em-dashes** (the author's "soul" voice rule, enforced by a write hook). Use commas, colons, parentheses, or sentence breaks; restructure rather than dash. (This applies to *every* file you write here, including this one.)
- Worldlines is a **companion, not a prerequisite**: gloss any borrowed concept (block universe, worldline, the braid) inline; never write "Worldlines established X" assuming the reader has been there.

---

## 8. Repositioning work

**Done (the mechanical rename):**
- Title first moved to the intermediate *The Indexing Problem: The Indifference of Computation* (later superseded; see the final-title entry below); set in `indexing-problem.tex` (`\title`, `hypersetup`) and `README.md`.
- `multitudes.tex` renamed to `indexing-problem.tex`; `Makefile` `MAIN` updated; misnamed `multitudes.*` build artifacts removed. Builds now produce `indexing-problem.pdf`.
- `README.md` rewritten for Vol III (correct title, status, lore list, build targets).

**Done (the QM-as-corroboration restructure, 2026-06-16):**
- Quantum mechanics demoted from Move III to corroboration across the canonical lore (`foundations.md`, `themes.md`, `outline.md`, `direction.md`, `implications.md`) and the Ch 8 prose, with Ch 7's closing reconciled. The move structure is now just Move I and Move II; observer-measure is no longer framed as "a fourth move"; the Born-measure / universal-prior bridge is foregrounded in Ch 8. Decision doc: `lore/2026-06-16-qm-as-corroboration-design.md`. (Option A, Shape 2: corroboration not a load-bearing route; Ch 8 shrunk in place rather than consolidating Part I.)

**Done (the re-aim and de-stale, 2026-06-17):**
- Ch 9 retitled *The Indifference of Computation* and rebuilt around the **doubled indifference** (over indices and over systems), with simplicity named as the book's one postulate (the floor where explanations stop) and the Born-measure / universal-prior bridge carried in. Thesis sites reframed across the lore (themes #6, outline, direction, grace, index).
- Full identity **de-stale**: "Multitudes" self-references → "this book" / *The Indexing Problem*; "Volume II" → "Volume III"; across all lore docs, keeping the correct Vol II cross-references (foundations, Ch 8, themes:23, outline:80). Manuscript prose was already nearly clean.
- Five new TikZ argument-figures: doubled-indifference (Ch 9), Born ↔ universal-prior (Ch 8), where-am-I underdetermination (Ch 8), Russell's chicken (Ch 1), the braid (Ch 10). The planned measure-over-systems figure was dropped as redundant with Ch 6's `fig:cut-argument` and the Ch 9 figure.

**Done (the simplicity-prior deepening, 2026-06-17):**
- Separated simplicity's two statuses. Ch 5 ("The bedrock, complete") now states explicitly that the prior is *earned* for prediction (Kraft forces it, dominance makes it optimal, invariance makes it robust, finite-scale caveat noted). Ch 9 relocates the "honest floor": the epistemic prior is earned; the *postulate* is the ontological reading plus the meta-question (why a measure at all). Stance: **Bridge** (the optimality *motivates* the ontological leap, explicitly not a proof; the anthropic-circularity vulnerability is named in a footnote). Decision doc: `lore/2026-06-17-simplicity-prior-design.md`. Also calibrated Ch 8's observer-requirement claim (observer-*moments*, Boltzmann-style, can occur without decomposability; only inference-*working* observers require it), with `index.md` aligned to match. Objections engaged across the book: anthropic circularity (Ch 9), UTM-at-finite-scale (Ch 5), speed-prior tension (Ch 8 Boltzmann footnote).

**Done (Ch 11, the regress, and numbering, 2026-06-17):**
- `landing.md` numbering reconciled to the 14-chapter scheme (Love 11→12, Pattern 12→13, Closing 13→14; the Worldlines Ch 11 cross-ref left as-is).
- **Ch 11 (The Dissolution of Death)** drafted and wired into the main file. Built distinct from Ch 10 (Ch 10 = does experience continue; Ch 11 = what death *is* and what the living lose); carries the apokatastasis "holding" and the information-hazard calibration (the permanence-of-suffering footnote).
- **"No view from the top"** integrated (the infinite-regress idea): a new section in Ch 8 (no maximal agent; the ladder of minds has no top; the limit is the structure, not a mind; deflates the simulator/God-as-agent refuge), a resonance in Ch 9's "deeper indifference" (indifference means *unwatched*), a `grace.md` note seeding the closing (no overseer above → warmth is among the rungs), and a `foundations.md` cascade bullet (traces to bedrock + Moves I, II). Kept argument-level; the Turing-jump detail is in a footnote.

**Done (full draft complete, 2026-06-17):**
- **Ch 12 (Love Across Branches), Ch 13 (The Pattern), Ch 14 (The Pattern Describing Itself)** drafted and wired in. The book is now a complete first draft: 14 chapters, ~21k words, ~97 pages, building clean. Ch 14 is a header-less coda; landing = A+B+C (indexical locality + performative + honest-darker), object = the book in the reader's hands, address = the single word "Stay.", closing on Camus.
- The **"ladder with no top"** figure (`fig:no-top`) added to the Ch 8 regress section.
- The **contingency / "why anything"** material deepened in Ch 7 (new section "The contingency, and where it goes"): the totality dodges "why this and not that" by selecting nothing; a modal hierarchy (a particular system radically contingent, the totality minimally contingent, the measure the brute floor); theology's necessary *mind* replaced by a near-necessary *measure* that is no one. Stance: **measured** (relocates and minimizes contingency, does not resolve it). Also a Ch 7 "A note on time" beat (computation is static; time is a logical index, the same eternalism as the block universe).

**Done (title finalized + front/back matter, 2026-06-17):**
- **Title locked** to *The Library: The Indifference of Enumeration* and propagated through `indexing-problem.tex` (`\title`, `pdftitle`, `pdfsubject`), `README.md`, and the lore. "The Library" (main title) + "The Indifference of Enumeration" (suite-pattern subtitle); "computational eternalism" kept as the genre term, "computable structures/multiverse" as technical terms. Borges *Library of Babel* epigraph on the half-title.
- **Front matter** written (`00_copyright`, `00_dedication` = "For Kimberly, at every index.", `00_preface` ending "Hello, fellow sufferer. Stay with me.", `00_note` = the crisis note flagged in `information_hazards.md`) and **back matter** (`97_resources` = hotlines + "Stay at this index.", `98_reading` = Further Reading, `99_about`, `99_also_by`). Modeled on `worldlines`/`multitudes`. All build clean.

**Done (Pass 1: structural / consistency read, 2026-06-17):**
- Whole-book read by two review agents. Cross-refs, terminology, and the bedrock→Moves cascade all came back consistent. Mechanical fixes applied directly:
  - **Three Part II epigraphs swapped** off verbatim *Worldlines* duplicates: Ch 12 Vonnegut → **Rilke** (*Letters to a Young Poet*); Ch 13 Rimbaud → **Hume** (*Treatise*, the bundle-of-perceptions); Ch 14 Sagan → **George Eliot** (*Middlemarch* finale, "unvisited tombs"). (Ch 9 had already been swapped Whitman → Crane.)
  - **Ch 9 file renamed** `09_indifference_of_measure.tex` → `09_indifference_of_enumeration.tex`; `\include` updated; stale `.aux` removed.
  - **Ch 10 "the room is what we walk into" dedup**: Ch 9 keeps the motif (its thesis hinge, used twice); Ch 10's verbatim echo reworded ("...the choosing is the part it never reaches"). Builds clean, 116 pages.

**Done (Pass 1 judgment calls, 2026-06-17, author-approved):**
1. **Braid duplication resolved.** `fig:braid` moved Ch 10 → Ch 12 (its thematic home, where it was already `\ref`d). Ch 10's asymmetry section stripped of the braid sentence + figure, leaving it to do its real job (the first-person/third-person death asymmetry from quantum immortality). Ch 11 (braid's endpoint / what the living lose) and Ch 12 (the braid while it holds) now own the braid, complementary not duplicative.
2. **Ch 12 thickened** (~870 → ~1,280 w): new section "The braid you have" with a concrete grounded vignette (a kitchen, late; a mug held both-handed; the cold coffee). Doubles as the **small physical object** the `landing.md` craft problem asked for. Placed just before "The braid that went wrong" so the warm concrete scene precedes the cold turn ("so are the cruel ones"). Ch 8 overload (still ~3,377 w) left as-is for now; not split.
3. **Motif thinned (light):** Ch 12's caption-echo paragraph reworded (dropped the "multiplicity multiplies the sites" echo of the new in-Ch-12 caption, and two stacked "at these coordinates"); Ch 11 line-37 cluster varied ("at coordinates you will never reach" → "at an index you will never reach") and the line-47 "in this branch, at these coordinates" doubling cut. Closing-cadence uses (e.g., Ch 11 final line) deliberately kept.
4. **Preface count fixed:** "takes three of them" → "takes a handful of them" (dodges the 3-vs-4 grain mismatch with Ch 5's "Four ingredients").

**Done (Pass 2 line-level + full review + closing doubt + Ch 8 split + B2/B3, 2026-06-18):**
*(All §8 entries above this point use the pre-split 14-chapter numbering. The split renumbered Part II +1.)*
- **Pass 2 (line-level prose):** four parallel review agents over the whole book; 16 mechanical fixes applied (fragment-joins, de-repetitions, appositive colons, an adverb-placement fix, a dangling-modifier fix, light motif thinning, a dangling possessive). No dashes; builds clean.
- **Full bookwright review** (`docs/superpowers/reviews/2026-06-17-book.md`): math, cross-refs, and the cascade all clean; 3 BLOCKING items raised (B1 Bayes normalization, B2 `K(x)` + dominance step, B3 Ch 8 hazard calibration).
- **Closing doubt named** (author-approved): the closing (now Ch 15) asks outright whether care is enough, answers "I do not know," names the hope as hope, and chooses unsure; seeded once in the "What this does not console" section (now Ch 10). Lore: `landing.md`, `grace.md` updated.
- **Ch 8 split (14 → 15 chapters).** Old Ch 8 split at the "Where am I?" / "No view from the top" seam into **Ch 8 *The Observer*** (QM corroboration, observer definition, Born bridge, where-am-I) and a new **Ch 9 *The Limits*** (no view from the top, the hazard catalogue, refusing the quantum reading, the Part I close; Spinoza epigraph). Part II renumbered +1 (old 9-14 to new 10-15); files renamed; all in-prose chapter-number cross-references repointed, including the content-based split of old "Chapter 8" references into 8 (observer/Born) vs 9 (hellscapes/no-top). Builds clean, 120 pages, TOC verified.
- **B2 done:** `K(x)` now defined in Ch 4 (with $M(x) \geq 2^{-K(x)}$), and the Ch 5 dominance proof carries a footnote reconciling the randomized $\mu$-sampler with Ch 4's deterministic prefix-based `M` (the sampler's random bits are part of the program).
- **B3 done:** the reader-safety calibration note (the framework permits this; it does not place you in one; you may decline to live inside it) added to the hazard catalogue, now in Ch 9.

**Done (B1 + remaining Pass 2 calls + lore sweep, 2026-06-18):**
- **B1 closed:** Ch 3 now shows the Bayes normalization explicitly (dividing every count by the Library size $|\Omega|$ turns it into the probability it stands for: $|H|/|\Omega| = P(H)$, etc.), so the "every step is a rearrangement of the same count" claim is demonstrated, not asserted. The "it's just counting" restatement chain also lightly trimmed (dropped the explicit "restated" flag).
- **Pass 2 judgment calls applied:** (a) Ch 5 scaling-law overclaim hedged ("empirical confirmation" to "suggestive empirical echo," plus an explicit "analogy, not a proof" beat). (b) The Ch 13/14 "nothing else will hold" echo varied at the Ch 13 (Love) end ("holding what the structure will not hold for them"); Ch 14 keeps the clean payoff. (c) Ch 13's vignette section retitled "The braid you have" to **"Two at a table"** (breaks the four-of-five "braid..." title run; concrete anchor). (d) Motif budget: Ch 4 "simplicity is forced" triple reduced (line 121 made descriptive); Ch 2 one "trivial" varied; Ch 3 "restated" flag dropped. (e) Ch 11's two-note opening merged into one flowing caveat pair (dropped the "A second note" header + extra `\medskip`, shortened the scope note).
- **Two missed split cross-refs fixed:** `11_continuation.tex` had two "Chapter 13" references to the self chapter (now 14) that the split pass missed; both corrected. Full manuscript re-grep confirms every chapter-number reference is now correct post-split.
- **Lore renumber sweep done:** the secondary lore docs (foundations, grace, landing, index, themes, implications, information_hazards) renumbered for the split via a guided checklist, with the content-based disambiguation for old Ch 8/9 refs. Dated decision docs left as historical snapshots.

**Done (cover-to-cover proofread, 2026-06-18):**
- Four parallel proofreaders over the whole book. The manuscript came back mechanically very clean: no typos, no banned dashes, no broken LaTeX or math-mode slips, citations/arithmetic/epigraph dates all verified. Fixes applied: three bare-title "Worldlines" italicized (Ch 12 x2, Ch 14) to match the house style; **Ch 15 count corrected** "thirteen chapters" to "fourteen" (split-induced: the closing is now Ch 15 with fourteen chapters before it); a doubled "further" thinned in Ch 11; the **MWI acronym** grounded at first mention (Ch 8 footnote now reads "Many-Worlds, interpretation, abbreviated MWI"); and the six commented `\includegraphics` image stems in the renumbered Part II chapters fixed off-by-one (`ch10` through `ch15`).
- **Flagged to the author:** (a) **resolved 2026-06-18:** Ch 12 line 29 "observer-state" vs "observer-moment", author chose to leave as-is (a deliberate state-vs-moment distinction: a *state* one occupies vs a momentary *observer*); (b) **resolved 2026-06-18:** title casing checked against `BOOKS.md` canon and the books' own files: "Good As New" was already correct; the real deviation was "What's It Like to Be Bob?" which was corrected to "What's It Like **To** Be Bob?" in `99_also_by.tex`; (c) **resolved 2026-06-18:** Ch 5 epigraph attribution to Hutter confirmed correct (web-verified: the dominance result and the "dominates every computable distribution up to a multiplicative constant" framing are Hutter's; and the epigraph says "*Solomonoff's* distribution," i.e. the speaker is a commentator, not Solomonoff). No change.

**Done (KDP build scaffold + the-library output, 2026-06-18):**
- **Source renamed** `indexing-problem.tex` -> `the-library.tex` (2026-06-18); `Makefile` `MAIN = the-library`, so `make` -> `the-library.pdf` and `make epub` -> `the-library.epub` directly (no `-jobname`). Source, outputs, metadata, and prose now all carry the display title.
- **`kdp/` scaffolded** (adapted from `../../worldlines/kdp/`): `metadata.yaml` (blurb, categories, keywords, CC-BY-NC-SA-4.0, checklist), `kindle.css`, `epub-filter.lua` (TikZ -> diagram descriptions with `\label` ids preserved so cross-ref links resolve; book-epigraph attribution left dashless per house style), `epub-postprocess.py` (TOC/Part labels/dedication + OCF mimetype-stored fix). EPUB **passes `epubcheck` cleanly** (pandoc 3.1.3).
- README §Building and §0/§7 here updated for the new output names and the planned dir move.

**Done (production, 2026-06-18):**
- **Cover** generated and validated: `kdp/the-library-cover-ebook.jpg` (1600x2560, 1.6:1, JPEG/RGB, passes `kdp_validate_cover`). Library-of-Babel shelves to a vanishing point, cold indigo palette, a faint gold double-helix braid as the one warm element. Embedded in the EPUB; `epubcheck` clean.
- **DOI metadata** at repo root: `.zenodo.json` and `CITATION.cff` (CC-BY-NC-SA-4.0, ORCID, v0.1.0, repo `queelius/the-library`).
- **Git repo + GitHub**: initialized, full history committed (author Alexander Richard Towell), pushed to **https://github.com/queelius/the-library** (PUBLIC; `lore/`, `CLAUDE.md`, and the review report are included per the author's call). Build outputs are gitignored (release assets, not committed).

**Done (release + DOI + move, 2026-06-18):**
- **GitHub release `v0.1.0`** cut at https://github.com/queelius/the-library/releases/tag/v0.1.0, with `the-library.pdf` and `the-library.epub` attached.
- **DOI minted** by Zenodo: concept DOI **10.5281/zenodo.20747069** (all-versions), version DOI **10.5281/zenodo.20747070** (v0.1.0). README badge points at the concept DOI; `CITATION.cff` carries it (`doi:`).
- **Directory moved** to `literature/the-library/` (out of `drafts/`), git/remote intact.

**Still pending:**
- **Optional epigraph art** per the commented `\includegraphics` stubs (may stay unfilled per the no-decoration discipline).
- **Parent catalog refresh:** `literature/CLAUDE.md` and `BOOKS.md` still list this under `drafts/the-indexing-problem` as "Parked"; they should be updated to show it published at `the-library/` with its DOI. (Out of this repo; the user maintains those.)

> State as of 2026-06-18: editorially complete (full draft, two editorial passes, a full review, the Ch 8 split, the closing-doubt naming, all BLOCKING items, a proofread). Build produces `the-library.pdf` (120 pages) and a clean-validating `the-library.epub` with the cover embedded. KDP pipeline complete; cover, DOI metadata, and the public GitHub repo are live. **Published: `v0.1.0` released, DOI 10.5281/zenodo.20747069 (concept) minted, directory moved to `literature/the-library/`.** Remaining is optional (epigraph art) or external (parent-catalog refresh).

This CLAUDE.md is the authoritative statement of what the book *is*.
