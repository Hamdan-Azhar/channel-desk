# 02_write - write one post, whatever its type

One job: write one page that holds everything a person needs to send this post out everywhere it goes.

## Inputs
- Working: the finished media, or a link to it, and what its maker says about it (below). A text post or a thread may have none
- Working: the idea it came from, if there is one
- Reference: `../_shared/post-types.md`, for what this type needs
- Reference: the channel's `RULES.md` and its `platforms/<platform>.md` for each platform that is `on`
- Reference: `../_shared/platforms/<platform>.md` for the same platforms

Do NOT load: files of platforms that are not `on`; other posts, except the last one or two for tone.

**What to ask the maker for**, whatever tool made the media: the files, their order, and where they are stored; size and shape; which parts AI
made; credits and licences that must be shown; facts that may be out of date by posting day. For a video also its length, language, and whether
captions are burned in. Take the file its maker delivered, never a copy saved from another platform: it may carry that app's mark.

## Process
1. Settle the type. If the owner didn't say, take it from what arrived: one picture, several pictures, a video, or words alone.
2. Look at all of it before writing a word: watch the video, or frames across it; open every picture at phone size; open the link. If you
   can't, say so in the notes.
3. Copy `_templates/post.md` to `channels/<channel>/posts/<NNN>-<slug>/post.md`. Fill `post_type:` and the Media part.
4. Check the type and the files against each platform: is this type taken there, and do size, shape, length and number fit? If not, say so.
   Ask for another version, send it there in another form (`As:`), or leave that platform out. This desk does not edit media.
5. Write the first line first. Write three, keep the best, and put the other two under Notes.
6. Write for each platform by itself. Share one text only where the same words really work.
   - **Images and carousels**: write alt text for every picture. The first picture has to make sense alone.
   - **Threads**: each part makes sense by itself and stays within the limit by itself. Number them only if the channel does.
   - **Stories**: few words, away from the edges, and where the link goes.
   - **Links**: say what is behind the link, in your own words. Look at the preview it makes.
7. For a video, choose the cover, and look at it at phone size.
8. Fill "Check on the day" and "Must keep".
9. Count characters the way each platform counts them. Set `status: ready`.

## Outputs
- `channels/<channel>/posts/<NNN>-<slug>/post.md`, with its pictures and cover, if any

## Check
Every platform listed takes this type, every text and file is within its limits, every picture has alt text, and every "Must keep" line is in
every text that needs it. One miss keeps the post at `draft`.
