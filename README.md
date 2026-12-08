# Juicer

**Teach your AI agent to drive the Juicer social media API.**

The `juicer` plugin gives Claude, Codex, Cursor and other agents working
knowledge of the [Juicer API](https://www.juicer.io/api)
([docs](https://developers.juicer.io)): one API over Reddit, X, Instagram,
Facebook, TikTok, YouTube, LinkedIn, Pinterest, Bluesky, Tumblr, Vimeo, Flickr,
Giphy and more. No per-platform OAuth, no scraping setup.

It ships two parts: the **Juicer connector**, a remote MCP server at
`https://api.juicer.io/mcp` with 33 tools (one per API operation, OAuth sign-in
in the browser), and the **`juicer` skill**, which teaches the agent when and
how to use them: credits, per-platform pagination, loose keyword matching,
what needs a connected social account.

## What your agent can do with it

- **Look up social data without building anything:** posts for a keyword,
  hashtag, handle, subreddit or YouTube channel across several platforms in one
  call, plus canonical profiles per platform.
- **Build and run social feeds:** create feeds, add sources, moderate posts,
  pull analytics, and get embed codes (JavaScript, iframe, WordPress shortcode)
  for putting a social wall on any website.
- **Wire up the rest:** webhooks, OAuth connections for social accounts, and
  team users on multi-tenant accounts.
- **Avoid the mistakes that aren't in the docs:** per-platform pagination
  cursors, loose keyword matching that needs re-filtering, rate limits, and
  key lifetimes.

## Install

**claude.ai, Cowork and Claude Code:** add **Juicer** from the Claude
directory, then connect the Juicer connector from the plugin's Connectors tab
(claude.ai, Cowork) or let `/mcp` open the sign-in (Claude Code). You enter
your email, click the link, approve. No API key to copy.

**Claude Code from this repo:**

```
/plugin marketplace add juicer-io/skills
/plugin install juicer@juicer-skills
```

**Any other agent** (Cursor, Codex, Gemini CLI, Copilot and more):

```bash
npx skills add juicer-io/skills
```

Or copy the folder straight into your agent's skills directory:

```bash
cp -r skills/juicer ~/.claude/skills/
```

**Then just ask:** "what are people on Reddit saying about Notion?", "embed
our Instagram and TikTok on the homepage", "pull last week's posts for
#coffee on Instagram and X". Invoke it directly with `/juicer` (`/juicer:juicer` when installed as a plugin).

## Also in this repo: `juicer-content-loop`

A second skill for the same Juicer connection. It runs a brand's weekly social
media loop in five steps: listen to what named accounts, hashtags and keywords
are posting, draft original posts in your voice from what is performing, ask
you to approve each draft by number, schedule the approved posts to your
connected channels and report how they did.

- **Nothing is scheduled without your yes** to that specific draft, and a
  scheduled or unattended run only proposes.
- **Original work only.** Other people's posts are evidence of what works. The
  skill does not copy their sentences, quote them or reuse their media.
- **What it costs.** Lookups spend Juicer credits. Publishing needs at least
  one social account connected to Juicer as a publishing channel, which is
  paid on every plan. The listen and draft steps work on the free Sandbox
  plan. See [API pricing](https://www.juicer.io/api/pricing).
- **Limits.** LinkedIn, X and Instagram can be read by named account and by
  hashtag, not by keyword. Keyword search works on Reddit and TikTok. The
  skill writes text and does not make images or video.

It is **not** part of the `juicer` plugin above, so install it by hand. It
contains no scripts: Markdown only.

```bash
cp -r skills/juicer-content-loop ~/.claude/skills/
```

**Then ask:** "plan next week's posts for us", and give it the brand brief it
asks for.

## Also in this repo: `juicer-social-publishing`

A third skill for the same Juicer connection. It schedules and publishes your
own posts from chat to Instagram, Facebook, LinkedIn, TikTok, X, YouTube,
Reddit, Bluesky, Pinterest, Threads, Google Business Profile, Snapchat and
Telegram, lists what is scheduled or failed, moves or withdraws posts and
reports likes, comments and views.

- **You approve what goes out.** A post the assistant wrote or chose is shown
  first and waits for your yes. A message that already gives the exact text,
  the account and the time counts as the yes. A scheduled or unattended run
  never publishes.
- **What it costs.** Publishing does not spend Juicer credits. Each social
  account connected for publishing is billed monthly. See
  [API pricing](https://www.juicer.io/api/pricing).
- **Limits.** 50 posts to X per 24 hours. A post that already went out on
  Instagram or TikTok cannot be deleted from here. Pinterest, Google Business
  Profile, Snapchat, Telegram and Threads report no counts.

It is **not** part of the `juicer` plugin above, so install it by hand. It
contains no scripts: Markdown only.

```bash
cp -r skills/juicer-social-publishing ~/.claude/skills/
```

**Then ask:** "what do I have scheduled this week?" or "post this to our
LinkedIn page tomorrow at 9".

## Also in this repo: `product-promo-video`

A second, separate skill that makes short motion-graphics product videos (kinetic text,
animated UI, synthesized music, subtitles and a thumbnail) from a storyboard, with no video
editor. It is the skill our team uses for Juicer's own videos and ships with the Juicer brand
as the worked example; swap in your own brand first.

It is **not** part of the `juicer` plugin above and does not need a Juicer account. Unlike the
plugin, it contains scripts: Node and Python files that render frames in your local Chrome and
synthesize audio on your machine. They make no network calls. You install `puppeteer-core` and
`ffmpeg-static` from npm in your build folder.

```bash
cp -r skills/product-promo-video ~/.claude/skills/
```

## What it runs and sends

The `juicer` plugin contains no scripts or binaries: a skill (Markdown) and a one-line
reference to the connector URL. Nothing in it holds a secret.

- **Connector path:** your agent calls `https://api.juicer.io/mcp`. Sign-in is
  OAuth 2.1 in your browser; Juicer issues an API key that Claude stores and
  sends as a Bearer token on each tool call. Tool arguments (search terms,
  handles, feed settings) are the only data sent. You can revoke the key from
  the Juicer dashboard at any time.
- The skill never reads a key from your environment or files, and never
  calls the API outside the connector.

No data goes anywhere except the Juicer API. Privacy policy:
https://www.juicer.io/privacy. Terms: https://www.juicer.io/terms.

## License

MIT. Built by the [Juicer](https://www.juicer.io) team.
