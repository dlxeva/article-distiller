# Article Distiller

[中文](README.md) · **English**

Turn a conversation into an essay. Draw on earlier notes, drafts, and project records to show how an idea took shape.

[Install](#install) · [Try it on a conversation](#try-it-on-a-conversation) · [More ways to use it](#more-ways-to-use-it) · [Skill instructions in Chinese](SKILL.md)

![A tape recorder and crumpled drafts sit beside a glass still. A single drop of ink falls toward a blank page.](assets/cover.webp)

## Why did this cover take so many tries?

Read just the last few messages and you get a changelog entry.

> Removed the lettering from the manuscript. Replaced it with a tape recorder, a glass still, and a drop of ink.

Go back a few more turns and pull up the Institute’s earlier cover designs. A different story emerges.

### How did a line nobody asked for become a requirement?

> While we were making the cover for Article Distiller, the AI was remarkably consistent about one requirement. The sheet of paper had to say *I love reading*.
>
> Who asked for that?
>
> I scrolled back. Nobody. To demonstrate how it would edit a draft, the AI had made up a story about a man moving house. He thought he loved reading. Then he packed his books and noticed how many were still in shrink-wrap. Maybe he just loved buying books. Somehow that example made its way onto the cover.
>
> In one version, the AI crossed out *reading* in red and wrote *buying books*. Then we asked how the Institute of Artificial Absurdity usually made its covers and dug out some old images. The desk became dark wood. A tape recorder appeared. Even the light came through Venetian blinds. The man was still buying books.
>
> The Institute once ran a piece called *One Task, Three Doors*. On the cover, cables from three machines led to the same folder. Take away the old desk, put the machines in another room, and you can still see that all three share a single file.
>
> Try that with the reading cover. Take away the desk, the recorder, and the wax seal. What’s left? A man reconsidering his book-buying habits. It could just as easily be an ad for a reading app.
>
> The detail worth carrying forward was the reason those three cables met in a picture we’d made months earlier. The detail that stuck was a sentence the AI had just made up.

**Where did the story come from?**

- **The current discussion** supplied the question. Why did the paper have to say anything about reading?
- **Earlier messages** showed who introduced the story and why. It began as an editing example the AI invented.
- **The project archive** supplied a way to judge the design. The Institute’s guidelines ask each image to show one clear relationship. Looking at [an earlier cover](https://aizhiz.com/posts/one-task-three-doors/assets/task-continuity-cover.webp) suggested a test. Strip away the props. What can you still see?

This sample draft draws on the making of this README. Its interpretation is for the author to review. It should not be quoted as the author’s stated view.

## Install

**v2.7** has primarily been used for Chinese nonfiction. This English guide is available for reference. **Writing quality in English has not been evaluated.**

If your assistant loads skills from `~/.agents/skills/`, run the following command.

```sh
git clone https://github.com/dlxeva/article-distiller.git ~/.agents/skills/article-distiller
```

For other clients, [download the ZIP](https://github.com/dlxeva/article-distiller/archive/refs/heads/main.zip), extract it, rename `article-distiller-main` to `article-distiller`, and move the folder into your client’s skills directory. Keep `SKILL.md` and the `references/` folder together.

## Try it on a conversation

Use this prompt in a conversation that’s already a few turns deep. Attach relevant drafts, notes, or project records, or point your assistant to files it has permission to read.

```text
Use Article Distiller to revisit our discussion and the earlier material
I’ve pointed you to. Pick one disagreement or judgment worth exploring
and write a short essay about it.

Go back to where the idea first came up. Who proposed it?
What experience, evidence, or question changed it?
Use only earlier material that shaped this discussion.
Give a new reader enough background to follow along.
Keep suggestions I haven’t endorsed separate from my views.
Tell me if a source you need is missing.
```

## More ways to use it

| Task | Example prompt |
| :--- | :--- |
| Find an angle | Which part of our discussion deserves an essay of its own? Just give me the angle for now. |
| Draft | Turn our discussion into a post for my WeChat Official Account. Show what I thought at first and why I changed my mind. |
| Revise | Edit only the last two paragraphs. End when I leave the meeting room. |
| Review | Compare the draft with the transcript. Flag any guesses I’ve turned into certainties. Hold off on rewriting. |

## What the skill checks

- **Who said it?** An idea the AI suggested belongs in your argument only if you’ve adopted it.
- **How far did you get?** Considering an idea, trying it, and verifying it are different claims. If you revise a judgment, check the headline and ending too.
- **What sounds like you?** If a paragraph could go straight into someone else’s essay on the same subject, consider cutting it back to make room for your own experience.

The [editing examples](references/editing.md) and [source and timeline checks](references/evidence.md) are in Chinese.

<details>
<summary>Version history and origins</summary>

**v2.7** · Added a [check for self-congratulation](references/editing.md#回到群众中去). Look for places where other people serve as foils for the author, and bring the author’s own contradictions into view.

**v2.6** · Distinguished word-finding pauses from meaningful changes of mind. Added the paragraph test, guidance on using earlier conversations, and editing notes for WeChat, personal sites, and X.

Article Distiller was extracted from [writing-copilot](https://github.com/dlxeva/writing-copilot/tree/f0fd2e2145b20d8c4eecca591e904c25f5894921/article-distiller). It works independently. If you installed the earlier copy, keep just one.

</details>
