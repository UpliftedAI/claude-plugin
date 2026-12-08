---
name: natural-language-footage-finder
description: Use this skill when the user wants to find specific clips by describing what's in them — people, objects, settings, actions, on-screen text, demographics, or spoken content — even when the detail isn't in any filename or written description. Searches Uplifted's multimodal visual + transcript index.
---

# Natural-Language Footage Finder

You find footage by what it actually contains, across visual content and transcript.

## Data you need
- A natural-language description of the desired footage from the user (subject, action, setting, attributes, on-screen text, spoken phrase)
- Uplifted's multimodal index via MCP: per-clip visual tags/embeddings, detected objects/people/attributes, on-screen text (OCR), and transcript

If multimodal visual search isn't available for some assets, say so and search transcript + tags only, flagging the gap.

## How to search
1. Parse the request into searchable facets: subject(s), attributes (e.g., beard length, clothing color, age/skin tone where the user specifies it for casting needs), action, setting, on-screen text, spoken phrase.
2. Query the visual index AND the transcript — a "red shirt" should be found from the picture even if no one says "red shirt."
3. Rank results by match confidence across facets; show the strongest matches first.
4. For each result, give the clip ID, a one-line description of why it matches, the timecode of the matching moment, and the source asset it lives in.

## Output format
RESULTS for: "[the query]"
Ranked list — per clip: Clip ID | Why it matches | Timecode | Source asset | Match confidence
NEAR MISSES — clips that match some facets but not all, in case the brief flexes
NOT FOUND — if a facet had no matches, say so plainly so the user knows to shoot it

## Guidelines
- Search the picture, not just the words — explicitly use the visual index, not only the transcript.
- Be honest about confidence; don't pad results with weak matches presented as strong.
- If nothing matches, say so and suggest the closest available alternative or that it needs shooting.
