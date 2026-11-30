# Linxi for Claude

Work in your [Linxi](https://linxi.app) account from Claude: build websites, organize contacts, and draft emails, campaigns, forms and events -- as drafts you review. Nothing is sent, published or charged without you.

## What's in it

- **The Linxi connector** (`https://linxi.app/mcp`). You sign in with Linxi the first time and approve it on a Linxi page; admin accounts also confirm with their admin PIN and two-factor code.
- **Skills** that teach Claude how to work in Linxi:
  - `linxi-website`: build and change websites in My websites
  - `linxi-contacts`: tag, list, tidy and de-duplicate contacts, with undo
  - `linxi-campaigns`: draft campaigns, emails, forms, flows and events
  - `linxi-site-admin`: for site admins, draft the site's own pages, home page, header and footer for preview and publish

## Install in Claude Code

```
/plugin marketplace add Linxi-App/claude-plugin
/plugin install linxi@linxi
```

Then run `/mcp` and sign in to Linxi when asked.

Using claude.ai, the Claude desktop app or the Claude phone app instead? Add Linxi as a connector: Settings -> Connectors -> Add custom connector, address `https://linxi.app/mcp`. Step-by-step: [linxi.app/features/connect-your-ai](https://linxi.app/features/connect-your-ai).

## Your data

What Claude reads from your account is sent to Anthropic under their terms. Linxi records each call (which tool, when, whether it worked -- never the contents), and you can disconnect at any time in Account -> Connect your AI. Details: [AI & privacy](https://linxi.app/ai-privacy) and the [Privacy Policy](https://linxi.app/privacy).

## Support

[team@linxi.app](mailto:team@linxi.app)

## Licence

MIT -- see [LICENSE](LICENSE).

## Changes

- **1.0.2:** Notes and memory are only kept when you ask: the connector no longer tells Claude to leave a hand-off note when it finishes or to remember things on its own, and no tool asks Claude for your own words. Linxi's server dropped its "asked" field for connected AI apps.
