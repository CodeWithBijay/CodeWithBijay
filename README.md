<p align="center">
  <img src="./assets/banner.svg" alt="Bijay Paudel — Analytics & Data Engineer" width="100%">
</p>

[![Website](https://img.shields.io/badge/Website-0f766e?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.bijay-paudel.com.np) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge)](https://www.linkedin.com/in/b-paudel/) [![Résumé](https://img.shields.io/badge/R%C3%A9sum%C3%A9-b45309?style=for-the-badge&logo=readthedocs&logoColor=white)](https://www.bijay-paudel.com.np/resume.pdf) [![Email](https://img.shields.io/badge/Email-c5221f?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mr.bijaypaudel@gmail.com)

🎓 **M.S. in Informatics (Analytics), Saint Louis University, December 2026** · Volunteer Data Engineer at St. Louis HELP

## 🏆 Awards

Portfolio website recognition from [Shemoqmedi](https://www.shemoqmedi.space/sites/bijay-paudel-data-analyst-analytics-engineer-portfolio):

<a href="https://www.shemoqmedi.space/sites/bijay-paudel-data-analyst-analytics-engineer-portfolio"><img src="https://www.shemoqmedi.space/badge/bijay-paudel-data-analyst-analytics-engineer-portfolio-hm-2026-12-14" alt="Shemoqmedi Honorable Mention" height="60"></a>
<a href="https://www.shemoqmedi.space/sites/bijay-paudel-data-analyst-analytics-engineer-portfolio"><img src="https://www.shemoqmedi.space/badge/bijay-paudel-data-analyst-analytics-engineer-portfolio-f100-022" alt="Shemoqmedi First 100, Honorary No. 022" height="60"></a>

## 🎯 Can you beat the fraud queue?

You have time to review **one** alert. Which do you pick?

| Alert | Amount | Chance it's fraud |
|---|---|---|
| 🅰️ | $900 | 5% |
| 🅱️ | $300 | 40% |

<details>
<summary><b>I pick 🅰️, the bigger amount</b></summary>
<br>

❌ Not the best pick. Its expected loss is $900 × 5% = **$45**.

</details>

<details>
<summary><b>I pick 🅱️, the riskier one</b></summary>
<br>

✅ Good call. Its expected loss is $300 × 40% = **$120**. My fraud project ranks alerts this way.

</details>

*These two alerts are made-up examples.*

## 💻 Query me

*Click a query to run it.*

<details>
<summary>▶️ <code>SELECT * FROM projects WHERE topic = 'fraud';</code></summary>
<br>

Fraud teams often get more alerts than they can review. This app helps a team decide which alerts to check first and whether tomorrow's volume will exceed its capacity. It was my master's research project at Saint Louis University, built by a team of two. I worked on the data pipeline, features, time split, leakage checks and app.

- **Data:** 590,540 card transactions from the public IEEE-CIS dataset in PostgreSQL, with generated customer, account and device IDs
- **Features:** customer behaviour calculated in SQL using only earlier transactions
- **Models:** logistic regression for fraud probability and Poisson regression to forecast alert volume
- **App:** a Streamlit queue ranked by expected exposure, with alert explanations, what-if scenarios, analyst decision logging and an AI assistant
- **Results:** 32.7% of fraud dollars caught at 50 reviews a day, compared with 19.7% for largest-amount-first
- **Limits:** built as a classroom demonstration; it under-forecasts sudden spikes and is weaker for some products and debit cards

[Live app](https://fraud-operations-decision-intelligence-group4.streamlit.app/) (sign-in required) · [Case study](https://www.bijay-paudel.com.np/#work/fraud)

[Code](https://github.com/CodeWithBijay/fraud-operations-decision-intelligence)

</details>

<details>
<summary>▶️ <code>SELECT * FROM projects WHERE topic = 'nonprofit';</code></summary>
<br>

St. Louis HELP lends donated medical equipment free of charge. Its data sat inside online form submissions, so reporting was manual and slow. As a volunteer data engineer, I'm building a pipeline to automate it. *(In progress; the code is private.)*

- A nightly Python job pulls new submissions from the Jotform API, scheduled with GitHub Actions
- **Raw** keeps data as it arrived, **cleaned** types and de-duplicates it, and **reporting** shapes it for use
- The reporting layer feeds an impact dashboard and donor reports, so their numbers match

[Case study](https://www.bijay-paudel.com.np/#work/help)

</details>

<details>
<summary>▶️ <code>SELECT * FROM projects WHERE topic = 'this_website';</code></summary>
<br>

My website logs its own visits without cookies and turns them into a public stats dashboard.

- Page views are stored in PostgreSQL, with bots filtered out and no IP addresses saved
- A nightly GitHub Actions job rebuilds the last three days of reporting tables, so re-runs are safe
- Each run is logged, and raw events are deleted after 90 days

[Case study](https://www.bijay-paudel.com.np/#work/pipeline)

</details>

<details>
<summary>▶️ <code>SELECT * FROM projects WHERE topic = 'dp600';</code></summary>
<br>

DP-600 Practice Lab is my free, unofficial study app for Microsoft's DP-600 (Fabric Analytics Engineer) exam. It is not real exam content.

- 1,452 practice questions across 60 topics
- Lessons, a mock exam and flashcards
- SQL, KQL and DAX drills, with 36 hands-on lab tasks
- Extra questions, flashcards and cheat sheet by mattamundson (dp600-stark-v2), used with permission

[Live app](https://dp600.paudelbijay.com) · [Code](https://github.com/CodeWithBijay/dp600)

</details>

<details>
<summary>▶️ <code>SELECT * FROM toolbox;</code></summary>
<br>

**`raw`**<br>
![Python](https://img.shields.io/badge/Python-3776ab?style=for-the-badge&logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088ff?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-f05032?style=for-the-badge&logo=git&logoColor=white)
![Azure Data Factory](https://img.shields.io/badge/Azure%20Data%20Factory-0078d4?style=for-the-badge)

**`cleaned`**<br>
![SQL](https://img.shields.io/badge/SQL-475569?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?style=for-the-badge&logo=postgresql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-ff3621?style=for-the-badge&logo=databricks&logoColor=white)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-117865?style=for-the-badge)
![Azure Synapse](https://img.shields.io/badge/Azure%20Synapse-0078d4?style=for-the-badge)

**`reporting`**<br>
![Power BI](https://img.shields.io/badge/Power%20BI-b7791f?style=for-the-badge)
![Tableau](https://img.shields.io/badge/Tableau-e97627?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-ff4b4b?style=for-the-badge&logo=streamlit&logoColor=white)
![Excel (VBA)](https://img.shields.io/badge/Excel%20%28VBA%29-217346?style=for-the-badge)
![R](https://img.shields.io/badge/R-276dc3?style=for-the-badge&logo=r&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-f37626?style=for-the-badge&logo=jupyter&logoColor=white)

</details>

<details>
<summary>▶️ <code>SELECT * FROM writing;</code></summary>
<br>

- [1 API call → 8 layers: how a company's AI feature grows up](https://www.bijay-paudel.com.np/#blog/llm-layers)

</details>

<details>
<summary>▶️ <code>SELECT * FROM certifications;</code></summary>
<br>

- Microsoft Certified: Fabric Analytics Engineer Associate (DP-600), December 2026
- Advanced SQL Data Analysis and Computer Science Career Path, Codecademy
- Digital Strategy Certificate, Excelerate (2025)
- Front-End Web UI Frameworks (Bootstrap 4 & React), University of Hong Kong

</details>

## 🔁 How I work

```mermaid
flowchart LR
    A[raw] --> B[cleaned] --> C[reporting] --> D[decisions]
```

**Open to analytics and data engineering roles.**
