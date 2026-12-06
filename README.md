<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="640" alt="“Great idea!” crossed out, replaced by “It already exists.”">
  </picture>
</p>

<h1 align="center">be-brutally-honest</h1>

<p align="center"><em>Your friends will say it's a great idea. This will check.</em></p>

<p align="center">
  <img src="https://img.shields.io/github/stars/YOUR-USERNAME/be-brutally-honest?style=flat-square&color=c8402f&label=stars" alt="GitHub stars">
  <img src="https://img.shields.io/badge/works%20with-Claude-c8402f?style=flat-square" alt="Works with Claude">
  <img src="https://img.shields.io/badge/size-one%20file-c8402f?style=flat-square" alt="One file">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-c8402f?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="#before--after">Before / after</a> &middot;
  <a href="#install">Install</a> &middot;
  <a href="#how-it-works">How it works</a> &middot;
  <a href="#faq">FAQ</a>
</p>

---

You have an app idea. It's 1 a.m. You've already picked the domain name.

**be-brutally-honest** is a skill for Claude that searches the web before you open your editor. It finds who already built your idea, what their users hate, and whether there's still a way in. Then it commits to a verdict, with links.

## Before / after

> **You:** I want to build a bill-splitting app for Indian flatmates, with UPI.

**Without it**

> Great idea! Shared living is booming, and UPI makes payments seamless. Here's a suggested tech stack…

**With it** (a quick check, shortened)

> ### DON'T BUILD · confidence medium
> Your flatmates already have this inside the apps they pay with.
>
> - [Google Pay India](https://support.google.com/pay/india/answer/11420982) splits a bill with a group.
> - [Paytm Split Bills](https://paytm.com/blog/bill-payments/paytm-split-bills/) tracks unlimited expenses for free and settles over UPI.
> - "Splitwise without the daily limit" is taken too. [A college student built it.](https://www.producthunt.com/products/splitease-2)

<sub>The "with it" findings come from four real searches in December 2026. The "without it" reply is an illustration, though you've probably received it.</sub>

## Install

**Claude app** (web, desktop)

1. Download [`be-brutally-honest.zip`](https://github.com/YOUR-USERNAME/be-brutally-honest/raw/main/be-brutally-honest.zip).
2. In Claude, open **[Customize → Skills](https://claude.ai/customize/skills)**, choose to upload a skill, and pick the ZIP.

**Claude Code** (send these as two separate prompts)

```
/plugin marketplace add YOUR-USERNAME/be-brutally-honest
```
```
/plugin install be-brutally-honest@be-brutally-honest
```

**Anything else that reads skills:** copy [`SKILL.md`](skills/be-brutally-honest/SKILL.md) into its skills folder. It needs web search to work.

## Use it

Just talk. It listens for questions like these:

| Say | Get |
| :-- | :-- |
| "I have an app idea: …" | The full check, up to 20 searches and page reads |
| "Quick check: does this exist?" | The short version, up to 5 |
| "Should I build A, B or C?" | A quick check on each |
| "How do I make it different?" | A hunt for a twist nobody seems to have built |

Tell it your country and your goal. A bad business can still be a great weekend project, and it will say so.

## How it works

```
1. Does it exist?      Five angles, including "your phone already does this"
        │
        ├─ solved   →  stop listing rivals, go straight to their complaints
        ├─ crowded  →  run every round
        └─ empty    →  get suspicious: did others try, or does nobody care?
        │
2. Are rivals good?    Opens only the 2–3 that could decide the verdict
3. Does anyone care?   Paying beats complaining. Complaining beats "I'd use that"
4. Any twist left?     Starts from real complaints, then tries to prove itself wrong
```

It ends in one of four verdicts:

| Verdict | Meaning |
| :-- | :-- |
| **BUILD IT** | Real pain, weak solutions, a clear reason to win |
| **BUILD IT, BUT ONLY LIKE THIS** | Too crowded, except for one specific way in |
| **PIVOT** | Right problem, wrong product |
| **DON'T BUILD** | It's solved, or nobody cares enough |

You also get the rivals in a table, the two things most likely to kill it, and a cheap test for this week with a pass/fail number.

## House rules

- **The hardest truth goes first.** No compliment sandwich.
- **Brutal, never rude.** It goes after the idea, not you.
- **No source, no claim.** If it didn't find it today, it doesn't say it.
- **"Not found" is not "doesn't exist."** Searching can't prove absence.
- **No pity twists.** Sometimes nothing saves it, and that's the answer.
- **Good news is blunt too.** If the idea holds up, it says build it.

## FAQ

**It killed my idea. Now what?**
You got your weekend back. Ask it how to make the idea different, or bring the next one.

**Can I argue with it?**
Yes. New facts change the verdict. Disappointment doesn't.

**Is it always right?**
No. It can miss stealth startups, small regional apps and anything search engines can't see. Every full report ends with what it couldn't check.

**Where are the benchmarks?**
There aren't any yet. It would be a strange skill to launch with made-up numbers.

**Did you run this skill on this skill?**
Not yet. We're scared.

## Contributing

Did it miss an obvious competitor or go soft on a bad idea? Open an issue with the idea and what it got wrong. Those are the most useful reports.

The whole skill is [one file](skills/be-brutally-honest/SKILL.md). Changes that make it shorter are especially welcome.

## License

[MIT](LICENSE). Take it, change it, be honest with it.
