# C1 · Thinking Methods for the AI Era

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Learning how to ask, doubt, design and decide, and checking it against real work**

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and worked examples. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/c1/)

<a href="images/poster.en.jpg"><img src="images/poster.en.jpg" width="300" alt="One-page poster"></a>

**One-page poster** · [中文](images/poster.zh.jpg)

## The idea

AI tools change every month. The thinking behind using them well changes more slowly: how to put a question, how far to believe an answer, how to build something that cannot quietly go wrong, what to hand over and what to keep. None of it needs code, and all of it shows up in daily work.

C1 collects these methods, puts them in my own words and tests them on my own projects. The aim is to get better at them myself. Sharing them comes second.

## Where the methods come from

| Source | What was used |
|---|---|
| **Official courses** | Claude Academy (Anthropic): [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations), [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations), [Human-agent teams](https://academy.claude.com/courses/building-effective-human-agent-teams), [AI Fluency for builders](https://academy.claude.com/courses/ai-fluency-for-builders), [AI-native SDLC playbook](https://academy.claude.com/courses/ai-native-sdlc-playbook). [OpenAI Academy](https://academy.openai.com/): public handouts and guides; lessons that need a sign-in have not been read yet |
| **My own practice** | What went right and wrong in the P and T projects |
| **Other public writing** | Added as it proves useful |

Put together with AI help and checked against the Claude Academy lessons; the OpenAI entries are not checked yet.

## The methods so far

Eighteen methods in five groups. Fifteen have a case in my projects, and three have not been tried.

### Asking

| Method | In short | Learned from | In my own work |
|---|---|---|---|
| **1 Decide what counts first** | A number depends on a definition. Settle it before asking | Own practice | P8: the same 36,578 address points agree 88% or 96%, depending on which differences count |
| **2 Define "done"** | Write it so that a stranger could say pass or fail | [Builders](https://academy.claude.com/courses/ai-fluency-for-builders/delegation-the-builder-s-toolkit); [OpenAI](https://academy.openai.com/public/resources/3-prompts-champions) | T5: the reviewer must answer for every requirement of the job |
| **3 Describe three things** | What you want, how to go about it, and how to work with you | [Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations/a-closer-look-at-description) | Not tried yet |
| **4 Restate the goal** | When the wording is obeyed and the purpose missed, explain the purpose again; pushing harder does not help | [Capabilities](https://academy.claude.com/courses/ai-capabilities-and-limitations/steerability) | Not tried yet |

### Critical thinking

| Method | In short | Learned from | In my own work |
|---|---|---|---|
| **5 Check the specifics** | Names, dates, figures, quotes and links are where invention gathers. A confident tone is no evidence | [Capabilities](https://academy.claude.com/courses/ai-capabilities-and-limitations/next-token-prediction) | C0: figures here were compared with their source pages before publishing |
| **6 Keep fact, inference and unknown apart** | Name the allowed sources. "Not in the source" is an answer | [OpenAI](https://academy.openai.com/public/clubs/government/resources/legal-workflows) | P9: the assistant says when evidence is insufficient. P8: which side is right is reported as not known |
| **7 Ask for disagreement** | A question built on a wrong premise tends to get agreement. Ask outright to be challenged | [Capabilities](https://academy.claude.com/courses/ai-capabilities-and-limitations/how-ai-gets-its-character) | Not tried yet |
| **8 Look from several angles** | Correct, good, fitting, usable, responsible. "It works" covers only one | [Builders](https://academy.claude.com/courses/ai-fluency-for-builders/discernment-for-code) | P9: code passed its tests, a check and a human review, and still logged the wrong time zone |

### Engineering thinking

| Method | In short | Learned from | In my own work |
|---|---|---|---|
| **9 Let someone else check** | Whoever made it shares its blind spots | Own practice; [Playbook](https://academy.claude.com/courses/ai-native-sdlc-playbook/give-claude-a-feedback-loop) | P9: one model wrote both the faulty code and its tests. T5: another vendor's agent reviews |
| **10 What must hold goes into code** | An instruction makes something likely; a check in code enforces it, if the worker cannot switch it off | Own practice; [Playbook](https://academy.claude.com/courses/ai-native-sdlc-playbook/hooks-as-approval-gates) | P9: a stricter prompt did not stop an AI reviewer approving a bad draft; re-running the tests did. P1: 20 of 59 manipulated requests got through before a rule was added |
| **11 A test the worker cannot edit** | When fixing a bug, write the failing test first; whoever makes the fix cannot change it | [Playbook](https://academy.claude.com/courses/ai-native-sdlc-playbook/give-claude-a-feedback-loop) | T3 on P9: the agent fixing two defects was not allowed to change the tests |
| **12 Put what matters first** | A full window is cut off without warning, and what sits in the middle of a long input gets overlooked | [Capabilities](https://academy.claude.com/courses/ai-capabilities-and-limitations/working-memory) | T5: opening context cut by 52% and 70%; the effect on quality is not measured yet |

### People and AI

| Method | In short | Learned from | In my own work |
|---|---|---|---|
| **13 Split the problem, then share it out** | Break the problem down before asking what AI should do | [Builders](https://academy.claude.com/courses/ai-fluency-for-builders/delegation-the-builder-s-toolkit); [Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations/a-closer-look-at-delegation) | P1: the model suggests, fixed rules decide, a person approves |
| **14 One owner per job, in the open** | Agents included, written where everyone can read it | [Teams](https://academy.claude.com/courses/building-effective-human-agent-teams/practical-ways-to-get-started) | T5: all jobs on one board, claimed before work starts |
| **15 Name when to stop** | Missing, stale or conflicting data: stop and ask a person | [OpenAI](https://academy.openai.com/public/resources/skill-lab-template-agent-requirements-doc-2026-04-30) | P9: a payment reported both ways goes to a person |
| **16 Widen permission step by step** | Start with a job that can be checked; widen each kind of job only after repeated good results on it | [Teams](https://academy.claude.com/courses/building-effective-human-agent-teams/practical-ways-to-get-started) | P9: the weekly agent may only open a draft pull request |

### Responsibility

| Method | In short | Learned from | In my own work |
|---|---|---|---|
| **17 Propose, preview, approve** | Nothing is sent, changed or shared before a person has seen it | [Playbook](https://academy.claude.com/courses/ai-native-sdlc-playbook/hooks-as-approval-gates); [OpenAI](https://academy.openai.com/public/resources/skill-lab-handout-managing-daily-work) | P1, P9, T5: AI may suggest and review; a person gives the final yes |
| **18 Stand behind it** | "The AI wrote it" is no excuse. Say what was checked and what was not | [Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations/a-closer-look-at-diligence); [Builders](https://academy.claude.com/courses/ai-fluency-for-builders/stand-behind-what-you-build) | Each project page lists what is not built |

In method 18, "what was not checked" is my own addition: the lessons ask you to say what was checked and what the AI did, not what was left out.

## Claims not taken on trust

Critical thinking applies to the courses too. These sound right, and the lessons read gave no data for them:

- that a framework for working with AI will hold whatever models come next (Fluency, course introduction);
- that a written standard for passing, for every job handed to an agent, scales trust between people and agents fastest (Teams, lesson 5).

I also have no data yet showing that cutting context keeps quality. The first round of [T6](https://github.com/Zeeekrom/agent-performance-showcase) tried one kind of trimming: it showed no gain, and one question came out worse. The sample was small, so this settles nothing.

## How a method is learned

1. **Read** the original and put it in plain words.
2. **Use** it once on a real task, with and without it.
3. **Compare**, and keep the cases where it did nothing.
4. **Keep or drop** it, on one page: when to use it, how, what it costs, when not to use it, the evidence.

## Status

Methods collected. A few are easier to feel than to read, so I plan short hands-on lessons for them; none is built yet. Part of the C series: [C0 · Beyond Code](../README.md).

Which of these do you use at work, and what is missing? [Message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

The methods are summarised in my own words; no course text, scenario or design is reproduced. The courses belong to their publishers, who are not affiliated with this repository and have not endorsed it. Follow the links to take them.

Last updated 31 December 2026. © 2026 C0 Beyond Code. All rights reserved; see [LICENSE](../LICENSE).
