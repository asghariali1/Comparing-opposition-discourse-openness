# Comment-Proxy-Democratic-Values

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Platform: Apify](https://img.shields.io/badge/Platform-Apify-orange.svg)](https://apify.com/)

An empirical, computational study analyzing digital speech architecture within the Iranian opposition ecosystem. This project utilizes Instagram comment section restrictions as a behavioral proxy to measure, quantify, and compare commitments to deliberative democratic values across two major opposing political discourses: **Monarchism** (`#جاویدشاه`) and **Secular Democracy/Republicanism** (`#زن_زندگی_آزادی`).

---

## 📌 Research Core & Hypothesis

In computational political science, mapping echo chambers usually relies on following-networks. This project pivots to **behavioral architecture**. 

We hypothesize that a political movement's commitment to democratic values—specifically pluralism, free speech, and tolerance of dissent—can be measured by how its primary cultural vectors manage public commentary. By treating comment section openness as a proxy, we evaluate the structural willingness of each discourse to engage with public friction versus curating a top-down, non-interactive narrative.

> **Important Caveat on Defensive Moderation:** This study explicitly differentiates between *ideological censorship* and *defensive moderation*. Due to heavy cyber-troll and state-sponsored bot operations targeting the Iranian diaspora space, actions like limiting comments to "Followers Only" are treated as security mitigations, whereas total comment shutdowns are weighed as structural rejections of public discourse.

Markdown
## 🛠 Project Architecture & Workflow

The pipeline is split into three main stages: high-engagement post collection, author profile extraction, and a Bayesian analysis to test for differences in comment-limiting behavior.

[Hashtag Search] ──> [Top 2K Posts Per Tag] ──> [Extract Author Profiles] ──> [Bayesian Analysis]
(#زن_زندگی_آزادی vs #جاویدشاه)              (Metadata & Restrictions)       (Uninformative Prior)


### 1. High-Engagement Post Collection
*   **Target Scope:** The pipeline fetches the top 2,000 most engaging, visible posts for both hashtags: `#زن_زندگی_آزادی` and `#جاویدشاه`.
*   **Engine:** `apify/instagram-hashtag-scraper` (or equivalent high-performance actor).
*   **Output:** A dataset containing post metrics, timestamps, and crucially, the unique user profiles (`username` / `userId`) of the authors behind these 4,000 highly visible posts.

### 2. Author Profile Extraction & Feature Engineering
*   **Engine:** The extracted author handles are passed directly into the `apify/instagram-profile-scraper` to collect detailed account-level configurations.
*   **The Proxy Variable:** For each profile, we extract features related to speech boundaries. This includes looking at their default comment-restriction status (e.g., *Open to everyone*, *Limited to followers/mutuals*, or *Completely disabled*) to evaluate how they architect their digital spaces.
*   **Categorization:** Authors are segmented into two branches based on the originating hashtag of their viral content, creating our two target comparison groups: **Branch Republican/Secular** and **Branch Monarchist**.

### 3. Bayesian Inference & Hypothesis Testing
To rigorously evaluate whether there is a meaningful difference in comment-limiting behaviors between the two branches, we implement a Bayesian framework rather than relying on traditional p-values.

*   **The Prior Formulation:** We assume a strict position of neutrality. We use an **uninformative flat prior** (e.g., a $Beta(1,1)$ distribution for a binomial model), which states that *a priori*, there is absolutely no assumed difference in democratic openness or comment restriction rates between the two political groups. 
*   **Likelihood Estimation:** We model the comment-limiting behavior of each group as a Bernoulli process, where the probability of a page restricting its comments is $\theta_{republican}$ and $\theta_{monarchist}$ respectively.
*   **Posterior Updating:** By updating our flat priors with the scraped empirical data from the author profiles, we compute the full posterior distributions for both groups.
*   **The Decision Metric:** We calculate the posterior probability distribution of the difference ($\delta = \theta_{republican} - \theta_{monarchist}$) to determine if the data forces a shift away from our neutral prior, defining the Probability of Direction and the Region of Practical Equivalence (ROPE).


### 1. Data Collection & Scraping (Apify Cloud)
*   **Target Scopes:** Deep historical scrape of hashtags `#جاویدشاه` and `#زن_زندگی_آزادی`.
*   **Temporal Boundary:** A rolling 2-month window divided into 8 discrete 7-day intervals.
*   **Engine:** `apify/instagram-hashtag-scraper` run via residential proxy rotation to ensure high-volume data continuity.
*   **Target Volume:** Extraction of a minimum of 15,000 recent post objects per hashtag to build a statistically robust base pool.

### 2. Post-Processing & Time-Slicing (Local Python)
*   **Chronological Sorting:** Timestamps are converted into standardized datetime objects and parsed into 8 distinct week-long buckets.
*   **Algorithmic Weighting:** To find the most visible and impactful content, posts are ranked within their respective weeks using a weighted Engagement Score:
    $$Engagement = Likes + (Comments \times 3)$$
*   **The Elite Slice:** The top 500 performing posts for each week are isolated, yielding a highly curated, statistically representative dataset of $4,000$ posts per discourse ($8,000$ total data points).

### 3. Quantitative Analysis Matrix
On the final slice of 8,000 viral posts, we calculate the following metrics:
*   **The Zero-Comment Ratio ($ZCR$):** The percentage of viral posts where `commentsCount == 0` (indicating comment capability was completely disabled by the publisher).
*   **Interaction Density Friction ($IDF$):** Tracking shifts in comment-to-like ratios during specific political trigger weeks to analyze which discourse closes its gates fastest during a crisis.

---

## 📁 Repository Structure

```text
├── config/                # JSON payloads and configuration files for Apify actors
├── data/                  # Anonymized data summaries (Raw data excluded per privacy terms)
├── notebooks/             # Jupyter notebooks covering EDA and statistical testing
│   ├── 01_data_cleaning.ipynb
│   ├── 02_engagement_weighting.ipynb
│   └── 03_proxy_evaluation.ipynb
├── src/                   # Core production scripts for pipeline execution
│   ├── processing.py      # Time-slicing and dataset ranking logic
│   └── analytics.py       # Calculation of proxy ratios and chart generations
├── requirements.txt       # Python dependencies
└── LICENSE                # MIT License
