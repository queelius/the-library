# Design spec: deepening the simplicity prior

**Date:** 2026-06-17
**Status:** Approved in direction (stance chosen); a dated decision/migration doc, not canonical lore.

## The problem

Ch 9 currently plants its "honest floor" under the wrong claim. It says, in effect, "why
simplicity? there is no further answer; it is the book's one postulate." But Part I already
answers "why simplicity" at the epistemic level with theorems, not taste. The floor is
mislocated, and the book gives away its strongest card (the provable optimality of the
universal prior) by implying simplicity is arbitrary.

Simplicity has two statuses, which the book must separate:

1. **Epistemic, earned.** Why simplicity as the prior for *prediction*?
   - **Kraft** forces length-weighting: you cannot place more mass on long programs and stay a probability measure. Simplicity is the geometry of self-delimiting description, not a preference.
   - **Solomonoff dominance** makes the universal prior *optimal*: it catches up to any computable distribution, so it is not one option among many.
   - **Invariance** makes it robust to the choice of universal machine, up to a constant.
2. **Ontological + meta, postulated.** The leap from "simplicity is the optimal *prediction* measure" to "simplicity is the measure on what is *real*" (CUH), plus the bottom: why a measure at all, why reality is the kind of thing prediction can grip.

## The decision: stance = BRIDGE (motivates, not proves)

The epistemic optimality of simplicity is offered as a genuine *reason* to take simplicity
ontologically, while being explicitly flagged as motivation, not proof.

The bridge, stated carefully: we proved that the simplicity prior tracks whatever reality is
doing better than any computable alternative. If a prediction rule provably tracks reality
better than any other, that is *suggestive* that reality has the structure the rule assumes:
that reality is itself simplicity-weighted and computable, the kind of thing the prior is
optimal *for*. This is not a valid inference (a perfect map is not the territory; "best
predictor of X" does not entail "X is built like the predictor"). The reader can decline it
and keep the epistemic result; CUH stays a labeled move. But the move is now *motivated* by
the optimality rather than merely posited. That is the work the bridge does.

(Stances considered and not taken: **Firewall** keeps epistemic and ontological strictly
separate, giving CUH no support from the optimality. **Deflationary** holds the distinction
collapses under CUH. The author chose Bridge: motivate CUH with the optimality, while naming
the inference as suggestive, not a proof.)

## The relocated floor

Even granting the bridge, two things remain genuinely unexplained, and this is where
explanations stop:

1. Why simplicity is *also* the ontological measure (the bridge motivates this; it does not establish it).
2. The meta-floor: why a measure at all, why reality is the kind of structure prediction can grip.

The "honest floor" in Ch 9 moves here, off "why simplicity at all" (which is answered) and
onto "why simplicity *ontologically* / why a measure at all" (which is not).

## Plan (lore-first, then prose)

- **Ch 5 (The Optimality):** add a short beat, "Why this prior and no other," marshalling Kraft + dominance + invariance *explicitly* as the non-arbitrariness of simplicity (currently implicit). End with a forward pointer: this optimality will matter again when we ask not how to predict but what is real.
- **Ch 9 (The Indifference of Computation):** revise the bottoming-out paragraph. Credit the earned epistemic prior; make the bridge move (optimality motivates the ontological reading, explicitly not a proof); relocate the floor to "why simplicity ontologically / why a measure at all."
- **Objection footnotes** (brief, the strongest three):
  - *Anthropic circularity.* Does the prior "work" only because we arose in a simple, predictable world (a selection effect), not because reality is simple? Response: dominance is a theorem about all computable distributions, not contingent on our world being simple, so the *epistemic* result survives. But the *ontological bridge* is genuinely vulnerable here (we would find simplicity ontologically natural either way), which is exactly why it is a bridge and not a proof. Name this honestly.
  - *UTM at finite scale.* Invariance is asymptotic; the cross-compiler constant matters for any finite agent ("no free lunch for Solomonoff"). Already flagged in foundations.md.
  - *Speed-prior tension.* The plain universal prior ignores runtime; the speed prior penalizes it (Bennett's logical depth). The book uses the plain prior; note the alternative exists and changes the picture (ties to the Boltzmann discussion, where the speed prior was discussed and not adopted).

## Discipline

Keep the math/metaphysics boundary visible even while bridging: the bridge is presented as an
inference the reader can refuse, never as a derivation. Do not let "best predictor" silently
become "true ontology." The whole point of the Bridge stance is that the motivation is real
and the gap is named.
