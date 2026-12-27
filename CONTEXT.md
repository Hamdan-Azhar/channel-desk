# How the desk works: the records, their state, and the order of work

A record library. The unit is a **post**: one piece of any type (a video, a picture, a carousel, a text, a thread, a story, a
link) going out on one or more platforms. Posts sit inside channels.

The flow in one line: an idea is picked, its media arrives if it needs any, the post is written, the owner says yes, it goes
out, and a record says where.

## Inside a channel

```
channels/<channel>/
├─ CONTEXT.md               who this channel is, for whom, who decides
├─ RULES.md                 what every post keeps, what it never does, and where there is room to play
├─ assets/                  profile picture, banners, cover templates
├─ platforms/<platform>.md  the account there: profile texts, settings for every post, how it is posted, notes
├─ ideas/<slug>.md          one idea each; nothing here is a promise
└─ posts/<NNN>-<slug>/
   ├─ post.md               its type, its media, and every platform's text on one page
   ├─ 01.jpg, 02.jpg, …     pictures, in the order they are shown; videos are stored elsewhere
   ├─ cover.jpg             for a video; cover-<platform>.jpg where one needs its own
   ├─ approval.md           the owner's yes, and to exactly what
   └─ records/<platform>.md what happened there: started, posted, link
```

Every file starts as a copy from `_templates/`. Make a file when there is something to put in it, not before.

## Post types

`post_type:` at the top of `post.md` is one of `video`, `short-video`, `image`, `carousel`, `text`, `thread`, `story`, `link`.
[post-types](_shared/post-types.md) says what each one is and what media and texts it needs. Each platform's file says whether it takes that type.

One post has one type. If a platform gets the same piece in another form, its section in `post.md` starts with `As: <type>`.
A piece that needs different media and different words there is a post of its own.

## Status words

Each status is one `status:` line at the top of the file it describes, and nowhere else.

| File | Words |
|---|---|
| channel `CONTEXT.md` | `active`, `paused`, `closed` |
| `platforms/<platform>.md` | `planned`, `on`, `paused`, `off` |
| `ideas/<slug>.md` | `new`, `picked`, `parked`, `used`, `dropped` |
| `post.md` | `draft`, `ready` (checked, waiting for the owner or going out), `closed` (out on every platform it lists), `dropped` |
| `records/<platform>.md` | `started`, `posted`, `failed` (it certainly did not go out), `unknown` (it may have), `removed` (taken down; a story that ran out by itself stays `posted`) |

**Where one platform stands**, for a post that lists it under `platforms:`

1. It has a record: the record's status.
2. No record, but `approval.md` names it and still fits: approved, not started.
3. Neither: waiting for approval.

All statuses at once, from this folder: `grep -rE --include='*.md' '^(status|post_type|when):' channels`

## Which rule wins

The platform's own limits, then the channel's `RULES.md`, then its `platforms/<platform>.md`, then `post.md`. The later, more
exact file wins on taste and habit. Nothing wins over a platform's limits or [safety](_shared/safety.md). Write the reason next to an exception.

## Names

- Folders and files are lower case with dashes: `teaspoon-observatory`, `003-why-tea-leaves-gather`.
- A post's number is the highest so far plus one. Its folder never changes name, even if the title does.
- Platforms are always written as in `_shared/platforms/`: `youtube`, `instagram`, `tiktok`, `facebook`, `x`, `linkedin`, `threads`, `snapchat`.
- Dates are `2031-05-04 18:00`, in the time zone the channel's `CONTEXT.md` names.

## Where this differs from plain ICM, on purpose

- **Steps are files in `steps/`, not folders with an `output/`.** Everything about a post stays in the post's own folder.
- **No generated index.** Several agents may work on separate branches, and one shared index would conflict in each. The line above prints it fresh.
- **State per platform.** One post can be out in one place and waiting in another, so a single status line could not tell the truth.
