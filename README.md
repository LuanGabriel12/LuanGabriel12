<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
    <img alt="Luan Gabriel — AI, data and software" src="./assets/header-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/luangabrielll"><strong>LinkedIn &amp; contact</strong></a>
  &nbsp;·&nbsp;
  <a href="#selected-work"><strong>Selected work</strong></a>
  &nbsp;·&nbsp;
  <a href="#technology-stack"><strong>Technology stack</strong></a>
</p>

AI &amp; Machine Learning undergraduate building projects across **machine learning, data analytics and software engineering**. I focus on reproducible workflows, clear validation and practical interfaces.

- **Education** · AI and Machine Learning, UNIASSELVI · expected July 2027
- **Experience** · IT / AI internship at Potenza Indústria: predictive maintenance prototype using simulated data, Python, C++/Arduino, PowerShell, exploratory analysis and PCA.
- **Availability** · Seeking a 4- or 6-hour technology internship in Lages, Brazil, or remote.

---

## Selected work

### 01 &nbsp; [Customer Churn Intelligence](https://github.com/LuanGabriel12/customer-churn-ml)

**Problem** · Help prioritize customers at risk of leaving a subscription service.

**Approach** · A leakage-aware scikit-learn pipeline, commercial risk analysis and a FastAPI service with validated individual and batch predictions.

**Evidence** · On the historical test split: **80.55% accuracy and 55.88% recall**. The repository documents 60 automated tests and explains the limits of the reused split and the model's false negatives.

**Stack** · Python · Pandas · scikit-learn · FastAPI · Pydantic · Pytest

<a href="https://github.com/LuanGabriel12/customer-churn-ml/actions/workflows/ci.yml"><img src="https://github.com/LuanGabriel12/customer-churn-ml/actions/workflows/ci.yml/badge.svg?branch=main" alt="Customer Churn CI status"></a>
&nbsp; [Repository and methodology](https://github.com/LuanGabriel12/customer-churn-ml) · [API reference](https://github.com/LuanGabriel12/customer-churn-ml/blob/main/docs/API_REFERENCE.md)

<details>
  <summary><strong>View the real API documentation</strong></summary>
  <br>
  <img src="./assets/customer-churn-api.png" alt="Customer Churn Intelligence Swagger UI showing four documented API endpoints" width="760">
  <p><sub>Captured locally from the project's API documentation. This is not a hosted demo or a prediction result.</sub></p>
</details>

### 02 &nbsp; [AI Planning Reviewer](https://github.com/LuanGabriel12/ai-planning-reviewer)

**Problem** · Explore how language models can help educators review fictional lesson plans for clarity and alignment.

**Approach** · A local prototype with structured Zod validation, single-agent and multi-agent workflows, bounded tool use and a reproducible evaluation protocol.

**Evidence** · **72 automated tests with mocks** and a 12-case dry-run evaluation are documented. V2 has no public deployment; its tests do not establish live-model performance.

**Stack** · TypeScript · React · Gemini API · Zod · Vitest

<a href="https://github.com/LuanGabriel12/ai-planning-reviewer/actions/workflows/ci.yml"><img src="https://github.com/LuanGabriel12/ai-planning-reviewer/actions/workflows/ci.yml/badge.svg?branch=main" alt="AI Planning Reviewer CI status"></a>
&nbsp; [Repository and evaluation](https://github.com/LuanGabriel12/ai-planning-reviewer)

<p>
  <img src="./assets/ai-planning-reviewer-v2.png" alt="AI Planning Reviewer V2 running locally with its built-in fictional lesson-plan example" width="560">
  <br><sub>V2 interface captured locally with the built-in fictional example; no model request was made for this capture.</sub>
</p>

### 03 &nbsp; [Contoso Retail Analytics](https://github.com/LuanGabriel12/contoso-retail-sql-analysis)

**Problem** · Turn a large retail dataset into consistent sales, margin and channel analysis.

**Approach** · T-SQL analysis, dimensional modeling and a three-page Power BI dashboard, with SQL-to-DAX reconciliation.

**Evidence** · **3.41 million FactSales rows** from the synthetic Contoso dataset; the documented SQL and DAX controls reconcile with zero difference.

**Stack** · SQL Server · T-SQL · Power BI · DAX · Star Schema

[Repository and SQL queries](https://github.com/LuanGabriel12/contoso-retail-sql-analysis) · [Reconciliation report](https://github.com/LuanGabriel12/contoso-retail-sql-analysis/blob/main/reports/sql_dax_validation_report.md)

<p>
  <img src="./assets/contoso-retail-dashboard.png" alt="Contoso Retail executive dashboard in Power BI Desktop, showing sales, profit, channels and categories" width="760">
  <br><sub>Actual Power BI Desktop report, using synthetic Contoso data. <a href="https://github.com/LuanGabriel12/contoso-retail-sql-analysis/blob/main/reports/01_powerbi_visao_executiva.png">Open full-size capture</a>.</sub>
</p>

## More projects

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/LuanGabriel12/adult-income-classification">Adult Income Classification</a></strong>
      <p>Model evaluation, error analysis and fairness assessment on the Adult Census dataset.</p>
      <p>Python · scikit-learn · Fairlearn<br>29 documented tests</p>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/LuanGabriel12/online-retail-sales-analysis">Online Retail Sales Analysis</a></strong>
      <p>Customer analytics and RFM segmentation with Decimal precision and reconciliation.</p>
      <p>Python · Pandas<br>29 documented tests</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/LuanGabriel12/automacao-relatorio-vendas">Sales Automation Engine</a></strong>
      <p>Sales reporting pipeline with validation and 11 reconciliation checks.</p>
      <p>Python · Pandas<br>46 documented tests</p>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/LuanGabriel12/planejamento-pedagogico-web">Planejamento Pedagógico Web</a></strong>
      <p>Teaching-plan workflow prototype with simulated roles and local persistence.</p>
      <p>React · TypeScript · <a href="https://planejamento-pedagogico-web.pages.dev/">V1 demo</a><br>V2 runs locally; no real authentication. Not for real school data.</p>
    </td>
  </tr>
</table>

## Technology stack

**Programming Languages**<br><img src="./assets/icons/python.svg" alt="" width="22" height="22">&nbsp;Python &nbsp; <img src="./assets/icons/typescript.svg" alt="" width="22" height="22">&nbsp;TypeScript &nbsp; <img src="./assets/icons/cplusplus.svg" alt="" width="22" height="22">&nbsp;C++ &nbsp; · &nbsp; SQL / T-SQL

**Artificial Intelligence &amp; Machine Learning**<br><img src="./assets/icons/scikitlearn.svg" alt="" width="22" height="22">&nbsp;scikit-learn &nbsp; <img src="./assets/icons/googlegemini.svg" alt="" width="22" height="22">&nbsp;Gemini API &nbsp; · &nbsp; Fairlearn

**Data Engineering &amp; Analytics**<br><img src="./assets/icons/pandas.svg" alt="" width="22" height="22">&nbsp;Pandas &nbsp; · &nbsp; SQL Server &nbsp; · &nbsp; Power BI / DAX &nbsp; · &nbsp; Decimal

**Software Engineering &amp; Testing**<br><img src="./assets/icons/fastapi.svg" alt="" width="22" height="22">&nbsp;FastAPI &nbsp; <img src="./assets/icons/react.svg" alt="" width="22" height="22">&nbsp;React &nbsp; <img src="./assets/icons/pytest.svg" alt="" width="22" height="22">&nbsp;Pytest &nbsp; <img src="./assets/icons/vitest.svg" alt="" width="22" height="22">&nbsp;Vitest &nbsp; · &nbsp; Pydantic / Zod

**Development Tools &amp; Infrastructure**<br><img src="./assets/icons/git.svg" alt="" width="22" height="22">&nbsp;Git &nbsp; <img src="./assets/icons/githubactions.svg" alt="" width="22" height="22">&nbsp;GitHub Actions &nbsp; · &nbsp; Cloudflare Pages

## GitHub activity

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=LuanGabriel12&amp;theme=transparent&amp;hide_border=true&amp;ring=42d5e8&amp;fire=9d8cf0&amp;currStreakLabel=42d5e8&amp;sideLabels=aabed1&amp;dates=aabed1&amp;currStreakNum=f3f9ff&amp;sideNums=f3f9ff">
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=LuanGabriel12&amp;theme=transparent&amp;hide_border=true&amp;ring=007e9b&amp;fire=6244bc&amp;currStreakLabel=007e9b&amp;sideLabels=3d5871&amp;dates=3d5871&amp;currStreakNum=10243b&amp;sideNums=10243b">
    <img alt="GitHub contribution streak statistics for LuanGabriel12" src="https://streak-stats.demolab.com/?user=LuanGabriel12&amp;theme=transparent&amp;hide_border=true" width="495">
  </picture>
</p>

<sub>Streak statistics are provided by a third-party service and reflect the contribution data it can access. See the <a href="https://github.com/LuanGabriel12">GitHub contribution graph</a> for the source activity.</sub>

---

<sub>Project screenshots and icon attribution: <a href="./assets/README.md">visual evidence notes</a>. GitHub's contribution graph and pinned repositories appear below this README.</sub>
