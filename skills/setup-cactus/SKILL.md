---
name: setup-cactus
description: Set up Cactus for a team's repository from an MCP client. Use it when someone wants to create a product, connect GitHub or another source, choose repositories, follow the first build, or add the Messenger.
---

Set up Cactus in the order the app uses. Ask for one thing at a time, and carry on as soon as the person answers. While setup runs, most results end with `next`, which says what to do now, and some with `say`, the words to give the person. Where `next` and this page differ, follow `next`.

1. Call `get_setup` first. While the person takes a step in the browser, call it again every few seconds, until that step shows `done` or `next` moves on.

2. If the team has no product, call `create_product`.

3. Connect the code: call `connect` with `github`, and give the person the line in `say`, with its link.

4. Once GitHub is connected, call `connect` with `github` again to read the repositories Cactus can see. Ask the person once which of them hold the product's code, and save those with `choose_repositories`.

5. Ask what to build now (the help center, the changelog, both, or neither), and whether anyone may read it or only the team. Then call `start_build` with `help_center`, `changelog`, and `public`. If it answers with a link, give it to the person, and make the same call again once they have pressed.

6. Follow the build with `get_activity` and `wait: true`. Call it again each time it answers, until the first page is published. Tell the person the stage in its own words. Do not promise a time.

7. If the build finds no code, give the person the reason as it is written, and go back to step 4. Then call `start_build` again. If it finds none a second time, tell them to write to support@heycactus.ai.

8. Once the first page is published, offer each step `get_setup` shows as not done, once each and in order, with the tools it names. Check with the person what each of its `websites` is for, and save it with `choose_sites`.

9. When the person wants the Messenger, call `get_messenger_install` and make the change in the site's code, or give them the code to add. If they turn it down for now, call `update_messenger` with `add_later: true`.

Never ask for a logo, a color, or a font. Cactus reads the brand from the product's website.
