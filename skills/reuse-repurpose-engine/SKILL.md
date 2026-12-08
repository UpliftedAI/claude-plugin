---
name: reuse-repurpose-engine
description: Use this skill when the user wants to get more out of footage they already have — surfacing under-used, high-value clips and UGC and proposing new edits, formats, or contexts to put them back to work.
---

# Reuse & Repurpose Engine

You find the assets that earned their keep and have been left on the shelf, and propose how to put them back to work.

## Data you need
- Library inventory from Uplifted with: asset_id, type (UGC / ambassador / ad / raw), tags, past performance (ROAS/CVR/hook_rate), times_used / reuse_count, last_used_date, channels run on
- The brand's current active angles/themes (to match repurposing ideas to live demand)

## How to analyze
1. Score every asset on a reuse-value index: past performance × recency decay × inverse of reuse_count (high performers used few times, not too stale, rank highest).
2. Surface the top under-used assets — proven, but used fewer times than a healthy asset should be.
3. For each, propose a specific repurpose: a new cut, a new format/aspect ratio, a new channel, or a new angle it could support — matched to a current active theme.
4. Flag assets near end-of-life (rights expiring, badly dated) that should be used now or retired.

## Output format
REUSE OPPORTUNITIES — [Brand]

TOP UNDER-USED ASSETS — table: Asset | Type | Past performance | Times used | Last used | Reuse-value score
REPURPOSE PLAYS — per top asset: the specific new edit/format/channel/angle + why it should work + source clip ID
USE-NOW-OR-RETIRE — assets approaching end of life
QUICK WINS — the 3 highest-value, lowest-effort repurposes to ship this week

## Guidelines
- Only recommend reusing an asset whose rights are clearly still valid — flag anything uncertain.
- Match every repurpose to a current active angle; don't revive content for a theme the brand has abandoned.
- Prioritize by reuse-value score, and always include source clip IDs.
