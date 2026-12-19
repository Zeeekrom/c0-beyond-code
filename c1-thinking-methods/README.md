# C1 · Thinking Methods for the AI Era

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Learning how to ask, doubt, design and decide, and checking it against real work**

> [!IMPORTANT]
> **Invite-only reading room: the full write-up of this project.** Design notes, decisions, data and worked examples that this page leaves out. First time here? Request access first: sign-in codes go only to approved emails.
>
> [![Request access](https://img.shields.io/badge/Request%20access-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already approved? Sign in →](https://img.shields.io/badge/Already%20approved%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/c1/)

## The idea

AI tools change every month. The thinking behind using them well changes more slowly: how to put a question, how far to believe an answer, how to build something that cannot quietly go wrong, what to hand over and what to keep. None of it needs code, and all of it shows up in daily work.

C1 collects these methods, puts them in my own words and tests them on my own projects. The aim is to get better at them myself. Sharing them comes second, and interactive lessons are one way to share.

## Where the methods come from

| Source | What was used |
|---|---|
| **Official courses** | Claude Academy (Anthropic): [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations), [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations), [Human-agent teams](https://academy.claude.com/courses/building-effective-human-agent-teams), [AI Fluency for builders](https://academy.claude.com/courses/ai-fluency-for-builders), [AI-native SDLC playbook](https://academy.claude.com/courses/ai-native-sdlc-playbook). [OpenAI Academy](https://academy.openai.com/): public handouts and guides; lessons that need a sign-in have not been read yet |
| **My own practice** | What went right and wrong in the P and T projects |
| **Other public writing** | Added as it proves useful |

The first pass was made with AI help on 1 December 2026. On 18 December I checked it against the Claude Academy lessons and changed the wording or source of nine entries; the OpenAI entries are not checked yet.

## The methods so far

Eighteen methods in five groups. Fifteen have a case in my projects, and three have not been tried. One more is a candidate, used once so far.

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
| **17 Propose, preview, approve** | Nothing is sent, changed or shared before a person has seen it | [Playbook](https://academy.claude.com/courses/ai-native-sdlc-playbook/hooks-as-approval-gates); [OpenAI](https://academy.openai.com/public/resources/skill-lab-handout-managing-daily-work) | P1, P9, T5: agents cannot approve or merge |
| **18 Stand behind it** | "The AI wrote it" is no excuse. Say what was checked and what was not | [Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations/a-closer-look-at-diligence); [Builders](https://academy.claude.com/courses/ai-fluency-for-builders/stand-behind-what-you-build) | Each project page lists what is not built |

In method 18, "what was not checked" is my own addition: the lessons ask you to say what was checked and what the AI did, not what was left out.

### Candidate: ask for the map first

| Method | In short | Learned from | In my own work |
|---|---|---|---|
| **19 Ask for the map, then the way** | AI answers what you ask, and you cannot ask about an idea you have never heard of. Get a list of terms first, then choose a direction | Own practice | C2: before changing how the AI radar recommends, I listed about thirty terms. "More of what I marked useful" was already my idea; "less of this" and "items at the top get clicked more anyway" I only saw on the list |

How it goes:

1. Think alone first and write it down, so the AI does not set the direction.
2. Have the AI search other people's experience, courses and public writing, and return **terms only**.
3. Give each term one line of explanation and one case from my own project.
4. Talk them through one by one against the notes from step 1. Whatever is extra is what I learned.
5. Start the work once the thinking has settled.
6. Look back afterwards: which terms were really used?

The first run has reached step 3. After all six, I will decide whether it joins the list.

## Claims not taken on trust

Critical thinking applies to the courses too. These sound right, and the lessons read gave no data for them:

- that a framework for working with AI will hold whatever models come next (Fluency, course introduction);
- that a written standard for passing, for every job handed to an agent, scales trust between people and agents fastest (Teams, lesson 5).

I also have no data yet on whether cutting context keeps quality. T6 is meant to find out.

## How a method is learned

1. **Read** the original and put it in plain words.
2. **Use** it once on a real task, with and without it.
3. **Compare**, and keep the cases where it did nothing.
4. **Keep or drop** it, on one page: when to use it, how, what it costs, when not to use it, the evidence.

## One way to show it: interactive lessons

Some methods are easier to feel than to read. For those I plan short lessons in which you predict, switch rules, and re-run the same task with and without the method, a form known as an *explorable explanation* [1].

### How the lessons are designed

Before building anything, I looked at how public AI courses teach non-technical habits—specifically [Claude Academy](https://academy.claude.com) (short team simulations, toggleable capability switches, "describe and discern" stress tests, and self-checks that export a prompt), [OpenAI Academy](https://academy.openai.com) public Skill Labs and handouts (shared sample files, workflow worksheets, and pre-share checklists), and Bret Victor's *Explorable Explanations* (inline controls that update the whole argument in real time).

Three lessons from that comparison shape how C1 is built:

1. **Connect a small choice to the big number.** Clicking buttons to swap canned text teaches nothing. Every lesson links concrete, readable examples directly to the aggregate outcome (*ladder of abstraction*): flip one rule on a sample case and watch the full total recalculate.
2. **Predict before you see the answer.** Passive animations are easy to watch and forget. Each lesson asks for a quick intuition call up front, then reveals the outcome using your own rule choices.
3. **Compare two reasonable rules, then take one line to work.** Real work rarely has a single multiple-choice answer. Lessons show two realistic viewpoints side by side, end with one transfer question on a new scenario, and let you copy a short starter prompt or checklist line into your own workflow.

Each lesson follows four steps—**Predict → Try → Compare → Transfer**—runs as plain static web logic with zero live API calls, and keeps recorded numbers from real projects strictly separate from simulated or illustrative cases.

### Planned lessons

| Lesson | Method | What you do | Prototype design |
|---|---|---|---|
| **Define it before you ask** | 1 | Predict the outcome, sort a few made-up address pairs, and watch P8's real 36,578-record totals move | [Lesson 1 design](prototype-lesson-01.md) |
| **Who checks the checker?** | 8, 9 | Switch checks on and off (self-tests, linter, human review, independent test) and see what slips past all of them | Planned |
| **Instruction or safeguard?** | 10 | Move rules between prompt and code and send the same requests again | Planned |

Recorded results and simulated ones will be marked apart.

## Status

Methods collected and checked once against the Claude Academy lessons; interaction design notes written; Lesson 1 prototype designed (not built yet). Part of the C series: [C0 · Beyond Code](../README.md).

Which of these do you use at work, and what is missing? [Message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

The methods are summarised in my own words; no course text, scenario or design is reproduced. The courses belong to their publishers, who are not affiliated with this repository and have not endorsed it. Follow the links to take them. Interactive layout ideas draw on Bret Victor's *Explorable Explanations*.

[1] Bret Victor, *Explorable Explanations*, 2011. https://worrydream.com/ExplorableExplanations/

Last updated 19 December 2026. © 2026 C0 Beyond Code. All rights reserved; see [LICENSE](../LICENSE).
