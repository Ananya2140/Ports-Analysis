# Talent Acquisition & Ports Operations Analytics Dashboard

An enterprise-grade Power BI dashboard engineered to monitor, analyze, and optimize the recruitment lifecycle and hiring efficiency across multiple business units and enterprise entities, with specialized focus tracking for heavy industrial and port operations divisions.

This project transforms fragmented, live operational data from corporate tracking platforms into structured, actionable business intelligence for leadership teams.

## 🚀 Project Overview

The core objective of this dashboard is to provide Talent Acquisition (TA) leads with comprehensive visibility into operational bottlenecks, recruiter workloads, and recruitment velocities. By centralizing key HR pipeline metrics, it enables data-driven decisions regarding resource allocation and process optimizations.

### Key Deliverables & Insights
* **Ports & Logistics Domain Slicing:** Tailored monitoring parameters to handle recruitment metrics specific to heavy port infrastructure, terminal operations, engineering bands, and site personnel logistics.
* **Turnaround Time (TAT) Tracking:** Deep-dive analysis of recruitment velocity segmented by departments, organizational grades, and operational units.
* **Pipeline Funnel Analysis:** High-level visibility into historical and active hiring loops (from open requisition state to closed/hired fulfillment status).
* **Efficiency Metrics:** Tracking actual closure times against target service level agreements (SLAs) to evaluate overall team efficiency.
* **Risk Identification:** Ageing bucket analytics (0-30 days up to 120+ days) serving as an early-warning risk indicator for delayed vacancies.

---

## 🛠️ Data Architecture & Engineering Pipeline

The solution implements an automated end-to-end data pipeline built inside Power BI to transition from static snapshots to seamless live feed ingestion.

### 1. Data ETL & Cleaning (Power Query / M-Code)
To ensure data integrity and prevent reporting friction from manual tracking sheets, the following automated transformations are implemented upstream:
* **Text Standardization:** Structural `Trim` and `Clean` steps to automatically strip away trailing whitespaces and non-printable system characters.
* **Structural Auditing:** Enforced mapping logic to handle data entries and system logic variations across tracking columns.
* **Chronological Filtering:** Custom Power Query logic to dynamically filter and scope reporting timeframes based on date validation benchmarks.

### 2. Analytical Modeling (DAX)
Advanced DAX measures were engineered to calculate time-to-hire velocities and dynamically manage missing fields or active pipelines without skewing historical data:
* **Dynamic Avg TAT Calculation:** Computes true turnaround durations between operational approval milestones and official offer release states.
* **Context Isolation:** Custom evaluation parameters mapping team performance benchmarks exclusively against validated candidate states.

---

## 🎨 Design & Layout Best Practices

* **Executive Dark Theme:** Built utilizing a high-contrast dark palette tailored for modern corporate presentation layouts and reporting screens.
* **Interactive Slicers:** Enabled dynamic cross-filtering by Legal Entity, Ports Business Unit, Department, Recruiter Name, and Grade Band.
* **Scannable Layout:** Structured using a top-down summary layout (KPI cards for instant status evaluation) transitioning into granular analytical matrices at the bottom.

---

## 📂 Repository Contents
* `Ports analysis.jpeg` - The primary analytical report visualization snapshot and architecture preview.
