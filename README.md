<p align="center">
  <img src="profile-banner.png" alt="Amosh Roopsingh, Business Analyst, Birmingham UK" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/amosh-roop-singh-business-analyst/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="https://amoshr.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-amoshr.github.io-8FA8FF?style=for-the-badge"></a>
  <img alt="Open to work" src="https://img.shields.io/badge/Open%20to%20work-Business%20Analyst%20roles%20in%20the%20UK-2EA043?style=for-the-badge">
</p>

## About me
I turn business needs into clear requirements, process maps and dashboards.

At SSP Group I analyse service performance and KPIs, look for the root causes of operational issues and support process improvements. Before that I spent 9+ years in sales in India, which taught me customers, commercial thinking and communication. I moved into Business Analysis, trained for it, and built the projects below.

## How I work

```mermaid
flowchart LR
    A["Understand the problem and needs"] --> B["Gather and prioritise requirements"]
    B --> C["Document them for the technical team"]
    C --> D["Validate the solution"]
```

## Education and certification

| | |
|---|---|
| 🏅 **Power BI Data Analyst Associate (PL-300)** | Microsoft, Oct 2026 |
| 🎓 **MBA in Marketing** | Alagappa University, India |
| 🎓 **B.Com in Retail Marketing** | PSG College of Arts & Science, India |
| 📚 **Programme** | AI-Powered Business Analyst Programme, Fortray / Simplilearn |

## Skills

| Area | What I do |
|---|---|
| 📝 **Requirements and documentation** | Requirements elicitation, functional requirements, BRD, user stories and acceptance criteria, use cases |
| 🔄 **Process analysis** | AS-IS / TO-BE process mapping, gap analysis, root cause analysis, business performance analysis, process improvement |
| 📊 **Data and reporting** | SQL (PostgreSQL, MySQL), Python (pandas), Power BI (Power Query, DAX), Advanced Excel, KPI dashboards, data cleaning and reconciliation |
| ✅ **Testing and delivery** | UAT support, Agile / Scrum frameworks |
| 🧰 **Diagram tools** | Lucidchart, draw.io |

**Training only (not used in my projects yet):** CBAP · Jira · Confluence · Microsoft Visio · Tableau Desktop · Python (Matplotlib, Seaborn) · Business Analytics with Excel · GenAI Powered SQL for Business Analysts · RPA and Process Mining basics · Agile Frameworks · Microsoft Azure Data Fundamentals

---

## Projects

| # | Project | Type | Tools | Repo |
|:---:|---|---|---|---|
| 1 | **Local Council Spending Project** | Programme project (synthetic data) | Python (pandas), PostgreSQL, Power BI, BRD | [local-council-spending-project](https://github.com/amoshr/local-council-spending-project) |
| 2 | **UK New Car and Van Registrations** | Portfolio project (fictional client, real DfT/DVLA data) | SQL, Power BI, Excel, BRD | [uk-new-car-van-registrations](https://github.com/amoshr/uk-new-car-van-registrations) |
| 3 | **Credit Card Fraud Analytics** | Programme capstone | SQL, Advanced Excel, Power BI, BRD | [credit-card-fraud-analytics](https://github.com/amoshr/credit-card-fraud-analytics) |
| 4 | **Unilever Canteen Ordering System** | Requirements case study | BRD, RACI, swimlane, ER diagram, prototype | [unilever-canteen-ordering-system](https://github.com/amoshr/unilever-canteen-ordering-system) |
| 5 | **WhatsApp Pay** | Requirements case study | BRD, use case diagram, process flows, wireframes | [whatsapp-pay-requirements](https://github.com/amoshr/whatsapp-pay-requirements) |

### 1. Local Council Spending Project
**Question:** Can a council finance team trust its spending figures, and see where spend differs from budget, without losing track of the rows it removes?

<p align="center"><a href="https://github.com/amoshr/local-council-spending-project"><img src="card-council.png" alt="Local Council Spending Project" width="85%"></a></p>

| Result | Detail |
|---|---|
| ✅ Reconciled | 50,000 rows → 49,570 accepted + 180 rejected + 250 review |
| 💷 One trusted total | £494,674,327.33 Recorded Spend, identical in Python, SQL and views |
| 🧪 Checked | 9 SQL validation checks passed; every load logged in an audit table |
| 📉 Under budget | All six councils spent less than budget: £23.9M (4.6%) under |

**What I did**
- Wrote a Business Requirements Document and data dictionary.
- Built a repeatable Python (pandas) pipeline that keeps every rejected row with a reason code.
- Loaded the data into PostgreSQL through staging, validation checks and a single-transaction promotion.
- Built a 4-page Power BI dashboard and reconciled it to SQL.

### 2. UK New Car and Van Registrations
**Question:** Which vehicles and fuel types is the UK market moving towards, and which makes are winning?

<p align="center"><img src="chart-vehicles.png" alt="Electric overtook diesel in 2025" width="85%"></p>

| Finding | Result |
|---|---|
| ⚡ Battery electric share | 0.34% (2014) → 20.98% (2025) |
| ⛽ Diesel share | 55.94% (2014) → 15.39% (2025) |
| 🔁 Fuel switch | In 2025 electric passed diesel as a full-year share |
| 🚗 2025 total registrations | 2,401,231 (+1.6%) |
| ✅ Cross-check | Same 2025 total in Power BI, Excel and MySQL |

**What I did**
- Wrote a Business Requirements Document for a fictional fleet client.
- Cleaned and reshaped public data in Power Query.
- Built DAX measures and a 4-page Power BI dashboard.
- Checked the numbers with SQL. The check caught a slicer that was filtering to cars only.

<p align="center"><img src="https://raw.githubusercontent.com/amoshr/uk-new-car-van-registrations/main/Dashboard_4a.png" alt="UK vehicle registrations Power BI dashboard" width="85%"></p>

### 3. Credit Card Fraud Analytics
**Objective:** find unusual credit card spending patterns and possible fraud risks through transaction analysis.

<p align="center"><img src="chart-fraud.png" alt="42,308 transactions analysed, 180 fraud cases, 0.43% fraud rate" width="85%"></p>

**What I did**
- Wrote a Business Requirements Document: scope, stakeholder needs, analytical objectives.
- Designed the ERD and use case diagram.
- Fixed date-format and card-number data-type problems on import.
- Analysed transactions with SQL and Excel (COUNTIF, SUMIF, AVERAGEIFS).
- Built a 3-page Power BI dashboard to track suspicious transaction patterns.

### 4 and 5. Requirements case studies
Two course case studies. They are not real client projects. Each repo has the full Word document, the diagrams and wireframes.

<table>
  <tr>
    <td width="50%"><a href="https://github.com/amoshr/unilever-canteen-ordering-system"><img src="card-canteen.png" alt="Unilever Canteen Ordering System"></a><br><b>Unilever Canteen Ordering System</b><br>Pre-order lunch before 11:00 am. Food waste target: 25% to below 15%. <a href="https://amosh-canteen-prototype.lovable.app">Open the prototype</a> (sample data, built with an AI app builder).</td>
    <td width="50%"><a href="https://github.com/amoshr/whatsapp-pay-requirements"><img src="card-whatsapp.png" alt="WhatsApp Pay"></a><br><b>WhatsApp Pay</b><br>Send money inside a chat. 10 features, 26 requirements, 10 risks, 2 future-state flows and wireframes.</td>
  </tr>
</table>

---

<p align="center"><sub>Birmingham, UK · Case studies are course projects or use fictional clients. Prototype data is sample data.</sub></p>
