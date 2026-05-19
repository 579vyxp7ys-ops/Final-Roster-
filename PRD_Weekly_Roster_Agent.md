# Product Requirements Document: Weekly Roster Agent

**Version:** 1.0
**Date:** 19 May 2026
**Status:** Draft

---

## 1. Overview

The Weekly Roster Agent is an AI-powered scheduling assistant that automatically generates optimised weekly staff rosters. It considers staff availability, skills, labour regulations, business demand, and fairness constraints to produce balanced, compliant rosters — reducing manual scheduling effort from hours to minutes.

---

## 2. Problem Statement

Manual roster creation is time-consuming, error-prone, and often results in unbalanced shift distribution, compliance gaps, and last-minute scrambling when staff are unavailable. Managers spend significant time juggling constraints that a rule-based agent can handle systematically.

**Pain points addressed:**

- Hours spent each week building rosters by hand or in spreadsheets
- Accidental breach of maximum-hours or minimum-rest regulations
- Uneven distribution of desirable/undesirable shifts
- No single source of truth for availability, leave, and preferences
- Difficulty adapting rosters when staff call in sick or swap shifts

---

## 3. Goals & Success Metrics

| Goal | Metric | Target |
|------|--------|--------|
| Reduce scheduling time | Time from start to published roster | < 10 minutes |
| Regulatory compliance | Rosters violating labour rules | 0% |
| Staff satisfaction | Preference fulfilment rate | ≥ 80% |
| Coverage | Shifts left unfilled after generation | 0 |
| Adoption | Managers using the agent weekly | 90% within 3 months |

---

## 4. User Personas

### 4.1 — Roster Manager (Primary)
- Creates and publishes weekly rosters
- Needs to balance business requirements with staff wellbeing
- Wants to resolve conflicts quickly and have an auditable schedule

### 4.2 — Staff Member
- Submits availability and shift preferences
- Wants fair treatment, predictable hours, and easy swap requests
- Needs visibility of their upcoming shifts

### 4.3 — Business Owner / Operations Lead
- Monitors labour cost, coverage levels, and compliance
- Wants reporting and cost forecasting per roster period

---

## 5. Functional Requirements

### 5.1 — Data Inputs

| ID | Requirement | Priority |
|----|-------------|----------|
| F-01 | Accept a staff list with roles, skills, and employment type (full-time, part-time, casual) | Must Have |
| F-02 | Accept staff availability windows (day/time blocks they can work) | Must Have |
| F-03 | Accept approved leave and blocked-out dates | Must Have |
| F-04 | Accept shift templates defining required roles, headcount, and time windows per day | Must Have |
| F-05 | Accept staff preferences (preferred days, max shifts per week) | Should Have |
| F-06 | Accept demand/forecast data to adjust staffing levels | Could Have |
| F-07 | Accept historical roster data to improve fairness balancing | Could Have |

### 5.2 — Roster Generation

| ID | Requirement | Priority |
|----|-------------|----------|
| F-10 | Generate a complete 7-day roster assigning staff to shifts | Must Have |
| F-11 | Ensure every shift meets minimum headcount and required skill coverage | Must Have |
| F-12 | Respect staff availability — never assign a shift outside their available window | Must Have |
| F-13 | Enforce maximum weekly hours per staff member | Must Have |
| F-14 | Enforce minimum rest period between consecutive shifts (e.g., 10 hours) | Must Have |
| F-15 | Distribute shifts fairly across eligible staff | Should Have |
| F-16 | Optimise for staff preferences where possible without breaking constraints | Should Have |
| F-17 | Flag any shift that cannot be filled and suggest resolution options | Must Have |
| F-18 | Support multiple roster scenarios for comparison | Could Have |

### 5.3 — Output & Publishing

| ID | Requirement | Priority |
|----|-------------|----------|
| F-20 | Output roster as a structured table (day × shift × staff) | Must Have |
| F-21 | Export roster to CSV, PDF, or spreadsheet | Must Have |
| F-22 | Provide a per-staff view showing their individual schedule | Should Have |
| F-23 | Provide a summary: total hours per person, cost estimate, coverage % | Should Have |
| F-24 | Notify staff of their published roster via email or messaging integration | Could Have |

### 5.4 — Adjustments & Overrides

| ID | Requirement | Priority |
|----|-------------|----------|
| F-30 | Allow manual override of any assignment after generation | Must Have |
| F-31 | Re-validate the roster after manual changes and warn of violations | Must Have |
| F-32 | Support shift-swap requests between two staff members | Should Have |
| F-33 | Re-generate partial roster (single day) without disrupting the rest | Should Have |
| F-34 | Handle last-minute sick leave: suggest replacement from available pool | Should Have |

---

## 6. Non-Functional Requirements

| ID | Requirement | Target |
|----|-------------|--------|
| NF-01 | Generate a roster for up to 50 staff and 7 days in under 30 seconds | Performance |
| NF-02 | Scale to 200 staff with acceptable latency (< 2 minutes) | Scalability |
| NF-03 | All constraint violations surfaced with clear explanations | Transparency |
| NF-04 | Deterministic output given the same inputs (seed-based) | Reproducibility |
| NF-05 | Data stored securely; staff PII handled per privacy regulations | Security |
| NF-06 | Accessible via API and CLI; optional web dashboard | Usability |

---

## 7. Constraints & Assumptions

**Constraints:**
- Must comply with applicable local labour laws (configurable per jurisdiction)
- Must not schedule minors outside legally permitted hours
- Must respect union or collective agreement rules if provided

**Assumptions:**
- Staff availability data is provided and kept up to date by staff or managers
- Shift templates are pre-defined by the business before roster generation
- The agent does not handle payroll — it produces hours data that can feed a payroll system

---

## 8. User Flows

### 8.1 — Weekly Roster Creation (Happy Path)

1. Manager opens the agent and selects the upcoming week
2. Agent loads staff list, availability, leave, and shift templates
3. Manager confirms or adjusts demand/headcount requirements
4. Agent generates the roster and presents it as a grid
5. Manager reviews the roster summary (hours, cost, coverage, warnings)
6. Manager makes any manual tweaks
7. Agent re-validates and confirms compliance
8. Manager publishes the roster; staff are notified

### 8.2 — Sick Leave / Last-Minute Change

1. Manager marks a staff member as unavailable for a specific shift
2. Agent identifies the gap and suggests eligible replacements ranked by suitability
3. Manager selects a replacement or asks the agent to auto-fill
4. Roster is updated; affected staff are notified

---

## 9. Out of Scope (v1)

- Payroll calculation or integration
- Time-clock / attendance tracking
- Multi-week or rolling-schedule generation
- Demand forecasting models (accepts external forecast as input only)
- Mobile app (API and web first)

---

## 10. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Incomplete availability data | Incorrect assignments | Validate data completeness before generation; flag missing entries |
| Conflicting hard constraints make roster infeasible | No valid roster | Relax soft constraints progressively; clearly report infeasibility |
| Staff perceive unfair allocation | Low morale | Track and report fairness metrics; allow transparency into scoring |
| Regulatory changes | Non-compliance | Externalise labour rules as configurable policies |

---

## 11. Future Considerations (v2+)

- AI-driven demand forecasting integration
- Multi-location roster coordination
- Staff self-service portal for availability and swap requests
- Integration with HRIS, payroll, and messaging platforms (Slack, Teams)
- Rolling / recurring roster templates with auto-adjustment
