# C0 · Beyond Code

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**A series on ways of thinking and working: learn one, use it once on something real, write down what happened.** This one repository holds the whole series, C1 and C2 included.

## What this is

AI has made code, text and ideas cheap to produce. Three things are still hard: deciding what to ask, deciding whether to believe the answer, and doing something useful with everything that turns up. This series works on those.

Each study takes one way of working, tries it on a real project and records what changed, including when it did not help. The subject is the idea and how people and AI share the work. Where a technology is needed, it belongs to the T series.

The first two start with AI because I work with it every day. The series is not limited to AI: how organisations decide, how to put a case to people and what the rules require are all in scope.

The numbers: **C0** is this front page. **P** numbers are my product projects, see **P0**, [p0-projects](https://github.com/Zeeekrom/p0-projects). **T** numbers are technology studies, see **T0**, [t0-tech-lab](https://github.com/Zeeekrom/t0-tech-lab). All three are introduced at [evanh.dev](https://evanh.dev).

## In the series

| No. | Study | The question | State | Draws on | Read |
|---|---|---|---|---|---|
| **C1** | Engineering Thinking in the AI Era: Explorable Lessons | How do you frame a question, test an answer and build in a safeguard? Can someone see the difference for themselves in a few minutes? | Planned | P1, P8, P9, T3 | [C1](c1-engineering-thinking/README.md) |
| **C2** | Turning Ideas into Projects | Good ideas turn up every day. How can people and AI get them tried, and then adopted or dropped? | Two of seven steps in use, the rest planned | T1, P series | [C2](c2-ideas-into-projects/README.md) |

### C1 · Engineering Thinking in the AI Era

Short, hands-on lessons. You do the same task with and without one method and see what changes. The cases come from things that happened in my own projects: a figure that moves from 88% to 96% when the definition changes, a bug that passed every check, an AI reviewer that talked itself into approving.

### C2 · Turning Ideas into Projects

A way for a person and AI to work together. AI filters the day's news and I choose; AI proposes where an idea could help, and I approve. Unproven ideas go through a small trial in T1 first, and those that hold up move into the P series. The outcome is recorded either way.

## How P, T and C fit together

```mermaid
flowchart LR
  C["C · how to think and work"] -- "ideas worth trying" --> T["T · understand one technology"]
  C -- "checked ideas, ways of working" --> P["P · systems built from real needs"]
  T -- "what holds up" --> P
  P -- "what to understand next" --> T
  P -- "cases and lessons" --> C
```

The step from T to P is already in use; [T0](https://github.com/Zeeekrom/t0-tech-lab#already-used-in-real-projects) lists where. The steps to and from C are planned.

## How a study works

1. **Learn.** Take one method and say in plain words what it claims.
2. **Use.** Apply it once, to a real task in one of my projects.
3. **Review.** Compare with and without it. Keep the cases where it made no difference or made things worse.
4. **Write it up.** One page: name, when to use it, how, what it costs, when not to use it, and the evidence.

## Rules the series keeps

- **Recorded and simulated are labelled apart.** A number is either from a real run or marked as simulated.
- **A person decides.** AI can filter, connect and propose. It does not approve, publish or change its own rules.
- **"It did not help" is a result.** So is "no connection found".
- **Small first.** One lesson or one trial at a time.

## Contact, status and terms

If you have met the same problems at work, I would like to hear how you handle them: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

At the planning stage; no code is published here. Last updated 1 December 2026. These are independent personal studies, not affiliated with or endorsed by any organisation or vendor. Figures about P and T projects come from those projects' own public pages.

© 2026 C0 Beyond Code. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
