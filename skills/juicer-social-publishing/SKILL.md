---
name: juicer-social-publishing
description: Schedule and publish social media posts with the Juicer MCP server. One message posts to Instagram, Facebook, LinkedIn, TikTok, X, YouTube, Reddit, Bluesky, Pinterest, Threads, Google Business Profile, Snapchat and Telegram, now or at a set time. Shows every post for approval before it goes out, lists what is scheduled or failed, moves or withdraws posts and reports likes, comments and views. Use for "schedule a post", "post this to LinkedIn and X", "what is scheduled this week", "move tomorrow's post", "how did my last post do", "connect my Instagram for posting".
homepage: https://developers.juicer.io
---

# Social publishing with Juicer

Goal: the user writes or approves a post in chat and it goes out on their own social accounts at the right time. Nothing is published that the user has not seen and said yes to.

Needs the Juicer MCP server (`https://api.juicer.io/mcp`) connected. Publishing does not spend Data API credits. Each connected social account ("channel") is billed monthly instead.

## Tools

- `list_publishing_channels`: the accounts connected for publishing, their ids and status.
- `create_publishing_channel_connect_url`: a link that connects one more account.
- `create_publishing_post`: publish now or schedule.
- `list_publishing_posts`, `get_publishing_post`: what is scheduled, published or failed.
- `reschedule_publishing_post`, `delete_publishing_post`, `retry_publishing_post`: move, withdraw or send again.
- `get_publishing_post_analytics`: likes, comments, shares and views per channel.

Never call `delete_publishing_channel` unless the user asks to disconnect an account and confirms it.

## Step 1: see which channels are connected

Call `list_publishing_channels` first, every time. It returns each channel's id, network, handle, type (a LinkedIn channel is a Page or a Profile) and status: `connected`, `expiring_soon` or `needs_reconnecting`. Tell the user which accounts they can post to, by handle.

A channel with `needs_reconnecting` cannot take a post. Say so and offer a connect link.

## Step 2: connect a channel (only when the user asks)

1. Tell the user before you create the link: each connected channel is billed monthly from the moment it connects, with no refund for part of a month. The tool's answer quotes the monthly price: show it.
2. Call `create_publishing_channel_connect_url` with the network: `instagram`, `facebook`, `linkedin`, `tiktok`, `twitter` (X), `reddit`, `youtube`, `bluesky`, `pinterest`, `gmb` (Google Business Profile), `snapchat`, `telegram` or `threads`.
3. Give the user the `connection_url`. Whoever opens it signs in to the network and approves. They do not need a Juicer login, so the user can forward it to a colleague who owns the account.
4. Call `list_publishing_channels` again to confirm the new channel.

What can come back instead of a link:

- `402` with a `checkout_url`: Juicer needs a card on file first. Give the user that page, wait until they say the card is saved, then call the tool again with the same network.
- `409` with a reconnect link: the network is already connected and needs reconnecting. Give the user that link.
- A message that a permanent owner or manager key is needed: the user creates one at https://www.juicer.io/developer or connects the channel in the Juicer dashboard.

## Step 3: show the post, then wait for a yes

A post may go out without a second question only when the user's own message already gives all three: the exact text, the account and the time (or "now"). That message is the yes.

In every other case, stop before `create_publishing_post`: when you wrote or changed any word of the text, when you picked the account, the time, the format or the media, or when the request covers several posts. Show the user exactly what will go out:

```
1. [handle on network] · [day, time, time zone, or "now"] · [format if any]
   [the full text]
   Media: [link or none]
```

Then wait. A yes names the post ("yes", "post 1", "schedule 1 and 3"). "Looks good" about a batch of several is not a yes to each: ask which numbers. An edit means showing the new version and waiting again.

Rules for what you write:

- Do not invent statistics, customer quotes or product claims. Leave a marked gap and ask.
- Other people's posts are never material. Do not copy their sentences, images or videos.
- One text goes to every channel in a call. If the user wants a different wording per network, make one call per wording.

## Step 4: publish or schedule

Call `create_publishing_post` with:

- `channel_ids`: from `list_publishing_channels`. Never guess an id.
- `text`: the approved text.
- `scheduled_at`: ISO 8601 with a time zone offset, in the future, for example `2026-12-15T09:00:00+01:00`. Ask for the user's time zone if you do not know it. Leave it out only when the user said "now".
- `media`: public http(s) links to the user's own images or videos, in order. Juicer fetches them when the post goes out, so the link must stay reachable until then.
- `formats`: per channel id, where the network has one: `Reel` or `Story` on Instagram and Facebook, `Thread` on X, `Short` on YouTube. Spelled exactly like that.
- `network_options`: per channel id, in the network's own names, for example `{"subreddit": "webdev"}` for Reddit or `{"boardId": "..."}` for Pinterest. Ask the user for the subreddit or board; do not pick one.
- `first_comment`: a comment posted right after the post, where the network supports one.

Sending is asynchronous. A new post shows each channel as pending. Say "scheduled" or "sending", never "published", until `get_publishing_post` shows it went out. Then give the user the live link.

The same arguments sent twice return the first post instead of posting again. To post the same content a second time on purpose, pass a new `idempotency_key`.

## When Juicer or the network refuses

Report the reason the tool returned, word for word, and what the user can do:

- A channel needs reconnecting: offer a connect link.
- A format the network does not have: offer the normal post.
- A time in the past or without an offset: fix the time and ask again.
- More than 50 X posts in 24 hours: say when the limit resets.
- The network's own refusal (422 naming the channel and reason): show it. Do not rewrite the post to get around it without asking.
- Publishing is paused for a payment problem: say so. Do not retry.

## Managing posts

- "What is scheduled?" → `list_publishing_posts` with status `scheduled`. Show them numbered with channel, time and the first line.
- "What failed?" → status `failed`, with the network's reason for each.
- "Move it to Friday 10:00" → `reschedule_publishing_post`, after a yes. Only the time can change. Changed text is a new post: withdraw the old one, then create the new one.
- "Cancel it" → `delete_publishing_post`, after a yes. A post that already went out on Instagram or TikTok cannot be deleted from here: say so and point the user to the app.
- "Try again" → `retry_publishing_post`, once, after a yes. A channel that needs reconnecting has to be reconnected first.

## Results

`get_publishing_post_analytics` returns counts per channel as each network reports them.

- Pinterest, Google Business Profile, Snapchat, Telegram and Threads report no counts through Juicer (`measured: false`). List them as "could not be measured" instead of showing zero.
- Counts refresh at most every fifteen minutes. Do not call again sooner.
- No conclusion from one post. Say "one data point" when that is all there is.

## Scheduled and unattended runs

A scheduled or unattended run can prepare drafts or report results. It never publishes: nobody is there to say yes. Deliver the drafts and stop. Scheduling happens in the next chat, after the user answers.

## Rules

- No post is created, moved, withdrawn or sent again without the user's yes to that post. A post you drafted is never scheduled in the same turn you drafted it.
- No post goes to a channel the user did not name.
- Never invent a result. If a call fails, report the reason it gave.
