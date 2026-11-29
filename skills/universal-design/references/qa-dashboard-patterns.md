# QA & Testing Dashboard UI Patterns

## Core Principles for QA UIs

QA dashboards are **decision-support tools**. Every design choice should answer: "Does this help the engineer find the problem faster?"

- **Scannability over beauty**: Engineers are under pressure. Status must be readable in 2 seconds.
- **Density with hierarchy**: More info per pixel is fine, as long as hierarchy guides the eye
- **Never color-only status**: Always pair color with an icon or label (colorblindness, dark rooms)
- **Monospace for technical content**: Test IDs, file paths, error traces, stack traces → monospace
- **Time always matters**: Timestamps, durations, and run order must always be visible

---

## Pattern Selection Guide

| Brief contains... | Use pattern |
|---|---|
| "test run", "build result", "CI status" | Run Summary |
| "test suite", "spec results", "pass/fail list" | Test Results Table |
| "flaky tests", "failure trends" | Analytics / Trend View |
| "test case", "scenario list" | Test Case Manager |
| "error", "failure", "stack trace" | Failure Detail View |
| "coverage", "metrics", "health" | Coverage Dashboard |
| "pipeline", "stages", "jobs" | Pipeline Status View |

---

## Status Badge System

Always use this system for status across all QA UIs:

```
Passed    → green  + check icon
Failed    → red    + x icon
Skipped   → gray   + skip icon
Pending   → amber  + circle icon
Running   → blue   + spinner (animated, the only moving badge)
Blocked   → orange + ban icon
```

Badge anatomy: `[icon] [Label]` in sentence case, in a pill with 4px by 8px padding, line icons from the project's one set (never Unicode glyphs), tabular-nums for counts.

---

## Run Summary Dashboard

**Layout**: Top stats bar + results breakdown + recent runs list

**Top stats bar** (4 cards):
- Total tests run
- Passed count (green accent)
- Failed count (red accent)  
- Duration (clock icon)

**Results breakdown**:
- One stacked bar (pass/fail/skip ratio), small, to the left
- Suite-level accordion list to the right: suite name, test count, status badge, duration
- Expand to show individual test names

**Recent runs list**:
- Run ID (monospace), branch name, triggered by (avatar + name), timestamp, duration, status badge
- Click row → Failure Detail View

---

## Test Results Table

**Columns** (in order):
1. Status badge (sortable, filterable)
2. Test name (full path on hover/expand)
3. Suite / file path (muted, monospace)
4. Duration (right-aligned, tabular-nums)
5. Last run timestamp
6. Flakiness indicator (if tracked, e.g. "3 flaky runs this week")
7. Actions: View details, Retry, Copy ID

**Toolbar**:
- Status filter chips: All | Failed | Passed | Skipped | Flaky
- Search: by test name or file path
- Sort: by duration (slowest first), by status, by last run
- Export button

**Row states**:
- Failed row: subtle error-tinted row background plus a status icon, scannable at a glance (no side stripe)
- Flaky row: amber-tinted row background plus a flaky icon (no side stripe)
- Running row: animated shimmer effect

---

## Failure Detail View

**Layout**: Two panels: test info (left 40%) + error detail (right 60%)

**Left panel**:
- Test name (large, weight 500 to 600)
- Suite path (monospace, muted)
- Status badge
- Run metadata: date, duration, browser/env, CI run link
- History sparkline: last 10 runs (pass/fail dots)
- Tags / labels

**Right panel** (tabbed):
- **Error** tab: error message (prominent), stack trace (monospace, scrollable, syntax-highlighted)
- **Screenshots** tab: before/after/diff image comparison if visual test
- **Logs** tab: console output, network requests (collapsible)
- **Steps** tab: step-by-step execution log with timestamps

**Actions bar** (top right):
- "Mark as known issue" 
- "Create Jira ticket" 
- "Re-run test"
- "Copy error"

---

## Pipeline Status View

**Layout**: Horizontal stage flow (left to right) for a single run, or vertical list for multiple runs

**Single run view**:
- Stages as connected nodes: Install → Lint → Unit Tests → Integration → E2E → Deploy
- Each node: stage name, status icon, duration
- Active stage: pulsing blue border
- Failed stage: red fill, click to expand error
- Connecting arrows: green when preceding stage passed, red when failed

**Multi-run list**:
- Each row = one pipeline run
- Commit hash (monospace), branch, author avatar, timestamp
- Mini stage dots across the row (colored by status)
- Total duration, final status badge

---

## Coverage Dashboard

**Layout**: Summary header + file tree + coverage heatmap

**Summary header**:
- Overall % (large, prominent, color-coded: green >80%, amber 60-80%, red <60%)
- Delta vs. last run: "+2.3%" or "-0.8%" with directional arrow
- Lines / Branches / Functions / Statements: 4 metric cards

**File tree**:
- Expandable folder structure
- Each file: name, line coverage %, branch coverage %
- Color indicator bar (like a mini progress bar) per file
- Uncovered files highlighted

**Trend chart**:
- Line chart: coverage % over last 30 runs
- Overlay: PR merge events as vertical markers

---

## Analytics / Flakiness View

**Layout**: Chart-heavy, filter-first

**Filters** (top): Time range | Suite | Branch | Author

**Charts**:
- Flakiness rate over time (line chart, % of tests that were flaky per day)
- Top 10 flakiest tests (horizontal bar chart, test name + flaky run count)
- Slowest tests (bar chart, p50 / p95 duration)
- Failure heatmap by hour-of-day × day-of-week (shows when failures cluster)

**Table below charts**:
- Test name | Flaky count | Avg duration | Last flaky run | Assigned owner
