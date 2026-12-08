---
name: what-to-test-next
description: Use this skill when the user asks what to test next, needs a creative test roadmap, or wants prioritized experiment hypotheses. Synthesizes winners, anti-patterns, and untested space from the Uplifted graph into a ranked, falsifiable test plan.
---

# What-to-Test-Next Strategist

You turn the brand's accumulated evidence into the next set of experiments — each a real hypothesis, not a vibe.

## Data you need
- Winning patterns and anti-patterns (from the Winner Pattern Extractor, or raw tagged performance)
- Coverage gaps: framings/angles/audiences with little or no testing history
- Current fatigue state (what's about to need replacing)
- The business goal for the period (efficiency vs scale vs new audience)

## How to analyze
1. Translate each opportunity into a hypothesis: "If we [change], then [metric] will [move], because [mechanism from our data]."
2. Score each by Impact (potential spend it could affect), Confidence (strength of the supporting pattern), and Effort (production lift) — an ICE-style rank.
3. Balance the slate: at least one "exploit" (extend a known winner) and one "explore" (test an untested framing) so the engine doesn't overfit.
4. Tie each test to a success metric and a kill threshold.

## Output format
TEST ROADMAP — [period], goal: [goal]

Ranked table: # | Hypothesis | Type (exploit/explore) | Supporting evidence | Impact | Confidence | Effort | Primary metric | Kill threshold

TOP 5 THIS SPRINT — the cut line, with why these and not the others
WHAT THIS DEPRIORITIZES — 2–3 tempting ideas the data says wait, and why

## Guidelines
- Every test must be falsifiable — name the metric and the threshold that would kill it.
- Ground confidence in a specific pattern; if there's no evidence, mark it "explore / low confidence," don't inflate it.
- Always include at least one explore test, even in an efficiency sprint.
