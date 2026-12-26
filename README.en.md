# Article Distiller

[中文](README.md) · **English** | [Install](#install) · [Example](examples/big-sleep.en.md) · [Who it’s for](#who-it-is-for)

**You may have spent six months thinking about it. You just haven’t written it down yet.**

Article Distiller is a writing skill for people who think things through with AI. It draws on voice transcripts, conversations, and earlier drafts to show how you reached a conclusion and where you changed your mind.

![A tape recorder and crumpled drafts sit beside a glass still. A single drop of ink falls toward a blank page.](assets/cover.webp)

## How did Cristiano Ronaldo end up in an essay about AI?

The Big Sleep Theory starts with a joke. Say I spend a month solving a problem. Six months later, a model update lets me solve it with a single prompt. Why didn’t I just sleep through that month?

As we talked, I noticed something odd about my own habits. Some days I want AI to finish the job and spare me the details. Other times I have the answer and still spend hours figuring out how it works.

**A chat from July 2024 put a face to that second impulse.** I was practicing the power clean. GPT and I got into how muscles work together and how the nervous system coordinates them. I’d just remarked on how long all this would take to learn. Two minutes later I was asking about Cristiano Ronaldo’s knuckleball free kicks.

Summarize that as “AI makes learning more efficient” and you lose those two minutes. I’d answered one question and promptly found myself another.

> It seems to be getting easier and easier to come away with an answer without coming away with an understanding.

[Read the published essay](https://aizhiz.com/posts/ai-big-sleep-theory/) · [Try the Big Sleep exercise](examples/big-sleep.en.md)

## Install

If your assistant loads skills from `~/.agents/skills/`, run this command.

```sh
git clone https://github.com/dlxeva/article-distiller.git ~/.agents/skills/article-distiller
```

You can also [download the ZIP](https://github.com/dlxeva/article-distiller/archive/refs/heads/main.zip). Extract it, rename `article-distiller-main` to `article-distiller`, and move the whole folder into your client’s skills directory. Keep `SKILL.md` and `references/` together.

## Try it

**Already deep in a conversation?** Send this prompt in the same chat.

```text
Use Article Distiller to turn this discussion into a short essay.
Revisit the earlier material we discussed. Show what I thought at
first and what changed my mind. Keep suggestions I never adopted
separate from my views. Tell me if a source is missing.
```

**Starting fresh?** Paste the [Big Sleep exercise](examples/big-sleep.en.md) into your assistant. Then open the comparison draft. Did it capture two impulses in the same person, or did it divide people into two camps?

## Who it is for

If you finish a long discussion with AI and immediately scroll back past the summary to find your best example or the idea you reconsidered, this skill may be useful to you.

One voice transcript, a conversation, or a few drafts will do. The skill works with material your assistant can access. It can’t fetch conversations from other apps on its own. Paste or attach anything important that’s missing.

**v2.7** has mainly been used for Chinese nonfiction. Writing quality in English has not been evaluated.

## How I write an essay

I’ve talked to GPT about all sorts of things. Most conversations end there. Every so often I see something I want to say a few words about, so I open a new chat. As we talk, GPT brings up earlier discussions. Put a new example next to something I believed a few months ago, and suddenly I’m less sure.

Once we’ve talked it through, I ask Article Distiller for a draft. I check it against the conversation. Where did “maybe” become “definitely”? Did that elegant paragraph start out as GPT’s opinion? I correct those passages, edit the prose, and publish.

## Why I built it

I tried plenty of prompts and writing skills other people shared. I kept looking for one that fit the way I worked.

In December 2025 I was bored on a train and started chatting with AI about extraction shooters. I’d stopped playing one a while earlier. At first I blamed the two guys I played with. I kept losing in-game currency round after round. Then I caught myself.

> Honestly, I was just looking for a good excuse to quit.

I could get so absorbed that I’d have little time to try other games. Even after I quit, I still thought it was a great game. The draft eventually raised a bigger question. Once a genre takes off and every studio wants in, what makes a player stay?

GPT’s draft sounded so much like AI that I took it to DeepSeek for another pass. After enough rounds of edits, I thought I might as well write about the process of revising the piece.

In January 2026, the [writing brief](https://github.com/dlxeva/writing-copilot/blob/66d68d3846781ae9083557bae9aee63fbca4e093/01_Workbench/current_brief.md) in this repository’s predecessor still asked for the central insight and a supporting example up front. In late September we started turning this way of writing into Article Distiller. Now I can talk first and go back through the discussion for those two things when I’m ready to write.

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

The [skill instructions](SKILL.md), [editing examples](references/editing.md) and [source and timeline checks](references/evidence.md) are in Chinese.

<details>
<summary>Version history and origins</summary>

**v2.7** · Added a [check for self-congratulation](references/editing.md#回到群众中去). Look for places where other people serve as foils for the author, and bring the author’s own contradictions into view.

**v2.6** · Distinguished word-finding pauses from meaningful changes of mind. Added the paragraph test, guidance on using earlier conversations, and editing notes for WeChat, personal sites, and X.

Article Distiller was extracted from [writing-copilot](https://github.com/dlxeva/writing-copilot/tree/f0fd2e2145b20d8c4eecca591e904c25f5894921/article-distiller). It works independently. If you installed the earlier copy, keep just one.

</details>
