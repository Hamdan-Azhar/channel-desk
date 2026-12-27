# Facebook: limits and habits (a Page)

Checked 2026-12-27. Limits change often: before relying on a number for something that matters, open its source.

## Post types

| Type | Taken? | Called here, and what it needs | Source |
|---|---|---|---|
| video | yes | a video on the Page | [2] |
| short-video | yes | a Reel | [1] |
| image | yes | a photo post | [3] |
| carousel | yes | a post with several photos | [3] |
| text | yes | a post with words only | [2] |
| thread | no | | |
| story | yes | a photo or a video, 9:16 | [4] |
| link | yes | a text with a link; the API has its own field for the address | [2] |

## Limits

| What | Limit | Source |
|---|---|---|
| Reel length | 3 to 90 seconds (API) | [1] |
| A Reel also shown as a story | 60 seconds at most (API) | [1] |
| Reel shape and size | 9:16; 1080×1920 recommended, at least 540×960 (API) | [1] |
| Reel frame rate | 24 to 60, fixed (API) | [1] |
| Reels a day | 30 in 24 hours (API) | [1] |
| Photo | JPEG, PNG, GIF, BMP or TIFF, up to 10 MB; PNG better under 1 MB (API) | [3] |
| Story photo | the same as a photo (API) | [4] |
| Story video | 3 to 60 seconds, 9:16, 1080×1920 recommended, at least 540×960 (API) | [4] |

## Good to know
- The Reels API posts to Pages only, not to personal profiles [1].
- A photo or video used in an earlier post cannot be used again for a story through the API [4].
- A Reel posted to a Page through the API is always public [1].

## Made with AI
- The same rules as Instagram: see "Made with AI" in [instagram.md](instagram.md).

## Not confirmed
- How long a text may be, for any type, and how many photos fit in one post. The API pages give no number.
- Length and size of a video that is not a Reel, and how long a Reel may be when posted in the app. Read the upload screen.

## Sources
1. [Reels publishing API](https://developers.facebook.com/documentation/video-api/guides/reels-publishing)
2. [Pages API: posts](https://developers.facebook.com/documentation/pages-api/posts)
3. [Page photos](https://developers.facebook.com/docs/graph-api/reference/page/photos)
4. [Page stories API](https://developers.facebook.com/documentation/video-api/page-stories-api)
