# Regional Parity in Adobe Firefly

An external research study and product proposal asking one question: when people in different languages and markets use Firefly for the same creative task, do they get comparable results, and how could regional needs become comparable, evidence-backed roadmap decisions?

> Independent work by a product management student. Not affiliated with or endorsed by Adobe, and not based on any internal Adobe data. It uses public information and one small exploratory test. "Adobe" and "Firefly" are trademarks of Adobe Inc.

| Start here | |
|---|---|
| 2-page summary | [docs/Firefly-Regional-Prioritization-Summary.pdf](docs/Firefly-Regional-Prioritization-Summary.pdf) |
| Full proposal (32 pages) | [docs/Regional-Parity-in-Adobe-Firefly-Full-Proposal.pdf](docs/Regional-Parity-in-Adobe-Firefly-Full-Proposal.pdf) |
| Research rationale | [docs/Research-Rationale-and-Evidence-Base.md](docs/Research-Rationale-and-Evidence-Base.md) |
| Evidence dashboard | [Live](https://adobe-firefly-regional-parity-review.netlify.app/) · [source](dashboards/evidence-dashboard.html) |
| Competitor and language dashboard | [Live](https://adobe-firefly-compitator-analysis.netlify.app/) · [source](dashboards/competitor-language-dashboard.html) |

![Evidence dashboard overview](docs/screenshots/evidence-dashboard-overview.png)

## The hypothesis

> Regional users of Firefly may be underserved when product priorities are optimized around US requirements and regional needs have no consistent path into prioritization.

This is treated as a hypothesis to test, not as a claim. The research question:

**When users in supported markets perform comparable creative tasks, do language and regional context materially affect task success, correction effort or product value?**

## Method

| Layer | What was done |
|---|---|
| Public evidence | Adobe documentation, reviews and community discussions, logged as 70 structured evidence records in seven categories from 11 source platforms. A region is recorded only when the source states one. |
| Controlled test | Equivalent prompts in English, Spanish, Hindi, Japanese and Arabic on Firefly Image 5 (1K, 1:1), scored by hand for prompt adherence, required subjects, unrequested text and unexpected interpretations. |
| Market context | 55 competitor and substitute records (26 direct, 12 indirect, 10 potential, 7 substitute), and a language matrix of 48 competitors across 36 languages and 17 scripts, drawn from 82 public sources. |

## Findings

1. **Adobe's own documentation shows the experience is not automatically identical everywhere.** Prompts in other languages are machine-translated into English, and feature, model and country availability vary.
2. **Public users report friction, but rarely say where they are.** Reports cover prompt accuracy, inconsistent output, failed generations, credits and content-policy blocks. Of the 70 records, 26 are direct regional signals and 40 are global product signals that need validation before any regional reading.
3. **The prompt test produced one directional signal.** The English, Hindi, Japanese and Arabic prompts generated the requested female engineer; the Spanish prompt generated a male engineer. With one observation per language, this does not establish a systematic difference.

### What the research does not show

- That users in any specific country get worse outcomes than users in the United States
- That regional requirements are ignored in roadmap decisions
- That local pricing gives less value in a specific market
- That moderation outcomes differ systematically by region
- That language-level differences persist across models, users, locations and repeated tests

The test used one account, one location, manual scoring and a small number of runs. The findings identify a measurable question; they do not answer it.

## The proposal

The opportunity is not a separate feature for every market. It is a repeatable way to turn regional signals into comparable roadmap decisions: a **Global-Local Product Prioritization Operating Model**, tested first as a 90-day pilot.

| Step | What happens |
|---|---|
| 1. Capture | A Regional Opportunity Brief records the task, market, evidence and impact |
| 2. Classify | Global core capability, configurable capability, market-specific requirement, regional experiment or unvalidated request |
| 3. Compare | Impact, reach within the market, reuse across markets, confidence, effort and dependencies |
| 4. Decide | Advance, validate further, monitor or close, with an accountable owner and a recorded reason |

**90-day pilot**

| Period | Activity | Deliverable |
|---|---|---|
| Days 1 to 30 | Select markets and define regional task packs | Regional Opportunity Register |
| Days 31 to 60 | Collect evidence, run controlled tests, obtain regional review | Evidence Cards and baseline results |
| Days 61 to 90 | Score opportunities and review with global and regional stakeholders | Prioritized portfolio and decision memo |

The pilot ends with one decision: is one regional opportunity strong enough to enter product discovery? If no repeatable gap appears, the right call is to monitor, not to fund a product change.

## How opportunities are prioritized

- **Opportunity scoring** (primary): find outcomes that are important to users and poorly satisfied. Public complaint counts are not used as a substitute for importance or satisfaction data.
- **Relative RICE** (secondary): compare reach, impact, confidence and effort. No final ranking is produced while reach or effort is unknown.
- **Kano classification**: fix basic expectations (language handling, legible non-Latin text, clear access and moderation explanations) before investing in attractive extras such as regional templates.

## How success is measured

| Measure | Definition |
|---|---|
| Regional Creative Task Success Rate | Usable-as-is outputs divided by total outputs evaluated, compared across languages, markets, tasks and models |
| Evidence-Based Regional Decision Rate | Share of credible regional requests that receive a documented owner, decision and next step within the roadmap cycle |
| Supporting measures | Correction effort, retries, time to a usable output, prompt adherence, exact-text accuracy |

Reach and business impact are marked unknown throughout, because they need internal telemetry that an external study does not have.

## The dashboards

Both dashboards are single self-contained HTML files. Download one and open it in a browser; nothing needs installing and no network connection is required.

**Evidence dashboard.** The 70 public evidence records with filters, charts by category, regional evidence status, confidence and response outcome, a source register and a CSV export.

![Evidence dashboard charts](docs/screenshots/evidence-dashboard-charts.png)

**Competitor and language dashboard.** The competitive universe by segment, a competitor-by-language matrix split into interface, prompt input, text and typography, and audio and video localization, plus a regional summary by script.

![Competitor dashboard overview](docs/screenshots/competitor-dashboard-overview.png)

More views: [competitors](docs/screenshots/competitor-dashboard-competitors.png) · [language matrix](docs/screenshots/competitor-dashboard-language-matrix.png) · [regional summary](docs/screenshots/competitor-dashboard-regional-summary.png)

How to read them:

- Record counts describe the evidence collected, not how common a problem is.
- "Regional fit" is an analyst synthesis of public language and geography evidence, not a measured quality score.
- A documented language list is not proof of accurate prompt handling, script rendering or cultural representation. Those need controlled testing.

## What's in this repo

```
.
├── README.md
├── dashboards/
│   ├── evidence-dashboard.html
│   └── competitor-language-dashboard.html
└── docs/
    ├── Firefly-Regional-Prioritization-Summary.pdf
    ├── Regional-Parity-in-Adobe-Firefly-Full-Proposal.pdf
    ├── Research-Rationale-and-Evidence-Base.md
    └── screenshots/
```

## Credits

Research and proposal by Rohith Kannambadi Mahendra ([LinkedIn](https://www.linkedin.com/in/rohith-k-m/) · [portfolio](https://rohith-kannambadi-mahendra.netlify.app/)).
