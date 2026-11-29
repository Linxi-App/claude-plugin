---
name: linxi-site-admin
description: For site owners and administrators -- draft a Linxi site's own pages, home page, header and footer for an admin to preview and publish. Use when an admin asks to redesign or change their Linxi site itself (not a member website in My websites).
---

# Working on a Linxi site as its admin

1. Call `site_admin_guide` first. It says whether site admin is switched on for this connection and how the site's pages are written. If it is off, tell the person to press "Turn on site admin" beside this connection in Account -> Connect your AI (it asks for their admin PIN) and stop.
2. `site_admin_overview` lists the pages and the drafts waiting. Read with `site_admin_read` before changing anything.
3. `site_admin_draft` saves a draft of the home page, the header, the footer, a page or a new page. Send the whole HTML or CSS you want for it, not a fragment.
4. Nothing goes live from you, and there is no publish tool. The draft is shown to the admin with "Publish on Linxi": it opens the page with the draft in it and a Publish bar, behind their admin PIN.
5. No scripts, no outside fonts or files; use the site's colour tokens. Use only facts they gave you or that are on the site, and mark anything missing as a `[placeholder]`.
