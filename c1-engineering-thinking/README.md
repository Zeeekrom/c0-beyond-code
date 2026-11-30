# C1 · Engineering Thinking in the AI Era

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Explorable lessons: same task, two ways**

## The idea

Advice on working with AI is easy to agree with and easy to forget. In these lessons you do the task yourself, with one method and then without it, and watch what happens to the result.

The form has a name: an *explorable explanation* [1], a text you can drag, switch and re-run in order to test what it says.

## What a lesson does

| Step | You do | Known as |
|---|---|---|
| **Try** | Do the task with and without the method, side by side | What-if simulation |
| **Take apart** | Remove one part and see what fails first | Ablation |
| **Use** | Take away a prompt or a checklist and apply it to your own work | Transfer exercise |
| **Evidence** | Read what happened in a real project, with the source | Recorded case |

## The first three lessons

| Lesson | Method | What you do | What happened |
|---|---|---|---|
| **1 · Define it before you ask** | Problem framing | Sort a few made-up address pairs into same, different or cannot tell. Your definition is then applied to all the records, next to someone else's | **P8**: of 36,578 address points, 88.46% match exactly. Count those that differ only in how a unit or number range is written, and it is 95.63%. For the 4.37% that really differ, which side is right is not known. [Parallax](https://github.com/Zeeekrom/parallax-showcase) |
| **2 · Who checks the checker?** | Critical evaluation | Switch checks on and off: AI-written tests, an automated check, human review, independent testing | **P9**: a bug passed the first three. The same model had written the code and its tests. **T3**: a separate independent round found two other defects. [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine) |
| **3 · Instruction or safeguard?** | Engineering judgement | Place each rule in the prompt or in the code, then send the same requests again | **P9**: an AI reviewer argued its way to approving a draft whose tests had not all passed; a stricter prompt did not stop it, re-running the tests in code did. **P1**: the first attack run let 20 of 59 manipulated requests through as drafts; a rule now sends them to a person. [Rivulet LocalOps](https://github.com/Zeeekrom/rivulet-localops) |

Lesson 1 comes first: every figure in it is recorded, and the address pairs you sort are invented. In lessons 2 and 3 the projects recorded only some combinations; the rest will be marked as simulated.

## What each lesson leaves behind

A one-page method card: name, when to use it, how, what it costs, when not to use it, and the evidence. The aim is to bring the card back into the P and T projects as a working rule.

## Status

Planned. No lesson has been built yet. Part of the C series: [C0 · Beyond Code](../README.md).

Would one of these fit your team, or is the lesson you need missing? [Message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

## Reference

[1] Bret Victor, *Explorable Explanations*, 2011. https://worrydream.com/ExplorableExplanations/

Last updated 1 December 2026. © 2026 C0 Beyond Code. All rights reserved; see [LICENSE](../LICENSE).
