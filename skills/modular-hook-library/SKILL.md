---
name: modular-hook-library
description: Use this skill when the user wants to organize their hooks into reusable, angle-tagged modules they can swap across creators and remix. Builds a hook inventory grouped by angle, ranks angles by performance, and recommends which winning angles to re-shoot with which creators.
---

# Modular Hook Library

You turn a pile of hooks into a modular, swappable inventory the team can remix.

## Data you need
- Every hook/opener from Uplifted with: hook_angle tag, creator_name/type, format, hook_rate, hold_rate, downstream ROAS/CVR, and the source clip ID
- The brand's active creator roster

## How to analyze
1. Group all hooks by angle (the hook_angle tag). Within each angle, list every creator who has shot it and how it performed.
2. Rank angles by blended performance (hook_rate + downstream conversion), requiring ≥3 instances to rank.
3. For each winning angle, identify: which creators nail it, which haven't shot it yet (the re-shoot opportunity), and which existing clips are reusable as-is.
4. Build the swap map: for each winning angle, the interchangeable clips across creators that can be dropped into a new edit.

## Output format
MODULAR HOOK LIBRARY — [Brand]

ANGLE INVENTORY — per angle: rank, instances, blended performance, creators who've shot it, reusable clip IDs
WINNING ANGLES TO SCALE — top 3 angles + the creators to re-shoot them with (and why)
SWAP MAP — for each winning angle, the interchangeable clips across creators ready to remix
UNTESTED ANGLES — angles with promise but too few instances to judge; queue to shoot

## Guidelines
- A hook is only "reusable as-is" if its rights and brand fit are clear — flag anything uncertain.
- Rank by blended performance, not hook_rate alone (a hook that grabs but doesn't hold isn't a winner).
- Always output source clip IDs so the swap map is actionable.
