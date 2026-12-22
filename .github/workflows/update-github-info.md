---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
strict: true
engine: gemini
model: gemini-3.5-flash-lite
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch:
safe-outputs:
  threat-detection: false
  create-pull-request:
    base-branch: main
    draft: false
    fallback-as-issue: false
    allowed-files:
      - site/content/github-info.md
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making changes.

Use these sources:
- Mona's notes: `notes/mona-notes.md`
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Use web-fetch to retrieve the GitHub Blog, GitHub Changelog, and Awesome Copilot workflows pages. Update `site/content/github-info.md` with concise, practical updates for readers and include source context whenever content comes from the GitHub Blog, GitHub Changelog, or Awesome Copilot workflows.

Open a pull request for Mona to review. Use a pull request title that mentions Mona or GitHub Info. Do not write directly to `main`; use `safe-outputs` with `create-pull-request` so the changes are proposed through a pull request.
