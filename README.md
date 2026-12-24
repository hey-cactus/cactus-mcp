# Cactus MCP server

**Writes and updates your help center from your code, and answers your customers and their agents.**

[Cactus](https://heycactus.ai/?utm_source=github.com&utm_medium=referral&utm_campaign=cactus-mcp-readme) learns your product from the code and explains it to anyone who asks: your customers, your team, and the AI agents working for them.

- **Help center.** Written from your code, on your own domain, and updated when you ship.
- **Messenger.** A chat for your site that answers customers and brings in your team when it should.
- **MCP server.** Your customers' agents can ask how your product works. Yours can set Cactus up and run it.
- **Changelog.** What you shipped, written up for the people who use it.
- **Inbox.** Every conversation in one place, for you to read, answer or hand over.

New here? Connect Cactus and say "Set up Cactus for my product." Free for 14 days, no card.

This repository holds no server code. It lists Cactus's hosted MCP server: how to connect, the tools it offers, and the manifests that plugin and MCP directories read.

## Connect

- Server: `https://mcp.heycactus.ai/mcp`
- Transport: Streamable HTTP
- Sign-in: OAuth 2.0 with your Cactus account (Google or GitHub). Dynamic client registration and client ID metadata documents are supported, with PKCE (S256).
- Scopes: `cactus:read` is for the read-only tools below. `cactus:ask` is for `ask` and `contact_team`. `cactus:setup` is for every other tool.
- Sign in with a Cactus account to connect an existing product, or set up a new one straight from your AI client with `get_setup`.

Step-by-step setup for each AI client: [https://heycactus.ai/mcp](https://heycactus.ai/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=cactus-mcp-readme)

In Claude Code:

```sh
claude mcp add --transport http cactus https://mcp.heycactus.ai/mcp
```

The repository also includes a Claude Code plugin manifest at `.claude-plugin/plugin.json`.

Grok Build reads the `.grok-plugin/plugin.json` manifest in this repository and the root `.mcp.json` that points at `https://mcp.heycactus.ai/mcp`.

In Antigravity:

```sh
agy plugin install https://github.com/hey-cactus/cactus-mcp
```

The plugin uses the root `plugin.json`, `mcp_config.json`, and `skills/` directory.

In ChatGPT, Claude, VS Code, or any other client that supports Streamable HTTP, add `https://mcp.heycactus.ai/mcp` as a remote MCP server or connector. Sign in when the client opens the Cactus OAuth page.

## Plans and trial

Cactus is open to new teams. Every team gets 14 days of Pro free, with no card needed. Start free at [https://heycactus.ai](https://heycactus.ai/?utm_source=github.com&utm_medium=referral&utm_campaign=cactus-mcp-readme).

Pro is 145 USD a month with 1,000 answers, and Starter is 45 USD a month with 200. The first 50 teams that join by January 31, 2027 pay 100 USD a month for Pro or 35 USD a month for Starter for their first 12 months. From month 13, the price is 145 or 45 USD a month. Extra answers: 1,000 more for 30 USD on Pro, 100 more for 10 USD on Starter. Plans: [https://heycactus.ai/pricing](https://heycactus.ai/pricing?utm_source=github.com&utm_medium=referral&utm_campaign=cactus-mcp-readme).

## Tools

The team server at `https://mcp.heycactus.ai/mcp` offers 55 tools. Every tool carries MCP annotations. The tables below group them by what they can do.

### Read-only tools

These change nothing.

| Tool | What it does |
|---|---|
| `get_setup` | Shows how far setup is for each product, with the next step and the tools that take it. |
| `list_products` | Lists the team's products. |
| `get_activity` | Shows whether the help center is ready, the last 50 builds, and the background tasks, such as imports, page changes and tickets. |
| `search` | Finds help pages by words or meaning, and conversations by their words. |
| `fetch` | Reads one help page, changelog week or conversation in full. |
| `list_pages` | Lists the help pages by topic, in reading order. |
| `get_changelog` | Shows everything that shipped, by week, newest first, twelve weeks at a time. |
| `list_rules` | Lists the rules Cactus follows when it writes and answers, the ones it suggests, and the team's notes. |
| `list_reviews` | Lists the help center's open decisions: conflicts, where two sources disagree, and pages Cactus kept off the public help. |
| `list_conversations` | Lists the conversations from the help site, Messenger, Slack and AI apps, and the signed-in person's own with Cactus. |
| `list_requests` | Lists the features and fixes customers ask for, most asked first. |
| `get_settings` | Shows the product's settings as they are now. |
| `get_team` | Shows who is on the team, its plan and its usage. |

### Write and action tools

These create something or start an action.

| Tool | What it does |
|---|---|
| `create_product` | Creates a product in Cactus, ready to connect to its code. |
| `connect` | Connects GitHub, Slack, Jira and Confluence, Linear or Intercom, and returns the link the person opens. Also gives the steps to add Cactus to another AI app. |
| `learn_from` | Has Cactus read old help pages, past conversations, or how the team writes. |
| `ask` | Answers a question about the product from its code, help pages and past conversations. |
| `create_page` | Turns one of the signed-in person's own conversations with Cactus into a help page. |

### Destructive tools

MCP calls these destructive because each can change, send, or remove something.

| Tool | What it does |
|---|---|
| `disconnect` | Disconnects a tool, an AI app or an access token. Its access ends at once. |
| `choose_repositories` | Adds or removes the repositories Cactus reads. |
| `choose_sites` | Says what one of the websites Cactus found is for, or that it isn't this product's. |
| `remove_import` | Removes an import, or one page of it, from Cactus. |
| `get_messenger_install` | Gets the code that puts the Messenger, Cactus's chat widget, on a website. |
| `delete_product` | Deletes a product and its help center, address and conversations. It cannot be undone. |
| `start_build` | Writes the help center and changelog from the code. |
| `stop_build` | Stops the build that is running, or one background task. |
| `retry_task` | Runs a failed background task again. |
| `pause_builds` | Holds new builds of this product, or lets them run again. |
| `share_conversation` | Makes a link to one of the signed-in person's own conversations with Cactus, or turns it off. |
| `update_pages` | Rewrites help pages to follow an instruction or a rule, or writes them again from the code. |
| `set_page_access` | Chooses who can read help pages or whole weeks of the changelog. |
| `restore_page` | Puts a help page back to an earlier version. |
| `update_page_picture` | Changes the caption of a picture on a help page, or removes the picture. |
| `save_rule` | Saves or changes a rule for what Cactus writes and answers, or accepts one it suggested. |
| `retire_rule` | Stops a rule, or turns down a suggestion. |
| `save_team_note` | Saves a note on how the team works, such as who handles billing. |
| `settle_conflict` | Records which side of a conflict is right. |
| `review_kept_page` | Decides on a page Cactus kept off the public help. |
| `file_ticket` | Files a ticket in Linear or Jira for a settled conflict, when the code, words in the app or the website are wrong. |
| `reply_to_customer` | Sends a message to the customer, as the signed-in teammate. |
| `add_note` | Adds a note to one conversation, as the signed-in teammate. |
| `update_conversation` | Changes where a conversation stands. |
| `update_customer_memory` | Corrects or drops one thing Cactus remembers about a customer. |
| `forget_customer` | Erases everything Cactus remembers about one customer. |
| `update_request` | Merges two requests for the same thing, moves one ask to another request, or marks a request. |
| `update_help_center` | Changes who can read the help center, its address, layout, featured pages, footer links and changelog. |
| `update_brand` | Changes how the product looks in its help center and Messenger, or reads its website's look. |
| `update_messenger` | Changes the Messenger, the chat on the product's site. |
| `update_languages` | Adds or removes the help center's languages, and sets how Cactus translates. |
| `update_alerts` | Sets where escalations and releases are posted, and which emails and notifications go out. |
| `set_domain` | Serves the help center on a domain such as help.acme.com, or takes it off. |
| `invite_person` | Emails someone an invitation to the team. |
| `update_member` | Changes a member's role or the person's own name, or lets in or turns down someone who asked to join. |
| `remove_member` | Removes a member, or takes back an invitation. |
| `update_team` | Renames the team, which is the company's name in Cactus, or sets its email domains and whether people there join at once. |

## Public help-center servers

Every product's public help center has its own server, with no sign-in: `https://mcp.heycactus.ai/p/<slug>/mcp`. Cactus's own help center is `https://mcp.heycactus.ai/p/cactus/mcp`.

It offers 6 tools:

| Tool | What it does |
|---|---|
| `ask` | Answers a question about the product, from its public help. |
| `contact_team` | Sends the person's message to the team behind this product, as a customer. |
| `search` | Finds help pages by words or meaning. |
| `fetch` | Reads one help page or one week of the changelog in full. |
| `list_pages` | Lists the help pages by topic, in reading order. |
| `get_changelog` | Shows what shipped, by week, newest first, twelve weeks at a time. |

`contact_team` opens a conversation in the team's Inbox, and the team answers by email.

## Links

- Website: [https://heycactus.ai](https://heycactus.ai/?utm_source=github.com&utm_medium=referral&utm_campaign=cactus-mcp-readme)
- MCP: [https://heycactus.ai/mcp](https://heycactus.ai/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=cactus-mcp-readme)
- Team server card: https://mcp.heycactus.ai/.well-known/mcp/server-card.json
- Cactus help center server card: https://cactus.heycactus.ai/.well-known/mcp/server-card.json
- Privacy: https://heycactus.ai/privacy
- Terms: https://heycactus.ai/terms
- Support: support@heycactus.ai

The files in this repository are under the MIT license.
