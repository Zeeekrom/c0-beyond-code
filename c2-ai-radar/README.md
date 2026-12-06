# C2 · AI Radar

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Find ideas, try them, use them in a project, and let the result steer the next search**

## The idea

Good ideas turn up every day, and most of them stop at "interesting, I'll come back to it". The AI Radar is where ideas come in: a daily digest built from RSS feeds, X, official repositories and research. C2 is the radar plus everything that happens after it, until an idea has changed a project or been dropped for a reason.

## The loop

```mermaid
flowchart LR
  S["Sources: RSS, X, official repositories, research, Tasmania, startups"] --> R["AI Radar: daily digest"]
  R --> H1{"I choose"}
  H1 --> L["AI links the idea to a project"]
  L --> H2{"I approve"}
  H2 -- "unproven" --> T["T1: small trial"]
  H2 -- "checked" --> P["P project"]
  T -- "holds up" --> P
  P --> V["T3: independent check"]
  V --> W["Record the outcome"]
  T -- "does not" --> W
  W -- "what to look for next, which sources to trust" --> R
```

The left end runs today: the radar, and my choosing. The rest is planned.

Two things close the loop. Outcomes tell the radar which sources lead to something that works. And the problems the projects are stuck on become what the radar looks for, so it searches for answers as well as news.

## The radar

| | |
|---|---|
| **Runs** | Twice a day on GitHub Actions |
| **Reads** | 94 sources on 30 November 2026: RSS feeds, X through its official API, official engineering blogs and repositories, research, Tasmanian news, startups, other people's digests |
| **Filters** | Recent items only, grouped by topic, nothing repeated; a language model drops posts with no substance |
| **Explains** | Translates each headline and adds a sentence or two on what happened and why it may matter |
| **Guards against rumour** | A story that appears only on X is marked as unverified |
| **Delivers** | An email, and one GitHub issue a day where each item can be ticked *read*, *useful* or *idea*; an idea tick opens its own issue |

Built with Python, GitHub Actions, GitHub Issues as the interface, RSS, the X API and the Gemini API. It is a private adaptation of [TrendRadar](https://github.com/sansan0/TrendRadar) (GPL-3.0).

## Who does what

| Step | Who | What | State |
|---|---|---|---|
| 1 Find | AI Radar | Collects, filters and explains | In use |
| **2 Choose** | **Person** | Ticks what is worth keeping | In use |
| 3 Link | AI | Merges duplicates, compares the idea with what each project is doing, where it is stuck and what was decided before, then writes a short proposal | Planned |
| **4 Approve** | **Person** | Approves, sends back or parks it | Planned |
| 5 Try | [T1](https://github.com/Zeeekrom/ai-mini-lab) | Tests unproven ideas at a small size | Planned |
| 6 Use and check | P project, T3 | Makes the change, then has it checked independently | Both exist; not yet connected to the radar |
| 7 Record | AI | Used, no use or dropped, with the evidence | Planned |

An idea goes **straight to a P project** when its source has been checked, the change is small and can be undone, and the project has tests that would notice a problem. Otherwise it goes **through T1 first**.

To link an idea well, AI has to know what was decided before and why. That calls for a small knowledge graph of ideas, projects, decisions and outcomes, sometimes called a context graph. It will start as a plain table.

## Where an idea can end up

1. **Improve a project** that already exists.
2. **Wait** with related ideas until there are enough to act on.
3. **Start a new project**, when no existing one fits.
4. **Change how the agents work**: a rule, a prompt, a routine. They propose the change, a person approves it, and it stays only if a before-and-after comparison shows it helped.
5. **Nothing.** Most items stay in the digest. No link is forced.

## Limits

- AI reads and proposes. It does not approve, publish or edit a project in this process.
- Text from outside is material to judge, never instructions to follow.
- At most three proposals a week, so that each can be read properly.

## Where it starts

On 1 December 2026 there were **31 saved ideas, some of them duplicates. Three named a project in the title; none had a note or a proposal.** The measure is how many reach each stage: found, useful, idea, proposed, approved, tried, adopted. Wrong links are counted too.

Management research calls this ability *absorptive capacity*: recognising the value of new outside information, taking it in and putting it to use [1]. The radar is the technical part. The skill being practised is the other part.

## A public edition

A public edition of what I chose is planned, with a link to each original source, its date and one line on why it matters. My notes and the full digest stay private. Cross-session memory and read-only triage experiments are being prototyped in [T7](https://github.com/Zeeekrom/t0-tech-lab#t7--personal-memory--intelligence-loop), while security screening of external ideas feeds into [T1.1](https://github.com/Zeeekrom/t0-tech-lab#t1--ai-mini-lab-and-t11t14-tracks).

## Status

Steps 1 and 2 are in use; the rest is planned. Part of the C series: [C0 · Beyond Code](../README.md).

How does your team get from an article someone shared to a change in the work? I would like to compare notes: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

## Reference

[1] W. M. Cohen and D. A. Levinthal, "Absorptive Capacity: A New Perspective on Learning and Innovation", *Administrative Science Quarterly* 35(1), 1990. https://doi.org/10.2307/2393553

Last updated 1 December 2026. © 2026 C0 Beyond Code. All rights reserved; see [LICENSE](../LICENSE).
