# C2 · AI Radar

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Find ideas, try them, use them in a project, and let the result steer the next search**

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and worked examples. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/c2/)

## The idea

Good ideas turn up every day, and most of them stop at "interesting, I'll come back to it". The AI Radar is where ideas come in: a daily digest of what is new in AI. C2 is the radar plus everything that happens after it, until an idea has changed a project or been dropped for a reason.

## Results, and how it fits with the other projects

**What it has produced**

- 6 to 13 December 2026: 5 triage runs produced 57 candidate to-dos, each naming the project it is for and why it matches.
- On 7 December one run read 113 radar items and proposed 7 actions.
- Items that are dropped are archived with the reason, so nothing is lost quietly.
- 25 and 26 December: two pages that are only for reading, with nothing to tick. One explains cyber security news in plain words, next to a block of what ordinary people ran into and how they dealt with it. The other follows a fixed set of interviews: 189 past episodes, one line on each theme, and a link to the original.

**What I learned from the cyber security page**

- **Official notices are not enough.** A notice says there is a flaw. The people who were hit can say how they noticed and how they cleaned up, so forums and personal blogs are read too.
- **Every tip has to be traceable.** The program looks for the supporting sentence in the original and drops the tip if it is not there. In an early trial the model had made up how a flaw was found.
- **Strangers' commands and links are never shown,** because a forum reply is not something to run.
- **Sort first, then keep.** Telling the model "no product updates" did not work. Making it name the type of post, and letting the program keep by type, did: out of 40 posts, 16 were kept before the change, several of them padding, and 10 after it.

**How it works with the other projects**

- The radar feeds the daily triage in [T7](https://github.com/Zeeekrom/personal-memory-radar-showcase), which matches each item against the P and T projects.
- I approve item by item. Approved items go into the to-do list of the project they belong to, or on to the AI workers in [T5](https://github.com/Zeeekrom/agentops-devops-lab-showcase); code reaches the project only after I approve it again.
- The radar belongs to C2. T7 maintains the part that connects it to the T series, such as the daily triage.

## Limits

- AI reads and proposes. It does not approve, publish or edit a project in this process.
- Text from outside is material to judge, never instructions to follow.
- Cyber security items are marked unverified. The page is updated twice a day and is not a real-time alarm.

## Where it starts

On 1 December 2026 there were **31 saved ideas, some of them duplicates. Three named a project in the title; none had a note or a proposal.**

Management research calls this ability *absorptive capacity*: recognising the value of new outside information, taking it in and putting it to use [1]. The radar is the technical part. The skill being practised is the other part.

## A public edition

A public edition of what I chose is planned. My notes and the full digest stay private.

## Status

In use: the radar feeds T7's daily triage, and approved items reach the projects. Part of the C series: [C0 · Beyond Code](../README.md).

How does your team get from an article someone shared to a change in the work? I would like to compare notes: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

## Reference

[1] W. M. Cohen and D. A. Levinthal, "Absorptive Capacity: A New Perspective on Learning and Innovation", *Administrative Science Quarterly* 35(1), 1990. https://doi.org/10.2307/2393553

Last updated 26 December 2026. © 2026 C0 Beyond Code. All rights reserved; see [LICENSE](../LICENSE).
