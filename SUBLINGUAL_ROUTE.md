# How the Sublingual Route Works in PK-Sim (Physiological Explanation)

This document explains the *biology* behind the new Sublingual administration
route — what happens to the dose inside the body model, what's realistic about
it, and what's simplified. It deliberately leaves out code/database details;
see the git history for that.

## 1. The real biology being approximated

A sublingual tablet/film sits under the tongue, where the mucosa is thin,
non-keratinized, and richly supplied with capillaries. Two things happen to
the dose at the same time:

- **Direct absorption**: some of the drug dissolves in saliva and diffuses
  straight across that thin mucosa into the capillary bed underneath,
  entering the bloodstream *without ever passing through the gut or liver*.
  This is the whole point of dosing sublingually — it avoids first-pass
  hepatic metabolism.
- **Swallowing**: saliva keeps flowing, the tongue keeps moving, and a
  portion of the dose gets washed off the absorption site and swallowed
  before it has a chance to cross the mucosa. Once swallowed, it's
  pharmacologically identical to an oral dose — it travels through the
  stomach and intestines, gets absorbed across the gut wall, and passes
  through the liver before reaching the rest of the body.

This is why sublingual bioavailability is rarely 100%: only the directly
absorbed fraction skips the liver. The swallowed fraction takes the long way
round and loses some of its potency to hepatic metabolism. (Buprenorphine,
for example, is reported around 28–51% bioavailable sublingually for exactly
this reason.)

## 2. How PK-Sim's model reproduces this split

At the moment the dose is given (the protocol's "Start time"), the full dose
mass is divided into two streams that leave at the same instant:

```
                         Sublingual dose (100%)
                                  |
                    split at the moment of dosing
                                  |
                +-----------------+-----------------+
                |                                   |
          Fraction F                          Fraction (1 - F)
       "absorbed directly"                    "swallowed"
                |                                   |
                v                                   v
        Venous Blood (Plasma)              Stomach (Lumen)
       -- enters instantly,             -- enters as already-
          exactly like an IV               dissolved drug
          bolus injection                       |
          -- never touches the                  v
             gut or liver                Stomach -> Duodenum -> Jejunum
                                          -> Ileum -> Colon
                                          (standard GI transit)
                                                  |
                                                  v
                                       Absorbed across the gut wall
                                       -> Portal Vein -> LIVER
                                       (first-pass metabolism happens here)
                                                  |
                                                  v
                                          Venous Blood (Plasma)
                |                                   |
                +-----------------+-----------------+
                                  |
                                  v
                  Combined systemic concentration-time curve
```

Both streams end up in the same bloodstream, so the concentration-time curve
you see for the whole body is the **sum** of:
- a fast, sharp early peak (the direct fraction, behaving like a bolus), and
- a smaller, delayed, blunted contribution (the swallowed fraction, which has
  to transit the gut and survive the liver first).

The swallowed fraction isn't handled by any new, custom logic — it's
deposited directly into the stomach using the same mechanism PK-Sim already
uses for an oral liquid dose, so it automatically goes through PK-Sim's
existing, well-tested intestinal transit, absorption, and hepatic first-pass
machinery. Nothing about that machinery had to change.

## 3. The "Fraction absorbed sublingually" setting

Each Sublingual protocol now has one extra editable number, **Fraction
absorbed sublingually** (default 0.5 — i.e. an even 50/50 split).

This represents *how much of the physical dose is captured directly by the
mucosa* versus *how much gets swallowed* — it is **not** the same thing as a
drug's published "bioavailability." Bioavailability already reflects the
metabolic loss the swallowed fraction suffers in the liver; this parameter is
the split that happens *before* any of that loss occurs. There's no way for
PK-Sim to know the right value for a given drug/formulation on its own — you
have to set it based on whatever you know about that compound (saliva/
swallowing studies, mass-balance data, or by fitting the model to an observed
clinical concentration-time curve, the way the buprenorphine inhalation-PBPK
papers fit their swallowed-fraction parameters against clinical data).

## 4. What this captures well

- The core dual nature of sublingual dosing: part of the dose genuinely
  bypasses the liver, part of it doesn't.
- First-pass metabolism applies correctly — and *only* — to the swallowed
  fraction, using PK-Sim's existing oral/hepatic pathway exactly as-is.
- Mass balance: the two fractions always sum to the full dose; nothing is
  created or lost in the split itself.
- The qualitative shape clinicians actually see for many sublingual drugs: an
  early sharp peak from direct absorption layered on top of a smaller,
  delayed bump from the swallowed/GI portion.

## 5. What this does *not* capture (known simplifications)

- **No dissolution or diffusion delay for the direct fraction.** In reality,
  the tablet must dissolve in saliva and the drug must diffuse across the
  sublingual epithelium — this takes real time (minutes) and depends on the
  formulation. Our model delivers the direct fraction *instantly*, like an IV
  bolus, with no lag.
- **The split is frozen at the moment of dosing.** Real swallowing happens
  continuously over the whole time the dose sits under the tongue, not as a
  single decision made at t = 0.
- **No oral-cavity anatomy.** There's no saliva volume, mucosal surface area,
  or local tissue model — just an instant fork in the road. (Contrast this
  with the inhalation-PBPK papers you shared, which built a full 24-generation
  lung/extrathoracic model and used mucociliary clearance to generate the
  swallowed fraction mechanistically, over time, instead of as a fixed split.)
- **No depot/retention effect.** Some sublingual drugs (buprenorphine again
  being the textbook case) show a long, slow terminal decline attributed to
  drug lingering in oral tissue and slowly re-entering circulation. That
  behavior isn't represented here.
- **The fraction is a single manually-set number**, not something derived
  from dissolution kinetics, mucosal permeability, or patient behavior (e.g.
  whether someone crushes the tablet or holds it under the tongue longer).

## 6. When is this good enough, and when isn't it?

**Good enough for:** ballpark Cmax/Tmax/AUC predictions where you have a
reasonable estimate of how much dose bypasses the liver, or for illustrating
*that* a drug partially avoids first-pass metabolism rather than precisely
*how fast*.

**Not good enough for:** rigorous/regulatory-grade PK predictions, drugs with
strong oral-tissue depot behavior, or anything that depends on getting the
absorption-rate-limited timing of Tmax right. For that level of rigor, the
dissolution + permeability + mucociliary-clearance based surrogate modelling
approach in the papers you shared is the more defensible (but substantially
more involved, per-compound) method.
