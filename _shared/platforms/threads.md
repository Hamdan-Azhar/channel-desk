# Threads: limits and habits

Checked 2026-12-27. Limits change often: before relying on a number for something that matters, open its source.

## Post types

| Type | Taken? | Called here, and what it needs | Source |
|---|---|---|---|
| video | yes | a post with one video | [1] |
| short-video | yes | the same | [1] |
| image | yes | a post with one picture | [1] |
| carousel | yes | 2 to 20 pictures, videos or both (API) | [1] |
| text | yes | a post | [1] |
| thread | yes | a post, then replies to it from the same account; through the API, each part names the post it answers | [5] |
| story | no | the nearest is a "ghost post": words only, put away after 24 hours (API) | [3] |
| link | yes | a post with words only; the first address in it becomes the preview (API) | [2] |

## Limits

| What | Limit | Source |
|---|---|---|
| Post text | 500 characters; an emoji counts as its UTF-8 bytes, so 4 or more for most (API) | [1], [2] |
| Longer text | an attached text of up to 10,000 characters, on a post with words only (API) | [4] |
| Links | 5 different ones in a post at most; more, and it fails (API) | [2] |
| Topic tag | 1 to 50 characters (API) | [2] |
| Picture | JPEG or PNG, up to 8 MB, at least 320 pixels wide, up to 10:1 (API) | [1] |
| Video length | up to 5 minutes (API) | [1] |
| Video file size | 1 GB (API) | [1] |
| Video shape | 9:16 recommended (API) | [1] |
| Video file | H.264 or HEVC, 23 to 60 frames a second, up to 100 Mbps; AAC sound (API) | [1] |
| Posts | 250 in 24 hours; a carousel counts as one (API) | [1] |
| Replies | 1,000 in 24 hours (API) | [1] |

## Made with AI
- The API has a setting that marks a post as made with AI [2].
- Meta's newsroom page names Instagram and Facebook ([instagram.md](instagram.md)). Whether it covers Threads in the same way is not confirmed.

## Sources
1. [Threads API: overview](https://developers.facebook.com/documentation/threads/overview)
2. [Threads API: posts](https://developers.facebook.com/documentation/threads/posts)
3. [Threads API: ghost posts](https://developers.facebook.com/documentation/threads/create-posts/ghost-posts)
4. [Threads API: text attachments](https://developers.facebook.com/documentation/threads/create-posts/text-attachments)
5. [Threads API: publishing reference](https://developers.facebook.com/documentation/threads/reference/publishing)
