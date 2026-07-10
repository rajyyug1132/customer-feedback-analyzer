# LinkedIn Post — Project 2

---

Most companies pay to collect customer feedback and then read about 20% of it. I built a workflow that reads 100% — and the interesting part was proving it could be *trusted*.

The setup: 23,000 real product reviews. Two off-the-shelf Hugging Face models — one for sentiment, one for zero-shot topic tagging (sizing, quality, shipping, price…). Output lands in a Looker Studio dashboard: sentiment trend, a topic Pareto of what to fix first, and an urgent-negative queue for at-risk customers.

No model training. That was the point. The PM skill isn't building a classifier — it's **choosing off-the-shelf models and validating them on your actual data.**

Three learnings:

1. **Find the free ground truth.** The reviews came with star ratings. That's a labeled test set nobody had to build — I checked model sentiment against it and could state "85% agreement" on the dashboard itself. Decisions made with the error bar visible.

2. **Name the failure modes out loud.** Sarcasm ("great, it shrank, love it") breaks sentiment models. So I route positive-sentiment-but-1-star reviews to a manual bucket instead of pretending the model caught it.

3. **Match the eval to the stakes.** This triages topics for a human to act on. It doesn't need ROC curves — it needs to be good enough to rank, and honest about its limits.

The output isn't a model. It's a Monday-morning decision surface.

Business case + workflow + eval criteria in comments. 👇

#AIProductManagement #DataProducts #MachineLearning #ProductManagement
