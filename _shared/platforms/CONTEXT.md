# Platform limits - one file per platform

One job: hold which post types each platform takes and what it allows, with the date it was checked and where it was read.
Also what a new account there needs: handle, profile pictures, and when it can earn.

| File | video | short-video | image | carousel | text | thread | story | link |
|---|---|---|---|---|---|---|---|---|
| [youtube.md](youtube.md) | yes | yes | yes | yes | yes | no | no | ? |
| [instagram.md](instagram.md) | as a Reel | yes | yes | yes | no | no | yes | in a story |
| [facebook.md](facebook.md) (Page) | yes | yes | yes | yes | yes | no | yes | yes |
| [tiktok.md](tiktok.md) | yes | yes | yes | yes | ? | no | ? | no |
| [x.md](x.md) | yes | yes | yes | up to 4 | yes | yes | no | yes |
| [linkedin.md](linkedin.md) | yes | yes | yes | yes | yes | no | no | yes |
| [threads.md](threads.md) | yes | yes | yes | yes | yes | yes | no | yes |
| [snapchat.md](snapchat.md) | up to 5 minutes | yes | in a story | no | no | no | yes | in a story or Spotlight |

`?` means not confirmed. `no` means the official pages we read describe no such type. The details are in each file, and the file wins if this table disagrees.
What each type is: [post-types](../post-types.md).

## How to read them
- Open only the files of platforms the post goes to.
- Every number has a source. Most come from official pages. The few that don't are marked.
- **App and API can differ.** Several platforms publish exact limits only for their API. Those lines say "API". The app may allow more or less: the upload screen decides.
- A source marked "read as a search engine's copy" could not be opened itself. Open it before relying on the number.
- "Not confirmed" means what it says. Don't turn it into a rule.

## When a number is wrong
Fix it in the platform's file, change its date, and give the source. To add a platform, copy `_templates/platform-reference.md`, and add a row above.

## Check
Every number names a source, and the file's date is the day somebody opened that source.
