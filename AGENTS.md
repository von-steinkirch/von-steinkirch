# AGENTS.md

GitHub profile README for von-steinkirch. Make localized edits to `README.md`; commit or push only when she asks.

## Commit hash and message rule

- Commit messages never mention Claude or any AI: no `Co-Authored-By` trailer, no "Generated with" line.
- The first 7 characters of every commit hash may only be `0`, `1`, `3` or `7` (e.g. `3000307`). After
  committing (or amending), find a committer date that gives such a hash, then amend once with it:

  ```sh
  date=$(python3 - <<'PY'
  import hashlib, re, subprocess
  raw = subprocess.check_output(["git", "cat-file", "commit", "HEAD"])
  m = re.search(rb"^committer .* (\d+) ([+-]\d{4})$", raw, re.M)
  base = int(m.group(1))
  for d in range(2_000_000):
      for t in (base - d, base + d):
          body = raw[:m.start(1)] + str(t).encode() + raw[m.end(1):]
          if set(hashlib.sha1(b"commit %d\0" % len(body) + body).hexdigest()[:7]) <= set("0137"):
              print(t, m.group(2).decode()); raise SystemExit
  PY
  )
  GIT_COMMITTER_DATE="$date" git commit --amend --no-edit --no-verify
  git log -1 --format=%h   # check: only 0, 1, 3, 7
  ```

  The final amend changes only the committer date, so skipping the hook there is fine; the first commit
  still runs it.

## README style for Marina

When editing a README for Marina's public projects or profiles, use these conventions while preserving project meaning, required notices, and generated or upstream content:

- Put one fitting emoji in the top-level title, alongside the project or page name.
- Add a useful index near the top with links to the main sections, and keep it in sync with headings.
- Separate major sections with a horizontal rule (`---`).
- Use `<br>` for intentional spacing throughout, including around callouts, examples, and section transitions. Do not put it inside code blocks or where it breaks lists, tables, or badges.
- Use GitHub callouts such as `> [!NOTE]`, `> [!IMPORTANT]`, `> [!WARNING]`, and `> [!TIP]` when useful. Keep them concise.
- Keep headings descriptive, relative links valid, and code fences labeled with their language when known.
- Apply the style to README edits; do not rewrite large or upstream READMEs wholesale unless Marina asks.


When Marina adds an article to the monthly TIP or publishes a new article, follow [the monthly profile article TIP skill](.agents/skills/monthly-profile-article-tip/SKILL.md).
