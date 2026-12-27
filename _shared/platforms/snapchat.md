# Snapchat: limits and habits (Spotlight and public stories)

Checked 2026-12-27. Limits change often: before relying on a number for something that matters, open its source.

## Post types

| Type | Taken? | Called here, and what it needs | Source |
|---|---|---|---|
| video | up to 5 minutes | the same as a short video | [1] |
| short-video | yes | a Spotlight | [1] |
| image | only in a story | | [1] |
| carousel | no | send the pictures as separate Snaps in a story | [1] |
| text | no | | |
| thread | no | | |
| story | yes | a picture or a video on the Public Profile; it stays 24 hours, or up to a week if you choose (API) | [1] |
| link | only in a story or Spotlight | as a link on the Snap (API) | [1] |

## Limits

| What | Limit | Source |
|---|---|---|
| Spotlight description | 160 characters, hashtags included (API) | [1] |
| Video length | 5 to 300 seconds (API) | [1] |
| Words drawn on a story | 1 to 250 characters on one line, no emoji (API) | [1] |
| Text on a link sticker | 40 characters on one line, no emoji (API) | [1] |
| Video shape | any; it must be vertical 9:16 if a link or a caption is added (API) | [1] |
| Video file | MP4 (API) | [1] |
| Scheduling | up to 30 days ahead (API) | [1] |

## Good to know
- The API posts to a Public Profile [1].
- A long video in a story is cut into several Snaps [1].

## Not confirmed
- Size and format of a picture for a story. The API page gives none.
- The app's own limits, and rules on labelling AI-made videos. Snapchat's help pages could not be read when this was checked.

## Sources
1. [Public Profile API: posting](https://developers.snap.com/marketing-api/Public-Profile-API/ProfileAssetManagement)
