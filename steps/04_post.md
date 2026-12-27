# 04_post - send it out once, and write down what happened

One job: get the approved post out on each platform, exactly once, with a record.

## Inputs
- Working: `post.md`, `approval.md`, and `records/` if it exists
- Reference: the channel's `platforms/<platform>.md`, for `posted_by:` and the settings
- Reference: `../_templates/record.md`

Do NOT load: other posts.

## Process
For each approved platform, one at a time:

1. Look for a record. `posted` means stop. `started` or `unknown` means look at the platform first.
2. Compare the texts, cover and video with the approved version. Any difference goes back to 03.
3. Copy `_templates/record.md` to `records/<platform>.md` with `status: started`, and save it where others can see it (commit and push, if the desk is in git).
4. Post the way `posted_by:` says:
   - `person`: give them the file, the cover, each text in its own block and the settings, in the order the screen asks for them.
   - `scheduler` or `api`: use the tool the owner set up. It has its own sign-in; this desk only gives it the text. Check that it is signed in to the
     channel's account, not a private one.
5. Write the result: the link and the time, or what went wrong. If you can't tell, write `unknown`.
6. Do what comes after: pin a comment, link a related video, switch automatic captions off.

A failure on one platform does not stop the others.

## Outputs
- `records/<platform>.md` for each approved platform

## Check
Someone opened each link while signed out and saw the right video under the right account.
