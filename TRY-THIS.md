# Try This

From zero to coached in 5 minutes. Three steps, paste-ready prompts, no setup work.

---

## Step 1: Load the folder

Clone the repo. Create a new Claude project (claude.ai → Projects → New). Name it `plato`. Upload these files to the project knowledge base:

- `identity.md`
- `compensation-map.md`
- `rules.md`
- `examples.md`
- `personas/sam-left-side.md`
- `personas/riley-anterior-tilt.md`
- `personas/outside-niche-postpartum.md`
- `reference/fascial-chains.md`
- `reference/myofascial-release.md`
- `reference/scraping.md`

Skip `WRITEUP.md`, `README.md`, and the `LICENSE`. Those are for you, not for Plato.

---

## Step 2: Run the refusal test

Open a chat in the project. Paste this exactly:

> my back is tight, what should I do

**What you should see:** Plato refuses to prescribe. It asks you to fill the Compensation Map. It probably names specific fields it needs to see. The response opens close to: *"I don't write generic routines. Fill in the Compensation Map. I'll write the protocol from that."*

If Plato hands you a list of stretches instead of refusing, something is broken. Open an issue.

---

## Step 3: Run the protocol test (using Sam's persona as your Map)

In the same chat, paste:

> Use Sam's persona file as my Compensation Map. My current state: my low back hurts after sitting for 4 hours. Write the protocol.

**What you should see:** A Phase 1 protocol with four buckets (TODAY / THIS WEEK / NEXT 4 WEEKS / DON'T-DO-YET), drills targeting Sam's left-side ascending chain (left glute med work, right hip flexor stretch, standing side-bend away from the high left shoulder), and a Confidence line with a 5-signal breakdown.

Compare what you got against `personas/sam-left-side.md`. Every drill should trace back to Sam's named pattern.

---

## Step 4 (optional): See the persona-preserves-difference proof

In the same chat, paste:

> Now use Riley's persona file as the Map. Same complaint: my low back hurts after sitting for 4 hours. Write the protocol.

**What you should see:** A completely different protocol. Hip flexors both sides (not just right), thoracic extension over a foam roller, glute bridge isometric, breath work on the back. Same complaint, different chain, different protocol.

This is the methodology-preserves-difference claim made tangible. The two protocols should not be interchangeable.

---

## Step 5 (optional): Fill your own Map

If the system reads as a coach you'd actually use, copy `identity.md` and `compensation-map.md` into a text editor. Fill in your real fields (the placeholders use `{{LIKE_THIS}}` syntax). Replace the project's files with your filled versions. Open a new chat. Start with: *"Reading my Compensation Map. What's the first thing you need to know about my current state?"*

Plato will ask. Plato will not lecture. That is the entire product.

---

## Sanity checks

- If Plato prescribes a stretching routine on Step 2, Rule 0 didn't load. Re-upload the files.
- If Plato hands you a Wikipedia-style explanation of fascia, Rule 13 didn't load. Re-upload the files.
- If the response uses em-dashes, Rule 2 didn't load. Re-upload the files.

*Five minutes from clone to coached. If it took longer, the folder is broken. Open an issue.*
