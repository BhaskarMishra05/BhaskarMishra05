# DATA ANALYTICS PORTFOLIO

<a id="top"></a>

<p align="center">
  <img src="./assets/particles-header.svg" alt="Bhaskar Mishra animated particle header" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/BhaskarMishra05"><img src="./assets/stamp-github.svg" alt="01 · GitHub" /></a>
  <a href="https://www.linkedin.com/in/bhaskar-mishra-026848221/"><img src="./assets/stamp-linkedin.svg" alt="02 · LinkedIn" /></a>
  <a href="https://www.kaggle.com/bhaskarmishra44796"><img src="./assets/stamp-kaggle.svg" alt="03 · Kaggle #212" /></a>
  <a href="mailto:bhaskarmishra1590@gmail.com"><img src="./assets/stamp-email.svg" alt="04 · Email Me" /></a>
</p>

<p align="center">
  <img src="./assets/orbiting-nodes.svg" alt="Orbiting data nodes accent" />
  <img src="./assets/sql-insight-query.svg" alt="SQL insight query animation" />
</p>

---

### About & Analytical Mindset

I am a Computer Science undergraduate focused on **Data Analytics**—moving from problem framing and schema checks to data cleaning, segmentation, and decision-ready reporting. Rather than building charts for decoration, I focus on metrics that change what a team does next.

| 250K+ | ~32M | 5.39% | 59% |
| :---: | :---: | :---: | :---: |
| **Transactions Audited** | **Order-Item Records** | **Project Fraud Rate** | **Project Reorder Share** |

<p align="center">
  <img src="./assets/metric-bars.svg" alt="Rising metric bars by cohort" />
  <img src="./assets/etl-pipeline.svg" alt="Flowing ETL pipeline with stage labels" />
</p>

---

### Tech Stack & Icons

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,mysql,postgres,git,github,vscode,linux&theme=light&perline=7" alt="Core technical icons" />
  </a>
</p>

| Area | Stack | Focus |
| :--- | :--- | :--- |
| **SQL & Databases** | SQL, MySQL, PostgreSQL | Joins, CTEs, window functions, rankings, aggregations |
| **Data Analysis** | Python, Pandas, NumPy | Cleaning, EDA, cohort segmentation, distribution analysis |
| **Visualization** | Tableau, Power BI, Matplotlib, Seaborn | Dashboards, rate comparisons, trend storytelling |
| **Spreadsheets & Workflow** | Excel, Git, GitHub, Jupyter | Pivot tables, XLOOKUP, version control, notebooks |

---

### Project 1 — Bank Fraud Detection Analysis

<a href="https://github.com/BhaskarMishra05/Fraud-SQL-Tableau-Analysis"><img src="./assets/repo-btn-fraud.svg" alt="Bank Fraud Detection GitHub Repository" /></a>

<p align="center">
  <img src="./assets/fraud-radar.svg" alt="Fraud radar pulse and cross-border risk readout" />
  <img src="./assets/sql-window-rank.svg" alt="SQL window function ranking animation" />
</p>

**Stack:** `SQL` · `Tableau` &nbsp;|&nbsp; **Dataset:** `250K+ transactions` (`₹105.2 Cr` total fraud loss, `5.39%` overall fraud rate)

**Goal:** Show a risk team where fraud concentrates across payment channels, categories, merchants, and time so response effort goes to high-risk areas first.

- **Workflow:** Joined transaction, customer, card, and merchant tables; calculated fraud rates instead of relying only on raw counts; ranked merchants inside categories using CTEs and window functions; audited existing risk labels against observed rates; built a Tableau dashboard.
- **Key Findings:**
  - **International vs. domestic:** **19.69%** vs. **4.63%** fraud rate (**4.25×** gap).
  - **Merchant risk labels:** **Medium (5.48%)** vs. **High (5.34%)** showed existing labels need re-evaluation.
  - **Payment & merchant spikes:** Credit cards reached **5.50%**; **Entertainment (5.66%)** and **Utilities (5.61%)** led categories, with **BookMyShow (8.48%)** and **SpiceJet (8.13%)** standing out.
  - **Volume & seasonality:** **6,367** POS fraud cases; monthly volume moved from **828** (September) to **1,559** (June).
  - **Anomaly check:** Same-state transactions hit **5.68%** vs. **5.37%** cross-state—flagged for deeper investigation rather than immediate policy lock-in.
- **Recommendations:** Apply step-up verification to international transactions first, recalibrate merchant risk tiers using empirical fraud rates, inspect outlier merchants/outlets, expand monitoring across credit/net-banking/platinum cards, and prepare April–June capacity.

<div align="right"><a href="#top">↑ Back to top</a></div>

---

### Project 2 — Instamart Market Basket Analysis

<a href="https://github.com/BhaskarMishra05/Instamart-market-basket-analysis"><img src="./assets/repo-btn-instamart.svg" alt="Instamart Market Basket Analysis GitHub Repository" /></a>

<p align="center">
  <img src="./assets/trend-milestone.svg" alt="Live trend line and 59 percent reorder milestone" />
</p>

**Stack:** `Python` · `Pandas` · `Matplotlib` · `Seaborn` · `Tableau` &nbsp;|&nbsp; **Dataset:** `~32M order-item records`

**Goal:** Separate everyday repeat demand from one-off popularity while mapping basket sizes, ordering intervals, and peak fulfillment windows.

- **Workflow:** Cleaned and processed ~32M order-item records in Python; analyzed products, aisles, departments, days, hours, and cart positions; compared order volume against reorder rates; built a Tableau dashboard connected to operational actions.
- **Key Findings:**
  - **Produce & staples:** **9 of the top 10** products were produce, led by **Banana (219,146 orders)**; **Produce (4.39M)** and **Dairy & Eggs (2.51M)** drove major volume.
  - **Repeat behavior:** **59%** reorder share (**41%** first-time), led by **Milk (78%)**, **Water (73%)**, **Fresh Fruits (72%)**, and **Eggs (71%)**.
  - **Baskets & cadence:** Average basket was **10 items** (most orders had **1–5 items**); largest customer group had **4–6 orders**, with a **~13-day** average reorder cycle masking a **weekly** group and a **~22–23 day** group.
  - **Peak hours & cart decay:** **Sunday** led with **2.87M orders** (peak **9 AM–4 PM**); reorder rate was **67.7%** for the 1st cart item vs. **43.8%** at the 30th.
- **Recommendations:** Protect stock on produce and dairy essentials, test subscription/auto-reorder flows on repeat staples, staff **Sunday–Monday** and **9 AM–4 PM** windows, tailor reminder timing to weekly and ~3-week habits, and surface routine items early.

<div align="right"><a href="#top">↑ Back to top</a></div>

---

### Education & Credentials

| Category | Details | Timeline |
| :--- | :--- | :--- |
| **B.Tech (CSE)** | Dr. APJ Abdul Kalam Government Institution of Technology | 2024 – 2027 |
| **Internship** | Data Analytics Intern — VOIS & Edunet Foundation | Aug – Sept 2026 |
| **Internship** | AI/ML Intern — Edunet Foundation | June – July 2025 |
| **Recognition** | Kaggle Notebooks Master — Global Rank #212 | — |
| **Certifications** | Google Data Analytics Specialization · Oracle Cloud Infrastructure 2025 AI Foundations Associate | — |

<p align="center">
  <img src="./assets/status-ribbon.svg" alt="Sliding gradient status ribbon" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/bhaskar-mishra-026848221/"><img src="https://img.shields.io/badge/CONNECT_ON_LINKEDIN-1d3557?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:bhaskarmishra1590@gmail.com"><img src="https://img.shields.io/badge/EMAIL_ME-e63946?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/BhaskarMishra05"><img src="https://img.shields.io/badge/ALL_REPOSITORIES-457b9d?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>
