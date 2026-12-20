<p align="center"><a href="https://anto-abraham.vercel.app"><img src="banner.png" width="100%" alt="Anto Abraham A J · Business Analyst · I don't trust a number until I've checked it."></a></p>

<p align="center"><a href="https://anto-abraham.vercel.app"><img src="btn-portfolio.png" height="34" alt="Portfolio"></a> <a href="https://anto-abraham.vercel.app/linkedin"><img src="btn-linkedin.png" height="34" alt="LinkedIn"></a> <a href="https://anto-abraham.vercel.app/cv"><img src="btn-resume.png" height="34" alt="Resume (PDF)"></a> <a href="https://anto-abraham.vercel.app/notes"><img src="btn-notes.png" height="34" alt="Notes"></a> <a href="mailto:anto.abraham.aj@gmail.com"><img src="btn-email.png" height="34" alt="Email"></a> <a href="https://anto-abraham.vercel.app/sql"><img src="btn-sqlproofs.png" height="34" alt="Audit my SQL"></a></p>

<table><tr>
<td width="180" align="center" valign="middle"><img src="anto-photo.png" width="170" alt="Anto Abraham A J"></td>
<td valign="top">

**Hi, I'm Anto.** An EEE undergraduate at Amrita Vishwa Vidyapeetham, Coimbatore, who takes business questions all the way to a decision: **SQL** to find the answer, **statistics** to test it, **Power BI** to show it, and a one-page memo to say what to do next.

Looking for **Business Analyst · Product Analyst · Data Analyst** roles.

**Now:** [13 certificates earned](https://anto-abraham.vercel.app/resume.html#certs) · practicing analyst interviews · running my portfolio work in Jira sprints

</td></tr></table>

## Three projects, three industries
<sub>Click a project to open it.</sub>

<details>
<summary><b>EFPIP</b> · FinTech fraud — The existing rule caught <b>16 of 8,213</b> frauds. My model catches <b>85%</b>, the honest number after I found a leak.</summary>
<br>
<a href="https://anto-abraham.vercel.app/efpip"><img src="https://anto-abraham.vercel.app/og-efpip.jpg" width="100%" alt="EFPIP case study preview"></a>

| | |
|---|---|
| **Question** | Where does fraud hide in 6.36M payments, and why does the existing rule miss it? |
| **Data** | PaySim: 6.36M simulated payments, loaded into a SQL Server star schema |
| **What I did** | Fraud KPIs in T-SQL; Logistic Regression, Random Forest and XGBoost; SHAP to explain them; it pointed to four balance features, and checking them showed a simulator artifact (leakage) |
| **Decision** | Reported 84.97% recall and 78.47% precision instead of the leaky 99%. Monitor TRANSFER and CASH_OUT now; pilot model scoring next. |
| **Open** | [Case study](https://anto-abraham.vercel.app/efpip) · [Live app](https://efpip-fraud-risk.streamlit.app/) · [3-min note](https://anto-abraham.vercel.app/notes-85-percent) · [Code](https://github.com/ANTO-ABRAHAM-AJ/Enterprise_FinTech_Payment_Intelligence_Platform) |

</details>
<details>
<summary><b>ORGEE</b> · E-commerce growth — Five popular growth ideas tested; <b>3 of 5</b> rejected. Personalization lost to best-sellers offline and showed no A/B lift (<b>p = 0.81</b>), so it was not shipped. On real orders, a broken delivery promise costs <b>1.25 stars</b> at the same wait.</summary>
<br>
<a href="https://anto-abraham.vercel.app/orgee"><img src="https://anto-abraham.vercel.app/og-orgee.jpg" width="100%" alt="ORGEE case study preview"></a>

| | |
|---|---|
| **Question** | Which of five popular growth ideas deserve funding? |
| **Data** | 99,441 real Olist orders plus a labeled synthetic layer: 500K sessions, about 3M events, one A/B test |
| **What I did** | 16-table star schema with 28/28 validation checks; funnel, RFM and cohort analysis; SRM check and a z-test written in T-SQL; a natural experiment on 95,824 real orders comparing the same wait with and without a broken delivery promise |
| **Decision** | Personalization not shipped. Protect delivery promises with a storm-week buffer (broken promises 7.61% → 5.29% on 2018 orders) and fix the first month after purchase; check the product page (62.76% drop to cart in synthetic sessions) on real traffic. |
| **Open** | [Case study](https://anto-abraham.vercel.app/orgee) · [3-min note](https://anto-abraham.vercel.app/notes-a-no-is-a-deliverable) · [Code](https://github.com/ANTO-ABRAHAM-AJ/Omnichannel-Retail-Growth-Experimentation-Engine-ORGEE) |

</details>
<details>
<summary><b>PULSE</b> · Mobility marketplace — <b>72%</b> of lost jobs came from partners in the wrong place. Moving them with OR-Tools cuts lost jobs <b>13%</b> in simulation.</summary>
<br>
<a href="https://anto-abraham.vercel.app/pulse"><img src="https://anto-abraham.vercel.app/og-pulse.jpg" width="100%" alt="PULSE case study preview"></a>

| | |
|---|---|
| **Question** | Why do rides and food orders go unserved when partners are available? |
| **Data** | Simulated Bengaluru: 24 real ward zones, 850 partners, 1.1M rides and food orders over 16 weeks |
| **What I did** | Marketplace Pressure Index; lost jobs classified by cause; week-ahead forecast (31% lower error); OR-Tools repositioning replayed on the same customers |
| **Decision** | Reposition every day with no measurable change in contribution; keep partner bonuses (₹43–55 per extra job) for surge days only. |
| **Open** | [Case study](https://anto-abraham.vercel.app/pulse) · [3-min note](https://anto-abraham.vercel.app/notes-move-before-you-pay) · [Code](https://github.com/ANTO-ABRAHAM-AJ/PULSE---Predictive-Urban-Logistics-Supply-Exchange) |

</details>

## Toolkit, with proof
<img src="toolkit.png" width="100%" alt="Toolkit: SQL Server, Python and Power BI in all three projects; machine learning in EFPIP and PULSE; statistics and A/B testing in ORGEE; OR-Tools in PULSE.">

## Business analysis, in practice
PULSE run the way a BA would run it: stakeholders, six functional requirements, user stories with acceptance criteria, a traceability map, a full [Business Requirements Document (PDF)](https://anto-abraham.vercel.app/PULSE_BRD.pdf), and the backlog in Jira. [See the BA toolkit →](https://anto-abraham.vercel.app/ba)

## Notes
Short write-ups on the decision behind each project, about 3 minutes each:

- [The number I'm proudest of is the lower one](https://anto-abraham.vercel.app/notes-85-percent) · EFPIP
- [A "no" is still a deliverable](https://anto-abraham.vercel.app/notes-a-no-is-a-deliverable) · ORGEE
- ["Hire more partners" sounded obvious](https://anto-abraham.vercel.app/notes-move-before-you-pay) · PULSE

## How I work
**Ask. Measure. Decide.** Every project starts with a business question and ends with a recommendation, and key dashboard figures are reconciled back to SQL. [Audit the key numbers on my portfolio →](https://anto-abraham.vercel.app/sql)

<p align="center"><a href="https://anto-abraham.vercel.app"><b>▶ Open my portfolio</b></a> · <a href="https://anto-abraham.vercel.app/story"><b>Read my story</b></a></p>
