# Prototype Design: Lesson 1 — Define It Before You Ask

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](prototype-lesson-01.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](prototype-lesson-01.zh-CN.md)

**Status:** Design specification complete (not built yet). Part of [C1 · Thinking Methods for the AI Era](README.md) ([Method 1](README.md#asking)).

## 1. Why start with this lesson

Lesson 1 teaches **Method 1: Decide what counts first** (*"A number depends on a definition. Settle it before asking."*).

Three reasons make it the right first prototype:

1. **100% backed by recorded public summary figures.** Every percentage comes from P8's real comparison across **36,578 address points**, so the core interaction needs no simulated middle values.
2. **Clear to both technical and non-technical readers.** Anyone who has ever asked for a match rate, completion rate, or count has run into two conflicting numbers built from the same data.
3. **Zero backend cost.** The prototype runs with deterministic client-side rules—no server, no database, and no live model API calls.

## 2. Five-step interactive flow

```mermaid
flowchart LR
  S1["1. Predict: guess the gap"] --> S2["2. Classify sample pairs"]
  S2 --> S3["3. Watch 36,578-record total shift"]
  S3 --> S4["4. Compare two real roles side by side"]
  S4 --> S5["5. Transfer check and copyable prompt"]
```

1. **Predict first.** Before touching any rule, the reader sees the prompt *"Do these two public address lists agree? What single match rate would you report?"* and picks an intuitive guess (for example: one fixed rate vs 1–2% difference vs a 7+ percentage-point swing). The guess is locked without spoiling the answer.
2. **Classify concrete sample pairs.** The reader toggles or sorts made-up address pairs into **Count as agreement** or **Do not count as agreement**.
3. **Watch the whole total recalculate in real time.** Each rule switch updates the headline match rate and stacked bar across all **36,578** records, then compares the result against the reader's Step 1 guess.
4. **Compare two valid definitions side by side.** One click shows why a strict mailing check (**88.46%**) and a normalised location check (**95.63%**) are both telling the truth—and highlights the remaining **4.37%** where the two lists genuinely disagree and neither side can be proven right from the comparison alone.
5. **Check understanding and take one line to work.** A short transfer question tests the habit on a new work scenario, followed by a copyable "define what counts first" starter block.

## 3. Screen layout and data boundary

### Layout (*ladder of abstraction*)

The desktop layout pairs concrete cases on the left with the aggregate consequence on the right (stacking vertically on mobile):

```text
+-----------------------------------+-----------------------------------+
| CONCRETE: Sample Address Rules    | ABSTRACT: Impact on 36,578 Points |
|                                   |                                   |
| [x] Exact same address            | Reported agreement rate:          |
|     "12 Smith St" vs "12 Smith St"|          88.46%  -->  95.63%      |
|                                   |                                   |
| [ ] Unit / range format differs   | [=============|===|.]             |
|     "Unit 2, 14 Davey" vs "2/14"  |  Exact 88.46% | Format 7.16%      |
|     "10-12 Macquarie" vs "10"     |               | Different 4.37%   |
|                                   |                                   |
| [ ] Different street / number     | Your Step 1 guess vs result       |
|     "25 Elizabeth" vs "25 Bathurst" | Strict view vs Normalised view    |
+-----------------------------------+-----------------------------------+
```

### Recorded numbers vs made-up examples

To follow the series rule (*recorded and simulated/illustrative stay labelled apart*), every number and example in the interface is tagged:

| Rule bucket | Share of 36,578 records | Source status | Fictional UI examples |
|---|---|---|---|
| **Exact match** | **88.46%** | **Recorded** (P8 public summary) | `12 Smith St, Hobart TAS 7000` vs `12 Smith St, Hobart TAS 7000` |
| **Formatting differences only** (unit prefix or street-number range) | **7.16%** | **Recorded** (P8 public summary) | `Unit 2, 14 Davey St` vs `2/14 Davey St`; `10-12 Macquarie St` vs `10 Macquarie St` |
| **Genuinely different** (ground truth unknown from comparison alone) | **4.37%** | **Recorded** (P8 public summary) | `25 Elizabeth St` vs `25 Bathurst St` |

*Design choice for v1:* Keep the two formatting examples inside a single **7.16%** toggle group so every displayed percentage stays strictly recorded without inventing an artificial split between unit numbers and street ranges.

## 4. How understanding is checked

Interactive diagrams fail when readers merely click buttons for fun. Three small checks turn clicking into judgement:

1. **Prediction lock (Step 1 → Step 3):** The surprise comes from seeing your own rule choice move the number away from your initial guess.
2. **Unknown ground-truth callout (Step 4):** Even if a reader toggles the `4.37%` bucket, the UI explains why comparing two lists still leaves an open question (*which* side is right is **not known**—linking directly to Method 6).
3. **Transfer question (Step 5):** Present a fresh prompt—*"How many meaningful PRs did we ship this week?"*—and ask which definition must be settled before running the count (for example: whether draft PRs or doc-only edits count), rather than adding *"please count carefully"* to the prompt.

### Copyable takeaway

At the end of the page, the reader picks a task type (record comparison, engineering metrics, or support tickets), types one edge case to exclude, and copies a three-line prompt prefix:

> *Before counting, use this definition of what counts: [included cases]. Exclude: [edge case]. Report uncertain or conflicting items separately instead of guessing which side is right.*

## 5. Method card embedded in the page

- **When to use:** Before asking AI (or an analyst) *"how many"*, *"what percentage"*, or *"did it improve?"*
- **How:** Pick 3 boundary cases first, decide **counts / does not count / unknown** for each, then run the count.
- **Cost:** Two minutes up front to agree on edge cases.
- **When not to use:** Rough early exploration where only order of magnitude matters and nobody will act on the exact percentage.
- **Evidence:** P8 address comparison (`36,578` points: `88.46%` exact, `7.16%` formatting only, `95.63%` combined, `4.37%` different with unknown ground truth). Example addresses are fictional.

## 6. Technical footprint and v1 scope

- **Stack:** Single static HTML/CSS/JS page (or self-contained static web component), zero backend, zero external API calls, tap-friendly controls on mobile, bilingual toggle (`EN / 中文`).
- **Out of scope for v1:** Live LLM calls, user accounts, database persistence, and Lessons 2–3 builds (Lesson 2 on check ablation and Lesson 3 on prompt vs code safeguards will be designed separately).
- **Attribution:** Interactive design inspired by Bret Victor's *Explorable Explanations* (2011). Independent personal study; not affiliated with or endorsed by Anthropic or OpenAI.

Last updated 7 December 2026. © 2026 C0 Beyond Code. All rights reserved; see [LICENSE](../LICENSE).
