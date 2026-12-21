# Cactus MCP server

**Writes and updates your help center from your code, and answers your customers and their agents.**

[Cactus](https://heycactus.ai/?utm_source=github.com&utm_medium=referral&utm_campaign=cactus-mcp-readme) learns your product from the code and explains it to anyone who asks: your customers, your team, and the AI agents working for them.

- **Help center.** Written from your code, on your own domain, and updated when you ship.
- **Messenger.** A chat for your site that answers customers and brings in your team when it should.
- **MCP server.** Your customers' agents can ask how your product works. Yours can set Cactus up and run it.
- **Changelog.** What you shipped, written up for the people who use it.
- **Inbox.** Every conversation in one place, for you to read, answer or hand over.

New here? Connect Cactus and say "Set up Cactus for my product." Free for 14 days, no card.

Moving from Intercom or Mintlify? Sign up by January 31, 2027 for extra perks and free migration support.

This repository holds no server code. It lists Cactus's hosted MCP server: how to connect, the tools it offers, and the manifests that plugin and MCP directories read.

## Connect

- Server: `https://mcp.heycactus.ai/mcp`
- Transport: Streamable HTTP
- Sign-in: OAuth 2.0 with your Cactus account (Google or GitHub). Dynamic client registration and client ID metadata documents are supported, with PKCE (S256).
- Scopes: `cactus:read` reads products, help pages, the product map, the timeline, and conversations. `cactus:ask` runs answers and changes rules, pages, settings, the team, and the Inbox. `cactus:setup` sets up Cactus.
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

The team server at `https://mcp.heycactus.ai/mcp` offers 29 tools. Every tool carries MCP annotations. The tables below group them by what they can do.

### Read-only tools

These change nothing.

| Tool | What it does |
|---|---|
| `list_products` | Lists the team's products, each with its ref, name, active state, and help site. |
| `search_help` | Searches the product's help pages and returns the best matches with the passage that matched. |
| `read_page` | Reads one help page in full by its slug. |
| `list_topics` | Lists the help site's topics in reading order, with page counts. |
| `product_map` | Reads the whole help site as one map: topics, pages, parent pages, related pages, and links. |
| `read_timeline` | Reads what shipped, one written release a week, newest first, with links to the pages that explain each change. |
| `search` | Searches help pages, and for a teammate past conversations, and returns ids for `fetch`. |
| `fetch` | Reads one `search` result in full by its id. |
| `rules` | Reads every writing rule in force for the product. |
| `plan` | Reads the team's plan, its answers this period, and any visitor given links or a pause instead. |
| `search_conversations` | Searches the product's conversations by status, age, or words. |
| `read_conversation` | Reads one conversation with its messages, channel, and status. |
| `get_setup` | Reads where setup stands for each product, with the next step and the tools that take it. |
| `get_build` | Reads the latest build's stage and published page count, with an optional wait of up to 50 seconds. |
| `get_messenger_install` | Reads the Messenger install snippet and the instructions for a site's framework. |

### Write and action tools

These change the active product, create something, or start an action.

| Tool | What it does |
|---|---|
| `switch_product` | Makes one of the team's products the one every other tool acts on. |
| `ask` | Runs a full Cactus answer on a question against the team's help, code, and conversations. It waits up to about four minutes and can resume a long turn. |
| `create_product` | Creates a product on the team, named after the product in the code. Only a teamspace owner can. |
| `connect_source` | Connects GitHub, Slack, Discord, Atlassian, Intercom, or help pages, and returns the link the person opens. |

### Destructive tools

The MCP marks these destructive because each can change or remove something that already exists.

| Tool | What it does |
|---|---|
| `add_rule` | Records a writing rule a member stated or approved, and lists the pages it changes. |
| `retire_rule` | Stops applying a rule and edits the pages it was written into so they no longer follow it. |
| `update_page` | Updates help pages now, in place, with every rule in force. |
| `rebuild_docs` | Builds the whole help again, or writes one page again from its code. |
| `keep_page_internal` | Takes a page off the public help site so only the team reads it. |
| `settings` | Changes the product's settings, as a member can in the app. |
| `team` | Shows the team and changes its members, invitations, join policy, domains, name, or plan. Only the owner may change it. |
| `inbox` | Resolves, reopens, escalates, claims, or replies to a conversation, and corrects or retires what Cactus remembers about the person. |
| `choose` | Settles the repositories Cactus reads or the product's sites. A new repository set replaces the old one and starts a build. |
| `disconnect_source` | Stops Cactus using a source at once. GitHub and Slack are connected for the whole team, so disconnecting either ends it for every product. |

## Public help-center servers

Every product's public help center has its own server, with no sign-in: `https://mcp.heycactus.ai/p/<slug>/mcp`. Cactus's own help center is `https://mcp.heycactus.ai/p/cactus/mcp`.

It offers 9 tools:

| Tool | What it does |
|---|---|
| `search_help` | Searches the help pages. |
| `read_page` | Reads one help page in full by its slug. |
| `list_topics` | Lists the help site's topics in reading order. |
| `product_map` | Reads the whole help site as one map. |
| `read_timeline` | Reads what shipped, week by week. |
| `search` | Searches help pages and returns ids for `fetch`. |
| `fetch` | Reads one `search` result in full by its id. |
| `ask_help` | Answers a question the way the help center answers a visitor, from what the help site publishes. |
| `contact_team` | Sends the team a message with the person's email, and the team's reply reaches that email. |

`ask_help` starts from the published help pages and reads the product map, the code index, and the code when those fall short. `contact_team` opens a conversation the team is alerted to.

## Links

- Website: [https://heycactus.ai](https://heycactus.ai/?utm_source=github.com&utm_medium=referral&utm_campaign=cactus-mcp-readme)
- MCP: [https://heycactus.ai/mcp](https://heycactus.ai/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=cactus-mcp-readme)
- Team server card: https://mcp.heycactus.ai/.well-known/mcp/server-card.json
- Cactus help center server card: https://cactus.heycactus.ai/.well-known/mcp/server-card.json
- Privacy: https://heycactus.ai/privacy
- Terms: https://heycactus.ai/terms
- Support: support@heycactus.ai

The files in this repository are under the MIT license.
