# Business Case — Customer Feedback Analyzer

**Owner:** Yyug Mohapatro · **Status:** Complete (analysis + dashboard spec) · **Last updated:** 2026-07

## The problem, in one number

An e-commerce team collects thousands of product reviews. Someone skims the 1-star ones when they have time. **The other 95% of the signal is never read** — which means the company is paying to collect feedback it doesn't act on.

Demonstrated on the public Kaggle **Women's E-Commerce Clothing Reviews** dataset (~23,000 reviews with star ratings), standing in for any mid-size retailer's review corpus.

## Cost of the status quo (stated assumptions)

| Assumption | Value |
|---|---|
| Reviews/week | 500 |
| Time to read + tag one review manually | 45 sec |
| Analyst fully-loaded cost | $35/hr |
| Manual reading cost/week | 500 × 45s = 6.25 hrs → **~$219/wk (~$11k/yr)** |
| Realistic manual coverage | ~20% of reviews get read → **80% of signal lost** |

The real cost isn't the labor — it's the **decisions not made** because the insight never surfaced: the recurring sizing complaint that a size-guide fix would have solved, the shipping-delay spike that predicted a churn wave.

## The proposal

A workflow that reads **100% of reviews automatically**, tags each with sentiment and topic using off-the-shelf models, and surfaces the result as a dashboard the merchandising and support leads actually open on Monday morning.

No model training. The product skill here is **selecting and *validating* the right off-the-shelf models** and turning their output into a decision surface — not building a classifier. See [workflow.md](workflow.md) and [evaluation.md](evaluation.md).

## ROI

| | Manual (today) | Automated (proposed) |
|---|---|---|
| Coverage | ~20% | 100% |
| Cost/week | ~$219 | ~$5 compute + amortized setup |
| Latency | days, if ever | minutes |
| Output | ad-hoc notes | ranked topic Pareto + urgent-negative queue |

Payback is immediate on labor alone; the real return is faster, evidence-backed merchandising decisions.

## Who cares (stakeholders)

| Stakeholder | What they get |
|---|---|
| **Merchandising lead** | Which products/categories drive complaints → what to fix or delist |
| **Support lead** | Urgent-negative queue → respond to at-risk customers within SLA |
| **Marketing** | Verbatim positive themes → real language for copy & social proof |
| **Exec** | Sentiment trend line → one number for "are customers getting happier?" |

## From insight to action (worked examples)

| Insight the dashboard surfaces | Action it triggers |
|---|---|
| "Sizing" is the #1 negative topic, concentrated in Dresses | Add/fix size guide + model-measurements on dress PDPs |
| Negative sentiment on "shipping" spikes week-over-week | Investigate carrier/warehouse before it becomes a churn event |
| "Quality" complaints cluster on one supplier's SKUs | Supplier review / sourcing decision |

## Recommendation

Build the automated triage workflow. It's cheap, uses proven models, and converts a currently-wasted data asset into weekly decisions. The gating risk is **model accuracy on our data** — which is why this project ships with a real evaluation, not a vibe check ([evaluation.md](evaluation.md)).
