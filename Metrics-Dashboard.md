# Metrics Dashboard

*Verified engagement data and growth trends for VerifiMind™ PEAS*

*Last Updated: July 15, 2026 — Phase 90 "Adoption First" (COO Report 102, period 2026-07-08 → 2026-07-15) | Forensic methodology v2.5 (Success-Gated), Maxis-Hardened + CF-Cluster-Aware*

---

## Primary KPI: Value Confirmation Rate

> **61.7%** — Proportion of sessions where the endpoint sent a follow-up prompt after the first VerifiMind response — direct behavioral proof that the first answer delivered value. Success-Gated v2.5 methodology: scrapers, bots, and owner traffic excluded.

**23.4%** of all sessions are "Robust Value" tier (5+ prompts — deep, multi-turn problem solving).

---

## Headline Metrics (Report 102 — Phase 90)

| Metric | Value | Notes |
|--------|-------|-------|
| **Value Confirmation Rate** | 61.7% | 6,511 of 10,556 sessions with ≥2 tool-call requests |
| **Verified Engagement Window** | 11,000+ hours | All-time cumulative, success-gated, scrapers/owner excluded |
| **Total Unique Endpoints** | 5,400+ | Conservative estimate, confidence-tiered |
| **Weekly Active Endpoints** | 348 | Week of Jul 8–15 |
| **Connection Success Rate** | 77.1% | Valid sessions / total sessions this week |
| **Early Adopter Cohort** | 70 active this week · 166 honest-baseline reach (audited) · 1 fully UUID-registered | Three orthogonal measures — see methodology |

---

## Engagement Intensity Distribution (Report 102)

| Tier | % of Sessions | Description |
|------|--------------:|-------------|
| **Casual** (1 prompt) | 38.3% | Curiosity / bounced |
| **Spark** (2–4 prompts) | 38.3% | Initial verification success |
| **Flow** (5–10 prompts) | 9.0% | Standard problem solving |
| **Deep Dive** (11+ prompts) | 14.4% | Complex / robust engagement |

---

## Recent Weekly Trajectory (Report 102 audit trail)

| Week | Period | Hours | Endpoints | Cumulative Hours |
|------|--------|------:|----------:|-----------------:|
| W24 | Jun 08 – Jun 14 | 733.6 | 645 | 7,446.9 |
| W25 | Jun 15 – Jun 21 | 759.0 | 584 | 8,205.9 |
| W26 | Jun 22 – Jun 28 | 742.8 | 370 | 8,948.6 |
| W27 | Jun 29 – Jul 05 | 1,031.9 | 303 | 9,980.5 |
| W28 | Jul 06 – Jul 12 | 1,317.2 | 343 | 11,297.7 |
| W29 | Jul 13 – Jul 19 *(in progress)* | 399.5 | 111 | 11,697.2 |

*Full weekly history since 2026-W03 lives in the Command Central Hub audit trail and is summarized in each weekly COO report.*

---

## Traffic Classification (All-Time, Report 102)

| Channel | Hours | Share | Description |
|---------|------:|------:|-------------|
| **MCP Client** | 5,861.1 | 50.1% | Claude Desktop, Claude Code, Cursor IDE, AI agents |
| **Human Browser** | 5,122.8 | 43.8% | Direct web visitors |
| **API Integration** | 713.3 | 6.1% | Programmatic API consumers |
| Scraper *(excluded)* | 74.5 | — | Automated crawlers, not counted |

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
- **Active-week cohort (70):** high-usage endpoints active in the current reporting week — moves weekly
- **Honest-baseline reach (166):** deepest forensic dedup (proxy-prefix collapse + CDN-cluster collapse + ≥50-success gate) — the credibility floor for external reporting
- **Registered (1):** consent-first UUID registration via [/register](https://verifimind.ysenseai.org/register) (Z-Protocol v1.1, Firestore-verified)

### Audit lineage
- **Phase 47 (Mar 15, 2026):** forensic deduplication audit — duplicate sessions and bot traffic removed retroactively; engagement hours corrected downward (4,000+ → 2,100+), VCR corrected (84.5% → 63.7%). Announcement: [Discussion #97](https://github.com/creator35lwb-web/VerifiMind-PEAS/discussions/97)
- **Phase 90 / Hub Cleanup (May–Jul 2026):** canonical-pipeline guard, ingestion registry with duplicate protection, Maxis-Hardened identity (proxy-prefix-aware), CDN-cluster-aware tagging, success-gated v2.5 classification
- We publish honest, audited numbers — self-correction is documented in place, not hidden

---

## Announcements

- **[Discussion #98 v1.1](https://github.com/creator35lwb-web/VerifiMind-PEAS/discussions/98)** — Frontier Research Validation (Multi-Agent Validated) (March 18, 2026)
- **[Discussion #97](https://github.com/creator35lwb-web/VerifiMind-PEAS/discussions/97)** — Phase 47 Ground Truth (March 17, 2026)
- **[Discussion #62](https://github.com/creator35lwb-web/VerifiMind-PEAS/discussions/62)** — v0.5.0 Foundation (March 1, 2026)
- **[Discussion #58](https://github.com/creator35lwb-web/VerifiMind-PEAS/discussions/58)** — v0.4.5 BYOK Live + W09 Metrics (March 1, 2026)

---

*[← Back to Home](Home)*
