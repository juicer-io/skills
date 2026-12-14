# Step 1: Listen

Goal: find three to five ideas that are working right now around the brand's
topics, each backed by a real post.

## What each network can tell you

Confirm against `list_platforms`, the server's current answer.

| Source | How | What it is good for |
|--------|-----|---------------------|
| A named account (`username`, or `channel` on YouTube) | LinkedIn company slug, X handle, Instagram handle and so on | Posts with real reaction counts. Best evidence of what performs. |
| A hashtag on LinkedIn, X or Instagram | `hashtag` | The newest posts, usually with few reactions yet. Good for what is being talked about, not for what performs. |
| A hashtag on TikTok or YouTube | `hashtag` | Popular videos of any age. Check the date. |
| A keyword on Reddit or TikTok | `mentions` | Open listening. The only two networks with keyword search. |
| A subreddit | `channel` | What a community cares about this week. |

LinkedIn, X and Instagram have no keyword search. Say so when the user asks
for "everything about a topic" there.

## Cost and order

- One call per platform and term. A call that names many platforms can time
  out. Retry a failed platform once.
- Read the live cost per platform from `get_account`. LinkedIn and Facebook
  cost more than the others.
- Add up the plan before you start. Over the budget: drop the least useful
  lookups first (hashtags before named accounts), or ask.

## Picking ideas

For each watched account, compare a post's reactions with that account's own
usual level, not with other accounts. A post at several times the usual level
is a signal. Note for each signal: the idea in one line, the format (text,
image, carousel, short video, thread), the angle, the numbers, the link.

Drop anything that is on the "Never post about" list, anything that only works
because of who posted it, and anything older than the user's time frame.
