<img src="assets/whoami.svg" alt="SELECT name, role, based_in, stack, learning FROM gold.engineers WHERE github = 'Data2Subhash'; returns Subhash B, Data Engineer, Hyderabad, Fabric · PySpark · SQL · Delta, Databricks" width="100%">

I take raw data from an app database, payment and ad APIs, Google Analytics and sales calls, and turn it into tables that sales, marketing and product teams use every day. I work on **Microsoft Fabric** with **PySpark**, **SQL** and **Delta Lake**.

<img src="assets/pipelines.svg" alt="Six production pipelines: checkout_recovery (hourly), learner_lakehouse (3 schedules), hourly_payments (hourly), ad_spend (daily), ga4_email_queue (daily), sales_call_insights (3 times a day)" width="100%">

| Pipeline | The problem it solves | My part |
|:---|:---|:---|
| [`checkout_recovery`](https://github.com/Data2Subhash/checkout-recovery-pipeline) | Learners who reach checkout but don't pay were called from spreadsheets | Built it |
| [`learner_lakehouse`](https://github.com/Data2Subhash/learner-lakehouse) | Reports couldn't run on the live app database | Built it |
| [`hourly_payments`](https://github.com/Data2Subhash/hourly-payments-pipeline) | A daily report reached sales too late to call back failed payments | Built it |
| [`ad_spend`](https://github.com/Data2Subhash/ad-spend-meta-google) | No single view of spend across Meta and Google | Co-built |
| [`ga4_email_queue`](https://github.com/Data2Subhash/ga4-email-queue) | Emails didn't match what a learner actually did on the site | Maintain with my team |
| [`sales_call_insights`](https://github.com/Data2Subhash/sales-call-insights) | Nobody had time to listen to sales calls | Worked on it |

<sub>These run in production at work, so the code stays private. Each repo has the key decisions and a two-page case study.</sub>

### On the whiteboard

How each pipeline is built, sketched by hand. Click one to open its repo.

<table>
<tr><td width="50%" valign="top"><a href="https://github.com/Data2Subhash/checkout-recovery-pipeline"><img src="https://raw.githubusercontent.com/Data2Subhash/checkout-recovery-pipeline/main/assets/architecture.png" width="420" alt="Architecture sketch: Checkout Recovery"></a><br><sub><b>Checkout Recovery</b></sub></td><td width="50%" valign="top"><a href="https://github.com/Data2Subhash/learner-lakehouse"><img src="https://raw.githubusercontent.com/Data2Subhash/learner-lakehouse/main/assets/architecture.png" width="420" alt="Architecture sketch: Learner Lakehouse"></a><br><sub><b>Learner Lakehouse</b></sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://github.com/Data2Subhash/hourly-payments-pipeline"><img src="https://raw.githubusercontent.com/Data2Subhash/hourly-payments-pipeline/main/assets/architecture.png" width="420" alt="Architecture sketch: Hourly Payments"></a><br><sub><b>Hourly Payments</b></sub></td><td width="50%" valign="top"><a href="https://github.com/Data2Subhash/ad-spend-meta-google"><img src="https://raw.githubusercontent.com/Data2Subhash/ad-spend-meta-google/main/assets/architecture.png" width="420" alt="Architecture sketch: Ad Spend: Meta + Google"></a><br><sub><b>Ad Spend: Meta + Google</b></sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://github.com/Data2Subhash/ga4-email-queue"><img src="https://raw.githubusercontent.com/Data2Subhash/ga4-email-queue/main/assets/architecture.png" width="420" alt="Architecture sketch: Website Visits to Email Queue"></a><br><sub><b>Website Visits to Email Queue</b></sub></td><td width="50%" valign="top"><a href="https://github.com/Data2Subhash/sales-call-insights"><img src="https://raw.githubusercontent.com/Data2Subhash/sales-call-insights/main/assets/architecture.png" width="420" alt="Architecture sketch: Sales Calls to Call-back List"></a><br><sub><b>Sales Calls to Call-back List</b></sub></td></tr>
</table>

### How I got here

```console
$ git log --oneline --graph career
* 2026-03  (HEAD -> main) Data & Product Analyst @ Codebasics: building Fabric pipelines
* 2024-08  Junior Data Analyst & Product Associate @ Codebasics
* 2024-03  Junior Data Analyst @ Deloitte
* 2023-07  init: Subject Matter Expert, part-time @ Codebasics
```

```console
$ git checkout -b learning/databricks
Switched to a new branch 'learning/databricks'
```

### Tools

<p>
  <img src="https://img.shields.io/badge/Microsoft%20Fabric-0F6CBD?style=flat-square" alt="Microsoft Fabric">
  <img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="PySpark">
  <img src="https://img.shields.io/badge/SQL-336791?style=flat-square" alt="SQL">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?style=flat-square&logo=delta&logoColor=white" alt="Delta Lake">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white" alt="BigQuery">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white" alt="Power Automate">
  <img src="https://img.shields.io/badge/Azure%20Key%20Vault-0078D4?style=flat-square" alt="Azure Key Vault">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/Learning-Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white" alt="Learning Databricks">
</p>

### Say hi

<a href="https://www.linkedin.com/in/subhash-bala/"><img src="https://img.shields.io/badge/LinkedIn-Subhash%20B-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://data2subhash.github.io/portfolio/"><img src="https://img.shields.io/badge/Portfolio-data2subhash.github.io-B5583A?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio"></a>

<sub>A message on LinkedIn reaches me fastest.</sub>
