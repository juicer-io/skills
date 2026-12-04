# Juicer for Hermes Agent

Juicer connects Hermes to your [Juicer](https://www.juicer.io) account. Look up
public social posts and profiles, build and moderate social feeds for a website,
read feed analytics, and schedule or publish posts to your connected social
channels.

## Install

```bash
hermes plugins install juicer
hermes plugins enable juicer
```

The first command takes the pinned release from the Hermes plugin catalog. To
take this repository directly instead, run
`hermes plugins install juicer-io/skills/hermes`. Hermes installs a plugin
switched off, so the second command turns it on.

## Sign in

This package's `mcp.json` names the Juicer server, but it cannot sign you in.
Add the server to `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  juicer:
    url: https://api.juicer.io/mcp
    auth: oauth
    trust: untrusted
```

An entry in `config.yaml` replaces this package's entry for the same server, so
keep `trust: untrusted`: with it, Hermes asks you before every tool call that
is not marked read-only. Then sign in and check the connection:

```bash
hermes mcp login juicer
hermes mcp test juicer
```

Start a new session, or run `/reload-mcp`, so Hermes loads the Juicer tools.

You need a Juicer account. Sign up at https://www.juicer.io.

## What this package does

- It contains no local code: it adds one skill and one remote MCP server
  (https://api.juicer.io/mcp).
- Hermes stores the sign-in token; none is in the package. Signing in creates a
  named API key on your Juicer account. You can review or revoke it at any time
  in the Juicer API dashboard at https://www.juicer.io/dashboard-api.
- Every tool call goes to Juicer (api.juicer.io) and acts on your Juicer
  account with your own role.
- What the tools return reaches your model provider through the session: your
  feeds, sources, collected and scheduled posts, analytics, team members, and
  the public posts and profiles a lookup returns.
- The tool list comes from the Juicer server at run time, so a pinned commit
  does not fix it. The current list is at https://developers.juicer.io/mcp-tools.
- There is no background process and no self-update, and the package itself
  sends no telemetry.

## What the tools can change

Hermes asks before each of these, because the package marks the server
untrusted:

- **Publishing tools** send posts to your connected social accounts. A
  published post is public. They can also reschedule, retry and delete
  scheduled posts.
- **Feed tools** create, change and delete feeds and sources, and approve,
  reject, pin and delete posts in a feed.
- **Team and webhook tools** create and delete users on your account and
  create, change and delete webhooks.
- **Connection tools** return a link you open in a browser to connect a social
  account or a publishing channel. Each connected publishing channel is billed
  monthly on your Juicer plan.
- **Data lookups** (`get_data_posts`, `get_data_profiles`) spend Juicer
  credits per platform per call.

Some tools need a plan that includes the feature. Juicer answers with an error
that names the plan when a call is outside yours.

## Files

`plugin.json`, `mcp.json`, `skills/juicer/SKILL.md`, this README and `LICENSE`.
The skill is a copy of `skills/juicer/SKILL.md` at the root of this
repository, without the `metadata` line that is specific to another agent.

The skill covers data lookups and feeds. The server also lists publishing
tools, which the skill does not describe yet.

## Links

- Docs: https://developers.juicer.io/mcp-server
- Privacy: https://www.juicer.io/privacy
- Terms: https://www.juicer.io/terms
- Support: https://www.juicer.io/contact
