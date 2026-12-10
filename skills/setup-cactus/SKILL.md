---
name: setup-cactus
description: Set up Cactus for a team's repository from an MCP client. Use it when someone wants to create a product, connect GitHub or another source, choose repositories, follow the first build, or add the Messenger.
---

Set up Cactus in the order the app uses. Ask for one thing at a time, and carry on as soon as the person answers.

1. Call `get_setup` first. It says where setup stands for each of the team's products, the next step, and the tools that take it. Call it again every few seconds while the person takes a step in the browser, until that step shows done.

2. If the team has no product, call `create_product` with the name the product's users know. Only a teamspace owner can create a product. The result gives its ref and the address its help site will have.

3. Connect the code with `connect_source`, source `github`. It returns a link and the words to give the person. Give them the link and those words. If GitHub asks them to log in first, that is expected. Call `get_setup` until GitHub shows connected.

4. Call `connect_source` again with source `github` to read the repositories Cactus can see. Ask the person which repository or repositories hold the product's code, once. Save them with `choose`, source `github`, and the ids of their options in `picked`. Saving a new set starts the product's build.

5. Follow the build with `get_build`. Pass `wait: true` to wait up to 50 seconds for the next page or stage. Call it again each time it answers, until the first page is published. Tell the person the stage in its own words. Do not promise a time.

6. If the build stops, give the person the reason as it is written. Offer to choose the repositories again with `choose`. If it stops again, tell them to write to support@heycactus.ai.

7. Once the first page is published, offer each setup step that is not done, once each and in order. `get_setup` names the tools. Sources can be `slack`, `discord`, `atlassian`, `intercom`, or `help_pages`. For `help_pages`, pass the address of the help pages in `address`. Settle the product's sites with `choose`, source `sites`. Each site takes a role of `marketing`, `app`, `docs`, or `help`, or `declined: true`.

8. When the person wants the Messenger, call `get_messenger_install` with the site's framework: `script`, `webflow`, `wordpress`, `react`, `svelte`, `vue`, or `next`. Make the change in the site's code. If they turn it down for now, call it with `later: true`. The setup page keeps the Messenger for them to add later.

Setup never asks for a logo, a color, or a font. Cactus reads the brand from the product's website on its own. GitHub and Slack are connected for the whole team, so only call `disconnect_source` when the person asks, and tell them that disconnecting either ends it for every product.
