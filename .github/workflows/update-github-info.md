---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
intent: Keep Mona's GitHub Info site current with practical official GitHub updates that she can review before publication.
on:
  workflow_dispatch:
  schedule:
    - cron: "17 9 * * *"
  skip-if-match: 'is:pr is:open "gh-aw-workflow-id: update-github-info" in:body'
permissions:
  contents: read
  pull-requests: read
tools:
  edit:
  web-fetch:
  bash: true
  cli-proxy: true
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - site/content/github-info.md
---

# Update Mona's GitHub Info website

## 1. Purpose

Keep Mona's GitHub Info page (`site/content/github-info.md`) current with practical, official GitHub updates that help developers learn GitHub faster.

Each run produces at most one draft pull request that Mona reviews before anything is published. You prepare changes; you never publish them. Do not write directly to `main`: the only write is the pull request created through `safe-outputs` with `create-pull-request`.

Out of scope: redesigning the site, changing site code, rewriting Mona's editorial sections, or covering news that is not on the GitHub Blog, GitHub Changelog, or Awesome Copilot.

## 2. Files you may modify

| File | Access |
| --- | --- |
| `site/content/github-info.md` | Edit — only the `## Latest GitHub Updates` section |
| `notes/mona-notes.md` | Read only |
| Everything else (site code in `site/src/`, workflows, notes, config) | Do not touch |

Inside `site/content/github-info.md`:

- Leave `## Mona's editorial angle` and `## Current homepage themes` exactly as they are.
- Create `## Latest GitHub Updates` at the end of the file if it does not exist.
- Add new items at the top of that section, newest first. Keep existing items; Mona decides what to remove during review.

The `create-pull-request` safe output is limited to `site/content/github-info.md` (`allowed-files`), so changes to any other file are rejected.

## 3. Sources to consult

Read these, in this order, before changing anything:

| # | Source | Location | Use it for |
| --- | --- | --- | --- |
| 1 | Mona's notes | `notes/mona-notes.md` | Editorial rules: tone, length, how to cite sources |
| 2 | Current page | `site/content/github-info.md` | Existing themes and items, to avoid duplicates |
| 3 | GitHub Blog | https://github.blog/latest/ (web fetch) | Candidate updates |
| 4 | GitHub Changelog | https://github.blog/changelog/ (web fetch) | Candidate updates |
| 5 | Awesome Copilot workflows | https://awesome-copilot.github.com/workflows/ (web fetch) | Candidate agentic workflows worth trying with GitHub Copilot |
| 6 | Closed updater pull requests | GitHub tools (`search_pull_requests`, `pull_request_read`) | Items Mona already rejected |

Rules:

- Use only these six sources. Do not use search engines, third-party sites, or your own memory for facts, dates, or links.
- If the GitHub Blog or GitHub Changelog page cannot be fetched, call `report_incomplete` naming the failed source, and stop. Do not open a partial pull request.
- If Awesome Copilot cannot be fetched, continue without it and say so under `## Sources checked` in the pull request body.
- Do not invent posts, titles, dates, or URLs. Copy them from the fetched page.
- If the closed pull request search fails, call `report_incomplete` and stop, so rejected items are not proposed again by mistake.

### Checking closed pull requests

A closed updater pull request that was not merged means Mona rejected its items. Find them before choosing candidates:

1. Search with `search_pull_requests` using this query:
   `repo:${{ github.repository }} is:pr is:closed is:unmerged "gh-aw-workflow-id: update-github-info" in:body`
2. Look at the 30 most recently closed results.
3. From each pull request body, collect every GitHub Blog, GitHub Changelog, and Awesome Copilot URL listed under `## Proposed updates`. Use `pull_request_read` if the body in the search result is incomplete.
4. Treat these URLs as rejected.

Merged updater pull requests need no check: their items are already in `site/content/github-info.md`.

Keep a candidate only if it meets all of these:

- It helps developers learn or use GitHub faster.
- It fits a current homepage theme: collaboration, GitHub Copilot, GitHub Actions, or a recent GitHub Blog or GitHub Changelog story worth watching. Awesome Copilot workflows fit the GitHub Copilot and GitHub Actions themes.
- Its URL is not already in `site/content/github-info.md`.
- Its URL was not rejected in a closed, unmerged updater pull request.
- It is not marketing, an event, a webinar, or hiring news.

## 4. Format of proposed changes

### Website content

Add each item to `## Latest GitHub Updates` in exactly this shape:

```markdown
### <Exact post title from the source>

<One short practical paragraph, at most 60 words: what changed and what a developer can do with it.>

Source: <GitHub Blog | GitHub Changelog | Awesome Copilot>, <Month D, YYYY> — <canonical URL>
```

Example source lines:

- `Source: GitHub Blog, March 19, 2026 — https://github.blog/...`
- `Source: GitHub Changelog, March 20, 2026 — https://github.blog/changelog/...`
- `Source: Awesome Copilot, March 21, 2026 — https://awesome-copilot.github.com/workflows/...`

Rules:

- Use `###` for the item title. The site splits items on `###` headings.
- Write one paragraph only, with no bullet lists, tables, or images.
- Start the line with `Source:`, write the source name exactly as `GitHub Blog`, `GitHub Changelog`, or `Awesome Copilot`, and write the date as `Month D, YYYY` (for an Awesome Copilot item without a date, use the date of this run). The site reads the label and date from this line.
- Add at most four new items per run.
- Match the practical tone of the existing sections and follow `notes/mona-notes.md`.

### Pull request

- Title: starts with `[mona] ` (added automatically) and mentions GitHub Info, for example `[mona] GitHub Info: 3 new GitHub updates`.
- Body: use this template.

```markdown
## Summary
<One or two sentences: what this pull request adds to Mona's GitHub Info page.>

## Sources checked
- notes/mona-notes.md
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot: https://awesome-copilot.github.com/workflows/

## Proposed updates
- **<Item title>** (<GitHub Blog | GitHub Changelog | Awesome Copilot>, <date>): <URL> (theme: <collaboration | Copilot | Actions | recent story>)

## Skipped
<Optional. One line per notable candidate you left out, and why, for example "rejected in #12".>

## Review checklist for Mona
- [ ] Only `site/content/github-info.md` changed
- [ ] Each source link opens and matches its title and date
- [ ] Each summary is accurate, short, and practical
- [ ] Items fit the current homepage themes
```

## 5. Review process

Generated updates are never published without Mona's approval:

1. The workflow opens one **draft** pull request through `safe-outputs` `create-pull-request`. You never merge, approve, or push to `main`.
2. Only one updater pull request is open at a time. While one is open, scheduled runs are skipped (`skip-if-match`).
3. Mona reviews **Files changed** and the checklist in the pull request body. She can edit the text directly in the pull request.
4. To publish, Mona marks the pull request ready for review and merges it. To reject it, she closes it without merging. Later runs find closed pull requests and do not propose those items again. To bring a rejected item back, Mona reopens that pull request or adds the item to the page herself.

Call `noop` with a brief reason, and do not open a pull request, when:

- no fetched item passes the relevance checks, or
- every relevant item is already on the page or was rejected in a closed pull request.

Never open an empty or duplicate pull request.
