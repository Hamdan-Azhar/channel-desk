---
type: post
post_type:            # video | short-video | image | carousel | text | thread | story | link
status: draft         # draft | ready | closed | dropped
platforms: []         # e.g. [youtube, instagram]
when:                 # planned date and time, in the channel's time zone
---

# {Title}

From the idea: {link, or none}

## Media
{What each type needs is in `_shared/post-types.md`. For a text or a thread without pictures, write "None: words only." and remove the tables.}

One row per file, in the order they are shown:

| # | File | Size and shape | Length | What it shows (alt text for a picture) |
|---|---|---|---|---|
| 1 | `{name}` | {32 MB · 1080×1920} | {0:58, or none} | {…} |

| | |
|---|---|
| Stored | {this folder for pictures; for a video, where, in words or a link} |
| Checksum | {sha256, if you can} |
| Cover | {`cover.jpg` for a video; otherwise none} |
| Captions | {video only: burned in, a separate .srt, or none} |
| Language | {of the voice and of words in the picture} |
| Made with | {any tool} |
| AI made | {pictures, voice, music, or nothing} |

## {Platform}
{One section per platform listed above. Every text gets a label and a code block, ready to copy. Use the labels this type needs, and remove the rest.
If this platform gets another form, start with "As: {type}".}

Title:
```
{video on platforms that have one}
```
Caption:
```
{video, short-video, image, carousel}
```
Text:
```
{text, link: the whole post}
```
Link:
```
{link, story: the full address, opened and checked}
```
Part 1 of {n}:
```
{thread: one block per part, in order}
```
Words on frame 1:
```
{story: one block per frame}
```

## Settings that differ
{Only where this post leaves the defaults in `platforms/` or a rule in `RULES.md`, with the reason.}

## Must keep
- {credits and lines that have to be in the text, and on which platforms}

## Check on the day
- {a fact, link or date that may have changed by then}

## Notes
{First lines not used, doubts, ideas for the pinned comment.}
