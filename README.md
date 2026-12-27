# channel-desk

A template for running the social media side of one or more channels with any AI agent. It is made of plain files: no app,
no database, nothing to install.

It covers every kind of post: videos, short videos, images, carousels, text posts, threads, stories and links. Your videos and
pictures can come from anywhere: an AI tool, code, a camera, a friend. The desk holds everything around them, for each channel
and each platform:

- **accounts**: profile texts, settings for every post, notes on how each account behaves
- **rules**: what every post keeps, what it never does, and where an agent may play
- **ideas**: a place to be bold, where nothing goes public
- **posts**: titles, captions, threads, alt text and covers, one page per post, ready to copy
- **approvals**: your yes, in your words, for exactly one version
- **records**: what went out, where, when, and the link

It does not make videos or pictures. It does not post by itself, and it holds no passwords.

## Who it is for

Anyone who runs a channel with help from an agent, and is tired of captions in chats, links in notes, and nobody knowing what
was posted. It works for one person with one channel, and for several channels with several agents.

## Quick start

1. **Make your own copy, and keep it private.** Click **Use this template** on GitHub and choose *Private*. Or run:
   ```
   gh repo create my-desk --private --clone --template Hamdan-Azhar/channel-desk
   ```
   Your copy will hold account notes and plans that nobody has seen yet, so don't make it public.
2. **Open the folder in your agent** and say:
   > Read AGENTS.md, then set up my channel.
3. **Answer its questions.** It fills in your channel's files and lists what is still missing.
4. **When you have something to post, say so:**
   > Here is a finished video. Write its post for every platform.

   > Here are six photos. Make them a carousel.

   > Write a thread from this idea.

After that: "give me five ideas, one of them strange", "what is ready to go out?", "what is posted, and what is next?".

### Which agents

`AGENTS.md` is the entry file, and many agents read it by themselves. `CLAUDE.md` and `GEMINI.md` point Claude Code and Gemini CLI to it. For
any other agent, say "read AGENTS.md first".

You can also install it as a skill, so that your agent finds your desk from any project. Put this folder, named
`channel-desk`, where your agent keeps skills (for example `~/.claude/skills/` or `~/.agents/skills/`). The skill sets up a
desk somewhere else and never writes your channels into itself.

## What is inside

```
AGENTS.md            start here: what lives where, and where to go for each task
CONTEXT.md           how the records work, their status words, which rule wins
SKILL.md             for agents that load skills
steps/               new-channel, 01_idea, 02_write, 03_approve, 04_post
_shared/             safety, post types, ideas, new accounts, limits for 8 platforms
_templates/          blank starters for channel, platform, idea, post, approval, record
channels/            your channels (empty)
examples/            one invented channel, filled in
```

A channel, once it is running:

```
channels/my-channel/
├─ CONTEXT.md  RULES.md  assets/
├─ platforms/   youtube.md  instagram.md  …
├─ ideas/       one file per idea
└─ posts/
   ├─ 001-first-video/      post.md  cover.jpg  approval.md  records/
   └─ 002-first-carousel/   post.md  01.jpg  02.jpg  approval.md  records/
```

See [the example](examples/teaspoon-observatory/CONTEXT.md) for a filled-in one.

## Platforms

[YouTube](_shared/platforms/youtube.md) · [Instagram](_shared/platforms/instagram.md) · [Facebook](_shared/platforms/facebook.md) ·
[TikTok](_shared/platforms/tiktok.md) · [X](_shared/platforms/x.md) · [LinkedIn](_shared/platforms/linkedin.md) ·
[Threads](_shared/platforms/threads.md) · [Snapchat](_shared/platforms/snapchat.md)

Each file says which post types the platform takes, gives its limits with a date and a source, what a new account there needs, and what could not be confirmed. Platforms change these often, so look at
the date. Corrections are welcome: see [CONTRIBUTING](CONTRIBUTING.md).

## Sign-ins and safety

Passwords, codes, tokens and cookies stay outside the desk, always. You sign in, and you say yes before anything goes out. The desk only notes who holds a
sign-in, never the sign-in itself. More in [_shared/safety.md](_shared/safety.md).

## Credit

The structure follows [icm-architect](https://github.com/RinDig/icm-architect) and its Interpretable Context Methodology by Jake Van Clief and
David McDermott ([paper](https://arxiv.org/abs/2603.16021)), MIT licensed. [NOTICE](NOTICE) says what was taken from it.

MIT licence, see [LICENSE](LICENSE). Not connected to, or endorsed by, any platform named here.
