# Dive Deep: Uncovering a Hidden Data Leakage That Had Poisoned Our Recommendation Model for Three Months

## Overview

**Behavioral Question:** "Tell me about a time you discovered a problem that others had overlooked. How did you investigate it, and what did you find?"

**Summary:** After noticing an unusually large online/offline performance gap in our newly launched recommendation model, I rejected the team's surface-level explanation, traced the issue through our feature engineering pipeline, and uncovered a target leakage bug that had been silently corrupting our model evaluation for three months — preventing flawed decisions from continuing to affect 12 million daily active users.

**Time Format:** 5-minute verbal delivery

---

## Situation

This happened during my second year as a data scientist at a mid-sized e-commerce company based in Seattle. My team owned the product recommendation system — a LightGBM Learning-to-Rank model that served personalized product rankings to roughly 12 million daily active users.

We had just shipped a major model iteration. The A/B test results looked excellent: the treatment group showed an 8.3% lift in CTR and a 4.1% increase in GMV compared to control. The model passed review and was fully rolled out to production. The first week post-launch, the business team was thrilled.

But around day ten after launch, during a routine model monitoring check, I noticed something off: the model's online NDCG — Normalized Discounted Cumulative Gain, our primary ranking quality metric — was sitting at 0.63 in production logs, compared to 0.71 during offline evaluation. That's a **12-percentage-point gap**.

Some degree of online/offline discrepancy is expected, but 12 points was far outside anything we'd seen historically. Our typical gap across previous model iterations was 2 to 4 points.

> 💡 **Why this works:**
> This opening does two things simultaneously: it establishes stakes (12M users, GMV impact, a model that just went to full production) and it introduces tension — the A/B test said everything was fine, but something quietly wasn't. The specific numbers (8.3% CTR lift, NDCG dropping from 0.71 to 0.63) make the story credible and concrete. Mentioning NDCG by name signals that you speak the right professional language for this domain.

---

## Task

My job was to figure out where that gap was coming from — and decide whether we needed to roll back the model.

There were two opposing voices on the team. The PM said, "The CTR is up, let's not overthink it." My tech lead said, "Online/offline distribution shift is normal, this is probably just that." 

Neither explanation sat right with me. A drop in NDCG means the model's ranking quality genuinely degraded. Short-term CTR gains in recommendation systems can be misleading — if we're surfacing clickbait-style listings over genuinely relevant ones, we might be burning user trust for a quick metric win. That's a trap we'd discussed in previous postmortems.

I asked for two days to do a focused investigation.

> 💡 **Why this works:**
> This Task section demonstrates the core of Dive Deep: **refusing to accept a convenient explanation when the data says something is wrong**. The two pushback voices actually strengthen the story — acting in the face of skepticism shows intellectual conviction, not just curiosity. Framing CTR as potentially misleading also shows product judgment beyond just engineering, which resonates well with senior interviewers.

---

## Action

**Step 1: Validate the signal — feature distribution analysis**

I started by pulling 30 days of production serving logs from our data warehouse using Spark SQL and ran a feature distribution comparison against the offline test set. I computed KL divergence across all 47 model features.

Three features stood out with statistically significant distribution shifts: `item_historical_ctr_7d`, `item_buy_rate_14d`, and `user_avg_price_30d` — all time-windowed aggregate features.

That gave me a direction: the problem likely lived in how these features were being computed.

**Step 2: Trace the root cause — discovering target leakage**

I dug into the ETL pipeline for those three features in our Airflow DAGs. The SQL generating `item_historical_ctr_7d` looked like this:

```sql
SELECT
item_id,
SUM(click) / COUNT(*) AS ctr_7d
FROM user_behavior_log
WHERE dt BETWEEN '{{ds}}' AND DATE_ADD('{{ds}}', 7)
```

That's when I saw it. Our training labels were defined as *"did the user click within the next 7 days?"* — and this feature's computation window was also *the next 7 days*. Classic **target leakage**: the model was being trained on information it could never have access to at serving time. In production, that future data doesn't exist, so performance tanks.

I traced it back through git history and found the bug had been introduced **three months earlier** during a feature engineering refactor. Because our offline evaluation pipeline used the same leaky dataset, the NDCG appeared strong — it was entirely an artifact of the data contamination.

**Step 3: Quantify the damage and present a clear recommendation**

I rebuilt a clean training dataset with the leakage removed, retrained the model, and benchmarked three versions on a holdout set:

| Version | NDCG@10 | Precision@5 |
|---|---|---|
| Leaky model (offline eval) | 0.71 | 0.63 |
| Fixed model (offline eval) | 0.68 | 0.61 |
| Leaky model (production) | 0.63 | 0.57 |

The fixed model's offline numbers were slightly lower — because we removed the "cheat" features — but its online/offline gap shrank to 0.05, well within normal range. I wrote a two-page Root Cause Analysis, posted it to Confluence, and shared it with the full team. It covered: the exact source of the leakage, why our A/B test conclusions from the past three months needed to be re-evaluated, and a remediation plan with a proposed go-live timeline.

> 💡 **Why this works:**
> This is the section that carries the most weight. It shows three distinct levels of depth: **tooling (Spark SQL + KL divergence) → code-level investigation (Airflow DAG + the actual SQL) → data-driven recommendation (the comparison table)**. The story doesn't just say "I found a bug" — it shows the specific reasoning chain that got you there. The technical vocabulary (target leakage, KL divergence, DAG) is used naturally, not to impress, but because that's how practitioners actually talk about these problems.

---

## Result

- After deploying the fixed model, our third A/B test showed online NDCG recovering to **0.67**, with an online/offline gap of just **4 points** — back in the normal range.
- User 7-day return visit rate improved by **1.8%**. CTR dipped slightly in the short term, which was expected and acceptable — we were surfacing genuinely relevant products instead of high-click bait.
- I drove the adoption of an automated **Feature Leakage Detection check** integrated into our CI/CD pipeline. Before any new feature goes to production, the system automatically validates that the feature computation window does not overlap with the label window.
- The incident was documented as a case study in our team's ML Best Practices wiki and became part of the onboarding checklist for new data scientists joining the team.

> 💡 **Why this works:**
> The Result section operates on two levels: **immediate, quantified impact** (NDCG recovery, gap normalization, return rate lift) and **systemic, lasting change** (automated leakage detection, wiki documentation). The second level is what elevates this from "I fixed a bug" to "I changed how the team operates." The honest acknowledgment that CTR dipped slightly — while explaining why that was fine — adds credibility. Interviewers trust stories that don't pretend everything went perfectly.

---

## Follow-Up Questions to Prepare For

1. **"Why didn't anyone else catch this during code review?"**
   - Angle: Be honest that the review process had a gap — the SQL logic looked reasonable in isolation, and the leakage only became visible when you traced the relationship between the feature window and the label definition. Then pivot to the systemic fix: the automated check now makes this class of error impossible to miss.

2. **"How did you convince the team to act on your findings, given that the PM was happy with the CTR numbers?"**
   - Angle: The RCA document was key. Rather than arguing in Slack, you wrote up the evidence clearly, quantified the risk, and let the data make the case. Also: framing it as "our A/B test infrastructure has a gap" rather than "someone made a mistake" kept the conversation constructive.

3. **"You mentioned the fixed model had slightly lower offline NDCG. How did you justify shipping something with worse offline metrics?"**
   - Angle: This is a great question about the limits of offline evaluation. Offline metrics are only valid if the evaluation setup is correct. A lower number from a clean evaluation is more trustworthy than a higher number from a contaminated one. The online A/B test is the ground truth.

4. **"What is NDCG, and why is it the right metric here instead of just CTR?"**
   - Angle: NDCG measures how well a ranking model places the most relevant results at the top of the list, weighted by position. Unlike CTR, it accounts for the order of results and penalizes good items buried lower in the list. In a recommendation system, rank quality matters as much as raw click volume.