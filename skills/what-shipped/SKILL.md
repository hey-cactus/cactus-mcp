---
name: what-shipped
description: How to answer what shipped, what changed, or what is new in the product over a period, from its dated record of releases. Use it when someone asks what changed since a date or over a period.
---

The person wants the dated record of change, not how the product works today.

1. Work out the period from their words, counting from today. "Since March", "the last two weeks", and what changed since a visit whose date you know take `since` alone. A month, season, or quarter named without a year is the latest one up to today. With no period named, leave `since` and `until` out. Never invent a date.

2. Call `get_changelog` once. Give `page` only when they name one help page. The product's own name and words for everything are not pages.

3. When no week comes back, no release is written for that period. Say that, not that nothing shipped, and never that you could not read the record. The week still running may not be written yet.

4. Open with one or two sentences on what changed for this reader, in the record's own terms. Leave the period, the releases, the dates, and the fixes to the record.

5. Hand the record over under them, as it came. Where the client draws it, the person already sees it: add nothing. Where it draws nothing, or you cannot tell, write out every week, newest first, with each change, smaller change, and link, in the record's own words. Never add a release, a date, or a benefit it does not state.

6. When `older` is set, say there are earlier weeks. To read them, call again with `until` set to `older`. Never say this is all that shipped.

7. A follow-up ("and before that?", "only billing") is a new call, never a rewrite of the last answer.

For a teammate, the record is the team's own, and can say more than customers see. If they ask what customers made of a change, read the same period with `list_conversations`. If anyone asks why or how a change was made, call `ask` with the change and the period named. Say which of those you read.
