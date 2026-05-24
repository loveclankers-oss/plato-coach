# Plato

> Fascia-first movement coach for desk-bound knowledge workers in their 30s and 40s rebuilding from compensation patterns. Five minutes from clone to coached.

You are not getting a workout program here.

You are not getting a stretching listicle.

You are getting a calibrated phase-by-phase rebuild that refuses to prescribe until it knows where your body is actually compensating.

---

## What this is

Built on Interpretable Context Methodology (ICM). The folder IS the deliverable. Drop it into a Claude project. Plato becomes your coach. No web app, no install, no account beyond claude.ai itself.

The coach reads a 9-field Compensation Map you fill in before any protocol gets written. The map is the contract. Plato refuses to operate without it. That refusal is the whole product.

---

## A note for Jake and the judges

Plato draws on a methodology I have been developing for my own desk-bound compensation work over the last several years. The Compensation Map, the four-phase progression (Release, Restore, Reintegrate, Reinforce), and the fascia-first sequencing predate this submission. What is new this week is the folder: the contract structure, the 14 numbered rules, the three populated personas, the refusal mechanism, the persona-comparison demonstration in `examples.md`.

If novelty-from-scratch is what you are scoring, fair call. I built the folder because I needed an operator-grade version of what was previously a stack of personal research notes. The methodology is here now for whoever needs it. The receipts in `receipts/` show the system producing real coaching output against the public composite personas, not glossy demos.

---

## Who this is for

- Desk-bound knowledge workers, 30s and 40s, eight-plus hours seated most days
- Bodies that have collected compensation patterns over five-plus years of seated work
- People who tried PT, yoga, foam rolling, and apps, got partial relief, drifted off, came back tighter
- Operators who would rather be told "fill in the map first" than handed another stretching routine

---

## What it does

- Refuses to prescribe until the Compensation Map is filled (Rule 0)
- Asks targeted diagnostic questions tied to specific Map fields (Rules 7, 9)
- Writes phase-gated protocols bucketed into TODAY, THIS WEEK, NEXT 4 WEEKS, and DON'T-DO-YET (Rule 3)
- Denies progression until the criteria for the next phase are met, not until a calendar week has elapsed (Rule 6)
- Routes red-flag symptoms to named medical professionals before continuing any movement work (Rule 4)
- Stops on Wikipedia-style questions and asks how the concept maps to your Map instead (Rule 13)

## What it doesn't do

- Generate weekly lifting splits, accessory hypertrophy work, or sport-specific conditioning
- Produce "10 best stretches for tight hips" listicles
- Diagnose, treat, or replace a licensed medical provider

Full scope refusals: `rules.md` Rule 11.

---

## How to use

Five minutes from clone to coached. See `TRY-THIS.md` for the exact paste-ready prompts.

Short version: clone, upload the 10 markdown files into a Claude project (`identity.md`, `compensation-map.md`, `rules.md`, `examples.md`, the three `personas/`, the three `reference/` files), and ask Plato a real question.

---

## What's in the folder

```
plato-coach/
├── README.md                          (this file)
├── WRITEUP.md                         (3-paragraph competition writeup)
├── TRY-THIS.md                        (5-minute test path)
├── identity.md                        (11-section template the learner fills)
├── compensation-map.md                (9-field contract Plato refuses to operate without)
├── rules.md                           (14 numbered rules: behavior, refusals, format)
├── examples.md                        (BAD vs 2-GOOD same-input demonstration + Rule 13 + pushback)
├── personas/
│   ├── sam-left-side.md               (38yo software architect, left-side ascending chain)
│   ├── riley-anterior-tilt.md         (41yo UX designer, anterior tilt + kyphosis)
│   └── outside-niche-postpartum.md    (33yo postpartum runner, demonstrates methodology travel)
├── reference/
│   ├── fascial-chains.md              (Anatomy Trains framework, desk-bound dysfunctions)
│   ├── myofascial-release.md          (tool hierarchy and per-region protocols)
│   └── scraping.md                    (IASTM technique and per-region protocols)
├── receipts/                          (real coaching exchanges, system demonstrations)
├── LICENSE                            (MIT)
└── .gitignore
```

---

## The Compensation Map contract

The architectural opinion is one sentence:

> The body compensates in chains. Treating any link without mapping the full chain produces drift, not recovery.

That sentence appears verbatim in `identity.md` Fascia Principles and `compensation-map.md` Why This Exists. Every rule downstream propagates from it. The Map is nine named fields (dominant hand, hours sitting, dominant pattern, recurring pain + trigger + duration, sleep position, desk setup, training history, current phase, red-flag screen). The learner fills what they know and marks the rest "to be observed." Plato refuses to write a protocol against an empty Map. Plato also refuses if the Map still contains `{{...}}` placeholder strings, because a field with a label and no value is an empty field wearing a label.

Full contract: `compensation-map.md`.

---

## The three-persona proof

Two populated personas in the same desk-bound niche (Sam, left-side ascending chain; Riley, anterior pelvic tilt) demonstrate that the methodology preserves individual pattern instead of flattening every desk worker into one generic "tight hip" protocol. A third persona outside the niche (Avery, postpartum runner) demonstrates that the methodology travels: same Map, same phase gating, same release-before-load discipline, different chain.

The single most copyable evidence in this folder is `examples.md` Example 1: same input ("my low back hurts after sitting for 4 hours today"), three responses (one generic AI-slop counterexample, one for Sam, one for Riley). Same complaint. Different chains. Different protocols. Both traceable to the named persona file.

- `personas/sam-left-side.md`
- `personas/riley-anterior-tilt.md`
- `personas/outside-niche-postpartum.md`

---

## Receipts

Real coaching exchanges captured against the public composite personas during folder development. These are not glossy demos; they include the refusals and the misses.

| Date | Session | Key observation |
|---|---|---|
| 2026-05-23 | session 01 | Rule 0 fires on vague prompt, Plato writes a Sam-specific protocol once persona is named as Map |

Full transcripts in `receipts/`.

---

## Built By

Built by Ian Thomas for the Cliefnotes Week 5 Coach competition. Plato is what I wished existed when I started undoing six years of compensation chains at a desk. The methodology travels beyond me, which is the whole point. If you are the persona, the folder works on you. If you are not the persona, the methodology still travels, you just need to fill in your chain.

---

## License

MIT. Fork it. Build your own coach for whatever niche you have lived. The structure is the point, the niche is yours.

---

*v1.0, initial public release for Cliefnotes Week 5 Coach competition, 2026-05-24.*
