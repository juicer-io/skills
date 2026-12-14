# Step 5: Report

For each post in the last scheduled batch, call `get_publishing_post` and, for
posts that went out, `get_publishing_post_analytics`. If you have no saved
batch, call `list_publishing_posts` and ask the user which posts to report on.

```
Results, week of [date]

1. [Channel] · [day] · live: [url]
   [counts as the network reports them]
2. [Channel] · [day] · FAILED: [the network's reason]

Could not be measured: [networks that report no counts]

Repeat next week: [one line, tied to a number above]
Drop: [one line, tied to a number above]
```

Rules:

- Pinterest, Google Business Profile, Snapchat, Telegram and Threads report no
  counts through Juicer. List them under "Could not be measured".
- Counts refresh at most every fifteen minutes. Do not call again sooner.
- A failed channel can be sent again once with `retry_publishing_post`, after
  a yes. A channel that needs reconnecting has to be reconnected first.
- Compare each post with the brand's own earlier results, if you have them,
  not with other brands.
- No conclusion from one post. Say "one data point" when that is all there is.
