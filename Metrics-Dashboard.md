# Metrics Dashboard

*Verified engagement data and growth trends for VerifiMind™ PEAS*

*Last Updated: June 10, 2026 — Phase 90 "Adoption First" (COO Report 096, period 2026-06-03 → 2026-06-10) | Forensic methodology v2.5 (Success-Gated)*

---

## Primary KPI: Value Confirmation Rate

> **61.5%** — Proportion of sessions where the endpoint sent a follow-up prompt after the first VerifiMind response — direct behavioral proof that the first answer delivered value. Success-Gated v2.5 methodology: scrapers, bots, and owner traffic excluded.

**24.3%** of all sessions are "Robust Value" tier (5+ prompts — deep, multi-turn problem solving).

---

## Headline Metrics (Report 096 — Phase 90)

| Metric | Value | Notes |
|--------|-------|-------|
| **Value Confirmation Rate** | 61.5% | 4,598 of 7,471 sessions with ≥2 tool-call requests |
| **Verified Engagement Window** | 6,000+ hours | All-time, success-gated, scrapers/owner excluded |
| **Total Unique Endpoints** | 4,400+ | Conservative estimate, confidence-tiered |
| **Weekly Active Endpoints** | 669 | Week of Jun 3–10 |
| **Retention Rate** | 25.4% | Multi-day endpoints / all endpoints |
| **Early Adopter Cohort** | 49 active this week · 134 honest-baseline reach (audited) · 1 fully UUID-registered | Three orthogonal measures — see methodology |

---

## Engagement Intensity Distribution (Report 096)

| Tier | % of Sessions | Description |
|------|--------------:|-------------|
| **Casual** (1 prompt) | 38.5% | Curiosity / bounced |
| **Spark** (2–4 prompts) | 37.3% | Initial verification success |
| **Flow** (5–10 prompts) | 9.4% | Standard problem solving |
| **Deep Dive** (11+ prompts) | 14.9% | Complex / robust engagement |

---

## Recent Weekly Trajectory (Report 096 audit trail)

| Week | Period | Hours | Endpoints | Cumulative Hours |
|------|--------|------:|----------:|-----------------:|
| W18 | Apr 27 – May 03 | 176.1 | 340 | 3,090.2 |
| W19 | May 04 – May 10 | 299.2 | 259 | 3,389.3 |
| W20 | May 11 – May 17 | 594.9 | 324 | 3,984.2 |
| W21 | May 18 – May 24 | 787.3 | 318 | 4,771.6 |
| W22 | May 25 – May 31 | 966.7 | 680 | 5,738.3 |
| W23 | Jun 01 – Jun 07 | 1,005.5 | 717 | 6,743.9 |
| W24 | Jun 08 – Jun 14 *(in progress)* | 118.8 | 202 | 6,862.7 |

*Full weekly history since 2026-W03 lives in the Command Central Hub audit trail and is summarized in each weekly COO report.*

---

## Traffic Classification (All-Time, Report 096)

| Channel | Hours | Share | Description |
|---------|------:|------:|-------------|
| **MCP Client** | 4,299.8 | 62.7% | Claude Desktop, Claude Code, Cursor IDE, AI agents |
| **Human Browser** | 2,456.7 | 35.8% | Direct web visitors |
| **API Integration** | 106.2 | 1.5% | Programmatic API consumers |
| Scraper *(excluded)* | 13.7 | — | Automated crawlers, not counted |

---

## Methodology Notes

### Verified Engagement Window (Success-Gated v2.5)
- Time between an endpoint's **first** and **last** tool call per session — an indirect proxy for engagement depth, not a direct measure of value received
- Sessions with **0 successful handshakes are excluded** (success-gating)
- Owner IP, scrapers, and bot traffic excluded
- Source: GCP Cloud Run production logs, COO-AY canonical pipeline (`generate_weekly_report.py`)

### Value Confirmation Rate
- Formula: `(sessions with ≥2 tool-call requests) / (total valid sessions) × 100`
- A second prompt is behavioral proof the first response delivered value
- Primary quality KPI since W09

### Early Adopter Cohort — three orthogonal measures (Taxonomy v1.2)
- **Active-week cohort (49):** high-usage endpoints active in the current reporting week — moves weekly
- **Honest-baseline reach (134):** deepest forensic dedup (proxy-prefix collapse + CDN-cluster collapse + ≥50-success gate) — the credibility floor for external reporting
- **Registered (1):** consent-first UUID registration via [/register](https://verifimind.ysenseai.org/register) (Z-Protocol v1.1, Firestore-verified)

### Audit lineage
- **Phase 47 (Mar 15, 2026):** forensic deduplication audit — duplicate sessions and bot traffic removed retroactively; engagement hours corrected downward (4,000+ → 2,100+), VCR corrected (84.5% → 63.7%). Announcement: [Discussion #97](https://github.com/creator35lwb-web/VerifiMind-PEAS/discussions/97)
- **Phase 90 / Hub Cleanup (May 2026):** canonical-pipeline guard, ingestion registry with duplicate protection, Maxis-Hardened identity (proxy-prefix-aware), CDN-cluster-aware tagging, success-gated v2.5 classification
- We publish honest, audited numbers — self-correction is documented in place, not hidden

---

## Announcements

- **[Discussion #98 v1.1](https://github.com/creator35lwb-web/VerifiMind-PEAS/discussions/98)** — Frontier Research Validation (Multi-Agent Validated) (March 18, 2026)
- **[Discussion #97](https://github.com/creator35lwb-web/VerifiMind-PEAS/discussions/97)** — Phase 47 Ground Truth (March 17, 2026)
- **[Discussion #62](https://github.com/creator35lwb-web/VerifiMind-PEAS/discussions/62)** — v0.5.0 Foundation (March 1, 2026)
- **[Discussion #58](https://github.com/creator35lwb-web/VerifiMind-PEAS/discussions/58)** — v0.4.5 BYOK Live + W09 Metrics (March 1, 2026)

---

*[← Back to Home](Home)*
