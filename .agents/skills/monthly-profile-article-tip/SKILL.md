---
name: monthly-profile-article-tip
description: Keep Marina's monthly article TIP synchronized across her personal GitHub profile and organization profiles when adding a blog article.
---

# Monthly profile article TIP

Whenever Marina adds or publishes a blog article for the monthly TIP in `von-steinkirch/README.md`, update all three profile READMEs in the same work item:

- Add the article link to the matching month in the one-line `> [!TIP]` callout in `von-steinkirch/README.md`.
- Add the same month and same article link to the `> [!TIP]` callout above the actively maintained projects section in `storyteller-13-github/profile/README.md` and `future-ai-org-github/profile/README.md`.
- Keep all article links in chronological order, newest first, and keep each month's links together on one line.
- Preserve the Matrix story of the month link at the end of the storyteller-13 TIP when refreshing blog articles; do not copy that story link into von-steinkirch or future-ai-org.
- Use the canonical published URL from Marina's site. Do not guess slugs; verify them against the blog source or generated feed.
- Preserve the surrounding wording and layout. Do not add dates or emojis unless Marina requests them.
- If she asks to amend or push, amend each repository's current commit and push its main branch. Respect each repository's commit hash rule and stop if a push fails; report which repos still need pushing.

For article additions outside this README workflow, update these profiles only when Marina asks or when she requests an update to the monthly profile TIP.
