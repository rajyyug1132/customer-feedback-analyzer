# Workflow — Customer Feedback Analyzer

## Data pipeline

```mermaid
flowchart LR
    A[Kaggle CSV\n~23k reviews + star ratings] --> B[Clean & prep\ndrop empties, keep rating as ground truth]
    B --> C[HF Sentiment\ndistilbert-sst-2]
    B --> D[HF Zero-shot Topics\nbart-large-mnli]
    C --> E[Tagged dataset\nreview + sentiment + topics + rating]
    D --> E
    E --> F[Google Sheet\nsource of truth]
    F --> G[Looker Studio dashboard]
    G --> G1[Sentiment trend]
    G --> G2[Topic Pareto]
    G --> G3[Urgent-negative queue]
```

## Stages

| Stage | Tool | In | Out |
|---|---|---|---|
| Ingest | Kaggle dataset (CSV) | Raw reviews + metadata | DataFrame |
| Prep | Pandas (notebook) | Raw | Cleaned; star rating held aside as eval ground truth |
| Sentiment | HF `distilbert-base-uncased-finetuned-sst-2-english` | Review text | POSITIVE/NEGATIVE + score |
| Topic tagging | HF `facebook/bart-large-mnli` (zero-shot) | Review text + candidate labels | Topic(s): sizing, quality, shipping, price, fit, style, service |
| Store | Google Sheets | Tagged rows | Shareable source of truth |
| Visualize | Looker Studio | Sheet | 3-view dashboard |

## Why these models

| Choice | Reason |
|---|---|
| `distilbert-sst-2` for sentiment | Small, fast, strong on short English review text; runs free on CPU/Colab |
| `bart-large-mnli` zero-shot for topics | No labeled training data needed — define topic labels as plain strings, change them without retraining |
| **No fine-tuning** | The dataset has star ratings as free ground truth; off-the-shelf models clear the accuracy bar (see [evaluation.md](evaluation.md)). Fine-tuning would be effort with no decision-changing payoff. |

## Candidate topic labels (zero-shot)

`sizing` · `quality` · `shipping & delivery` · `price & value` · `fit & comfort` · `style & design` · `customer service`

These are product decisions, not model output — chosen to map directly to a team that can *act* (merchandising owns sizing/quality/style; ops owns shipping; support owns service).

## Dashboard views (Looker Studio)

| View | Question it answers | Chart |
|---|---|---|
| Sentiment trend | Are customers getting happier? | Line, % positive over time |
| Topic Pareto | What should we fix first? | Bar, negative-review count by topic, sorted |
| Urgent-negative queue | Who needs a reply now? | Table, filtered to negative + high-value SKUs |

## Orchestration

MVP is a Colab notebook (ingest → infer → write to Sheet) run on demand, with Looker Studio live-connected to the Sheet. A scheduled refresh (weekly) is the obvious v1 upgrade — noted, not built, because on-demand proves the value first.
