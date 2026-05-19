# Technical Design Document: Weekly Roster Agent

**Version:** 1.0
**Date:** 19 May 2026
**Status:** Draft

---

## 1. System Overview

The Weekly Roster Agent is a constraint-satisfaction scheduling engine wrapped in an agentic interface. It accepts structured inputs (staff, availability, shift templates, rules), solves for valid assignments, and outputs an optimised weekly roster. The agent layer handles conversation, clarification, validation, and iterative refinement on top of the core solver.

```
┌─────────────────────────────────────────────────────┐
│                   Agent Interface                   │
│         (CLI / API / Chat / Web Dashboard)          │
├─────────────────────────────────────────────────────┤
│               Orchestration Layer                   │
│   ┌───────────┐  ┌───────────┐  ┌───────────────┐  │
│   │  Input     │  │ Constraint│  │  Output       │  │
│   │  Parser &  │→ │ Solver &  │→ │  Formatter &  │  │
│   │  Validator │  │ Optimiser │  │  Publisher     │  │
│   └───────────┘  └───────────┘  └───────────────┘  │
├─────────────────────────────────────────────────────┤
│                    Data Layer                        │
│   Staff DB · Availability · Shift Templates · Rules │
└─────────────────────────────────────────────────────┘
```

---

## 2. Core Components

### 2.1 — Input Parser & Validator

**Responsibility:** Ingest, normalise, and validate all scheduling inputs before they reach the solver.

**Inputs accepted:**

| Input | Format | Source |
|-------|--------|--------|
| Staff list | JSON / CSV | HRIS import, manual entry, or API |
| Availability | JSON time-blocks per staff per day | Staff self-service or manager entry |
| Leave / blocked dates | Date ranges per staff | Leave management system or manual |
| Shift templates | JSON defining shifts with role, headcount, start/end | Business configuration |
| Labour rules | JSON policy file | Admin configuration |
| Preferences | JSON per staff (preferred days, max shifts) | Staff self-service |

**Validation rules:**
- Every staff member has at least one available time block in the roster period
- Every shift template has a valid time range and positive headcount
- Leave dates don't extend beyond the roster period (warn, don't block)
- No duplicate staff IDs
- Role requirements in shifts match at least one staff member's skill set

**Output:** A validated `RosterRequest` object or a list of validation errors.

### 2.2 — Constraint Solver & Optimiser

This is the core engine. It models the roster as a constraint-satisfaction problem (CSP) and uses a solver to find valid, optimised assignments.

#### 2.2.1 — Decision Variables

For each `(staff, shift, day)` triple, a binary variable:

```
x[s][d][t] ∈ {0, 1}
```

Where `s` = staff index, `d` = day (0–6), `t` = shift template index. Value 1 means staff `s` is assigned to shift `t` on day `d`.

#### 2.2.2 — Hard Constraints (Must satisfy — roster is invalid otherwise)

| ID | Constraint | Formulation |
|----|-----------|-------------|
| HC-1 | Availability | `x[s][d][t] = 0` if staff `s` is unavailable during shift `t` on day `d` |
| HC-2 | Leave | `x[s][d][*] = 0` for all shifts on days staff `s` is on leave |
| HC-3 | One shift per day | `Σ_t x[s][d][t] ≤ 1` for each staff `s`, day `d` |
| HC-4 | Minimum headcount | `Σ_s x[s][d][t] ≥ minCount[t][d]` for each shift `t`, day `d` |
| HC-5 | Skill coverage | At least `n` assigned staff have required skill for each shift |
| HC-6 | Max weekly hours | `Σ_{d,t} hours(t) · x[s][d][t] ≤ maxHours[s]` |
| HC-7 | Minimum rest gap | If staff `s` works shift `t1` on day `d`, they cannot work shift `t2` on day `d+1` unless `start(t2) - end(t1) ≥ restGap` |

#### 2.2.3 — Soft Constraints (Optimise toward — scored, not enforced)

| ID | Constraint | Weight | Formulation |
|----|-----------|--------|-------------|
| SC-1 | Preference fulfilment | Medium | +score if assigned to preferred day/shift |
| SC-2 | Fair distribution | High | Minimise variance in shift count across staff with same role |
| SC-3 | Consecutive days limit | Low | Penalise > N consecutive working days |
| SC-4 | Cost minimisation | Medium | Prefer lower-cost staff (e.g., non-overtime) where equivalent |

#### 2.2.4 — Solver Strategy

**Primary approach:** Mixed-integer linear programming (MILP) using an open-source solver (e.g., OR-Tools CP-SAT, PuLP with CBC).

**Fallback:** Greedy heuristic for quick-and-dirty generation when the MILP times out (configurable timeout, default 30s).

**Algorithm flow:**

1. Build the constraint model from the `RosterRequest`
2. Add hard constraints
3. Add soft constraints as weighted objectives
4. Solve with timeout
5. If infeasible → relax soft constraints in priority order, re-solve
6. If still infeasible → report which hard constraints conflict
7. Return solution with assignment matrix and score breakdown

### 2.3 — Output Formatter & Publisher

**Responsibility:** Transform the raw assignment matrix into human-readable and machine-readable outputs.

**Output formats:**

| Format | Use Case |
|--------|----------|
| Grid view (day × shift) | Manager review in UI |
| Per-staff schedule | Individual staff notification |
| CSV export | Import into spreadsheets or payroll |
| PDF export | Printable roster for notice boards |
| JSON API response | Integration with other systems |

**Summary statistics included:**
- Total hours per staff member
- Estimated labour cost (if pay rates provided)
- Coverage percentage per shift
- Preference fulfilment score
- Fairness index (Gini coefficient of shift distribution)
- List of warnings or unfilled shifts

---

## 3. Data Model

### 3.1 — Entity Definitions

```
StaffMember {
  id: string (unique)
  name: string
  roles: string[]              // e.g., ["barista", "shift_lead"]
  employment_type: enum        // full_time | part_time | casual
  max_hours_per_week: number
  pay_rate_per_hour: number?   // optional, for cost estimation
  preferences: StaffPreferences?
}

StaffPreferences {
  preferred_days: number[]     // 0=Mon … 6=Sun
  preferred_shifts: string[]   // shift template IDs
  max_shifts_per_week: number?
  avoid_days: number[]
}

Availability {
  staff_id: string
  week_start: date
  blocks: AvailabilityBlock[]
}

AvailabilityBlock {
  day: number                  // 0–6
  start_time: time             // HH:MM
  end_time: time               // HH:MM
}

LeaveRecord {
  staff_id: string
  start_date: date
  end_date: date
  type: enum                   // annual | sick | other
}

ShiftTemplate {
  id: string
  name: string                 // e.g., "Morning", "Afternoon", "Close"
  start_time: time
  end_time: time
  required_roles: RoleRequirement[]
  days_applicable: number[]    // which days this shift runs
}

RoleRequirement {
  role: string
  min_count: number
  max_count: number?
}

LabourPolicy {
  max_hours_per_week: number         // legal cap
  min_rest_between_shifts_hours: number
  max_consecutive_days: number
  overtime_threshold_hours: number?
  minor_restrictions: MinorPolicy?   // for staff under 18
}

RosterAssignment {
  staff_id: string
  day: number
  shift_id: string
  start_time: time
  end_time: time
  role_assigned: string
}
```

### 3.2 — Storage

| Store | Technology | Purpose |
|-------|-----------|---------|
| Staff & config | PostgreSQL / SQLite | Persistent staff, templates, policies |
| Availability | PostgreSQL / SQLite | Weekly availability submissions |
| Generated rosters | PostgreSQL + JSON column | Historical rosters for fairness tracking |
| Session state | In-memory / Redis | Agent conversation context |

---

## 4. Agent Behaviour

The agent wraps the solver in a conversational or command-driven interface. It is responsible for:

### 4.1 — Workflow Orchestration

```
START
  │
  ├─ Load staff, availability, leave, shift templates, policies
  │
  ├─ Validate inputs
  │    ├─ If errors → report and request corrections
  │    └─ If warnings → report and continue
  │
  ├─ Generate roster (invoke solver)
  │    ├─ If infeasible → report conflicts, suggest relaxations
  │    └─ If feasible → present roster + summary
  │
  ├─ Accept manual overrides
  │    ├─ Re-validate after each change
  │    └─ Warn if override creates a violation
  │
  ├─ Publish roster
  │    ├─ Export to chosen format(s)
  │    └─ Notify staff (if integration enabled)
  │
  └─ Log roster for historical fairness tracking
END
```

### 4.2 — Agent Tools

The agent exposes these tools/functions for the orchestration layer or LLM to call:

| Tool | Description |
|------|-------------|
| `load_staff_data()` | Fetch staff list with roles and employment type |
| `load_availability(week)` | Fetch availability blocks for the target week |
| `load_leave(week)` | Fetch approved leave overlapping the target week |
| `load_shift_templates()` | Fetch shift definitions and headcount requirements |
| `load_labour_policy()` | Fetch applicable labour rules |
| `validate_inputs(request)` | Run validation checks; return errors/warnings |
| `generate_roster(request)` | Invoke the constraint solver; return assignments |
| `apply_override(roster, change)` | Swap/add/remove a single assignment |
| `validate_roster(roster)` | Check a roster for constraint violations |
| `export_roster(roster, format)` | Render roster as CSV, PDF, or JSON |
| `get_replacement_candidates(shift, day)` | List eligible staff for an open shift |
| `get_fairness_report(roster)` | Return distribution metrics across staff |

### 4.3 — Conversation Patterns

The agent should handle these interaction types:

- **"Build me a roster for next week"** → full generation flow
- **"Swap Alice and Bob on Tuesday"** → apply override, re-validate
- **"Alice called in sick for Thursday"** → mark unavailable, suggest replacements
- **"Show me who's working the most hours"** → fairness report
- **"Can we add another person to the Saturday close?"** → adjust headcount, re-solve
- **"Export this as a PDF"** → output formatting

---

## 5. API Design

### 5.1 — REST Endpoints

```
POST   /api/v1/rosters/generate
  Body: { week_start, staff_ids?, template_overrides? }
  Response: { roster_id, assignments[], summary, warnings[] }

GET    /api/v1/rosters/{roster_id}
  Response: { roster_id, assignments[], summary, status }

PATCH  /api/v1/rosters/{roster_id}/override
  Body: { changes: [{ staff_id, day, shift_id, action }] }
  Response: { updated_assignments[], validation_result }

POST   /api/v1/rosters/{roster_id}/publish
  Response: { status, notifications_sent }

GET    /api/v1/rosters/{roster_id}/export?format=csv|pdf|json
  Response: file download

GET    /api/v1/staff
  Response: { staff[] }

PUT    /api/v1/staff/{id}/availability
  Body: { week_start, blocks[] }

GET    /api/v1/shifts/templates
  Response: { templates[] }

GET    /api/v1/rosters/{roster_id}/fairness
  Response: { distribution_metrics }
```

### 5.2 — WebSocket (optional, for real-time updates)

```
ws://host/api/v1/rosters/{roster_id}/live
  Events: assignment_changed, roster_published, validation_warning
```

---

## 6. Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Solver | Google OR-Tools (CP-SAT) | Best-in-class open-source constraint solver |
| Backend | Python 3.12+ / FastAPI | OR-Tools native Python bindings; async API |
| Database | PostgreSQL 16 | Relational integrity for staff/roster data |
| Cache | Redis | Session state, solver result caching |
| Agent LLM | Claude API (Sonnet) | Natural-language interface for managers |
| Export | WeasyPrint (PDF), openpyxl (XLSX) | Lightweight doc generation |
| CI/CD | GitHub Actions | Automated testing and deployment |
| Hosting | Docker on cloud (AWS/GCP) or self-hosted | Portable deployment |

---

## 7. Testing Strategy

| Test Type | Scope | Tools |
|-----------|-------|-------|
| Unit | Constraint formulation, validation logic, data parsing | pytest |
| Solver | Known-answer tests: given inputs → expected assignments | pytest + fixtures |
| Edge cases | Infeasible inputs, zero availability, single staff | pytest parametrised |
| Integration | API endpoint → solver → output pipeline | pytest + httpx |
| Fairness | Verify distribution variance stays below threshold over N runs | Statistical assertions |
| Performance | 50-staff / 200-staff solve time benchmarks | pytest-benchmark |
| Regression | Golden-file comparison of roster outputs | Snapshot testing |

---

## 8. Deployment & Operations

### 8.1 — Deployment Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Client     │────▶│   API GW /   │────▶│   App Server │
│  (Web/CLI)   │     │   Load Bal.  │     │  (FastAPI)   │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                 │
                                    ┌────────────┼────────────┐
                                    │            │            │
                              ┌─────▼───┐  ┌─────▼───┐  ┌────▼────┐
                              │ Postgres│  │  Redis  │  │ OR-Tools│
                              │   DB    │  │  Cache  │  │ Solver  │
                              └─────────┘  └─────────┘  └─────────┘
```

### 8.2 — Monitoring

- Solver duration and outcome (feasible/infeasible/timeout) per request
- API latency percentiles (p50, p95, p99)
- Constraint violation rate in published rosters
- Error rate and failed validation counts

---

## 9. Security Considerations

- Staff PII (names, contact info) encrypted at rest and in transit (TLS 1.3)
- Role-based access: managers can generate/publish; staff can view own schedule and submit availability
- API authentication via JWT or OAuth 2.0
- Audit log of all roster changes with timestamp and actor
- Data retention policy configurable per organisation

---

## 10. Open Questions

| # | Question | Owner | Status |
|---|----------|-------|--------|
| 1 | Which specific labour regulations (NZ Employment Relations Act, etc.) must be encoded in v1? | Product | Open |
| 2 | Should the agent support multi-location scheduling in v1 or defer? | Product | Deferred |
| 3 | What is the target integration for staff notifications — email, Slack, SMS? | Product | Open |
| 4 | Is the LLM agent interface required for v1, or is API + web dashboard sufficient? | Engineering | Open |
| 5 | How will historical fairness data be seeded for new deployments? | Engineering | Open |
