# Hi, I'm Nika 👋

**Analytics Engineer.** 3+ years in banking data, building the layer between raw data and decisions: transformation pipelines, data models, tests, and the BI on top.

Currently at **TBC**, migrating reporting to Databricks. Focused on **dbt, dimensional modeling and data quality**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nika-karumidze/)
[![Databricks Certified](https://img.shields.io/badge/Databricks-Data_Analyst_Associate-FF3621?logo=databricks&logoColor=white)](https://credentials.databricks.com/0162a5ce-f7c8-4779-9155-f01212eec6f8)
[![Power BI Certified](https://img.shields.io/badge/Microsoft-Power_BI_Data_Analyst_Associate-F2C811)](https://learn.microsoft.com/en-us/users/nikakarumidze-0172/credentials/5273779e2e4d62b3)

---

## 🔧 Featured projects

### [yt_analytics](https://github.com/nikakarumidze/yt_analytics): dimensional model in dbt
[![CI](https://github.com/nikakarumidze/yt_analytics/actions/workflows/ci.yml/badge.svg)](https://github.com/nikakarumidze/yt_analytics/actions/workflows/ci.yml)

YouTube channel analytics modeled as a star schema: an incremental fact table plus video, channel, category and date dimensions.
- **SCD Type 2** channel history (dbt snapshot) with point-in-time joins from the fact
- **Incremental merge** with a configurable lookback window for late-arriving data
- **Correct metric definitions:** impression-weighted CTR and ratio-of-sums rates, guarded by custom tests
- Enforced **model contracts**, unit tests, reconciliation tests (marts ↔ fact), sqlfluff, **GitHub Actions CI**
- Power BI report on top of the marts

`dbt` `DuckDB` `SQL` `Power BI` `GitHub Actions`

### [media_analytics](https://github.com/nikakarumidze/media_analytics): engineering practices in dbt
[![CI](https://github.com/nikakarumidze/media_analytics/actions/workflows/ci.yml/badge.svg)](https://github.com/nikakarumidze/media_analytics/actions/workflows/ci.yml)

Video and comment-sentiment pipeline with a focus on reliability and portability.
- Sources with freshness config, deterministic deduplication and hash-based keys
- Shared metric macros, contracts on the marts, **unit tests**, exposures for the dashboard
- CI on every push: lint → `dbt build`; runs from a fresh clone on a committed sample dataset

`dbt` `DuckDB` `SQL` `Power BI` `GitHub Actions`

---

## 💼 Experience

**TBC** · **Bank of Georgia** · **Silk Bank**: Databricks pipelines, PL/SQL reporting layers, AWS Glue (PySpark) ETL. Full details on [LinkedIn](https://www.linkedin.com/in/nika-karumidze/).

---

## 🛠 Stack

**Transformation & modeling:** dbt · SQL · PySpark · PL/SQL · dimensional modeling (Kimball, SCD2)

**Platforms:** Databricks · AWS (Glue, S3, Athena) · DuckDB

**BI:** Power BI (DAX, PBIP) · Excel / Power Query

**Data engineering tooling:** Python · Git · GitHub Actions · sqlfluff

**Software engineering:** TypeScript · Next.js · backend & API integrations · data structures & algorithms · OOP

![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![AWS](https://img.shields.io/badge/AWS_Glue_|_S3_|_Athena-232F3E?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)

---

## 🌐 Also built

**[saminutrition.ge](https://saminutrition.ge)**: a production e-commerce site for a supplement brand, built solo end to end: frontend, backend and online payments.
- Next.js frontend: product catalog, blog, checkout
- Backend and order handling written from scratch
- Payment integration with the **Bank of Georgia (BOG) payments API**

---

🎯 **Currently:** going deeper on dbt and Databricks (next: Databricks Data Engineer Associate)
