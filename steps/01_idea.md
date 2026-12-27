# 01_idea - find something worth making

One job: write down ideas the owner can say yes or no to in a few seconds each.

## Inputs
- Working: what the owner asked for; the channel's `ideas/`
- Reference: the channel's `CONTEXT.md` and `RULES.md` (above all "Room to play")
- Reference: `../_shared/creative.md`, and `../_shared/post-types.md` for the forms an idea can take

Do NOT load: old posts one by one. Their folder names show what has been done.

## Process
1. Read the titles in `ideas/`, so you don't offer the same thing twice.
2. Go wide first: at least ten rough ideas, from at least three different ways in `creative.md`. Nobody sees this list.
3. Keep the three to five that differ most from each other. Include one that feels slightly too strange, and don't make them all the same post type.
4. Copy `_templates/idea.md` for each one kept.
5. Mark every fact an idea leans on as checked or not checked.

This step is free. Nothing here goes public, so no approval is needed to write, combine or rewrite an idea.

## Outputs
- `channels/<channel>/ideas/<slug>.md`, with `status: new`

## Check
The owner picks. A picked idea becomes `status: picked`, and it goes to whoever makes its video or pictures. A text post or a thread can go straight to [02_write](02_write.md). The rest become `parked` or `dropped`, with the reason in one line.
