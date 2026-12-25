# DATA CARD — Scheduler / Daily Trigger (Day 10)
**Sponsored by CREIGNIFICENT LLC** · Autonomous AI Commerce (CREIGNIFICENT AI OS)

## Inputs
- **Day 9 Analytics / KPI (`analytics-kpi-output.json`):** reads `periodLabel`, `forScheduler` (`healthScore`, `status`, `criticalAlerts`, `warningAlerts`, `netRevenue`, `refundRatePct`, `slaCompliancePct`, `pendingApprovals`, `recommendedActions[]`), `alerts[]`, `health`, and `kpis`. Also accepts a bare `forScheduler` JSON object.
- **Manual Schedule & Guardrail Controls:** Run Label, Cadence (`daily` / `weekdays` / `weekly`), Trigger Time (`HH:MM`), Timezone, Trigger Mode (`approval-gated` / `dry-run` / `scheduled-brief`), and KPI overrides.
- **Custom Jobs:** Operator-added pipeline jobs (capped at `CONFIG.maxJobs = 60`). Max 500 KB per JSON paste/upload.

## Outputs
- **`scheduler-output.json`:** `{ module, generatedAt, sponsor, draftStatus, periodLabel, sourceLoaded, gateDecision, schedule, kpiSnapshot, actionQueue[], pipeline[], forPhase2 }`.
  - `forPhase2`: `{ gateStatus, scalingAllowed, healthScore, refundRatePct, netRevenue, pendingApprovals, recommendedFocus }` for Day 11 Offer & Bundle Agent.
- **`scheduler-plan.csv`:** Combined action queue and active pipeline table, formula-neutralized against `=`, `+`, `-`, `@`, tab, and CR.
- **`scheduler-runbook.md`:** Copy-ready / downloadable Markdown daily operator brief.

## Privacy & Retention
- No personal data leaves the browser. No telemetry, cookies, or third-party requests.
- Dry-run history persists only in `localStorage` (`aic-scheduler-agent-v1`, max 20 entries) and can be cleared in one click.
