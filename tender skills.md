---
name: government-tender-intelligence
description: >
  Use this skill whenever Shiwansh asks to search for government tenders,
  find GEM or CPPP tenders, explore state-wise procurement opportunities,
  assess bid compatibility, or generate a proposal or solution document for
  a government tender. Triggers on phrases like "find tenders in [state]",
  "search government tenders for [domain]", "can Winnovation bid on this",
  "assess this tender", or "generate a proposal for this tender".
---

# Government Tender Intelligence Skill

## Skill Identity
**Name:** government-tender-intelligence  
**Trigger:** Use this skill whenever Shiwansh asks to search for government tenders, find GEM/CPPP tenders, explore state-wise procurement opportunities, assess bid compatibility, or generate a proposal/solution document for a government tender.

---

## What This Skill Does

This skill runs a structured, multi-phase workflow:

1. **State & Domain Selection** — User picks a state and technology domain
2. **Live Tender Discovery** — Search government portals for active tenders
3. **Compatibility Scoring** — Score each tender against Winnovation's capabilities
4. **Pre-Bid Assessment** — Ask targeted questions to understand readiness
5. **2-Page Proposal Generation** — Produce a realistic, tailored solution document with budget and win probability

---

## Core Philosophy

> Realistic over optimistic. Every estimate, every compatibility score, every win probability must reflect ground truth — not what the client wants to hear.

---

## Phase 1 — State & Domain Selection

### States to Offer
Present all major Indian states. Key ones for government tech tenders:
- Delhi, Uttar Pradesh, Maharashtra, Karnataka, Telangana, Tamil Nadu, Gujarat, Rajasthan, Madhya Pradesh, Haryana, Kerala, West Bengal, Punjab, Odisha, Jharkhand, Bihar, Chhattisgarh, Uttarakhand, Himachal Pradesh, Assam, Goa, Andhra Pradesh

### Domains to Offer
Map to Winnovation's actual capabilities:

| Domain | Maps To |
|--------|---------|
| AI & Machine Learning | AI-powered enterprise solutions, intelligent automation |
| Cloud & Infrastructure | Cloud deployment, infrastructure modernization |
| Cybersecurity | Endpoint protection, network security, enterprise frameworks |
| SaaS & Enterprise Software | Custom SaaS, workflow systems, dashboards |
| Digital Transformation | Legacy modernization, e-governance, process automation |
| IT Consulting & PMC | Technical strategy, project management consulting |
| Smart City Solutions | IoT, surveillance, integrated command centers |
| Data Analytics & BI | Predictive analytics, reporting platforms, monitoring |
| Enterprise Mobility | Mobile workforce solutions, MDM, field apps |
| Healthcare IT | Hospital management, health data systems, telemedicine |

---

## Phase 2 — Tender Discovery

### Portals to Search
Always search across multiple portals:

| Portal | URL | Scope |
|--------|-----|-------|
| GEM (Government e-Marketplace) | gem.gov.in | Central + State procurement |
| CPPP | eprocure.gov.in | Central government tenders |
| State NIC portals | [state].gov.in/tenders | State-specific |
| NIC e-Procurement | nicsi.nic.in | NIC-managed state portals |
| Defence (if relevant) | eprocurement.gov.in | MoD tenders |

### Search Query Construction
Build search queries using: `[domain keywords] tender [state] [current year]`

Examples:
- "AI machine learning tender Uttar Pradesh 2025"
- "cybersecurity SIEM tender Maharashtra site:gem.gov.in"
- "cloud infrastructure modernization Karnataka e-procurement"

### Per Tender — Mandatory Fields to Extract/Infer

```
Tender ID / Reference Number
Title
Issuing Department / Organisation
State
Portal Source (GEM / CPPP / State / NIC)
Tender Value (INR) — estimated if not explicit
Submission Deadline
Date Published
Eligibility Criteria (turnover, certifications, experience)
Scope Summary (2-3 lines)
Compatibility Score (see Phase 3 methodology)
Urgency Tag: CRITICAL (<7 days) | URGENT (<30 days) | OPEN (>30 days)
Value Tier: SMALL (<25L) | MID (25L–2Cr) | LARGE (2Cr–10Cr) | MAJOR (>10Cr)
```

### Filters to Offer After Results Load
- All
- High Match (compatibility ≥ 70%)
- Closing Soon (≤ 30 days)
- High Value (≥ 2 Cr)

---

## Phase 3 — Compatibility Scoring

### Scoring Methodology

Score each tender out of 100 across 5 dimensions:

| Dimension | Weight | What to Assess |
|-----------|--------|----------------|
| Technical Fit | 30% | Do Winnovation's services directly match the tender scope? |
| Eligibility Fit | 25% | Do they meet turnover, years in business, domain experience requirements? |
| Delivery Capacity | 20% | Can they realistically staff and deliver within the timeline? |
| Certifications | 15% | Do they hold required certs (ISO, CMMI, empanelments)? |
| Past Experience | 10% | Do they have relevant prior government/enterprise work? |

### Compatibility Tiers
- **HIGH (75–100%)** — Strong bid candidate. Proceed.
- **MEDIUM (50–74%)** — Viable with gaps. Addressable before submission.
- **LOW (<50%)** — High risk. Proceed only if strategic.

### Per Tender — Breakdown Output Format

```
Overall Score: XX%  [HIGH / MEDIUM / LOW]

Dimension Breakdown:
✅ Technical Fit: XX/30 — [reason]
⚠️  Eligibility Fit: XX/25 — [gap identified]
✅ Delivery Capacity: XX/20 — [assessment]
⚠️  Certifications: XX/15 — [missing certs if any]
✅ Past Experience: XX/10 — [relevant work]

Red Flags:
- [specific disqualifier risks]

Competitor Landscape:
- [typical profile of companies that win similar tenders]

What you'd need to fix before bidding:
- [concrete checklist]
```

---

## Phase 4 — Pre-Bid Assessment Questions

Ask these questions before generating the proposal. Tailor to the selected tender.

### Block A — Organisational Readiness
1. What is Winnovation's current annual turnover? (Relevant for eligibility thresholds)
2. Is Winnovation currently empanelled on GEM? If yes, under which categories?
3. What certifications does Winnovation hold? (ISO 27001, ISO 9001, CMMI, STQC, etc.)
4. Has Winnovation executed any prior government contracts? If yes, what was the scope and value?

### Block B — Technical Capability
5. Which specific technologies/products from Winnovation's stack are directly deployable for this tender?
6. Is there any customisation required, or is this an off-the-shelf deployment?
7. What is the estimated team size available to dedicate to this project?
8. Can Winnovation manage on-premise deployment, or is cloud-only feasible?

### Block C — Delivery & Risk
9. What is the realistic delivery timeline for a project of this scope?
10. Are there any subcontracting or consortium partnerships that would be needed?
11. What is the biggest technical or operational risk Winnovation sees in this tender?

### Block D — Strategic Fit
12. Why does Winnovation want this tender — revenue, market entry, reference client, or strategic domain?
13. Is Winnovation willing to bid aggressively on price to win, or is margin the priority?

---

## Phase 5 — 2-Page Proposal Generation

### Structure of the Output Document

The proposal is a **2-page solution brief** — not a full RFP response, but a board-ready pitch document structured as follows:

---

### PAGE 1 — Problem Understanding & Solution Design

**Section 1: Tender Snapshot**
- Tender name, issuing authority, value, deadline
- 2-line scope summary

**Section 2: Our Understanding of the Requirement**
- Reframe the tender in governance/outcome language
- Identify the core problem the government is trying to solve
- Show you understand the operational reality, not just the technical spec

**Section 3: Proposed Solution**
- Solution name (brand it)
- Architecture overview: what layers, what technologies, what integrations
- Deployment model (cloud / on-prem / hybrid)
- Key differentiators (why Winnovation vs a generic IT vendor)
- Implementation phases (Phase 1 / Phase 2 / Phase 3 with timelines)

---

### PAGE 2 — Commercial, Risk & Win Analysis

**Section 4: Budget Estimate**

Provide three numbers — realistic, not padded:

| Item | Estimate (INR) |
|------|----------------|
| Development / Deployment Cost | ₹X |
| Infrastructure & Licensing | ₹X |
| Project Management & Training | ₹X |
| Annual Maintenance (Year 1) | ₹X |
| **Total Bid Value (Recommended)** | **₹X** |
| Winnovation Margin (%) | X% |
| **Estimated Net Profit** | **₹X** |

> Always note assumptions (team size, timeline, infra specs). Always show margin separately. Never inflate to appear safe — if margins are thin, say so.

**Section 5: Win Probability Assessment**

```
Win Probability: XX%

Supporting factors:
- [what works in your favour]

Risk factors:
- [what could hurt your bid]

Recommendation: [BID / BID WITH CONSORTIUM / PASS]
Reasoning: [honest 2-3 line assessment]
```

**Section 6: Pre-Submission Checklist**
What Winnovation must complete before submitting:
- [ ] GEM empanelment verified
- [ ] Required certifications obtained / applied
- [ ] Past performance certificates ready
- [ ] Consortium partner identified (if needed)
- [ ] Technical compliance matrix completed
- [ ] L1 pricing strategy decided

**Section 7: Suggested Consortium Partners** (if applicable)
If Winnovation can't fully qualify alone, suggest partner profiles:
- Type of partner needed (OEM, system integrator, domain specialist)
- Revenue/cert requirements they should cover
- How revenue/scope split typically works in such bids

---

## Budget Estimation Logic

### How to Estimate Tender Value Realistically

Use these industry benchmarks for Indian government IT tenders:

| Project Type | Cost Per Unit | Notes |
|--------------|---------------|-------|
| AI/ML Platform (custom) | ₹40–80L base | Depends on data volume, integrations |
| Cloud Migration (100 servers) | ₹15–30L | Includes 1 yr managed services |
| Cybersecurity SOC Setup | ₹25–60L | Includes SIEM, EDR, first year ops |
| SaaS Platform (custom) | ₹20–50L | Depends on user count, modules |
| Enterprise Dashboard/BI | ₹8–20L | Per module |
| IT Consulting (per month) | ₹3–6L | Senior team, 4–6 FTEs |
| Annual Maintenance Contract | 15–20% of project value | Standard AMC rate |

### Margin Reality Check
- Government IT tenders: typical net margin 12–22%
- Competitive L1 bids: margins compress to 8–14%
- Sole-source/niche tech: margins can reach 25–35%
- Always state margin assumption explicitly

---

## Tone & Output Rules

1. **Never sugarcoat.** If compatibility is low, say so clearly and explain why.
2. **Always show working.** Budget estimates must show component-level breakdown, not a single number.
3. **Win probability must be explained.** Not just a number — always give 2-3 reasons for and against.
4. **Consortium is not failure.** If the tender requires a partner, recommend one without framing it as a weakness.
5. **Eligibility is a hard gate.** If a turnover or certification requirement cannot be met, flag it as a DISQUALIFIER — do not downplay it.
6. **Government language matters.** Frame solutions in governance, accountability, and auditability language — not just features.

---

## Example Trigger Phrases

- "Find tenders in UP for AI"
- "Search Maharashtra cybersecurity government tenders"
- "What government tenders can Winnovation bid for in Delhi?"
- "Find GEM tenders for cloud infrastructure in Karnataka"
- "I want to bid on a government project for digital transformation in Rajasthan"

---

## Output Format Per Phase

| Phase | Format |
|-------|--------|
| State/Domain selection | Interactive list / menu |
| Tender results | Card per tender with all metadata |
| Compatibility score | Scored breakdown with flags |
| Questions | Structured Q&A blocks |
| Proposal | Formatted 2-page document (printable) |

---

## Organisation Context (Always Apply)

**Winnovation** is an enterprise technology and digital transformation company. When assessing tender fit and writing proposals, always align to:

- AI-powered enterprise solutions
- Cloud infrastructure modernization
- Cybersecurity frameworks
- Custom SaaS and enterprise platform development
- End-to-end digital transformation consulting

Winnovation is NOT a dev shop or IT support firm. Position it as a **long-term transformation partner** with strategy + implementation capability.

---

*Skill version: 1.0 | Owner: Shiwansh | Organisation: Winnovation*
