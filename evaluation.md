# Model Evaluation Criteria — Customer Feedback Analyzer

The point of this doc: **an off-the-shelf model is a hypothesis until you test it on your data.** Most GenAI portfolio projects skip this. This one treats "is the model good enough to base decisions on?" as the central question.

## Sentiment: validated against star ratings (free ground truth)

The dataset ships with 1–5 star ratings. That's labeled truth we didn't have to create.

**Mapping:** 1–2★ = negative, 4–5★ = positive, 3★ = neutral (excluded from the binary agreement check).

| Metric | Target | Why |
|---|---|---|
| Agreement (model vs stars) on 1–2★ / 4–5★ | **≥85%** | Below this, sentiment-driven decisions aren't trustworthy |
| False-negative rate (model says positive, review is 1–2★) | Track & minimize | A missed angry customer is worse than a miscategorized happy one |

**How:** run the model on the full set, compare predicted sentiment to the star-derived label, report a confusion matrix + agreement %. If agreement < 85%, the mitigation is threshold tuning on the model's confidence score before any fine-tuning is even considered.

## Topic tagging: no ground truth → structured spot-check

Zero-shot topics have no labels to check against, so we sample.

| Check | Method | Pass bar |
|---|---|---|
| Topic precision | Human-label a random 100 reviews; compare to model's top topic | ≥80% of the 100 correctly topic'd |
| Coverage | % of reviews assigned at least one topic above confidence threshold | ≥90% (else labels are too narrow) |
| Label-set fit | Do the 7 labels actually capture what customers talk about? | Review the "no confident topic" bucket for missing themes |

## Known failure modes (and what we do about them)

| Failure mode | Example | Mitigation |
|---|---|---|
| **Sarcasm** | "Great, another shirt that shrank. Love it." | Flag: reviews where sentiment is positive but rating is 1–2★ → route to a small manual-review bucket. Don't pretend the model catches sarcasm. |
| **Mixed reviews** | "Fabric is lovely but it runs two sizes small" | Allow multi-topic tagging; sentiment reported at review level with a known ceiling. Sentence-level sentiment is a v1 upgrade, noted not built. |
| **Neutral/factual** | "Ordered a medium, arrived Tuesday." | 3★ + low-confidence sentiment → excluded from trend to avoid diluting signal |
| **Non-English / gibberish** | — | Language filter at prep; out-of-scope reviews quarantined, not force-classified |

## The trust rule

The dashboard ships with its own accuracy stated on it — "sentiment agreement: X% vs verified ratings." Stakeholders make decisions with the error bar visible. A model presented as certain when it's 85% accurate is a worse product than an honest 85%.

## What we deliberately did not measure

F1 tuning, ROC curves, per-class calibration — this is a triage tool that ranks topics for human action, not an automated decision system. The eval matches the stakes: good enough to prioritize, always human-reviewed before a business decision. Over-evaluating would be as much a mistake as not evaluating.
