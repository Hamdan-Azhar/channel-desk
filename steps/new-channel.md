# new-channel - set up a channel, or add a platform to one

One job: turn what the owner says about their channel into files every later step can read.

## Inputs
- Working: the owner's answers; anything that already exists (old captions, account pages, brand images)
- Reference: `../_templates/channel/`, `../_templates/platform.md`
- Reference: `../_shared/platforms/<platform>.md`, only for the platforms in use
- Reference: `../_shared/safety.md`
- Reference: `../_shared/new-accounts.md`, only if an account has to be made

Do NOT load: other channels, `../examples/` beyond a quick look at the shape.

## Process
1. Ask a few questions at a time, and only what the files need:
   - What is the channel about, now and later? Who is it for, and what do they get from it?
   - Which platforms are in use today, and which are only a wish? Which kinds of post does each get?
   - What must every post have, and what must never appear?
   - Who says yes before something goes out? Who holds the sign-ins?
   - Where do videos and pictures come from, and where are finished ones stored?
   - How bold may ideas be? What would be going too far?
2. Copy `_templates/channel/` to `channels/<channel>/` and fill `CONTEXT.md` and `RULES.md`. Use the owner's own words where you can.
3. For each platform, copy `_templates/platform.md` to `platforms/<platform>.md`. Put every text that gets pasted into a
   platform in a code block, and count it against the limit.
4. For a new account, follow `new-accounts.md`: name, handle, email, pictures. The owner creates the account and signs in; you never do.
5. Leave unknown fields empty, and list them for the owner.

## Outputs
- `channels/<channel>/` with `CONTEXT.md`, `RULES.md` and one file per platform

## Check
The owner reads `CONTEXT.md` and `RULES.md` and says they are right.
