# Customer Feedback Analyzer

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rajyyug1132/customer-feedback-analyzer/blob/main/prototype/feedback_analyzer.ipynb)

**Turn thousands of unread product reviews into a ranked list of what to fix — using off-the-shelf models, validated against real ground truth.**

Most companies pay to collect customer feedback and then read about 20% of it. This project reads 100% automatically, tags each review with **sentiment** and **topic**, and proves the tagging can be *trusted* before anyone makes a decision on it.

> Part of an AI Product Management portfolio by **Yyug Mohapatro**. The engineering is deliberately simple; the artifacts show the product thinking around it.

---

## ▶️ Live prototype

Click the **Open in Colab** badge above → *Runtime → Run all*. It runs end-to-end on Colab's free tier and falls back to an inline sample if no dataset is uploaded, so it always produces output. No setup, no keys.

---

## The problem, in one number

An e-commerce team collects ~500 reviews/week. An analyst can realistically read ~20% of them, so **80% of the signal is lost** — including the recurring sizing complaint a size-guide fix would solve, or the shipping-delay spike that predicts a churn wave. See [`business-case.md`](business-case.md) for the full ROI math (stated assumptions, no magic numbers).

## How it works

```mermaid
flowchart LR
    A[Reviews CSV<br/>+ star ratings] --> B[Clean & prep]
    B --> C[Sentiment<br/>DistilBERT SST-2]
    B --> D[Topics<br/>BART zero-shot]
    C --> E[Validate vs<br/>star ratings]
    C & D --> F[Tagged dataset]
    F --> G[Dashboard:<br/>trend · Pareto · urgent queue]
```

The key PM move is in [`evaluation.md`](evaluation.md): the dataset ships with **star ratings**, which are free ground truth. The notebook checks model sentiment against them and reports an agreement % — so decisions are made with the error bar visible, not on faith. Known failure modes (sarcasm, mixed reviews) are routed to a manual bucket instead of being hidden.

## What's in this repo

| File | What it is |
|---|---|
| [`business-case.md`](business-case.md) | Cost of the status quo, ROI, stakeholders, insight→action examples |
| [`workflow.md`](workflow.md) | Data pipeline, model choices, dashboard spec |
| [`evaluation.md`](evaluation.md) | Model-selection + validation criteria, thresholds, failure modes |
| [`linkedin-post.md`](linkedin-post.md) | Public write-up of the learnings |
| [`prototype/feedback_analyzer.ipynb`](prototype/feedback_analyzer.ipynb) | Runnable Colab notebook (the live demo) |

## Run it locally

```bash
pip install transformers torch pandas
jupyter notebook prototype/feedback_analyzer.ipynb
```

Optional real dataset: Kaggle [*Women's E-Commerce Clothing Reviews*](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews) (~23k reviews). Without it, the notebook uses a built-in sample.

## Stack

Hugging Face Transformers (`distilbert-base-uncased-finetuned-sst-2-english`, `facebook/bart-large-mnli`) · pandas · Google Sheets + Looker Studio (dashboard layer). **No fine-tuning** — the skill shown is choosing and *validating* off-the-shelf models.

---

*MIT licensed. Built as a portfolio project.*
