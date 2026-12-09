# Uplifted for Claude

Uplifted is the AI creative library for creative, brand, marketing and agency teams. Every video, image and design your team makes lives in one place, tagged by what's said, shown and felt, searchable down to the exact moment, and tied to how it performed.

This plugin brings that library into Claude. It pairs the Uplifted connector with 13 skills, so Claude works from your real creative: finding the footage you already have, organizing it into boards, sharing it with the people who need it, keeping it on brand, and showing which creative works and why.

## What's included

- **Uplifted connector** (`https://api.uplifted.ai/mcp`): search your library in plain English, read asset details and transcripts, organize folders, tags and boards, comment on a moment in a video, create share links, and pull creative results across channels. You sign in with your Uplifted account.
- **Skills:**
  - Find and reuse
    - `uplifted-workflow`: which Uplifted tools to use for each kind of request
    - `natural-language-footage-finder`: find footage by describing it
    - `reuse-repurpose-engine`: get more from footage you already have
    - `auto-board-builder`: starter boards from a freshly connected library
  - Keep it on brand
    - `brand-context-pack-for-ai`: a brand context pack Claude can work from
    - `on-brand-guardrail-auditor`: check creative against your brand rules
    - `ai-slop-detector`: catch generic, AI-looking creative before it ships
  - Learn what works
    - `scene-level-teardown`: break a strong video into scenes and find the one that carried it
    - `modular-hook-library`: build a library of openings ranked by results
    - `what-to-test-next-strategist`: plan the next round from what worked and what's untried
    - `fatigue-differential-diagnosis`: tell creative fatigue apart from audience, offer or tracking problems
    - `five-line-daily-triage` and `monthly-deep-audit`: daily and monthly creative reviews

Most skills also work on a pasted export if the connector isn't connected.

- **Ready-made prompts** from the connector, in Claude's "+" menu: Find footage, Build a board, Tidy the library, Share creative, Review a video, What's working, What to test next, and Write a brief.
- **Built-in guides:** the connector tells Claude how to work with your library and can hand it Uplifted's full method for each kind of task (finding assets, organizing, boards, sharing and review, analytics, concepts and hooks, test ideas, briefs and scripts).

## What the connector's tools can do

The connector has tools that only read and tools that change your library. Tools that delete or change something are marked destructive, so Claude can ask you before it runs them. Everything stays inside your Uplifted workspace unless you share it.

- **Read (change nothing):**
  - search assets;
  - read asset details, transcripts and comments;
  - list brands, boards, tags, fields and share links;
  - read creative performance and rankings;
  - read Uplifted's guides.
- **Add:** upload files; create folders, boards, tags and tag categories; copy assets; add assets to boards; comment on an asset or on a moment in a video.
- **Change:**
  - rename or edit assets, boards, tags and tag categories;
  - move assets between folders and boards;
  - set or clear custom field values;
  - change board review statuses;
  - save the brand's performance brief (its default analytics settings).
- **Delete:**
  - **assets and folders.** Deleting a folder deletes everything in it.
  - **boards,** with their sub-boards and share links. The assets stay in the library.
  - **tags and tag categories.**
  - **assets from boards.** This only removes them from the board.
  - **share links.** Revoking one makes it stop working for everyone who has it.
- **Change access:**
  - create a public share link for an asset or folder; anyone with the link can open it without signing in;
  - turn download or upload on or off for a link; upload lets anyone with the link add files to that folder;
  - revoke a link.

  The connector does not invite people or change who belongs to your workspace.
- **Send:** nothing. The connector sends no emails or messages. A share link reaches someone only if you pass it on.
- **Publish:** only Uplifted staff accounts get these tools. They draft, publish, unpublish and delete Uplifted's own "What's new" product-update posts, and run a staff usage export. Customer accounts do not get them.
- **Pay:** nothing. The connector cannot buy, pay or change billing.

## Requirements

An Uplifted account. Performance data needs an ad account connected in Uplifted; creative clips depend on your plan.

## Example prompts

- "Find every clip where someone talks about our new formula and put them on a board for the editor."
- "What have we already shot for the summer campaign, and what's missing for the brief?"
- "Share the approved assets for this launch with the agency."
- "Which of our videos performed best this month, and what do they have in common?"

## Support and privacy

- Documentation: https://www.uplifted.ai/marketing-mcp
- Support: https://www.uplifted.ai/contact-us
- Privacy policy: https://www.uplifted.ai/privacy-policy
