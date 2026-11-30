# Linxi for Claude

Work in your [Linxi](https://linxi.app) account from Claude: build websites, organize contacts, and draft emails, campaigns, forms and events.

What Claude can and cannot do through it:

- **It drafts; you send and publish.** Emails wait in Drafts, campaigns in the composer, events and pages unpublished, flows and forms switched off, meeting invites unsent. Claude has no tool that sends a message, publishes a page or takes a payment.
- **Website changes:** a website that is not live yet is private to you; on a live website every change waits in its test site until you press Publish.
- **Contacts:** tags, lists, names and details change right away, and every change is listed and can be undone (Account -> Connect your AI). Claude cannot delete a contact, change an email address or phone number, or touch an opt-out.
- **Artifacts:** pages and small tools Claude saves for you are private until you choose to share them.
- **Notes and memory:** kept in your account only when you ask Claude to remember something or pass a note to Linxi's assistant.
- **No spending:** no tool uses your Linxi balance or AI credit.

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

- **1.0.3:** The listing now says exactly what Claude can and cannot do, and the server matches it: no tool spends from your balance (resume tailoring and picture checks are not offered through Claude), the artifact tool is `save_artifact` because it saves privately, and website header, footer and brand changes say that a live site's change waits for Publish.
- **1.0.2:** Notes and memory are only kept when you ask: the connector no longer tells Claude to leave a hand-off note when it finishes or to remember things on its own, and no tool asks Claude for your own words. Linxi's server dropped its "asked" field for connected AI apps.
