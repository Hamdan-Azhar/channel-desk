# 02_write - turn a finished video into posts

One job: write one page that holds everything a person needs to post this video everywhere it goes.

## Inputs
- Working: the finished video, or a link to it, and what its maker says about it (below)
- Working: the idea it came from, if there is one
- Reference: the channel's `RULES.md` and its `platforms/<platform>.md` for each platform that is `on`
- Reference: `../_shared/platforms/<platform>.md` for the same platforms

Do NOT load: files of platforms that are not `on`; other posts, except the last one or two for tone.

**What to ask the maker for**, whatever tool made the video: the file and where it is stored; length, size and shape; whether captions are burned
in; language; which parts AI made; credits and licences that must be shown; facts that may be out of date by posting day.

## Process
1. Watch the video, or look at frames across it, before writing a word. If you can't, say so in the notes.
2. Copy `_templates/post.md` to `channels/<channel>/posts/<NNN>-<slug>/post.md` and fill the Video table.
3. Check the file against each platform: length, size, shape. If it doesn't fit, say so and ask for another version. This desk does not edit videos.
4. Write the first line first. Write three, keep the best, and put the other two under Notes.
5. Write for each platform by itself. Share one text only where the same words really work.
6. Choose the cover, and look at it at phone size.
7. Fill "Check on the day" and "Must keep".
8. Count characters the way each platform counts them. Set `status: ready`.

## Outputs
- `channels/<channel>/posts/<NNN>-<slug>/post.md` and its cover

## Check
Every text is within its platform's limit, every "Must keep" line is in every text that needs it, and the file fits every platform listed. One miss keeps the post at `draft`.
