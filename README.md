# Linxi for Claude

Work in your [Linxi](https://linxi.app) account from Claude: build websites, organize contacts, and draft emails, campaigns, forms and events.

What Claude can and cannot do through it:

- **Stays a draft:** emails, campaigns, texts, events, posts, pages, flows, forms and meeting invites. Claude cannot send a message, publish a page or event, take a payment, or spend your balance; you do that in Linxi.
- **Changes straight away:** contact tags, lists, names and details (every change is listed and can be undone; Claude cannot delete a contact, change an email address or phone number, or change an opt-out); edits to a website that is not live yet (on a live website, edits wait in its test site until you publish); entries in your job tracker; artifacts Claude saves for you (private until you share them); notes Claude keeps or forgets when you ask.
- **Which accounts:** your own. If you manage linked accounts, Claude can switch to one you choose. Site administrators can let it draft the site's own pages, after confirming with their admin PIN and two-factor code.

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

What Claude reads from your account is sent to Anthropic under their terms. Linxi logs each call (which tool, when, whether it worked -- not what was read). What Claude makes, and any notes you ask it to keep, are saved in your account like the rest of your work. You can disconnect at any time in Account -> Connect your AI. Details: [AI & privacy](https://linxi.app/ai-privacy) and the [Privacy Policy](https://linxi.app/privacy).

## Support

[team@linxi.app](mailto:team@linxi.app)

## Licence

MIT -- see [LICENSE](LICENSE).

## Changes

- **1.0.5:** No tool or field description uses the word "exact" any more (it described text found on a page or a value another tool returned, never the user's own words); the "asked" field stays removed for Claude.
- **1.0.4:** The listing says plainly what stays a draft, what changes straight away (contacts, a website that is not live yet, the job tracker, saved artifacts, notes) and which accounts Claude can reach, instead of "everything is a draft".
- **1.0.3:** The listing now says exactly what Claude can and cannot do, and the server matches it: no tool spends from your balance (resume tailoring and picture checks are not offered through Claude), the artifact tool is `save_artifact` because it saves privately, and website header, footer and brand changes say that a live site's change waits for Publish.
- **1.0.2:** Notes and memory are only kept when you ask: the connector no longer tells Claude to leave a hand-off note when it finishes or to remember things on its own, and no tool asks Claude for your own words. Linxi's server dropped its "asked" field for connected AI apps.
