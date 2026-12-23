# Canal Zone Medical Lab Analytics — Executive Summary

**Project Framework:** Google Data Analytics PACE (`Plan → Analyze → Construct → Execute`)  
**Dataset:** `Lab data.xlsx` (`medical_lab` sheet) — **3,000 orders**, **22 columns**, **Jun 1 – Nov 30, 2026** (183 days)  
**Branches Covered (4):** Ismailia - El Sheikh Zayed, Ismailia - El Sultan Hussein, Port Said - El Gomhouria, Suez - El Arbaeen  
**Deliverables:** `medical_lab_looker_ready.csv` · `Lab_data_completed.xlsx` · `Looker_Studio_Guide.md` · `dashboard_preview.html` · `Executive_Summary.md`

---

## 1. Headline KPIs

| Metric | Value | Context |
|---|---|---|
| **Total Orders** | **3,000** | Clean dataset: 0 nulls, 0 duplicates |
| **Unique Patients** | **1,480** | **898 repeat patients (60.7%)** generating **80.2% of Net Revenue** |
| **Gross Base Price** | **850,590.0 EGP** | Before syndicate/corporate discounts |
| **Total Discounts** | **117,163.5 EGP** | **13.8%** of base price |
| **Home Visit Fees** | **23,700.0 EGP** | 474 home visits × 50 EGP fee |
| **Net Revenue** | **757,126.5 EGP** | **AOV = 252.38 EGP** |
| **SLA On-Time / Delayed** | **65.3% / 34.7%** | 1,960 On-Time · 1,040 Delayed |
| **Avg Expected vs. Actual TAT** | **7.29h vs. 7.68h** | +0.39h average variance |
| **Avg Patient Satisfaction** | **4.11 / 5.00** | On-Time: **4.76** vs. Delayed: **2.87** |
| **Abnormal / Critical Results** | **29.4% / 4.2%** | 882 Abnormal · 126 Critical (**48 Critical delayed = 38.1%**) |

---

## 2. Key Analytical Findings

### Finding 1 — Home Sample Collection Is in an SLA Crisis
- Home Sample Collection represents **15.8% of orders (474)** and **17.9% of Net Revenue (135,658.5 EGP)**, yet suffers a **67.1% delay rate** — **2.3× worse** than Walk-in (**28.6%**).
- Average Actual TAT for Home visits is **8.3h vs. 7.0h Expected** (+1.3h), dragging satisfaction down to **3.51 / 5.00** (vs. **4.22** for Walk-in).
- Worst branch for Home visits: **Ismailia - El Sultan Hussein (73.5% delayed)**.

### Finding 2 — Morning Peak (10:00–12:59) Multiplies Delays
- Just **3 hours (10:00–12:59)** carry **36.5% of daily demand (1,094 orders)** and experience a **47.5% delay rate** (vs. **23–28%** during early morning and evening).
- **Compounding Effect:**
  - Walk-in Off-Peak: **21.3%** delayed (Sat **4.37**)
  - Walk-in Peak (10–12): **41.6%** delayed (Sat **3.95**)
  - Home Visit Off-Peak: **61.1%** delayed (Sat **3.64**)
  - **Home Visit Peak (10–12): 76.3% delayed (Sat 3.32)** — **3.6× worse** than Walk-in off-peak!

### Finding 3 — SLA Breach Causes an Immediate Satisfaction Cliff
- Data audit revealed the lab's SLA rule: orders are marked `Delayed` when **unrounded `Actual_TAT > Expected_TAT × 1.15`** (15% grace buffer).
- **On-Time orders (1,960)** average **4.76 / 5.00** — **100% are rated 4 or 5** (zero ratings ≤ 3).
- **Delayed orders (1,040)** collapse to **2.87 / 5.00** — **zero ratings of 5**. Even *Minor Delays (15–34% over)* plunge satisfaction to **2.88 / 5.00**, proving patients care most about whether the lab **keeps its promised deadline**.

### Finding 4 — Short-TAT Tests & Critical Results Carry Disproportionate Risk
- Fast-turnaround routine tests fail SLA most frequently:
  - **Urine Analysis** (Exp 2h): **49.1% delayed** (hits **60%** at Sultan Hussein)
  - **CBC** (Exp 3h): **43.9% delayed** (highest-volume test: 699 orders, 23.3% of volume)
  - **CRP** (Exp 4h): **37.2% delayed**
- **Clinical Safety Flag:** **48 of 126 Critical results (38.1%) were delayed** — *higher* than both Normal (**35.5%**) and Abnormal (**32.2%**). 17 of those 48 were Home Collection orders.

### Finding 5 — Repeat Patients & Vitamin D Anchor Revenue
- **60.7% of patients (898 / 1,480)** visited 2–7 times, driving **80.6% of all orders (2,418)** and **80.2% of Net Revenue (606,847.0 EGP)**.
- **Vitamin D (25-OH)** is only **7.1% of orders (214)** but generates **16.1% of Net Revenue (122,022.5 EGP)** — and carries **53.7% Abnormal + 7.5% Critical** (61.2% non-normal!). **Ferritin** also shows **7.8% Critical**.

### Finding 6 — Discount Leakage Concentrated in Syndicate Contracts
- **Cash / Out-of-Pocket** drives **45.1% of orders** and **52.1% of Net Revenue (394,690 EGP, AOV 291.7 EGP)**.
- **Medical Syndicate** receives the deepest discount (**30%**), representing **45,534 EGP** of foregone revenue (**38.9% of all discounts**) with the lowest AOV (**202.5 EGP**) and highest delay rate (**37.7%**) among payment types.

---

## 3. Prioritized Recommendations & Expected Impact

| Priority | Action | Target Area | Measurable Target |
|---|---|---|---|
| **P1 — Urgent** | **Redesign Home Sample Collection Logistics**: dedicated phlebotomist teams, zone-based route batching, cap/throttle 10:00–12:59 home slots, and add realistic travel buffer to SLA promise or express couriers. Start at **Sultan Hussein (73.5% delayed)**. | Operations / Logistics | Cut Home delay rate from **67.1% → <25%**; lift Home Sat **3.51 → >4.30** |
| **P1 — Urgent** | **Implement Critical Result Fast-Track & Auto-Escalation**: flag Critical/short-TAT results for priority analyzer queues + instant SMS/phone physician alert. | Clinical Quality & Safety | Cut Critical delay rate from **38.1% → <5%** |
| **P2 — High** | **Smooth Morning Peak (10:00–12:59) Demand**: shift break schedules, add peak shift support for Hematology/Clinical Pathology (**CBC & Urine**), and offer small booking incentives for **08:00–09:59** or **13:00–16:59** slots. | Staffing & Capacity | Cut Peak delay rate from **47.5% → <25%**; overall On-Time **65.3% → >82%** |
| **P3 — Growth** | **Monetize Retention & Preventive Screening**: launch SMS follow-up reminders & loyalty bundles for **Repeat Patients (80.2% of revenue)** and promote **Vitamin D + Ferritin wellness packages**; review **Medical Syndicate (30%)** contract margin vs. volume ROI. | Commercial & Finance | Boost AOV & preserve margin while reducing discount leakage by **10–15%** |

---

## 4. Suggested 8-Slide Presentation Outline

1. **Title & Project Goal** — Canal Zone Medical Lab Analytics (PACE Framework, 3,000 orders, Jun–Nov 2026)
2. **Executive KPI Snapshot** — Screenshot of Looker Studio **Page 1** + headline numbers
3. **The Problem: Why Are 34.7% of Orders Delayed?** — Home Visit crisis (`67.1%`) & SLA severity cliff (`4.76 → 2.87`)
4. **Root Cause #1: Morning Peak Bottleneck** — Looker Studio **Page 2** hourly chart + `Home × Peak = 76.3%`
5. **Root Cause #2: Branch & Short-TAT Bottlenecks** — Sultan Hussein Home (`73.5%`), Urine (`49.1%`), CBC (`43.9%`)
6. **Clinical Safety Alert** — Looker Studio **Page 4**: 48 delayed Critical results (`38.1%`) + Vitamin D (`61.2%` non-normal)
7. **Revenue, Discounts & Retention** — Looker Studio **Page 3**: Repeat patients (`80.2%` revenue), Cash vs. Syndicate discounts
8. **Action Plan & Expected Impact** — P1/P2/P3 roadmap + next steps & weekly Looker Studio tracking
