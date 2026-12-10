---
name: what-shipped
description: How to answer what shipped, what changed, or what is new in the product over a period, from its dated record of releases. Use it when someone asks what changed since a date or over a period.
---

The person wants the dated record of change, not a description of how the product works today. Use this skill when they ask what changed in the product over time. When they ask how to do something, answer as you normally would.

1. Work out the window from their words. A named period ("last two weeks", "since March", "in Q2") becomes `since` and `until` as ISO dates, counted from today. A month, season, or quarter named without a year is the latest one up to today. A period that runs to now, such as the last 48 hours, is `since` at now minus that period, with `until` left out. When they ask what changed since they last asked, visited, or logged in, and you know that moment, pass it as `since` and leave `until` out. With no period named, leave both out and read the newest weeks. Never invent dates. If the tool returns an error, call it again with no `since` and no `until`.

2. Call `read_timeline` once. Leave `page` out unless they named one help page. The product's own name, the product as a whole, and words for everything ("all releases", "everything") are not pages.

3. Read the result before the releases. A week with no release is a week nothing reached the product's readers in, or one not written yet. The week still running is never written. No releases in the window is not the same as nothing shipped. Say that no release is written for that window. Once `read_timeline` has returned, never tell the person you could not read the record.

4. Write the lede, and only the lede. The record lays itself out. Every release in the window is there, newest first, with its week, kind, title, summary, changes, and pages. One or two sentences say what changed for this reader over the window, in the releases' own terms. The lede does not repeat the window, a release, a date, or a fix. Never add a release, a date, or a benefit the record does not state.

5. Hand the record over. Where the client draws `read_timeline`'s view, the person already sees the record under your lede. Do not repeat it. Where the client draws nothing, or you cannot tell, give the person the markdown `read_timeline` returned, after your lede, as it came back: its headings, lists, links, and its line about older weeks.

6. When the result's `older` is set, the person can read the weeks before it. Call `read_timeline` again with `until` set to `older`. Never tell them that is all that shipped.

7. A follow-up ("and before that?", "only billing") is a new call with a moved window or a page, never a rewrite of the last answer.

On the team server, the record is the team's release, which can hold more than the public What's new shows. If the person asks what customers made of a change, and `search_conversations` is available, search the same window. If they ask why or how it was made, and `ask` is available, ask with the change and the window named. Say which of those you read. When they ask why, answer from the descriptions and say so.
