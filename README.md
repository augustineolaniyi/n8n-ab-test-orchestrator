# n8n A/B Test Orchestrator

## Production Workflow — End-to-End A/B Test Automation

Production n8n workflow that automates the full A/B testing cycle: audience segmentation, variant distribution, statistical significance calculation and automated winner rollout — replacing manual test management entirely.

---

## The Problem

A/B testing in paid media is conceptually simple but operationally heavy:

- Manually splitting audiences across variants introduces human error
- Tracking which user saw which variant requires consistent UTM hygiene
- Calculating statistical significance requires the right sample size and the right formula
- Rolling out the winner requires manually pausing the loser and duplicating the winning ad
- None of this is hard, but doing it consistently across 5+ concurrent tests is where fatigue and mistakes creep in

This workflow handles the full cycle automatically.

---

## What It Does

| Stage | Function |
|---|---|
| Trigger | Fires when a new A/B test is registered via webhook or Google Sheets row |
| Audience split | Divides the target audience into variant cohorts using deterministic hashing (consistent per user) |
| Variant deploy | Creates variant ad sets in Google Ads / Meta via API with variant-specific tracking parameters |
| Data collection | Polls platform APIs on schedule; pulls impressions, clicks and conversions per variant |
| Significance calc | Runs chi-squared or z-test calculation; flags when a winner reaches statistical significance |
| Rollout | Auto-pauses the losing variant; scales the winning variant's budget; logs the result |

---

## Workflow Graph

```
[Webhook / Sheets Trigger]
           │
           ▼
    [Validate Test Config]
    - Check sample size estimate
    - Validate variant count (max 4)
    - Confirm tracking parameters
           │
           ▼
    [Audience Split]
    - Deterministic hash of user_id → variant assignment
    - Stores variant mapping in Redis / PostgreSQL
           │
           ▼
    [Deploy Variants]
    - Create ad sets per variant via Google Ads / Meta API
    - Append variant_id to UTM parameters
           │
           ▼
    [Scheduled Poll — every 6 hours]
           │
    ┌──────┴──────┐
    ▼              ▼
[Pull Google    [Pull Meta
 Ads Metrics]   Ads Metrics]
    │              │
    └──────┬──────┘
           │
           ▼
    [Calculate Significance]
    - Chi-squared test on conversion rate per variant
    - Minimum sample size check before calling significance
           │
     ┌─────┴─────┐
     ▼           ▼
  Significant   Not yet
     │           │
     ▼           ▼
[Rollout       [Wait for
 Winner]        next poll]
     │
     ▼
[Pause losing variant]
[Scale winner budget +20%]
[Log result to Sheets / DB]
[Notify team via Slack]
```

---

## Tech Stack

- **Orchestration:** n8n (self-hosted or cloud)
- **Data store:** Redis (variant mapping, fast lookup) or PostgreSQL
- **APIs:** Google Ads API, Meta Marketing API
- **Statistics:** Built-in n8n Code node (JavaScript) or Python via HTTP request node
- **Tracking:** UTM parameter injection with variant_id (e.g., `utm_content=variant_a`)
- **Notifications:** Slack webhook, email
- **Logging:** Google Sheets or PostgreSQL for test history

---

## Key Design Decisions

**Why deterministic hash for audience split?** Random assignment means a user sees a different variant every time they return. Deterministic hashing (`hash(user_id + test_id) % variant_count`) assigns the same user to the same variant consistently — no cookie dependency, no cross-device mismatch.

**Why schedule-based polling instead of webhook?** Platform conversion APIs don't push real-time events reliably. Scheduled polling (every 4–6 hours) balances freshness with API quota constraints. The workflow is idempotent — re-polling the same window doesn't double-count.

**Why chi-squared, not t-test?** A/B test outcomes are categorical (converted / not converted), not continuous. Chi-squared test for independence is the correct significance test for conversion rate comparison. T-test requires normally distributed continuous data — which conversion rates aren't.

**Why max 4 variants?** Sample size requirements grow exponentially. Testing 4 variants requires 4x the traffic to reach significance compared to a 2-variant test. The workflow enforces this constraint to prevent underpowered tests.

---

## Sample Test Config (JSON)

```json
{
  "test_id": "motor-search-headline-ab-2025-10",
  "campaign_id": "123-456-7890",
  "platform": "google_ads",
  "hypothesis": "Headline with 'Instant Cover' outperforms 'Get a Quote'",
  "variants": [
    { "id": "control", "headline": "Get a Free Motor Insurance Quote", "budget_share": 0.5 },
    { "id": "variant_a", "headline": "Instant Cover — Get Your Motor Quote", "budget_share": 0.5 }
  ],
  "guardrails": {
    "min_sample_size": 200,
    "significance_threshold": 0.95,
    "max_test_duration_days": 14
  }
}
```

---

## Repo Structure

```
workflows/n8n-ab-test-orchestrator/
├── workflow/
│   └── ab-test-orchestrator.json   # Exportable n8n workflow file
├── nodes/
│   ├── validate_test_config.code.js
│   ├── audience_split.code.js
│   ├── deploy_variants.http
│   ├── calculate_significance.code.js
│   └── rollout_winner.http
├── config/
│   └── test-registry.yaml          # Active tests and their configs
├── stats/
│   └── significance_calculator.js  # Chi-squared test implementation
├── README.md
└── IMPORT.md                       # How to import into n8n
```

---

## Status

**Production — running in n8n at Webcoupers Consulting.** Used for automated A/B testing across Motor & Travel Insurance paid media campaigns.

*Interested in the workflow JSON or importing it into your n8n instance? Reach out.*

---

## Related

- [Scrutia — Creative Compliance Engine →](./../scrutia-compliance-engine)
- [Hermes LLM Server →](./../hermes-llm-server)
