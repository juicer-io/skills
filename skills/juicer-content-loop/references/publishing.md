# Step 4: Publish

Only the approved numbers. Only the channels on the "Publish to" list.

## Scheduling

1. Call `list_publishing_channels` and take the channel ids from it. A channel
   that needs reconnecting cannot take a post: tell the user.
2. Call `create_publishing_post` once per approved draft with the text, the
   channel ids, the format where one applies and the time as ISO 8601 with a
   time zone offset, in the future. Leave the time out only if the user said
   "now".
3. Media are public http(s) links to the user's own files. Juicer fetches them
   when the post goes out, so the link has to stay reachable until then.
4. Sending is asynchronous. A created post shows each channel as pending. Do
   not report it as published.

## When Juicer refuses

Report the reason the tool returned, word for word, and what the user can do:

- A channel needs reconnecting: offer a connect link.
- A format the network does not have: offer the normal post.
- A time in the past or without an offset: fix the time and ask again.
- More than 50 X posts in 24 hours: say when the limit resets.
- The network's own refusal: show its reason. Do not rewrite the post to get
  around it without asking.
- Publishing is paused for a payment problem: say so. Do not retry.

## Changing a scheduled post

- New time: `reschedule_publishing_post`, after a yes. Only the time can
  change. Changed text is a new post: withdraw the old one, then create the
  new one, both after a yes.
- Withdraw: `delete_publishing_post`, after a yes. A post that already went
  out on Instagram or TikTok cannot be deleted from here; say so.

Keep the scheduled batch: each post id, channel and time. If your assistant can
keep notes or files, save it there. If not, list the ids in your reply so the
user can bring them back for the report.
