# Instagram: limits and habits

Checked 2026-12-27. Limits change often: before relying on a number for something that matters, open its source.

## Post types

| Type | Taken? | Called here, and what it needs | Source |
|---|---|---|---|
| video | as a Reel | the API has no other type for a single video | [1] |
| short-video | yes | a Reel | [1] |
| image | yes | one picture with a caption | [1] |
| carousel | yes | up to 20 pictures, videos or both (API); Reels cannot be in one | [3], [1] |
| text | no | every post needs a picture or a video | [1] |
| thread | no | | |
| story | yes | one picture or video; it is gone after 24 hours | [1] |
| link | only in a story | with the Link sticker, added by hand in the app: the API cannot add it | [5], [1] |

## Limits

| What | Limit | Source |
|---|---|---|
| Caption | 2,200 characters and 20 @ mentions (API) | [1] |
| Hashtags | 5 in the app, announced December 2025; the API page still says 30. **Use 5 at most** | [2], a news site quoting Instagram; [1] |
| Reel length | 3 seconds to 15 minutes (API) | [1] |
| Reel file size | 300 MB (API) | [1] |
| Reel shape | 9:16 recommended; at most 1920 pixels wide (API) | [1] |
| Reel file | H.264 or HEVC, 23 to 60 frames a second, up to 25 Mbps; AAC sound (API) | [1] |
| Reel cover | JPEG, up to 8 MB, 9:16 recommended (API) | [1] |
| Picture | JPEG, up to 8 MB, between 4:5 and 1.91:1, 320 to 1440 pixels wide (API) | [1] |
| Story video | 3 to 60 seconds, up to 100 MB, 9:16 recommended (API) | [1] |
| Story picture | JPEG, up to 8 MB, 9:16 recommended (API) | [1] |

## Good to know
- Every picture in a carousel is cropped to the shape of the first one; the default is 1:1 [3].
- Alt text can be sent through the API for pictures, not for Reels or stories [1].
- New accounts don't get the Link sticker at once [5].
- Posting through the API needs a professional account [3].
- The API pages give the daily limit as 100 posts in one place and 50 in another. Plan with 50 [3].

## Made with AI
- Meta asks people to say when realistic content was made with AI, and labels what it detects. Realistic AI content without a label can lose its place in recommendations [4].

## Not confirmed
- Whether a web address in a caption can be tapped. No official page on it was read. Don't build a post on it.
- The app's own limits for Reel length and for pictures in a carousel. The numbers above are the API's.
- How the profile grid crops a cover. Keep faces and words near the middle, and look at the preview.

## Sources
1. [Instagram API: media](https://developers.facebook.com/documentation/instagram-platform/instagram-graph-api/reference/ig-user/media)
2. [Social Media Today: new limits on hashtags](https://www.socialmediatoday.com/news/instagrams-implementing-new-limits-on-hashtag-use/808309/) (not an official page)
3. [Instagram API: publishing](https://developers.facebook.com/documentation/instagram-platform/content-publishing)
4. [Meta: labelling AI-generated content](https://about.fb.com/news/2024/04/metas-approach-to-labeling-ai-generated-content-and-manipulated-media/)
5. [Instagram: links in stories](https://about.instagram.com/blog/announcements/expanding-sharing-links-in-stories-to-everyone)
