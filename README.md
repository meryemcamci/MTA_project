📈 **Multi-Touch Attribution (MTA) Project**

This project estimates the **true contribution of marketing channels** to e-commerce conversions using anonymized GA4 public data. The workflow covers **data extraction (BigQuery), session-level channel engineering, journey construction,** and **attribution modeling** with **Markov (removal effect)** alongside **Last-Touch / First-Touch / Linear baselines**.

📌 **Goal of this Project**

To rebuild customer journeys from GA4 logs and **attribute conversions & revenue** to channels more fairly than last-click—by:
 * deriving **session channels** from utm_*, gclid, and **referrer**,
 * constructing user **paths** with a 30-day lookback,
 * comparing **Markov removal-effect attribution** to **Last/First/Linear** baselines.

**Dataset**

**Source:** BigQuery Public Dataset — bigquery-public-data.ga4_obfuscated_sample_ecommerce (US region)
**Granularity:** GA4 event logs (page_view, add_to_cart, purchase, …)
**Export Window:** Configurable (e.g., Jan 2021); row count varies by window.

**Exploratory Data Analysis (EDA)**

**Channel distribution:** counts of sessions by session_channel
**Conversion rate by channel:** conversions / sessions
**Revenue by channel:** sum of revenue_usd per channel
**Path length distribution:** number of touches before conversion
**Top paths:** most frequent channel sequences ending in CONV

**Attribution Models**

**1) Baselines**
* **Last-Touch:** full credit to the final channel before conversion
* **First-Touch:** full credit to the first channel in the path
* **Linear:** equal credit across distinct channels in the path (consecutive duplicates collapsed)

**2) Markov (Removal Effect)**
* Build a first-order transition matrix from paths (START → … → CONV/NULL).
* Compute base conversion probability P(CONV) from START.
* For each channel k, remove it from all paths and recompute P(CONV | −k).
* **Removal effect:** RE(k) = [P(CONV) − P(CONV | −k)] / P(CONV)
* Normalize {RE(k)} to weights that sum to 1; allocate conversions and revenue accordingly.

**Evaluation / Sanity checks**
* **Totals conserved:** sum of per-channel allocations ≈ overall conversions/revenue.
* Reasonable base P(CONV) and stable transition matrix.
* Sensitivity to lookback window and consecutive-duplicate collapsing.

📌 **Key Insights** (typical patterns on this dataset)
* **Direct / Other** is over-credited by Last-Touch and usually shrinks under **Markov**, which reallocates credit to assisted channels.
* **Referral / Organic Search** often gain share in **Markov**, indicating they start or assist journeys more than they finish them.
* **Paid Search (gclid)** tends to act closer to mid/low-funnel Markov may credit it less than **Last-Touch** when other channels initiate discovery.

**Files**
* **MTA_project.ipynb** — full pipeline: cleaning, session engineering, EDA, path building, baselines, Markov, and exports.
* **README.md** — this file.

