# C0 · Beyond Code

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Ways of thinking and working, learned from courses, from public writing and from practice, and checked on real projects.** This one repository holds the whole series, C1 and C2 included.

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code for each study. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/)

<a href="images/poster.en.jpg"><img src="images/poster.en.jpg" width="300" alt="One-page poster"></a>

**One-page poster** · [中文](images/poster.zh.jpg)

## What this is

AI has made code, text and ideas cheap to produce. Three things are still hard: deciding what to ask, deciding whether to believe the answer, and doing something useful with everything that turns up. This series works on those.

C1 is about thinking: how to ask, doubt, design and decide. C2 is about turning what turns up each day into something used. The main subject is the idea and how people and AI share the work. Some technology appears where it helps; understanding it in depth belongs to the T series.

The first two start with AI because I work with it every day. The series is not limited to AI: how organisations decide, how to put a case to people and what the rules require are all in scope.

The numbers: **C0** is this front page. **P** numbers are my product projects, see **P0**, [p0-projects](https://github.com/Zeeekrom/p0-projects). **T** numbers are technology studies, see **T0**, [t0-tech-lab](https://github.com/Zeeekrom/t0-tech-lab). All three are introduced at [evanh.dev](https://evanh.dev).

## In the series

| No. | Study | The question | State | Draws on | Read |
|---|---|---|---|---|---|
| **C1** | Thinking Methods for the AI Era | How do you ask well, doubt well, design so that mistakes surface, and decide what to hand over? | Eighteen methods collected, fifteen with a real case | Anthropic courses, public OpenAI handouts, P and T projects | [C1](c1-thinking-methods/README.md) |
| **C2** | AI Radar | Good ideas turn up every day. How do they get found, tried, and then used or dropped? | Radar and choosing in use; the rest planned | AI Radar, T1, T3, P series | [C2](c2-ai-radar/README.md) |
| **C3** | AI Training Session | — | Being planned: working with others, with me as a tutor; the rest is to be decided | — | LinkedIn: [SoftGenius Club](https://www.linkedin.com/company/softgenius-club/) · Website: [softgeniusclub.com.au](https://www.softgeniusclub.com.au/) |

### C1 · Thinking Methods for the AI Era

What non-technical courses teach about critical thinking, asking, engineering thinking and working with AI, put in my own words and set against what happened in my projects. Official Anthropic courses and public OpenAI handouts are one main way in, and my own practice is the other.

### C2 · AI Radar

An AI radar, and the loop behind it: I choose, AI links the idea to a project, I approve, T1 tries what is unproven, a P project uses what holds up, and the outcome tells the radar what to look for next.

## How P, T and C fit together

```mermaid
flowchart LR
  C2["C2 · AI Radar finds ideas"] -- "unproven" --> T["T · understand one technology"]
  C2 -- "checked" --> P["P · systems built from real needs"]
  T -- "what holds up" --> P
  C1["C1 · thinking methods"] -- "ways of working" --> P
  P -- "cases and lessons" --> C1
  P -- "outcomes, open problems" --> C2
```

The step from T to P is already in use; [T0](https://github.com/Zeeekrom/t0-tech-lab#already-used-in-real-projects) lists where. C1 already draws on cases from P; the other steps to and from C are planned.

## Rules the series keeps

- **Recorded and simulated are labelled apart.** A number is either from a real run or marked as simulated.
- **A person decides.** AI can filter, connect and propose. It does not approve, publish or change its own rules.
- **"It did not help" is a result.** So is "no connection found".
- **Small first.** One lesson or one trial at a time.

## Contact, status and terms

If you have met the same problems at work, I would like to hear how you handle them: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

C1 and C2 are in use. Last updated 31 December 2026. C3 is a joint effort with others; C1 and C2 are independent personal studies, not affiliated with or endorsed by any organisation or vendor. Figures about P and T projects come from those projects' own public pages.

© 2026 C0 Beyond Code. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
