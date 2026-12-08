---
name: uplifted-workflow
description: Use this skill whenever the user asks about their creative library with the Uplifted connector available — finding assets, footage or a moment in a video, organizing folders, tags and boards, leaving feedback, sharing creative with a client, creator or editor, or seeing which creative performs. Explains which Uplifted tools to call, in what order, and how to present the results.
---

# Working with the Uplifted connector

Uplifted is the AI creative library for creative, brand, marketing and agency teams: every video, image and design in one place, tagged by what's said, shown and felt, searchable down to the moment, and tied to its results across Meta, TikTok, Google and Snapchat where an ad account is connected. Use its tools to answer from the user's real library and results, not from guesses.

## Before anything else
1. Call `list_brands` and pick the brand the user means. Every other tool needs its `brandId`. If there are several and the request doesn't say which, ask.
2. If the Uplifted tools aren't available, say the Uplifted connector isn't connected and offer to work from a pasted export instead.

## Pick the tool by the question
- **"Find me…" / footage, assets, examples:** `search_assets` with the user's words as the query. Use `list_filter_options` and `list_smart_tags` first when the user names a product, creator, tag or format, so filters match real values. Set `includeUrls` only when the user needs links.
- **"What's working?" / winners and losers:** `rank_ads`. It reads the brand's Performance brief for the goal metric and window; say which window and metric it used. For trends or custom cuts, use `get_creative_analytics` or `aggregate_creative_analytics` and report the `window` they return.
- **Why an ad works, scene by scene:** `get_asset_details` with `includeCreativeClips: true` for the hook, product shots, CTA and other clips with timecodes. If it returns `creativeClipsUnavailable`, say clip-level data isn't on this plan and fall back to the transcript.
- **Several assets at once:** `get_assets_details`.
- **Organize:** `list_boards` / `get_board` to read, `create_board` and `add_assets_to_board` to build. Confirm the board name and contents with the user before creating it.
- **Share with a client, creator or editor:** `create_share_link`, then give the user the link.
- **Change the brand's defaults** (goal metric, window, thresholds): `update_performance_brief`, only when the user asks.

## How to answer
- Lead with the answer, then the evidence: asset names, the metric and the window.
- Link each asset you mention when a dashboard link is in the result.
- Never invent a metric, tag or asset the tools didn't return. If data is missing (for example, no ad account connected), say what's missing and what it would unlock.
- Before any delete, move or bulk update, list what will change and wait for the user's go-ahead.
