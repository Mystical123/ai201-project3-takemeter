# TakeMeter Planning Document

## Community

**r/ufc** — the main subreddit for UFC and MMA discourse. This community is a strong fit for a classification task because posts range enormously in quality and intent: some are structured arguments about fighter attributes and matchup dynamics, some are bold opinions stated with no evidence, some are immediate emotional reactions to fight results or news, and some are fight predictions. These distinctions are real and meaningful to people who participate in the community — regulars actively call out "hot takes" and distinguish them from genuine analysis.

---

## Label Taxonomy

### `analysis`
A post that makes a structured argument using specific evidence — stats, fight tape observations, historical matchups, or fighter attributes. Evidence is specific and verifiable.

- **Example 1:** "Makhachev's path to beating Topuria runs through the clinch — his takedown percentage against southpaws is significantly higher and Topuria's sprawl has only been tested once at this level."
- **Example 2:** "People forget that Poirier has been rocked in 4 of his last 6 fights. His chin has been a liability since the Hooker fight — this isn't new."

### `hot_take`
A bold, confident opinion stated without supporting evidence. The post asserts rather than argues. The claim might be true, but no reasoning is provided.

- **Example 1:** "Jones would destroy Ngannou in a rematch, it's not even close. Ngannou got lucky once."
- **Example 2:** "Topuria is already the GOAT of featherweight. No one is touching him for the next 5 years."

### `reaction`
An immediate emotional response to a specific real event — a fight result, a weigh-in, an arrest, post-fight footage. Little to no argument. The post is expressing a feeling in the moment.

- **Example 1:** "WHAT A CHIN. I cannot believe he survived that shot and came back to finish. Insane."
- **Example 2:** "Seeing the damage on Topuria's face after that fight is crazy. Dude went to war."

### `prediction`
A forecast of a future fight outcome, round finish, or fighter performance before an event. Forward-looking, not reacting to something that already happened.

- **Example 1:** "Paddy finishes him in round 2, the size difference is going to be too much."
- **Example 2:** "I see this going to a decision. Neither guy has the power to put the other away early."

---

## Hard Edge Cases

**Prediction + reasoning:** A post like "Topuria wins because his footwork neutralizes any striker — he'll pick him apart for 5 rounds" is forward-looking about a specific upcoming fight.

**Decision rule:** If the post is forward-looking about a specific upcoming fight, label it `prediction` regardless of whether reasoning is included. `analysis` is reserved for posts that evaluate fighter attributes or past performance without forecasting a specific upcoming bout.

**Hot take with one stat:** A post like "Poirier's chin is shot — he got rocked by Islam and Islam doesn't even have KO power" cites a specific moment but uses it to support a dramatic claim.

**Decision rule:** If the evidence is a single cherry-picked moment used to justify a sweeping conclusion, label it `hot_take`. If the post establishes a pattern across multiple fights or opponents, label it `analysis`.

---

## Data Collection Plan

- **Source:** r/ufc — post titles, post bodies, and top-level comments from recent threads
- **Collection method:** Manual copy-paste into a CSV spreadsheet
- **Target distribution:** ~50 examples per label (50 analysis, 50 hot_take, 50 reaction, 50 prediction)
- **If a label is underrepresented:** Search r/ufc specifically for content that fits that label (e.g., search "prediction" threads before events, or post-fight threads for reactions)
- **CSV columns:** `text`, `label`, `notes` (for difficult cases)

---

## Evaluation Metrics

**Accuracy** alone is not sufficient because the dataset has 4 classes. A model that predicts `reaction` for everything could still get 25–30% accuracy by chance.

Additional metrics:
- **Per-class F1** — the harmonic mean of precision and recall for each label. This reveals if the model is failing on a specific label even when overall accuracy looks acceptable.
- **Confusion matrix** — shows which label pairs the model confuses and in which direction. Critical for diagnosing whether `hot_take` and `analysis` are being mixed up, which is the hardest boundary.
- **Macro F1** — average F1 across all 4 classes, weighted equally. Better summary metric than accuracy for a 4-class task.

---

## Definition of Success

A classifier is genuinely useful for a community moderation or discourse quality tool if it meets all of the following:
- Overall accuracy ≥ 70% on the test set
- No single class F1 below 0.55 (model must learn all 4 distinctions, not just the easy ones)
- Fine-tuned model outperforms the zero-shot Groq baseline by at least 10 percentage points on overall accuracy

---

## AI Tool Plan

**Label stress-testing:** Provide label definitions and edge case rules to Claude and ask it to generate 10 posts that sit at the boundary between `hot_take` and `analysis`, and between `prediction` and `analysis`. If any generated posts can't be cleanly classified, tighten the definitions before annotating 200 examples.

**Annotation assistance:** May use an LLM to pre-label a batch of examples by providing the label definitions and asking for one label per post. Every pre-assigned label will be reviewed and corrected manually before being committed to the dataset. Pre-labeled examples will be tracked with a note in the `notes` column.

**Failure analysis:** After fine-tuning, paste misclassified examples into Claude and ask it to identify common patterns — post length, sarcasm, specific label pairs being confused. Verify patterns manually before including in the evaluation report.

---

## Stretch Features (to be updated)

- [ ] Inter-annotator reliability
- [ ] Confidence calibration
- [ ] Error pattern analysis
- [ ] Deployed interface
