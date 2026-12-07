# Public Discourse on Autonomous Vehicles & AI on Mastodon
**Social Media Analytics — Exam Project**  
**Prof. Dr. Mehrdad Jalali · SRH University of Applied Sciences Heidelberg**

---

## 1. Project Overview
This project analyzes public discussions about **Autonomous Vehicles (AVs) and Artificial Intelligence (AI)** on **Mastodon** (`mastodon.social`). Using a reproducible Python pipeline, we examine:
1. **What people say & how they feel:** Comparing classical sentiment baselines (`VADER`, `TF-IDF + Logistic Regression`), pretrained Transformers (`RoBERTa` sentiment & `DistilRoBERTa` emotion), and zero-shot LLM validation (`Phi-3.5-mini-instruct`) against human gold labels.
2. **How users connect:** Building a directed reply-and-mention interaction network, identifying key hubs and bridges (`PageRank`, `In-Degree`, `Betweenness`), detecting Louvain communities, and testing sentiment homophily.
3. **How information spreads:** Measuring empirical post engagement and running an Independent Cascade (IC) diffusion simulation (`p = 0.25`, `300` Monte Carlo runs) across hub, random, and peripheral seed strategies.

**GitHub Repository:** `https://github.com/<Your-GitHub-Username>/srh-social-media-analytics-av-ai`

---

## 2. Key Findings
* **Dataset:** `4,571` raw public posts collected via the unauthenticated Mastodon v1 API (`#AutonomousVehicles`, `#SelfDriving`, `#Waymo`, `#Robotaxi`, `#ArtificialIntelligence`, `#AI` + reply threads), cleaned to **`2,738` English posts** across **`1,036` pseudonymised users**.
* **Neutral Framing vs. Hidden Fear:** Surface sentiment is predominantly **Neutral (`65.3%`)** due to objective news sharing, while underlying emotional classification reveals **`58.7%` Fear** driven by safety, crash, and regulatory concerns.
* **Hub-and-Spoke Network Without Echo Chambers:** The Giant Weakly Connected Component (`89` users, `150` directed edges) centers on primary hub **`u0279`** ($\text{PageRank} = 0.278$, $\text{In-Degree} = 68$). Near-zero sentiment assortativity ($r = -0.010$) shows that skeptics, neutral news sharers, and optimists debate directly within the same threads.
* **Information Spread:** Seeding a cascade at the top PageRank hub (`u0279`) reaches significantly more users than starting from a random or peripheral node.

---

## 3. Repository & Submission Files
* `SMA_Project_corrected.ipynb` — Complete, executed Jupyter/Colab notebook covering Chapters 1–5.
* `av_ai_clean.csv` — Cleaned, pseudonymised dataset (`2,738` posts).
* `av_ai_final_analyzed.csv` — Final dataset enriched with RoBERTa sentiment, DistilRoBERTa emotion, and Louvain community IDs.
* `gold_label_150_with_llm.csv` — `150` human-annotated gold posts with predictions from VADER, TF-IDF + LR, RoBERTa, and Phi-3.5-mini-instruct.
* `gold_recheck_50_labeled.csv` — Blind `50`-post re-annotation sheet used to compute human Cohen's $\kappa$.
* `model_comparison_gold150.csv` & `llm_prompt.json` — Model evaluation metrics and exact zero-shot LLM prompt template.
* `av_ai_network_wcc.gexf` — Directed Giant WCC graph exported for Gephi.
* `gephi_network.svg` & `gephi_network.png` — ForceAtlas 2 network visualization (colored by Louvain community, sized by PageRank).
* `Presentation_Group<Nr>.pptx` / `.pdf` — Exam presentation slides (SRH template).
* `Report_Group<Nr>.pdf` — Final project report and technical appendix.

---

## 4. How to Reproduce the Analysis
1. Open **`SMA_Project_corrected.ipynb`** in **Google Colab** (select **Runtime → Change runtime type → T4 GPU**) or local Jupyter.
2. Place `av_ai_clean.csv` and `gold_label_150_labeled.csv` in your working directory (or `/MyDrive/SRH_SMA_Project` in Google Drive).
3. Run **Cells 1 through 6** sequentially from top to bottom. All metrics, confusion matrices, diffusion plots, and `av_ai_network_wcc.gexf` will regenerate automatically.

---

## 5. Data Ethics & GDPR Compliance
* **Public Data Only:** Collected strictly from public Mastodon timelines via the official unauthenticated REST API; no private messages, follower lists, or user profiles were accessed.
* **Pseudonymisation:** All user IDs are replaced with sequential pseudonyms (`u0001`–`u1036`), and all `@handles` inside post text are masked as `@USER`.
* **No Sensitive Profiling:** No GDPR Art. 9 sensitive attributes or user-level political/personal profiles are inferred.
