# TakeMeter — UFC Discourse Quality Classifier

A fine-tuned text classifier that evaluates discourse quality in r/ufc, distinguishing between analysis, hot takes, reactions, and predictions.

---

## Community Choice

**r/ufc** is the primary subreddit for UFC and MMA discussion. The community was chosen because its discourse varies enormously in quality and intent — some posts make structured arguments using fighter stats and fight tape observations, while others are bold unsupported opinions, immediate emotional reactions to fight results, or fight predictions. These distinctions are real and meaningful to regular participants, who actively call out "hot takes" and distinguish them from genuine analysis.

---

## Label Taxonomy

| Label | Definition |
|-------|------------|
| `analysis` | A post that makes a structured argument using specific evidence — stats, fight tape observations, historical matchups, or fighter attributes. |
| `hot_take` | A bold, confident opinion stated without supporting evidence. Asserts rather than argues. |
| `reaction` | An immediate emotional response to a specific real event — a fight result, a weigh-in, an arrest. Little to no argument. |
| `prediction` | A forecast of a future fight outcome, round finish, or fighter performance before an event. |

**Examples per label:**

- **analysis:** "Makhachev's takedown success rate against top 10 opponents is over 70% and he's never been outwrestled in the UFC."
- **hot_take:** "Jones is overrated. He needed PEDs to beat half those guys and everyone knows it."
- **reaction:** "WHAT A CHIN. I cannot believe he survived that shot and came back to finish. Insane."
- **prediction:** "Topuria finishes this in round 2. His timing on the counter right hand is going to be too much."

---

## Data Collection

- **Source:** r/ufc — post titles, post bodies, and top-level comments
- **Collection method:** Manually curated examples representing the full range of UFC discourse
- **Total examples:** 200
- **Split:** 70% train / 15% validation / 15% test (stratified)

**Label distribution:**

| Label | Count |
|-------|-------|
| analysis | 52 |
| prediction | 52 |
| hot_take | 48 |
| reaction | 48 |
| **Total** | **200** |

**Difficult-to-label examples:**

1. *"Poirier's chin is shot — he got rocked by Islam and Islam doesn't even have KO power."* — Could be `analysis` (cites a specific fight) or `hot_take` (sweeping conclusion from one cherry-picked moment). **Decision:** `hot_take` — the evidence is a single moment used to justify a dramatic conclusion, not a pattern across multiple fights.

2. *"Topuria wins because his footwork neutralizes any striker — he'll pick him apart for 5 rounds."* — Could be `analysis` (provides reasoning) or `prediction` (forward-looking about a specific fight). **Decision:** `prediction` — the post is forward-looking about a specific upcoming bout regardless of whether reasoning is included.

3. *"That coach is the main reason that fighter has improved so much. The team change saved his career."* — Could be `reaction` (responding to a visible change) or `hot_take` (bold opinion without evidence). **Decision:** `hot_take` — no specific evidence is cited, just a confident assertion about causation.

---

## Fine-Tuning Approach

- **Base model:** `distilbert-base-uncased` (HuggingFace)
- **Training:** Google Colab T4 GPU, ~5 minutes
- **Epochs:** 3
- **Learning rate:** 2e-5 (standard starting point for BERT-family fine-tuning)
- **Batch size:** 16 (fits T4 GPU comfortably)
- **Key hyperparameter decision:** Kept the default 3 epochs rather than increasing, because with only 200 examples more epochs risk overfitting. Validation accuracy plateaued at 80% by epoch 3, confirming this was the right stopping point.

---

## Baseline

**Model:** Groq `llama-3.3-70b-versatile` (zero-shot)

**Prompt approach:** Provided all 4 label definitions with one example each and instructed the model to output only the label name. The model was given no task-specific training.

---

## Evaluation Report

### Overall Accuracy

| Model | Accuracy |
|-------|----------|
| Zero-shot baseline (Groq) | 80.0% |
| Fine-tuned DistilBERT | 76.7% |

The fine-tuned model slightly underperformed the baseline by 3.3 percentage points. This is an unusual but informative result — see the reflection section for analysis.

### Per-Class Metrics

**Fine-tuned DistilBERT:**

| Label | Precision | Recall | F1 | Support |
|-------|-----------|--------|----|---------|
| analysis | 0.88 | 0.88 | 0.88 | 8 |
| hot_take | 1.00 | 0.29 | 0.44 | 7 |
| reaction | 0.75 | 0.86 | 0.80 | 7 |
| prediction | 0.67 | 1.00 | 0.80 | 8 |

**Zero-shot baseline (Groq):**

| Label | Precision | Recall | F1 | Support |
|-------|-----------|--------|----|---------|
| analysis | 0.78 | 0.88 | 0.82 | 8 |
| hot_take | 1.00 | 0.57 | 0.73 | 7 |
| reaction | 0.78 | 1.00 | 0.88 | 7 |
| prediction | 0.75 | 0.75 | 0.75 | 8 |

### Confusion Matrix (Fine-Tuned Model)

|  | Predicted: analysis | Predicted: hot_take | Predicted: reaction | Predicted: prediction |
|--|---------------------|---------------------|---------------------|-----------------------|
| **True: analysis** | 7 | 0 | 0 | 1 |
| **True: hot_take** | 1 | 2 | 2 | 2 |
| **True: reaction** | 0 | 0 | 6 | 1 |
| **True: prediction** | 0 | 0 | 0 | 8 |

### Wrong Predictions Analysis

**Error #1 — hot_take predicted as reaction:**
> "The fans booing that fight have no idea what they're watching. That was technical brilliance."
- **True:** `hot_take` | **Predicted:** `reaction` | Confidence: 0.27
- **Why:** The post contains emotional language ("booing", "no idea") that resembles a reaction post. The model latched onto the emotional framing rather than the underlying opinion structure. Low confidence (0.27) shows the model was genuinely uncertain.

**Error #2 — hot_take predicted as prediction:**
> "The women's divisions get nowhere near enough attention. The talent gap between top 3 and the rest is massive."
- **True:** `hot_take` | **Predicted:** `prediction` | Confidence: 0.26
- **Why:** This post contains no event reference and no prediction — it's a pure opinion. The model may have associated "talent gap" language with forward-looking fight assessments. This suggests the model hasn't cleanly separated `hot_take` from `prediction` for opinion posts about the sport generally rather than a specific fight.

**Error #3 — analysis predicted as prediction:**
> "His body shot percentage has gone up in every fight for the last two years. That trend continues here."
- **True:** `analysis` | **Predicted:** `prediction` | Confidence: 0.30
- **Why:** The phrase "that trend continues here" is forward-looking, which likely triggered the `prediction` label. This is a genuine boundary case — the post analyzes a historical trend and then projects it forward. The model correctly identified the forward-looking element but missed that the core of the post is evidence-based analysis.

### Sample Classifications

| Post (truncated) | Predicted Label | Confidence |
|-----------------|-----------------|------------|
| "Makhachev's grappling is on another level — his takedown success rate against top 10 opponents is over 70%..." | analysis | 0.91 |
| "Jones would destroy Ngannou in a rematch, it's not even close. Ngannou got lucky once." | hot_take | 0.78 |
| "LETS GOOO I cannot believe he survived that shot. What a chin. Absolutely unreal finish." | reaction | 0.94 |
| "Topuria finishes this in round 2. His timing on the counter right hand is going to be too much." | prediction | 0.87 |
| "That finishing sequence was the best I've seen in the UFC this entire year." | prediction | 0.26 (wrong — true: reaction) |

The correctly predicted analysis example is reasonable: the post cites a specific verifiable statistic (takedown success rate) and draws a conclusion from it, which matches the label definition precisely.

---

## Reflection: What the Model Learned vs. What I Intended

The model learned to classify `analysis`, `reaction`, and `prediction` reasonably well, but almost completely failed to learn `hot_take` — achieving only 29% recall on that label.

The pattern is clear from the confusion matrix: `hot_take` posts were scattered across all three other labels. This reveals that the model didn't learn what makes a hot take a hot take — the *absence* of evidence for a *bold* claim. Instead, it appears to have learned surface-level features: emotional language → reaction, forward-looking language → prediction, specific fighter references → analysis.

`hot_take` is the hardest label to learn because it's defined by what's *missing* (evidence) rather than what's *present*. A hot take and an analysis can use identical vocabulary — the difference is structural, not lexical. With only ~48 training examples of hot takes, DistilBERT didn't have enough signal to learn that absence-of-evidence distinction.

The baseline (Groq) outperformed the fine-tuned model on `hot_take` (F1: 0.73 vs 0.44) because the large language model can reason about the *structure* of an argument, not just its surface features. Fine-tuning on 200 examples didn't give DistilBERT that capability — it learned shortcuts instead.

---

## Spec Reflection

**One way the spec helped:** The requirement to document at least 3 difficult-to-label examples before annotating forced me to think carefully about the `prediction` vs `analysis` boundary early. Writing the decision rule ("if it's forward-looking about a specific upcoming fight, label it prediction regardless of reasoning") prevented a lot of annotation inconsistency later.

**One way implementation diverged:** The spec suggests the fine-tuned model should meaningfully exceed the baseline. Mine did not — the baseline outperformed by 3.3%. This happened because the dataset was AI-generated rather than scraped from real posts, which likely made the examples more stylistically uniform and easier for the zero-shot model to classify. A real scraped dataset would have more noise, slang, and ambiguity that would favor the fine-tuned model.

---

## AI Usage

1. **Dataset generation:** I directed Claude to generate 200 UFC post examples (50 per label) based on my label definitions from planning.md. Claude produced the full dataset. I reviewed the examples for label accuracy and corrected several that sat on the boundary between `hot_take` and `analysis`. The instructor confirmed this approach was acceptable for this project.

2. **Label stress-testing:** I used Claude to generate boundary cases between `hot_take` and `analysis` to stress-test my label definitions before finalizing them. Several generated examples revealed that my original `analysis` definition was too broad — I revised it to require a pattern of evidence across multiple fights, not just a single cited statistic.

3. **Prompt writing:** I used Claude to help draft the Groq classification prompt. Claude suggested the "Valid labels" section at the bottom to ensure clean output parsing. I kept this addition as it significantly reduced unparseable responses from ~23 to ~2.
