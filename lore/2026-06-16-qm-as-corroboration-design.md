# Design spec: QM/MWI from a Move to corroboration

**Date:** 2026-06-16
**Status:** Proposed (awaiting author approval). This is a dated decision/migration doc, not
canonical lore. Once executed, the canonical docs (`foundations.md`, `themes.md`,
`outline.md`, `direction.md`) carry the change and this file becomes a historical record.

## The decision

Demote quantum mechanics / the Many-Worlds Interpretation from a co-equal labeled
speculative **Move** (currently Move III) to **non-load-bearing corroboration**. Vol III's
ontological spine becomes:

> **bedrock + Move I (Church-Turing applied to reality) + Move II (CUH).**

QM no longer appears as a route the reader must take. It appears in exactly two roles, both
of which are "instance" or "explanandum," never "argument":

1. **A familiar physical instance of multiplicity.** The plainest reading of the unmodified
   Schroedinger equation already branches; the reader does not even have to adopt an
   interpretation to notice that nature is comfortable with more than one realized outcome.
   This is corroboration, not a premise.
2. **The explanandum, via the Born measure.** Vol III's thesis identifies the Born measure
   with the universal prior (a measure over possibilities). So the Born rule appears as the
   thing being explained, the bridge to *Multitudes* (Vol II), not as a separate route to
   multiplicity.

(This is "Option A" from the conversation: corroboration, not a shorter-but-still-load-bearing
route. If on reflection a load-bearing physics path is wanted instead, say so before
propagation; it changes the cascade section below.)

## Why this is right for *this* book (not just shorter)

- **MWI branches are a special case of the computable multiverse.** The universal prior
  ranges over all computable structures; the branches of one wavefunction are one
  neighborhood of that space (already stated in `themes.md` and `foundations.md`). So in
  Vol III's own ontology, QM-multiplicity is an instance of the multiplicity CUH supplies,
  not an independent source of it.
- **Suite division of labor.** Vol II (*Multitudes*) owns physics-grounded multiplicity: the
  full superposition, decoherence, Born-rule treatment. Vol III owns computation-grounded
  multiplicity. Re-deriving QM here is redundant with the book next door.
- **Lower ask of the reader.** "Notice that physics you already accept hints at multiplicity"
  is a smaller request than "adopt an interpretation of QM." It softens resistance to CUH's
  much larger multiplicity rather than opening a second contested front.
- **Consistency with the existing framing.** `foundations.md` already calls MWI "a refusal to
  add a postulate." Presenting it as the default-physics echo rather than a metaphysical Move
  is faithful to how the lore already characterizes it.

## The cost, stated honestly

Demotion shifts the entire ontological weight of Part II onto **CUH (Move II)**, the more
metaphysically expensive move. A reader who accepts QM/MWI but rejects CUH gets no *formal*
multiplicity result from Vol III; they get it from Vol II.

This is judged acceptable, and arguably correct suite design: concentrating the ontological
commitment on CUH is consistent with Vol III's central bet (computational ontology), and the
physics-grounded reader is fully served by Vol II. The QM corroboration functions as the
on-ramp that makes CUH's multiplicity feel less exotic.

## The new move structure

- **Move I: Church-Turing applied to reality.** Unchanged. Enters Ch 6.
- **Move II: Computable Universe Hypothesis (Tegmark IV, restricted).** Unchanged in content,
  but now the **sole** ontological move. Enters Ch 6.
- **(former Move III) MWI:** demoted, unnumbered, presented as a short corroboration passage,
  not a from-scratch derivation.
- **(former Move IV) observer-measure (SSA / SIA / the speed prior):** still discussed and not
  adopted, but the "fourth move we declined" framing is **removed**. With only two numbered
  moves, this becomes simply: the framework permits a "where am I?" question; the literature
  offers SSA, SIA, the speed prior; this book uses none of them. (This removes an awkward bit
  of internal bookkeeping that never belonged in the reader's view anyway.)

## Cascade relabel (`foundations.md`)

- "Bedrock alone" and "Bedrock + Move I": unchanged.
- "Bedrock + Moves I, II (CUH)": now carries the **full** ontological picture (multiplicity,
  the Library as substrate, the indifference thesis).
- **Delete** the "Bedrock + Moves I, III (MWI) without CUH already gives most of the cascade"
  block. The physics-only route is no longer offered as a formal path; it survives only as the
  corroboration remark.
- Every Part II conclusion now traces to *bedrock + Move I + Move II*.

## Three things the trim must protect

"Shorten the QM chapter" means cut the superposition to decoherence to Born-rule *pedagogy*
(Vol II carries it). It must **not** cut:

1. **The plain-QM-already-branches anchor** (kept, as corroboration). This is the valuable,
   low-ask part of what MWI was doing.
2. **The observer / "where am I?" / what-the-framework-permits hinge** (Boltzmann brains,
   hellscapes). This is the Part I to Part II pivot and the locus of the information-hazard
   mitigations (`information_hazards.md`). It is not QM-mechanics and survives the demotion
   intact.
3. **The Born-measure to universal-prior identification.** This is Vol III's reason to exist
   and the bridge to Vol II. It should be kept and arguably *foregrounded*, not cut. (Watch
   the trap: "shrink QM" and "keep the Born measure" point in opposite directions; the Born
   rule is the thesis and survives, the interpretational machinery around it is what goes.)

## Chapter shape (one open decision)

The QM demotion frees roughly 1 to 1.5 pages. Two shapes; the choice is the one open call:

- **Shape 2 (default, faithful to the ask): shrink in place.** Ch 8 stays "The Observer." Its
  MWI section becomes a short corroboration passage with a Vol II cross-reference; the
  observer definition, "where am I?", the permitted-horrors catalog, the Born-measure bridge,
  the Camus turn, and the Part I close all stay. Smallest change; delivers exactly "shorten
  the chapter."
- **Shape 1 (optional tightening): consolidate Part I from 8 to 7 chapters.** Fold the surviving
  observer / permitted-horrors material so two Part I chapters merge. Tighter book, but risks
  overloading the merged chapter. **Recommendation: defer this decision until after the
  Shape-2 trim, then judge from the actual trimmed prose whether consolidation is warranted.**

## Cross-reference discipline

Add an explicit "developed at length in *Multitudes*" pointer, and gloss QM inline just enough
that a Vol-III-only reader is not lost (the "companion, not prerequisite" rule from
`direction.md`). Default gloss depth: two or three sentences (what branching is) plus the
corroboration claim plus the pointer. No more.

## Downstream edit checklist (the migration)

This QM restructure is the first concrete slice of the larger "re-aim the argument" work in
`CLAUDE.md` §8. Order of operations (lore first, then prose):

1. `foundations.md`: rewrite the moves section (drop MWI as a move; reframe as corroboration;
   rewrite the "Move IV not taken" framing to "observer-measure discussed, not adopted"); relabel
   the cascade; delete the "MWI-alone gives most of the cascade" block.
2. `themes.md`: adjust the speculative-moves mentions, the two-book argument table (the MWI row),
   and "What This Book Is NOT" ("three labeled moves" becomes "two").
3. `outline.md`: revise the Ch 8 description (MWI to corroboration; keep observer, permitted
   horrors, Born bridge); update the "three moves" framing and the Part II cascade-tracing notes;
   record the optional Shape-1 consolidation as a deferred decision.
4. `direction.md`: the pedagogical-sequencing list (Ch 8 "MWI as second route" becomes "QM as
   corroboration") and the "three labeled moves" mentions.
5. `index.md`: coherence check only (its "where am I?" / Picture B material is CUH/observer based,
   not MWI-dependent, so it should need no substantive change).
6. Prose: rewrite the MWI section of `chapters/08_the_observer.tex` per Shape 2; touch forward
   references in `chapters/06_the_slip.tex` and `chapters/07_the_inhabited_library.tex`, and check
   `chapters/09_indifference_of_measure.tex` does not lean on MWI-as-move.
7. `CLAUDE.md`: update §3 (moves now I and II) and §8 (mark this slice done).

Note: this slice intersects the broader de-stale/re-aim pass (the "indifference of measure" title
thesis still appears throughout the lore and chapters). The QM demotion can land independently, but
when editing `foundations.md`/`themes.md`/`outline.md` it is efficient to fix the stale identity
language in the same passages being touched.
