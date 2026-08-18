# Analytics Framework for a Location-Based Mobile Game — Atomiq Interactive

**Capstone Project | MGMT 6219 — Data Analytics Capstone | Summer 2026**
**Client:** Atomiq Interactive Limited (via Riipen) — a pre-launch, location-based mobile puzzle/discovery game studio

---

## About the Project

Atomiq Interactive is developing a location-based mobile game where players explore real cities, solve puzzles, and complete quests. Unlike most capstone projects, this engagement had **no live player dataset available** — the game had not yet launched. Rather than analyzing existing data, our team's objective was to **design a complete, ready-to-launch analytics framework**: what data should be collected, how it should flow through the system, what KPIs matter, and how insights would be presented to decision-makers — so that Atomiq can start capturing meaningful data from day one instead of retrofitting analytics after launch.

Our team worked directly with the founder throughout the project, translating business goals and mentor guidance into a concrete, technically grounded analytics blueprint.

## My Role

This was a team capstone project (Team 3), and this repository is submitted individually as part of the GitHub Portfolio & Reflection assignment. Within the team, my main contributions included:

- Contributing to the three-tier data dictionary (existing, behavioral, and future business data), based on the client's actual Firestore database structure
- Helping design the end-to-end data pipeline / ETL diagram
- Working on the planned KPI framework and RAG (Red/Amber/Green) performance thresholds, developed collaboratively with the client
- Contributing to the six-panel dashboard wireframe/mockup and the five testable hypotheses it's built around
- Writing sections of the Ethics & Governance assessment (privacy, data quality, bias, and governance considerations spanning NZ, Australian, and EU regulatory frameworks)
- Supporting the final written report and the stakeholder-facing presentation deck
- Communicating with the client throughout the engagement

## Key Skills & Tools

- **Data Modeling & Data Dictionary Design** → [`/docs/data-dictionary.md`](./docs/data-dictionary.md)
- **ETL / Data Pipeline Design (conceptual)** → [`/docs/data-pipeline-diagram.png`](./docs/data-pipeline-diagram.png)
- **KPI Design & RAG Threshold Setting**
- **Dashboard Design / Data Storytelling** → [`/dashboard-mockup`](./dashboard-mockup)
- **Hypothesis Formulation & Analytical Reasoning**
- **Ethics, Privacy & Data Governance** (NZ Privacy Act 2020, Australian Privacy Principles, GDPR)
- **Stakeholder Communication & Requirements Gathering**
- **Technical & Business Report Writing**
- **Presentation Design & Delivery**

## Project Highlights

- Designed a three-tier data dictionary that clearly separated *what data exists today*, *what needs to be instrumented*, and *what depends on future business systems* — avoiding the common mistake of assuming data that doesn't exist yet.
- Identified a critical data-loss risk: because the client's database only stores current player state (not history), the analytics pipeline **must be built before launch**, not after — this became the project's core recommendation.
- Set KPI thresholds (e.g., DAU/MAU stickiness targets) benchmarked against comparable location-based and casual mobile games, then validated them directly with the founder.
- Built an Ethics & Governance framework addressing multi-country privacy compliance ahead of the client's planned international expansion.
- Delivered a client-facing presentation, demoing the dashboard concept and roadmap to the founder and course instructor.

## How to Navigate This Repository

```
/docs                     → Final written report, data dictionary, ethics assessment
/dashboard-mockup          → Dashboard wireframe design and KPI reference sheet
/presentation               → Final presentation deck (PDF) and script
/README.md                  → You are here
```

## Privacy / Client Note

This project was completed as a pre-launch analytics design exercise — **no real player data was used or is included in this repository**, as the client's product had not launched at the time of this engagement. Any dashboard visuals shown use clearly labeled **synthetic/illustrative data only**. Company-sensitive details (e.g., internal database credentials, unreleased business plans) have been excluded or generalized in accordance with the client's confidentiality expectations.
