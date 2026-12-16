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

AI &amp; Machine Learning student at **UNIASSELVI** (expected graduation: **July 2027**). My portfolio covers data analytics and BI, Python back-end development, API testing and applied machine learning.

- **Open to:** internships and full-time trainee or junior roles.
- **Location:** on-site or hybrid in Lages, SC; remote within Brazil.
- **Start here:** [Contoso · SQL Server, Power BI and DAX](https://github.com/LuanGabriel12/contoso-retail-sql-analysis/pull/4) · [Churn · Python, FastAPI and tests](https://github.com/LuanGabriel12/customer-churn-ml/pull/8) · [AI Planning Reviewer · TypeScript and Gemini](https://github.com/LuanGabriel12/ai-planning-reviewer).
- **Internship experience:** worked on a predictive-maintenance prototype at Potenza Indústria using simulated data, C++/Arduino, PowerShell and Python. No industrial deployment.

<sub>PT-BR: estágio ou vagas de trainee e júnior em tempo integral. Presencial/híbrido em Lages/SC ou remoto no Brasil.</sub>

---

## Selected work

### 01 &nbsp; [Contoso Retail Analytics](https://github.com/LuanGabriel12/contoso-retail-sql-analysis)

**Question** · Why did revenue fall 9.02% while unit sales grew 20.06% in the synthetic Contoso dataset?

**Finding** · Changes in sales mix and lower revenue per unit within category and channel groups outweighed the volume gain. Revenue fell by USD 370.75 million. The decomposition is descriptive, not proof of price changes.

**Evidence from the open PR** · [Executive summary (PDF)](https://github.com/LuanGabriel12/contoso-retail-sql-analysis/blob/1b25b87e5486bc8a435b0c40d977897a09f4b0e8/reports/etapa06/resumo-executivo.pdf) · [198 SQL/DAX comparisons](https://github.com/LuanGabriel12/contoso-retail-sql-analysis/blob/1b25b87e5486bc8a435b0c40d977897a09f4b0e8/reports/etapa06/variant_measure/summary_original_and_variant.csv) · [PR #4](https://github.com/LuanGabriel12/contoso-retail-sql-analysis/pull/4)

**Stack** · SQL Server · T-SQL · Power BI · DAX · Star Schema

[Repository and SQL queries](https://github.com/LuanGabriel12/contoso-retail-sql-analysis) · [Reconciliation report](https://github.com/LuanGabriel12/contoso-retail-sql-analysis/blob/main/reports/sql_dax_validation_report.md)

<details>
  <summary><strong>View the Power BI dashboard</strong></summary>
<p>
  <img src="./assets/contoso-retail-dashboard.png" alt="Contoso Retail executive dashboard in Power BI Desktop, showing sales, profit, channels and categories" width="760">
  <br><sub>Actual Power BI Desktop capture of the V2 report, using synthetic Contoso data. <a href="https://github.com/LuanGabriel12/contoso-retail-sql-analysis/blob/main/reports/01_powerbi_visao_executiva.png">Open full-size capture</a>.</sub>
</p>
</details>

### 02 &nbsp; [Customer Churn Intelligence](https://github.com/LuanGabriel12/customer-churn-ml)

**Problem** · Help prioritize customers at risk of leaving a subscription service.

**Approach** · A leakage-aware scikit-learn pipeline, commercial risk analysis and a FastAPI service with four endpoints, including validated individual and batch predictions.

**Decision** · In an internal validation set of 1,409 customers, a lower threshold reduced missed churn cases from 174 to 70 but doubled the outreach list from 304 to 608. Simulated cost fell 17.89% under a 3:1 error cost ratio. The result uses twice the outreach capacity and does not measure retention impact.

**Evidence from the open V3 PR** · [Decision analysis](https://github.com/LuanGabriel12/customer-churn-ml/blob/927afcfc63c1554afbbba3e640fe881f0207adb3/docs/V3_DECISAO.md) · [Demo screenshot](https://github.com/LuanGabriel12/customer-churn-ml/blob/927afcfc63c1554afbbba3e640fe881f0207adb3/docs/images/v3-desktop.png) · [PR #8](https://github.com/LuanGabriel12/customer-churn-ml/pull/8)

**Stack** · Python · Pandas · scikit-learn · FastAPI · Pydantic · Pytest

<a href="https://github.com/LuanGabriel12/customer-churn-ml/actions/workflows/ci.yml"><img src="https://github.com/LuanGabriel12/customer-churn-ml/actions/workflows/ci.yml/badge.svg?branch=main" alt="Customer Churn CI status"></a>
&nbsp; [Repository and methodology](https://github.com/LuanGabriel12/customer-churn-ml) · [API reference](https://github.com/LuanGabriel12/customer-churn-ml/blob/main/docs/API_REFERENCE.md)

<details>
  <summary><strong>View the real API documentation</strong></summary>
  <br>
  <img src="./assets/customer-churn-api.png" alt="Customer Churn Intelligence Swagger UI showing four documented API endpoints" width="760">
  <p><sub>Captured locally from the project's API documentation. This is not a hosted demo or a prediction result.</sub></p>
</details>

### 03 &nbsp; [AI Planning Reviewer](https://github.com/LuanGabriel12/ai-planning-reviewer)

**Problem** · Explore how language models can help educators review fictional lesson plans for clarity and alignment.

**Approach** · A local prototype with versioned prompts, structured Zod validation, single-agent and multi-agent workflows, bounded function calling and a reproducible evaluation protocol.

**Evidence** · **72 automated tests** (with mocks for model interactions) and a 12-case fictional dry run are documented. V2 has no public deployment; its tests do not establish live-model performance.

**Stack** · TypeScript · React · Gemini API · Zod · Vitest

<a href="https://github.com/LuanGabriel12/ai-planning-reviewer/actions/workflows/ci.yml"><img src="https://github.com/LuanGabriel12/ai-planning-reviewer/actions/workflows/ci.yml/badge.svg?branch=main" alt="AI Planning Reviewer CI status"></a>
&nbsp; [Repository and evaluation](https://github.com/LuanGabriel12/ai-planning-reviewer)

<details>
  <summary><strong>View the local V2 interface</strong></summary>
<p>
  <img src="./assets/ai-planning-reviewer-v2.png" alt="AI Planning Reviewer V2 running locally with its built-in fictional lesson-plan example" width="560">
  <br><sub>V2 interface captured locally with the built-in fictional example; no model request was made for this capture.</sub>
</p>
</details>

## More projects

- [Online Retail Sales Analysis](https://github.com/LuanGabriel12/online-retail-sales-analysis) · Analyzes customer value and repeat purchases on the public UCI dataset. Python and pandas pipeline: 4,338 identified customers in five RFM segments and 18 reconciliation checks.
- [Sales Automation Engine](https://github.com/LuanGabriel12/automacao-relatorio-vendas) · Consolidates inconsistent sales CSVs. Python, pandas and Decimal; the sample run reconciles 36 valid and six rejected rows across 11 checks.
- [Adult Income Classification](https://github.com/LuanGabriel12/adult-income-classification) · Educational study of model errors and fairness on historical Census data. Compares classifiers with scikit-learn and audits group metrics with Fairlearn; not intended for decisions about people.
- [Planejamento Pedagógico Web](https://github.com/LuanGabriel12/planejamento-pedagogico-web) · React and TypeScript prototype for organizing 24 planning periods and simulating review roles. [Public V1 demo](https://planejamento-pedagogico-web.pages.dev/); V2 runs locally with fictional profiles and browser storage, not real authentication.

## Technology stack

**Programming Languages**<br><img src="./assets/icons/python.svg" alt="" width="22" height="22">&nbsp;Python &nbsp; <img src="./assets/icons/typescript.svg" alt="" width="22" height="22">&nbsp;TypeScript &nbsp; <img src="./assets/icons/cplusplus.svg" alt="" width="22" height="22">&nbsp;C++ &nbsp; · &nbsp; SQL / T-SQL

**Artificial Intelligence &amp; Machine Learning**<br><img src="./assets/icons/scikitlearn.svg" alt="" width="22" height="22">&nbsp;scikit-learn &nbsp; <img src="./assets/icons/googlegemini.svg" alt="" width="22" height="22">&nbsp;Gemini API &nbsp; · &nbsp; Fairlearn

**Data Engineering &amp; Analytics**<br><img src="./assets/icons/pandas.svg" alt="" width="22" height="22">&nbsp;Pandas &nbsp; · &nbsp; SQL Server &nbsp; · &nbsp; Power BI / DAX &nbsp; · &nbsp; Decimal

**Software Engineering &amp; Testing**<br><img src="./assets/icons/fastapi.svg" alt="" width="22" height="22">&nbsp;FastAPI &nbsp; <img src="./assets/icons/react.svg" alt="" width="22" height="22">&nbsp;React &nbsp; <img src="./assets/icons/pytest.svg" alt="" width="22" height="22">&nbsp;Pytest &nbsp; <img src="./assets/icons/vitest.svg" alt="" width="22" height="22">&nbsp;Vitest &nbsp; · &nbsp; Pydantic / Zod

**Development Tools &amp; Infrastructure**<br><img src="./assets/icons/git.svg" alt="" width="22" height="22">&nbsp;Git &nbsp; <img src="./assets/icons/githubactions.svg" alt="" width="22" height="22">&nbsp;GitHub Actions &nbsp; · &nbsp; Cloudflare Pages

---

<sub>Project screenshots and icon attribution: <a href="./assets/README.md">visual evidence notes</a>. GitHub's contribution graph and pinned repositories appear below this README.</sub>
