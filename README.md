# Operations, Revenue & SLA Monitoring Dashboard (Power BI)

An interactive two-page Power BI report covering **June – November 2026** to monitor branch performance, revenue, turnaround time (TAT), and SLA compliance across **Ismailia** (El Sheikh Zayed, El Sultan Hussein), **Port Said** (El Gomhouria), and **Suez** (El Arbaeen).

## Scope & Context
- **Context:** Program/assignment deliverable focused on operational monitoring rather than a full data-engineering pipeline.
- **Slicers & Filters:** Branch, Visit Type, Test Category, Payment Type, and Result Status.

## Report Pages
1. **Operations & Revenue Performance**
   - Executive KPIs: Total Patients, Total Revenue (EGP), Total Orders, Delayed Orders, and On-Time Rate.
   - Branch breakdown (orders, revenue share via treemap, and SLA status distribution).
   - Monthly revenue trend paired with delay rate and patient satisfaction by SLA severity.
2. **Operations & SLA Deep Dive**
   - SLA KPIs: Delayed Orders, Delayed Rate, Average Actual TAT (Hours), and Average TAT Variance (Hours).
   - Delay rate comparison by branch and visit type (`Home Sample Collection` vs. `Walk-in`).
   - Hourly order volume vs. delay rate bottleneck analysis.
   - Test-level comparison of average TAT against delay rate (e.g., Vitamin D, Ferritin, TSH, HbA1c, CRP, CBC, Urinalysis).

## Key Operational Takeaways
- **Collection channel gap:** Home sample collection consistently exhibits higher delay rates than walk-in visits across branches, pointing to dispatch/routing friction rather than lab capacity alone.
- **Peak-hour pressure:** Order volume clusters around late-morning hours (10:00–12:00), where SLA bottlenecks require tighter staffing alignment.
- **Test-level trade-offs:** Comparing average TAT against delay rates separates naturally longer assays from tests with elevated delay risk.

## Polish & Data Notes
- Updated currency formatting to EGP, enforced chronological month sorting, converted decimal rates to percentages, and cleaned visual borders/clipping prior to export.
- Sample/program dataset; no sensitive patient identifiers are included.



<img width="1382" height="782" alt="image" src="https://github.com/user-attachments/assets/5c7fcd57-ad32-40ce-9768-a4bdbf8cd47e" />

<img width="1382" height="782" alt="Screenshot 2026-12-23 091042" src="https://github.com/user-attachments/assets/df74d87f-7b6f-4537-a940-e33f620f789e" />

## Repository Structure
- `*.pbix` — Power BI report file
- `README.md` — Project documentation
- `assets/` — Exported dashboard screenshots
