---
name: summary
description: List what you changed for the user's latest task in this session — one short bullet per change, in plain, everyday words. Covers the most recent request that changed something. Use only when the user invokes it by name.
---

Tell the user what you changed for their latest task, in simple words.

## What to cover

- **The task** — the user's most recent request that led to a change, plus the follow-up fixes you made for it. Skip later questions, replies that changed nothing, and earlier runs of this skill.
- **A change** — anything that lasts beyond the chat: files created, edited, or deleted; commits and pushes; installs; posts such as PR comments. Reading, searching, tests, and checks are not changes.
- **The end result** — leave out changes later undone and attempts that failed and left nothing behind.
- Use only what this session shows: don't run git or read files to find more.
- If nothing in this session changed anything, reply `No changes.` and stop.

## How to write it

- One bullet per change, grouped by what it does, not where: a rename across five files is one bullet; two unrelated fixes in one file are two.
- Each bullet is one short sentence of at most 15 words, in everyday words.
- No file names, paths, code, or internal names (functions, flags): say what the change does instead.
- Output only the bullets: no title, intro, or closing line.
