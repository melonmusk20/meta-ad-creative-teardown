<div align="center">

# Meta Ad Creative Teardown

**An n8n + Apify + Gemini workflow that scrapes a brand's live Meta ads, watches every creative, breaks it into hook, body and CTA, and picks the best ad using market evidence instead of AI opinion.**

[![n8n](https://img.shields.io/badge/Workflow-n8n-EA4B71?logo=n8n&logoColor=white)](https://n8n.io)
[![Apify](https://img.shields.io/badge/Scraping-Apify-00A98F?logo=apify&logoColor=white)](https://apify.com)
[![Gemini](https://img.shields.io/badge/LLM-Gemini%202.5%20Flash-4285F4?logo=googlegemini&logoColor=white)](https://ai.google.dev)
![Cost](https://img.shields.io/badge/Runs%20on-free%20tiers-success)

[**▶ Watch the demo**](https://www.loom.com/share/a69e296bb6d74f41a20f3c9161bdd95e)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Why Evidence, Not Vibes](#why-evidence-not-vibes)
- [How It Works](#how-it-works)
- [Screenshots](#screenshots)
- [Ranking Model](#ranking-model)
- [What Gemini Extracts](#what-gemini-extracts)
- [Output](#output)
- [Results](#results)
- [Cost and Safety Controls](#cost-and-safety-controls)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Limitations](#limitations)

---

## Overview

Brands run many ad variations at once, across languages and audiences. Reviewing them by hand is slow, and it is hard to tell which creative is actually working.

This workflow automates the whole teardown for one brand. It was built and tested on **MySivi**, an AI English-speaking tutor app for Indian learners, but any brand can be analysed by changing the Config node.

It:

1. Scrapes the brand's **active ads** from the Meta Ad Library, sorted by total impressions.
2. Cleans the data, drops other advertisers that only mention the brand, and **merges duplicates** of the same creative.
3. **Downloads the actual video or image** and sends it to Gemini, so the hook is judged on the first seconds of the video, not just the caption.
4. Extracts the **hook, body and CTA** of every ad as schema-enforced JSON.
5. **Ranks the ads** using market evidence first and creative judgement second.
6. Has Gemini write a **founder-style readout**: why the winner wins, its weaknesses, patterns in strong and weak ads, and next creative tests.
7. Produces an **HTML report** (print to PDF) plus structured JSON.

## Why Evidence, Not Vibes

Meta does not publish spend or impressions for commercial ads in India, so asking an LLM "which ad is best" only returns an opinion. Instead, the ranking relies on what an advertiser's own behaviour reveals:

- **Impression rank.** The Ad Library URL is sorted by total impressions, so scrape order follows Meta's own ordering.
- **Longevity.** Losing ads are usually switched off within days. Ads still running after weeks are likely paying back.
- **Scale.** A creative duplicated into many ad versions is one the team is putting budget behind.

Gemini's creative score is used only as a **15% tie-breaker**.

## How It Works

```mermaid
flowchart LR
    A[Config<br/>brand, URL, keys, run mode] --> B[Run Settings<br/>limits and hard caps]
    B --> C[Apify<br/>scrape active ads]
    C --> D[Normalize & Dedupe<br/>filter pages, merge duplicates]
    D --> E{Loop over ads}
    E --> F[Download creative<br/>video or image]
    F --> G[Gemini 2.5 Flash<br/>hook, body, CTA as JSON]
    G --> H[Free-tier pause]
    H --> E
    E -->|done| I[Score & Rank<br/>evidence-weighted]
    I --> J[Gemini<br/>strategist readout]
    J --> K[HTML report + JSON]
```

| Step | Node | What it does |
|---|---|---|
| 0 | Config / Run Settings | Brand, Ad Library URL, API keys, run mode and hard limits |
| 1 | Scrape Ad Library (Apify) | Pulls active ads in Meta's impression order |
| 2 | Normalize & Dedupe | Handles different actor output formats, filters out other pages, merges duplicate creatives so each is analysed once |
| 3 | Download Creative → Gemini: Analyse Ad | Sends the real video or image plus ad copy to Gemini and gets structured output |
| 4 | Score & Rank | Combines evidence signals with the creative score |
| 5 | Gemini: Strategist Readout | Writes the founder readout from the ranked data |
| 6 | Build Report | Generates a print-ready HTML report |

## Screenshots

**The n8n workflow**

![n8n workflow canvas](screenshots/workflow-canvas.png)

**A successful run** (demo mode: 8 ads scraped, deduplicated to 3 unique creatives, each analysed by Gemini, then ranked and reported)

![Successful workflow run](screenshots/workflow-run.png)

## Ranking Model

| Signal | Weight | Source |
|---|---|---|
| Impression rank | 30% | Position in Meta's impression-sorted Ad Library |
| Longevity | 30% | Days the ad has been running (log-scaled) |
| Scale | 20% | Number of duplicated ad versions (log-scaled) |
| Creative score | 15% | Gemini's scores for hook, body, CTA and coherence |
| Platform reach | 5% | Number of placements the ad runs on |

Each signal is normalised across the ads in the run and combined into a score out of 100. Ads are flagged when:

- they have been live for **under 7 days** (too early to call a winner),
- Gemini **could not view the creative** and analysed copy only, or
- the analysis **failed**.

## What Gemini Extracts

For every ad, Gemini returns JSON validated against a fixed schema:

| Field | Details |
|---|---|
| **Hook** | Original text and English translation, the visual, the caption's first line, hook type (for example pain point, fear of judgement, curiosity gap), strength 1-10 and why |
| **Body** | Summary, pain point, proof elements, benefits, strength 1-10 and why |
| **CTA** | In-creative call to action, button, offer, urgency, strength 1-10 and why |
| **Context** | Language, creative style (UGC, skit, app demo, testimonial and more), target persona, hook-body-CTA coherence, one-line takeaway |

The prompt asks Gemini to quote words exactly in the original language, give English translations, never invent missing elements, and score against fixed anchors (3 = generic, 6 = clear and relevant, 9 = impossible to scroll past for this audience).

## Output

- **HTML report** (print → Save as PDF) with:
  - the best ad and why it wins,
  - how "best" is decided,
  - a leaderboard with signal bars for every ad,
  - patterns in top and weak ads,
  - next creative tests (hypothesis and test),
  - a full hook, body and CTA breakdown for every ad.
- **JSON** with the ranked ads, the best ad and the strategist readout, for further use.

## Results

In a test run on MySivi's live ads:

- Analysed **10 video ads** across **Hindi, Kannada, Bengali and Marathi**.
- Found **one script reused in 5 of the 10 ads**, adapted across languages.

The full walkthrough is in the [demo video](https://www.loom.com/share/a69e296bb6d74f41a20f3c9161bdd95e).

## Cost and Safety Controls

Built to run on free tiers without surprises:

| Run mode | Ads scraped | Ads analysed | Gemini calls |
|---|---|---|---|
| `test` | 5 | 2 | 3 |
| `demo` | 8 | 3 | 4 |
| `final` | 20 | 10 | 11 |

- **Hard caps** so a typo can never burn credits: at most 30 ads scraped, 12 analysed, and $0.02 of Apify usage per run.
- A **pause between Gemini calls** (6 to 30 seconds) keeps the workflow under the free-tier per-minute limit.
- **Retries** on Gemini calls, and failures are flagged instead of stopping the whole run.
- The workflow **refuses to run** until real API keys replace the placeholders.

## Getting Started

### Prerequisites

- An [n8n](https://n8n.io) instance (cloud or self-hosted)
- An [Apify](https://apify.com) account and API token
- A [Google AI Studio](https://aistudio.google.com) API key for Gemini

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/melonmusk20/meta-ad-creative-teardown.git
   ```
2. In n8n, open **Workflows → Import from File** and select `workflow/meta-ad-teardown.json`.
3. Open the **Config** node and set:
   - `apifyToken` and `geminiApiKey` (replace the `PASTE_...` placeholders)
   - `brandName`, `brandContext`, `adLibraryUrl` and `pageNameContains` for the brand you want to analyse
   - `runMode`: start with `test`
4. Click **Run Analysis**.
5. Download the HTML report from the last node and open it in a browser. Use **Print → Save as PDF** for a PDF.

> **Security note:** never commit real API keys. The workflow file in this repository uses placeholders only.

## Repository Structure

```
meta-ad-creative-teardown/
├── README.md
├── workflow/
│   └── meta-ad-teardown.json   # n8n workflow (API keys removed)
└── screenshots/
    ├── workflow-canvas.png     # The n8n workflow
    └── workflow-run.png        # A successful run
```

## Limitations

- Impression rank, longevity and scale are **proxies**, not actual spend.
- Ads under 7 days old are flagged because it is too early to judge them.
- Creative media links on the Ad Library expire after a few days, so reports should be generated close to the analysis.
- Creatives larger than about 15 MB are analysed from ad copy only.
