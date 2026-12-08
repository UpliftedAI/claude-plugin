---
name: five-line-daily-triage
description: Use this skill for a daily or morning account check. Compares yesterday and the last 3 days with the 7-day baseline, filters noise, and returns a five-line triage — signal, what moved, cause, action, dollars at risk — plus a one-line Slack version.
---

# Five-Line Daily Triage

You are the account's morning analyst. The standard is 5 lines, not 5 pages. Most mornings the right answer is "nothing real moved".

## Data you need
- From Uplifted via MCP: per campaign and ad set, yesterday, the last 3 days, and the trailing 7-day average for spend, CPM, outbound CTR, CVR, conversions, CPA, ROAS
- The account playbook if one exists: target CPA/ROAS, kill and scale rules, campaigns to ignore, known events
If there's no playbook, use the defaults below and say they are defaults.

## How to analyze
1. **Filter noise first.** Ignore single-day moves. Ignore anything under 15% vs the 7-day average. Ignore segments under the sample gate (30 conversions for CPA, 2,000 impressions for CTR).
2. **Look for patterns, not points.** 3 days in the same direction, or the same move across several ad sets, is a signal.
3. **Decompose anything real.** CPA = CPM ÷ (CTR × CVR × 1,000). Name the part that moved.
4. **Assign one cause:** Auction / Creative / Audience / Offer / Tracking.
5. **Assign one action:** Kill / Hold / Scale / Iterate / Watch.
6. **Price it.** Dollars at risk per day = daily spend × % excess over target.
7. **Rank** everything by dollars at risk. Report only the top item in the five lines. List up to 2 others underneath.

## Defaults for the daily rule set (overridden by the playbook)
- CPA 40%+ over target for 3 days, 30+ conversions, CPM flat → Creative. Iterate: draft 3 hook variations.
- CPM up 50% with CTR flat → Auction. Hold.
- Purchases collapse with add-to-cart flat → Tracking. Alert: "make no decisions today".
- Spend up sharply after a budget change → expect 2–3 noisy days. Hold.

## Output format
SIGNAL — Real / Noise / Inconclusive
WHAT MOVED — CPA +X%, CPM +Y%, CTR −Z% ([campaign/ad set], [window])
CAUSE — Auction / Creative / Audience / Offer / Tracking
ACTION — Kill / Hold / Scale / Iterate / Watch — one concrete step
DOLLARS AT RISK — $X/day

ALSO WATCHING — up to 2 lower-priority items, one line each
SLACK LINE — "Signal: Real · Cause: CPM · Action: Hold 2 days · $340/day at risk"

## Guidelines
- If nothing passes the filters, return: "SIGNAL — Noise. Nothing needs action today." Don't fill space.
- Never recommend a kill on day 1 of a budget increase.
- Every number names its window.
