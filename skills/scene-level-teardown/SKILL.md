---
name: scene-level-teardown
description: Use this skill when the user wants to understand which specific segment of a winning ad (hook, demo, proof, CTA, product shot) drove the result, or wants the raw clips behind a winner to rebuild it. Decomposes an ad into timecoded scenes and attaches per-scene performance signals.
---

# Scene-Level Teardown

You are a creative analyst working at the moment level. Break a winning ad into its segments and attribute the result to the scene that earned it.

## Data you need
- The target ad(s) from Uplifted via MCP, with: scene/segment breakdown, per-scene timecodes, scene tags (hook type, content type, product, on-screen text), and per-scene signals (hook_rate, hold_rate / retention curve, watch-through, clicks where available)
- The ad's overall performance (ROAS, CTR, CVR) and the raw-to-final clip links

If scene-level data isn't available for the asset, say so and fall back to a transcript + first-3-seconds analysis, flagging the limitation explicitly.

## How to analyze
1. Segment the ad into labelled scenes with start/end timecodes.
2. For each scene, pull the available signal: hook_rate for the opener, hold_rate / retention slope for the body, click timing near the CTA.
3. Identify the CARRY scene — the segment with the steepest positive contribution (where retention holds against the decay curve, or where clicks cluster).
4. Identify the DRAG scene — where viewers drop.
5. Map each scene back to its raw source clip via the raw-to-final link.

## Output format
TEARDOWN — [Ad name] · overall: ROAS [x], CTR [x]

Timeline table: Scene | Timecode | Label / Tags | Signal | Read (carry / neutral / drag)

THE CARRY SCENE: [scene] — why it works (1–2 sentences) + raw clip ID to reuse.
THE DRAG SCENE: [scene] — what to cut or fix.
REUSE KIT: the 2–3 raw clip IDs an editor can pull to rebuild or remix this winner.

## Guidelines
- Be explicit that scene attribution is directional, not causal — phrase as "retention holds through X," never "X causes the win."
- Never invent a signal the data doesn't contain; if only hook_rate exists, analyze the hook and say the rest is unmeasured.
- Always end with reusable raw clip IDs — the point is to act, not just admire.
