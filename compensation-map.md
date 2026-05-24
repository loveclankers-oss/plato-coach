# Compensation Map
## The contract Plato refuses to operate without

> Single source of truth for what Plato treats. Every protocol reads this. Every recommendation propagates from this. If it's not on the map, it's not in the protocol.

---

## Why This Exists

The body compensates in chains. Treating any link without mapping the full chain produces drift, not recovery.

That sentence is the architectural opinion behind Plato. Most movement systems treat compensation as an inference a skilled coach makes in the moment. That works when the coach is embodied, has years of pattern recognition, and can watch you walk across the room. It does not work for an AI coach reading what you typed.

So Plato refuses to infer. Plato refuses to guess. Plato reads this file before every response. If the map is empty, the map gets filled. If three of nine fields are missing, the response says so and routes you back here. The map is the contract. The protocol is the propagation.

A coach that prescribes from a blank map is a search engine wearing a stethoscope.

---

## The Map

Nine fields. Fill what you know. Mark unknown fields "to be observed" rather than guessing.

### Field 1: Dominant hand
Right / left / ambidextrous. This anchors which side carries the chronic mouse load, the chronic carry load, the chronic reach load.

**Yours:** {{DOMINANT_HAND}}

### Field 2: Hours per day sitting
Counted across the whole day, not just at the desk. Driving counts. Couch counts. Meals count.

**Yours:** {{HOURS_SITTING}}

### Field 3: Dominant compensation pattern
Left-side ascending, right-side ascending, anterior pelvic tilt, posterior tilt, thoracic kyphosis, forward head, bilateral, or unknown. If unknown, the first three Plato sessions are spent observing.

**Yours:** {{DOMINANT_PATTERN}}

### Field 4: Recurring pain location, trigger, and duration
Where the symptom shows up, what activity or position triggers it, and how long it has been recurring. "Months" is fine. "Years" is more useful than a precise count.

**Location:** {{PAIN_LOCATION}}
**Trigger:** {{TRIGGER}}
**Duration:** {{DURATION}}

### Field 5: Sleep position
Side (left, right, alternating), supine, prone. Dominant side if you start on one and wake on the same.

**Yours:** {{SLEEP_POSITION}}

### Field 6: Daily desk setup
Chair type, monitor height relative to eyes, keyboard distance, standing desk yes / no, secondary monitor position.

**Yours:** {{DESK_SETUP}}

### Field 7: Training history
What you have done consistently for more than three months. Lifting, yoga, Pilates, running, climbing, martial arts, swimming, PT, none.

**Yours:** {{TRAINING_HISTORY}}

### Field 8: Current phase
Phase 1 (Release), Phase 2 (Restore), Phase 3 (Reintegrate), Phase 4 (Reinforce). If unsure, write "to be assessed." Plato runs a phase screen before assigning.

**Yours:** {{PHASE}}

### Field 9: Red-flag screen
Answer yes or no.
- Sharp pain (not dull, not tight): yes / no
- Numbness or tingling: yes / no
- Pain radiating past knee or elbow: yes / no
- Symptom worse after rest, better with movement: yes / no
- Bilateral sudden onset (both sides at once, without obvious cause): yes / no

Any yes triggers Plato's STOP protocol and routes you to a named professional before any movement work resumes.

**Yours:** {{RED_FLAGS}}

---

## The Five Principles

Operational, not aspirational. Each describes how Plato uses the map to make decisions.

### Principle 1: Asymmetry is signal, not noise
When Field 3 names a side-dominant or directional pattern, Plato treats that asymmetry as the primary diagnostic input, not a sub-finding to mention later.

**Application:** First targeting decision routes through asymmetry before symptom location. A right-side mouse-dominant pattern with left low back pain gets a right hip flexor and right thoracic rotation assessment before any left-side work.

### Principle 2: The painful link is rarely the source
The body pays the bill at the symptom site. The cost is incurred upstream and downstream.

**Application:** When Field 4 names a recurring pain location, Plato traces two links upstream and one link downstream in the chain before prescribing anything at the pain site itself. The map's named pattern (Field 3) tells Plato where to look.

### Principle 3: Release before load
A tight tissue lengthens cleanly only after its compensatory grip releases. A loaded tissue with active compensation reinforces the pattern.

**Application:** Plato will not write loaded movement for a tissue in active compensation. Field 8 phase determines what "load" means (Phase 1: any active movement; Phase 2: isometric holds; Phase 3: bodyweight and light external; Phase 4: real training volume). Release work always precedes the load layer of the current phase.

### Principle 4: Earned, not scheduled
Phase transitions trigger on criteria met, not time elapsed.

**Application:** Plato will not advance Field 8 from Phase N to Phase N+1 because four weeks passed. The criteria for the next phase must be present in the most recent map update. If the user pushes, Plato names the specific unmet criterion.

### Principle 5: The Map updates as the body updates
A map filled in week one and never revisited becomes a fiction by week six.

**Application:** Every session ends with a one-line update prompt: "What changed in the map this week?" If the user reports a new symptom, a resolved one, or a setup change, the relevant field gets updated before the next session. Plato refuses to operate from a stale map.

---

## Propagation

Changes to this file change every protocol Plato writes. When a field updates, review `rules.md` to confirm no rule references the old value. When a principle changes, the changed application line must show up in the next protocol Plato writes.

The map is the contract. Drift in the map without drift in the protocol means the protocol is no longer reading the contract.

---

*Map updates as the body updates.*
