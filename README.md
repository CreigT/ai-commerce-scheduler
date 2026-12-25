# Scheduler / Daily Trigger — Day 10

**Autonomous AI Commerce · Scheduler & Daily Trigger module (Phase 1 Core Complete).** Simple, static, zero-build-step, zero-secret, 100% client-side. **DRAFT / DRY-RUN PLANNER — human approval required; never auto-executes.**

Ingest Day 9 `analytics-kpi-output.json` (or bare `forScheduler` JSON) via paste, file upload (500 KB cap), or 1-click **Load Sample**, or configure metrics manually. The scheduler evaluates deterministic **Phase 1 Guardrails** (`PROCEED` / `REVIEW_REQUIRED` / `HOLD_SCALING`), flags quiet-hours conflicts, builds cron expressions and the next 5 trigger windows, organizes a prioritized **P0–P3 Daily Action Queue**, manages the **Phase 1 Daily Pipeline (Days 2–10 + custom jobs)**, logs up to 20 dry-run snapshots in `localStorage`, and exports `scheduler-output.json` (with `forPhase2` handoff for Day 11), formula-neutralized CSV, and a Markdown daily runbook.

**Sponsored by CREIGNIFICENT LLC** · Part of CREIGNIFICENT AI OS

- Live preview (any static host): https://raw.githack.com/CreigT/ai-commerce-scheduler/main/index.html
- Repo: https://github.com/CreigT/ai-commerce-scheduler

## How to use (60 seconds)
1. Open `index.html` (double-click locally, or deploy to Vercel / Netlify / GitHub Pages).
2. Review the preloaded **Sample Day 9 KPI Output**, or paste/upload your own `analytics-kpi-output.json`.
3. Adjust cadence (`daily` / `weekdays` / `weekly`), trigger time, timezone, or guardrail inputs and click **Evaluate Gate & Schedule**.
4. Work through the **Prioritized Daily Action Queue**, toggle Phase 1 pipeline jobs, or add custom jobs.
5. Click **Log Dry-Run Snapshot** to save locally, and export `scheduler-output.json` (for Day 11), CSV, or Markdown runbook.

## Customize in one place
Every threshold, quiet-hours window, storage cap, and default pipeline job lives in a single `CONFIG` object at the top of the `<script>` in `index.html`.

## SECURE
- **Zero network / zero secrets:** Runs 100% client-side with `connect-src 'none'` in `vercel.json`. No API keys, no webhooks, no telemetry, and no external scripts or fonts.
- **XSS-safe DOM rendering:** All dynamic UI nodes are constructed with `document.createElement` and `textContent` (zero `innerHTML`, `outerHTML`, `eval`, or `new Function`).
- **Input & export hygiene:** 500 KB cap on pasted/uploaded JSON, bounded numeric clamping, integer-cent revenue formatting, and CSV formula neutralization (`=`, `+`, `-`, `@`, tab, CR prefixed with `'`).
- **Human-in-the-loop by design:** Produces dry-run schedules and runbooks only; never triggers live actions or payouts.

## VERIFY
- Static audit: clean JS parse, zero forbidden sinks (`innerHTML`, `eval`, `fetch`, `XMLHttpRequest`, `WebSocket`), OG/Twitter meta tags, Data Card section, and sponsor footer present.
- Headless Chrome / Playwright verification: zero console/page errors, XSS payload inert in inputs, deterministic gate switching (`HOLD_SCALING` on sample → `PROCEED` on healthy reset), cron generation verified, 375px mobile viewport zero horizontal overflow, and `og-card.png` (1200×630) verified.

## DOCUMENT
- [Operational Card](docs/OPERATIONAL_CARD.md) — Purpose, trust boundaries, enforcement, non-goals, verification, next step.
- [Data Card](docs/DATA_CARD.md) — Input/output contracts (`forScheduler` → `forPhase2`), privacy, and retention.
- Sample files: `sample-analytics-kpi-output.json` (input from Day 9) and `sample-scheduler-output.json` (output for Day 11).

## Autonomous AI Commerce Platform (CREIGNIFICENT AI OS)
| Day | Module | Repo |
|---|---|---|
| 1 | Storefront + Paywall | https://github.com/CreigT/ai-commerce-daily-storefront |
| 2 | Product Research Agent | https://github.com/CreigT/ai-commerce-product-research-agent |
| 3 | Product Creation / Content Agent | https://github.com/CreigT/ai-commerce-product-content-agent |
| 4 | Pricing Agent | https://github.com/CreigT/ai-commerce-pricing-agent |
| 5 | Inventory / Procurement Agent | https://github.com/CreigT/ai-commerce-inventory-agent |
| 6 | Sales / Order Agent | https://github.com/CreigT/ai-commerce-sales-order-agent |
| 7 | Customer Support Agent | https://github.com/CreigT/ai-commerce-support-agent |
| 8 | Refund / Reputation Agent | https://github.com/CreigT/ai-commerce-refund-reputation-agent |
| 9 | Analytics / KPI Agent | https://github.com/CreigT/ai-commerce-kpi-agent |
| 10 | **Scheduler / Daily Trigger** | https://github.com/CreigT/ai-commerce-scheduler |

## License
MIT License — Copyright (c) CREIGNIFICENT LLC. See [LICENSE](LICENSE).

**Sponsored by CREIGNIFICENT LLC**
