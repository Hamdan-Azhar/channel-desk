---
name: channel-desk
description: Runs the social media side of one or more channels from plain files, whatever tool made the videos. Keeps each channel's accounts, rules, ideas, post texts, approvals, posting records and results, per platform (YouTube, Instagram, TikTok, Facebook, X, LinkedIn, Threads, Snapchat). Use when a finished video needs titles, captions, a cover or a posting plan, when setting up a channel or a new platform, when looking for post ideas or experiments, when recording what was posted or how it did, or for "what is posted, what is next". Not for making or editing videos.
license: MIT
---

# Channel desk

A desk is a folder of plain files that holds everything about a channel except the videos and the sign-ins. This skill
finds the desk, or sets one up, and then follows the desk's own files.

## 1. Find the desk

A desk has an `AGENTS.md` whose first line is `# Channel desk: start here`. Look in the current folder, then its parents,
then ask the owner where it is.

**This skill's own folder is the blank template.** If it was installed as a skill, never write a channel into it: an update
would overwrite the work. Set up a desk instead.

## 2. No desk yet: set one up

1. Ask the owner where it should live. If it goes to a git host, it must be **private**: it will hold account notes and unposted plans.
2. Copy `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `CONTEXT.md`, `LICENSE`, `NOTICE`, `.gitignore`, `.gitattributes`, `steps/`, `_shared/`, `_templates/` and
   `channels/` there. `examples/` is optional.
3. Follow `steps/new-channel.md`.

## 3. Work

Open the desk's `AGENTS.md` and follow its table to one step at a time. Its four rules hold in every step.
