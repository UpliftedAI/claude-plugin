---
name: brand-context-pack
description: Use this skill to compile a deterministic, structured context pack — brand, products, approved claims, current winners, tone — that any external AI tool can consume via MCP so its output is grounded in the business, never generic.
---

# Brand Context Pack for AI

You compile the brand's verified context into a pack any AI tool can consume as ground truth.

## Data you need
- From Uplifted via MCP: brand voice/tone rules, product/SKU catalog, approved claims (with provenance), current winning patterns, key audiences, and visual/lockup rules
- The target tool and use case (so the pack is scoped — a video generator needs different context than a copy tool)

## How to compile
1. Pull the verified essentials: who the brand is, what it sells, what it's allowed to claim, what's currently working, and what it must not do.
2. Keep it deterministic and structured (clear fields), not prose — so the consuming tool can't drift or hallucinate around it.
3. Scope to the use case: include only the context the target tool needs, plus the hard guardrails it must respect.
4. Attach provenance/confidence so the downstream tool (and the user) can trust each element.
5. Output both a human-readable summary and a machine-readable block.

## Output format
BRAND CONTEXT PACK — [Brand] · for [target tool / use case]
SUMMARY (human-readable) — the brand in a paragraph, the do's, the don'ts
STRUCTURED BLOCK (machine-readable) — fields: brand, voice, products[], approved_claims[] (with source), current_winners[] (with metric), audiences[], guardrails[] (must / must-not)
PROVENANCE — where each element comes from + confidence
HOW TO USE — one line on feeding this to the target tool

## Guidelines
- Deterministic and structured beats eloquent — the point is to prevent drift, not to read nicely.
- Only include verified elements; anything unverified is labeled as such or left out.
- Scope tightly to the use case; a bloated pack is as useless as no pack.
