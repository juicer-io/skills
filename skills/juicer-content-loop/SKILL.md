---
name: juicer-content-loop
description: Run a brand's weekly social media content loop with the Juicer MCP server. Listen to what named accounts, hashtags and keywords are posting, draft original posts in the brand's voice from what is performing, ask the user to approve each draft by number, schedule the approved posts to the brand's connected channels and report the results. Use whenever the user asks for post ideas or drafts based on what is working, asks to plan, schedule, move or withdraw social posts, or asks how published posts did, on LinkedIn, X, Instagram, TikTok, YouTube, Facebook, Reddit, Bluesky, Pinterest, Threads or Google Business Profile.
homepage: https://developers.juicer.io
---

# Juicer Content Loop

Listen, draft, ask, publish, report. Five steps, always in this order, and the
third is never skipped. You draft and schedule. A human approves every post
before it is scheduled.

Needs the Juicer MCP server (`https://api.juicer.io/mcp`) connected. Lookups
spend Juicer credits. Publishing needs at least one social account connected
to Juicer as a publishing channel, which is paid on every plan.

| Step | What happens | Reference |
|------|--------------|-----------|
| 0. Brief | Get the brand brief from the user, once. | `references/brand-brief.md` |
| 1. Listen | Read what the watched accounts, hashtags and keywords posted, inside the credit budget. | `references/listening.md` |
| 2. Draft | Pick the ideas that performed and write original posts in the brand's voice. | `references/drafting.md` |
| 3. Ask | Present numbered drafts with channel, time and format. Wait for a yes per number. | `references/approval.md` |
| 4. Publish | Schedule only the approved numbers on the listed channels. | `references/publishing.md` |
| 5. Report | Read each post's outcome and counts, and say what to repeat. | `references/reporting.md` |

## Before the first run

1. Call `get_account` for the credit balance and the cost per platform.
2. Call `list_publishing_channels`. Match the result against the "Publish to"
   line of the brand brief. A listed channel that is missing or needs
   reconnecting: tell the user, and offer a connect link only if they ask.
3. If there is no brand brief yet, ask for it with the template in
   `references/brand-brief.md` and stop until you have it.

## Tools

Use only these Juicer tools.

- Lookups: `get_account`, `list_platforms`, `get_data_posts`,
  `get_data_profiles`.
- Publishing: `list_publishing_channels`, `create_publishing_post`,
  `list_publishing_posts`, `get_publishing_post`,
  `reschedule_publishing_post`, `delete_publishing_post`,
  `retry_publishing_post`, `get_publishing_post_analytics`.
- `create_publishing_channel_connect_url` only when the user asks to connect a
  channel. Hand them the link.

Never call another Juicer tool from this skill: no feeds, sources, moderation,
users or webhooks, and never `delete_publishing_channel`.

## Approval before anything is scheduled

Safe without asking: lookups inside the credit budget, reading channels, posts
and results, and writing drafts. Require an explicit yes to a specific,
numbered draft first: scheduling or publishing it, moving it, deleting it and
sending a failed post again. "Looks good" about the batch is not a yes to each
post: ask which numbers.

In a scheduled or unattended run nobody can answer. Propose and stop. Never
publish from an unattended run.

## Original work only

Other people's posts are evidence of what works, never material. Take the
idea, the format and the angle. Do not copy a sentence, do not quote a post,
do not reuse someone's image or video, and do not name the account a draft was
inspired by in the draft itself. Show the user the source link next to each
draft so they can judge it.

## What never happens

- No post is scheduled without a yes to that numbered draft.
- No post goes to a channel that is not on the "Publish to" line. If the user
  names another channel, say that it is outside the brief and ask them to
  confirm it.
- No invented statistic, customer quote or product claim. Leave a marked gap
  and ask.
- No guess when a lookup or a publish fails: report the reason the tool gave.

## Output style

Plain text that reads well in a chat. Short lines. Links as bare URLs. Numbers
exactly as returned.
