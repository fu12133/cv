![Bill Chen, Automation Service Lead](assets/share.jpg)

# Bill Chen

**[Open my interactive CV](https://fu12133.github.io/cv/#overview)** · [One-page PDF](https://fu12133.github.io/cv/assets/Bill-Chen-CV.pdf) · [21 projects](#project-library) · [Offline CV](https://github.com/fu12133/cv/raw/refs/heads/main/Bill-Chen-CV.zip) · [LinkedIn](https://www.linkedin.com/in/bill-chen-a4b412101/) · [Technical lab](https://github.com/fu12133/ai-cs-fde) · [Credentials](https://www.credly.com/users/chen-guang-fu)

In seven years, I went from learning to code to leading 5+ regional automation teams at HSBC. As Automation Service Lead, I worked across mortgages, collections and fraud. I introduced a skills matrix, targeted training and a shared delivery board. On-time delivery rose from **70% to 95%**.

My teams delivered **15+ cross-border projects** and freed capacity equivalent to **50+ full-time roles**. At $50,000 per role per year, that represents an estimated **$2.5M+ in annual capacity**.

Since 2024, I’ve worked directly with frontline teams on forward deployed engineering projects. I follow one case from start to finish, find where the process breaks, build a fix with the team and train the people who will run it.

[Leadership](https://fu12133.github.io/cv/#leadership) · [Flagship projects](https://fu12133.github.io/cv/#flagship) · [M1–M12 delivery](https://fu12133.github.io/cv/#method) · [Engineering deep dive](https://fu12133.github.io/cv/#technical)

## Selected projects

**15-second demos** · [Hotel audit](https://fu12133.github.io/cv/#hotel/demo) · [Bilingual sales assistant](https://fu12133.github.io/cv/#sales/demo) · [Mortgage review](https://fu12133.github.io/cv/#mortgage/demo)

The demos use sample data. You can pause a walkthrough or try the workflow yourself.

| Project | What I did | Outcome |
| --- | --- | --- |
| Hotel finance | Connected five systems, made audit results traceable and automated UI and API regression tests. | Web and mobile reporting went live in **35 working days**. |
| [Sales AI](https://fu12133.github.io/cv/#flagship/sales) | I worked with sales to define trusted sources and recommended that a sales lead retain approval authority. | **86% overall accuracy** hid **53.8% on discounts**. Discount questions accounted for 13% of tests and 43% of errors. |
| [Robot operations](https://fu12133.github.io/cv/#flagship/fleet) | I defined 15+ metrics with operators and led the Power BI build to trace repeated failures across 300+ active bots. | Daily reporting fell from **two hours to five minutes**, a reduction of about 96%. |
| Insurance workflow redesign | Reviewed underwriting, claims, policy issuance and onboarding with process owners. | **300+ workflows** reviewed and redesigned in two months. |
| [Fraud operations](https://fu12133.github.io/cv/#flagship/fraud) | I brought analysts, IT and compliance back together, fixed data compatibility issues and led development and testing. | We launched the team’s **first bot** after a **two-year pause**. Analysts could run the checks independently. |
| [Mortgage annual review](https://fu12133.github.io/cv/#flagship) | I proposed machine learning for scanned documents, secured funding and led the integration with the existing RPA workflow. | About **60,000 hours saved per year**, equivalent to an estimated **$1.5M** in annual capacity at $25/hour. |

I value capacity at $50,000 per full-time role and 2,000 working hours per year. The mortgage estimate and the wider portfolio figure may overlap. I keep them separate. Actual cash savings depend on staffing and operating costs.

## Project library

[Browse the interactive timeline](https://fu12133.github.io/cv/#projects) or open a project below to see my role, the architecture, the technical challenge and the result. The diagrams use illustrative records.

Projects appear by end month or the indicated milestone, newest first. An HSBC role period gives context when exact project dates are unavailable.

### 2026

<details>
<summary><strong>01 · Hotel finance &amp; daily audit</strong> &nbsp; Dec 2026 · Audit sample · In production</summary>

**Platform delivery & audit automation** · Python · JSON · Playwright · REST APIs · CI/CD

The hotel ran its daily close in Excel. When the email summary read formatted text, it could miss a warning. Finance needed to know which checks actually ran.

![Hotel finance & daily audit / Report exports → Audit engine → Control paths → Finance review](examples/hotel-architecture.jpg)

I rebuilt reporting for web and mobile, linking property management, point of sale, reservations, spa and finance. Python rules write masked results to JSON for the dashboard and email. I added Playwright and API regression tests and trained the team at launch.

The platform went live in 35 working days. In a 100-void simulation, five rule hits produced four distinct bills for review. A missing ledger blocks sign-off.

</details>

<details>
<summary><strong>02 · Returns &amp; approval lab</strong> &nbsp; Dec 2026 · Lab release · Teaching lab</summary>

**Lab designer & instructor** · Python · SQLite · Idempotency · Unit tests

If a warehouse sends the same receipt twice, a refund workflow could ask finance to approve the same return twice.

![Returns & approval lab / Test inputs → State checks → Transaction → Test evidence](examples/returns-architecture.jpg)

I built a Python and SQLite teaching lab. Learners replay the receipt, inspect the approval count, test an unauthorized action and check what happens when the audit log fails.

All 14 tests passed locally. Sequential replay left one approval request. The lab uses synthetic records and has no live payment connection.

</details>

<details>
<summary><strong>03 · Bilingual sales assistant</strong> &nbsp; Nov 2026 · Evaluation</summary>

**AI retrieval & acceptance testing** · BGE-M3 · Milvus · RAG · Evaluation

Product specifications and discount rules sat in different files. A relevant passage could still come from the wrong price list.

![Bilingual sales assistant / Inputs → Preparation → Retrieval → Sales support](examples/sales-architecture.jpg)

I worked with sales to define trusted sources and handoff rules. We indexed 17,357 entries in 27 categories. When the approved price list fell outside the results, we expanded the candidate pool from 100 to 500 and gave approved sources more weight.

The baseline was 172 correct answers out of 200, with retrieval averaging 0.28 seconds. Only 14 of 26 discount answers were correct. I recommended keeping discount approval with a sales lead.

</details>

<details>
<summary><strong>04 · Manufacturing AI discovery</strong> &nbsp; Jul 2026 · Needs analysis · Prototype</summary>

**Business discovery & prototyping** · AI agents · Feishu Base · Regression tests

Teams in sales, order entry and support had different priorities. Each prototype needed a business owner, a dependable data source and a clear boundary on what it could change.

![Manufacturing AI discovery / Fieldwork → Selection → Prototyping → User testing](examples/discovery-architecture.jpg)

I shadowed frontline staff and ranked opportunities by value and data readiness. I connected selected prototypes to Feishu Base, defined tool permissions, designed regression tests and taught staff to maintain the workflows.

The team identified 21 opportunities across more than ten departments. Frontline users could try the first prototypes with their own records and report failing cases.

</details>

<details>
<summary><strong>05 · Regional automation delivery</strong> &nbsp; 2024–26 · HSBC role · Programme</summary>

**Automation Service Lead** · Kanban · Power Platform · RPA · Governance

Mortgage, collections and fraud teams competed for the same development resources. A handoff could stall when the right specialist was unavailable.

![Regional automation delivery / Demand → Staffing → Controls → Outcomes](examples/program-architecture.jpg)

I led project managers and developers, mapped individual skills, organized targeted training and introduced a shared Kanban board. We agreed on exception handling, audit trails and staged releases with operations and risk owners.

On-time delivery climbed 25 percentage points. The automations averaged a 65% efficiency gain, with errors below 0.5% and more than 30 FTE of annual capacity released. At $50,000 per role, that capacity is worth an estimated $1.5M+ annually.

</details>

<details>
<summary><strong>06 · Mortgage data capture</strong> &nbsp; 2024–26 · HSBC role · In production</summary>

**Delivery lead** · RPA · UAT · Project delivery

The team needed to automate mortgage data entry without losing control of cost, release dates or operational exceptions.

![Mortgage data capture / Requirements → Implementation → Acceptance → Release](examples/capture-architecture.jpg)

I managed the milestones, staffed development and testing, and coordinated acceptance with the business. Progress reviews surfaced dependencies early enough to change the plan.

The data capture project launched two weeks early and within budget. Its delivery date is separate from the annual review project’s time savings.

</details>

### 2025

<details>
<summary><strong>07 · Robot operations dashboard</strong> &nbsp; Jun–Aug 2025 · In production</summary>

**Power BI project lead** · Power BI · Power Query · RPA

Operations compiled reports by hand. Inconsistent API responses and delayed status updates made it difficult to spot repeated failures across 300+ active robots.

![Robot operations dashboard / Operations → Data preparation → Monitoring → Daily reporting](examples/fleet-architecture.jpg)

I interviewed operators, defined more than 15 indicators and led the Power BI build. Power Query pulled robot status every 15 minutes. Three consecutive failures triggered an alert that staff could drill into by process.

The dashboard became the team’s daily monitoring tool. Preparing a report took about five minutes, freeing roughly 115 minutes per report.

</details>

<details>
<summary><strong>08 · Insurance workflow redesign</strong> &nbsp; Apr–Jun 2025 · Solution design</summary>

**Project lead** · Process mapping · RPA · Business process redesign

Underwriting, claims, policy issuance and onboarding teams followed different rules. Two steps that looked alike on paper could serve distinct compliance purposes.

![Insurance workflow redesign / Business areas → Process mapping → Design decisions → Handover](examples/insurance-architecture.jpg)

I led the review, agreed on scope with process owners and interviewed staff. I mapped each workflow, identified redundant tasks and checked where a robot could take over without removing required controls.

I handed over revised process maps and automation recommendations for more than 300 workflows, covering all four business areas.

</details>

<details>
<summary><strong>09 · AI contract review</strong> &nbsp; Mar–Jun 2025 · Prototype</summary>

**Prototype lead** · RPA · Generative AI · PDF · APIs

Reviewers spent much of their time finding terms and compiling a first summary from PDFs.

![AI contract review / Document → Automation → Review material → Decision](examples/contract-architecture.jpg)

I led the prototype and coordinated automation engineers with AI specialists. A robot collected the PDF, a language model extracted clauses and flagged risks, and a reviewer checked the structured summary against the source.

The prototype saved about 25 minutes per document. I designed a 15-minute demonstration for about 30 managers, engineers and business users, tracing each flagged clause to the original PDF.

</details>

<details>
<summary><strong>10 · Fraud detection automation</strong> &nbsp; Jan–Jun 2025 · In production</summary>

**Project lead** · RPA · System integration · End-to-end testing

The original process notes were two years out of date. Systems had changed, and analysts needed different checks before they could investigate a case.

![Fraud detection automation / Restart → Redesign → Validation → Operations](examples/fraud-architecture.jpg)

I brought fraud analysts, IT and compliance together to confirm the scope. I rebuilt the process documentation, resolved compatibility issues and led development and end-to-end testing against the current data sources.

The team put its first robot into production. Analysts could now run the same fraud checks across investigations on their own.

</details>

### 2024

<details>
<summary><strong>11 · Card TU audit reconciliation</strong> &nbsp; Sep–Dec 2024 · In production</summary>

**Project manager** · RPA · Data validation · Reconciliation · Audit reporting

An urgent TU audit finding required the card team to reconcile records across several systems. The team had little time to interpret different data structures and verify each discrepancy.

![Card TU audit reconciliation / Audit inputs → RPA checks → Findings → Evidence](examples/audit-architecture.jpg)

As project manager, I identified the manual checks slowing the review and defined the extraction rules. I led development, testing and deployment of a robot that validated records, compared sources and reported discrepancies.

The card team resolved the audit finding in its first use of RPA for risk management. The robot generated reports for auditors and replaced repeated manual comparisons.

</details>

<details>
<summary><strong>12 · Identity verification with OCR</strong> &nbsp; Apr–Sep 2024 · In production</summary>

**Project manager** · OCR · NLP · RPA · Data validation

Scans varied in quality and layout. The robot needed reliable fields from the recognition model without interrupting the existing verification process.

![Identity verification with OCR / Documents → Recognition → Verification → Operations](examples/verify-architecture.jpg)

I worked with risk specialists and AI consultants to select the recognition model and design the workflow. I integrated OCR and language processing with the robot so it could validate extracted fields against risk records.

The team deployed its first combined AI and RPA workflow. It populated fields automatically and flagged exceptions, giving the team a pattern it could reuse for other document checks.

</details>

<details>
<summary><strong>13 · Mortgage annual review</strong> &nbsp; Jan–Jun 2024 · In production</summary>

**Project manager** · Machine learning · RPA · Document AI

Scanned mortgage PDFs contained images instead of searchable text. The annual review workflow needed reliable fields before a robot could process each case.

![Mortgage annual review / Source → Extraction → Quality checks → Annual review](examples/mortgage-architecture.jpg)

I managed the project and proposed machine learning for document extraction. I secured the integration budget and coordinated the handoff from the extraction service into the existing RPA workflow.

The project reported approximately 60,000 hours of work saved per year. At $25 per hour, that represents an estimated $1.5M of annual capacity.

</details>

### 2021

<details>
<summary><strong>14 · Reusable Blue Prism workflows</strong> &nbsp; 2019–21 · HSBC role · In production</summary>

**Development lead** · Blue Prism · Configuration · Regression testing

Several workflows repeated the same system actions. Hard-coded parameters made changes hard to test across processes.

![Reusable Blue Prism workflows / Process inputs → Shared logic → Verification → Capacity](examples/blue-architecture.jpg)

I led development of five Blue Prism processes. I separated shared actions from configuration and defined logging and exception handling in the technical specifications.

The five processes released over 20 FTE of annual capacity. A shared component could be tested once and replayed in each workflow. This represents an estimated $1M+ of annual capacity.

</details>

### Other projects

<details>
<summary><strong>15 · Cross-border regression testing</strong> &nbsp; In production</summary>

**Process & test engineering** · RPA · Regression testing · CI/CD

A review crossed several systems. A successful screen action alone could hide a missing record downstream.

![Cross-border regression testing / Process → Test coverage → Release checks → Outcome](examples/cross-architecture.jpg)

I mapped the review with operations and built repeatable regression checks across robotic actions, handoffs and data fields. I worked with QA and IT to define what had to pass before release.

Teams could replay each handoff. Across these reviews, reported labour costs fell 30–50% and errors stayed below 1%. On a $50,000 annual cost base, that range would be $15,000–$25,000 per role.

</details>

<details>
<summary><strong>16 · Construction project controls</strong> &nbsp; Solution design</summary>

**Solution designer** · Access control · API testing · Data governance

Bidding, construction, budget and finance teams kept separate records. Opening a dashboard could expose information beyond a manager’s remit.

![Construction project controls / Sources → Platform design → Verification → PoC scope](examples/build-architecture.jpg)

I mapped departmental handoffs and designed seven modules. I separated permission to open an application from permission to see individual projects, then wrote interface tests and data quality rules.

The proof-of-concept plan covered a portfolio of more than 200 projects. It gave the team scenarios for testing access before implementation.

</details>

<details>
<summary><strong>17 · Accounts payable reconciliation</strong> &nbsp; In production</summary>

**Finance automation engineer** · Reconciliation · Data validation · RPA

A vehicle parts supplier needed an audit trail from the finance report back to each source record.

![Accounts payable reconciliation / Records → Reconciliation → Checks → Finance](examples/ap-architecture.jpg)

I automated accounts payable, reconciliation and reporting. I wrote matching checks, designed audit test cases and trained finance staff to maintain the workflow.

Staff could review unmatched items and reproduce the checks behind the report.

</details>

<details>
<summary><strong>18 · Supply chain handoffs</strong> &nbsp; Solution design</summary>

**Workflow & test design** · End-to-end testing · RPA · Process mapping

A consumer goods team needed to find where an order changed as it moved between systems.

![Supply chain handoffs / Order flow → Handoffs → Test evidence → Diagnosis](examples/supply-architecture.jpg)

I traced key supply chain steps and designed an AI and RPA workflow. I wrote end-to-end tests that compared upstream and downstream values and tracked processing time and errors.

The test cases identified the handoff to inspect when records disagree and gave the team a way to retest a fix.

</details>

<details>
<summary><strong>19 · Automation centre of excellence</strong> &nbsp; Solution design</summary>

**Automation governance design** · CoE · Architecture review · Quality assurance

Business units in a global manufacturer risked solving the same automation problem several times.

![Automation centre of excellence / Requests → Screening → Standards → Ownership](examples/coe-architecture.jpg)

I designed the centre’s responsibilities and governance process with management. The review covered opportunity ranking, technology selection and quality standards.

The design gave teams a point to check for reusable components and agree on who would own the service after rollout.

</details>

<details>
<summary><strong>20 · Telecom IT operations pilot</strong> &nbsp; Pilot</summary>

**Pilot delivery coach** · CI/CD · Regression testing · IT operations

A Canadian telecom team needed a way to introduce automation without disrupting daily IT operations.

![Telecom IT operations pilot / Assessment → Pilot → Release checks → Handover](examples/telecom-architecture.jpg)

I assessed operations, wrote the rollout roadmap and coached the local team through a pilot. We integrated regression checks into the build pipeline and agreed on support responsibilities.

The local team had a release check it could rerun on each change, plus a plan for operating the service after rollout.

</details>

<details>
<summary><strong>21 · AI &amp; test automation workshops</strong> &nbsp; Workshop</summary>

**Technical instructor** · Training · UI testing · API testing · AI evaluation

Engineers could follow individual tool demos but needed practice testing a complete business workflow.

![AI & test automation workshops / Practice → Test design → Execution → Acceptance](examples/training-architecture.jpg)

I taught AI, RPA and automated testing at HSBC. I also coached a consumer products team through hands-on workshops on development, UI tests, APIs and Agile delivery.

My HSBC sessions drew around 30 attendances per month. My workshop format asks learners to turn a business rule into a repeatable acceptance test.

</details>

## Career at HSBC

| Period | Role |
|---|---|
| May 2024 – May 2026 | **Automation Service Lead** |
| Jan 2020 – May 2024 | RPA Project Manager |
| Jan 2018 – Dec 2019 | Senior RPA Developer |
| Jun 2017 – Dec 2017 | Senior Staff Vetting Analyst |

## Training

In [this 80-second English lesson](assets/training.mp4), I trace a missing instruction from an AI conversation to a printed order and demonstrate how to retest the fix.

For all 21 project examples and demonstrations, unzip the [interactive CV](https://github.com/fu12133/cv/raw/refs/heads/main/Bill-Chen-CV.zip) and open the HTML file in a browser. English and Chinese are available offline. The demonstrations use sample data.

**Guangzhou, China (UTC+8)** · [Get in touch](mailto:guangfubill@gmail.com)
