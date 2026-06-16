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

---

## 🛠 Project Architecture & Workflow

The pipeline is split into three main stages: Cloud-based scraping (via Apify), Local Data Processing & Time-Slicing (via Python/Pandas), and Quantitative Analytics.

[Instagram Data]
          │
          ▼   (Apify Hashtag Scraper)
[Raw Chronological Data]
          │
          ▼   (Python Pandas Pipeline)




│
▼   (Top 2K Posts of each hashtags)
[Comment Architecture & Engagement Analysis]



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
