# C1 · AI 时代的思维方法

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**学怎么问、怎么怀疑、怎么设计、怎么决定，再拿真事检验**

> [!IMPORTANT]
> **想看完整的项目材料？** 设计说明、结构图、数据和样例都在里面。如果你有我的简历，点简历里的“Project notes”就能直接查看；也可以留个邮箱，我给你开通。
>
> [![找我要项目材料](https://img.shields.io/badge/%E6%89%BE%E6%88%91%E8%A6%81%E9%A1%B9%E7%9B%AE%E6%9D%90%E6%96%99-f0b44c?style=for-the-badge)](https://invite.evanh.dev/zh/request/) [![已经开通？登录 →](https://img.shields.io/badge/%E5%B7%B2%E7%BB%8F%E5%BC%80%E9%80%9A%EF%BC%9F%E7%99%BB%E5%BD%95%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/zh/c1/)

<a href="images/poster.zh.jpg"><img src="images/poster.zh.jpg" width="300" alt="一页海报"></a>

**一页海报** · [English](images/poster.en.jpg)

## 想法

AI 工具每个月都在变，用好它的思维变得慢得多：怎么提问题，答案信几分，怎么做出不会悄悄出错的东西，什么交出去、什么留在手里。这些都不用写代码，却天天用得上。

C1 把这些方法收到一处，用自己的话写，再拿自己的项目检验。首先是为了让我自己学会，分享在后。

## 方法从哪来

| 来源 | 用了什么 |
|---|---|
| **官方课程** | Claude Academy（Anthropic）：[AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations)、[AI 的能力与局限](https://academy.claude.com/courses/ai-capabilities-and-limitations)、[人机协作团队](https://academy.claude.com/courses/building-effective-human-agent-teams)、[给开发者的 AI Fluency](https://academy.claude.com/courses/ai-fluency-for-builders)、[AI 原生软件开发手册](https://academy.claude.com/courses/ai-native-sdlc-playbook)。[OpenAI Academy](https://academy.openai.com/)：公开的讲义和指南；要登录的课还没读 |
| **自己的实战** | P、T 项目里做对和做错的事 |
| **其他公开资料** | 有用的陆续加 |

在 AI 协助下整理，对照 Claude Academy 的原文核过；OpenAI 那几条还没核。

## 目前收了哪些

五类十八条。十五条在我的项目里有真事，三条还没试。

### 提问

| 方法 | 一句话 | 从哪学的 | 我自己的事 |
|---|---|---|---|
| **1 先定什么算数** | 数字取决于定义，先定义再问 | 自己的实战 | P8：同样 36,578 个地址点，看哪些差异算数，一致率是 88% 或 96% |
| **2 先写清“做完”** | 写到陌生人也能判过还是不过 | [Builders](https://academy.claude.com/courses/ai-fluency-for-builders/delegation-the-builder-s-toolkit)；[OpenAI](https://academy.openai.com/public/resources/3-prompts-champions) | T5：审查员必须对任务的每条要求作答 |
| **3 说清三件事** | 要什么、怎么做、怎么跟你配合 | [Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations/a-closer-look-at-description) | 还没试 |
| **4 重讲目的** | 字面照做、意思没到，就把目的再讲一遍；加重语气没用 | [能力与局限](https://academy.claude.com/courses/ai-capabilities-and-limitations/steerability) | 还没试 |

### 批判性思考

| 方法 | 一句话 | 从哪学的 | 我自己的事 |
|---|---|---|---|
| **5 查具体的** | 人名、日期、数字、引文、链接最容易编。口气肯定不算证据 | [能力与局限](https://academy.claude.com/courses/ai-capabilities-and-limitations/next-token-prediction) | C0：这里的数字发布前都和来源页对过 |
| **6 事实、推断、未知分开** | 指定能用的来源。“来源里没有”也是答案 | [OpenAI](https://academy.openai.com/public/clubs/government/resources/legal-workflows) | P9：助手会说证据不足。P8：哪边对不知道，就写不知道 |
| **7 请它反对** | 带着错的前提去问，它容易顺着你说。要明着请它反对 | [能力与局限](https://academy.claude.com/courses/ai-capabilities-and-limitations/how-ai-gets-its-character) | 还没试 |
| **8 换几个角度看** | 对不对、好不好、合不合适、好不好用、负不负责。“能跑”只占一项 | [Builders](https://academy.claude.com/courses/ai-fluency-for-builders/discernment-for-code) | P9：代码过了测试、检查和人工审查，日志时区还是错的 |

### 工程思维

| 方法 | 一句话 | 从哪学的 | 我自己的事 |
|---|---|---|---|
| **9 让别人来查** | 做的人和查的人是同一个，盲点也一样 | 自己的实战；[开发手册](https://academy.claude.com/courses/ai-native-sdlc-playbook/give-claude-a-feedback-loop) | P9：出错的代码和它的测试是同一个模型写的。T5：由另一家的智能体审 |
| **10 必须成立的写进代码** | 叮嘱只是让它更可能，代码里的检查才是强制，还要放在干活的人关不掉的地方 | 自己的实战；[开发手册](https://academy.claude.com/courses/ai-native-sdlc-playbook/hooks-as-approval-gates) | P9：更严的提示词没拦住 AI 审查员放行坏草稿，重跑测试拦住了。P1：加规则之前，59 条动过手脚的请求放过了 20 条 |
| **11 干活的改不了测试** | 修 bug 先写会失败的测试，修的人改不了它 | [开发手册](https://academy.claude.com/courses/ai-native-sdlc-playbook/give-claude-a-feedback-loop) | T3 查 P9：修两个缺陷的智能体不许改测试 |
| **12 要紧的放前面** | 窗口满了会悄悄截掉，埋在长输入中间的容易被忽略 | [能力与局限](https://academy.claude.com/courses/ai-capabilities-and-limitations/working-memory) | T5：开场上下文减了 52% 和 70%，对质量的影响还没量 |

### 人机分工

| 方法 | 一句话 | 从哪学的 | 我自己的事 |
|---|---|---|---|
| **13 先拆问题再分工** | 先把问题拆开，再问哪块给 AI | [Builders](https://academy.claude.com/courses/ai-fluency-for-builders/delegation-the-builder-s-toolkit)；[Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations/a-closer-look-at-delegation) | P1：模型建议，固定规则判定，人批准 |
| **14 一件事一个负责人，公开写着** | 智能体也算，写在大家都看得到的地方 | [人机团队](https://academy.claude.com/courses/building-effective-human-agent-teams/practical-ways-to-get-started) | T5：所有活在一块看板上，先领再做 |
| **15 写明什么时候停** | 数据缺、过期、互相矛盾，就停下找人 | [OpenAI](https://academy.openai.com/public/resources/skill-lab-template-agent-requirements-doc-2026-04-30) | P9：同一笔付款两种说法，交给人 |
| **16 权限一步步放** | 先给查得了的活。同一类活连着做好几次，再放宽这一类 | [人机团队](https://academy.claude.com/courses/building-effective-human-agent-teams/practical-ways-to-get-started) | P9：每周的智能体只能开草稿 PR |

### 责任

| 方法 | 一句话 | 从哪学的 | 我自己的事 |
|---|---|---|---|
| **17 先提、先看、再批** | 没人看过之前，不发、不改、不分享 | [开发手册](https://academy.claude.com/courses/ai-native-sdlc-playbook/hooks-as-approval-gates)；[OpenAI](https://academy.openai.com/public/resources/skill-lab-handout-managing-daily-work) | P1、P9、T5：AI 可以提建议、做审查，最后点头的是人 |
| **18 自己担着** | “AI 写的”不是理由。说清查过什么、没查什么 | [Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations/a-closer-look-at-diligence)；[Builders](https://academy.claude.com/courses/ai-fluency-for-builders/stand-behind-what-you-build) | 每个项目的页面都列出没做的 |

第 18 条的“没查什么”是我自己加的：课里要求说明查过什么、AI 做了什么，没要求写没查的。

## 先不当真的说法

批判性思考也要用在课程身上。下面两句听着有道理，读到的课文里没给数据：

- 一套用 AI 的框架，换什么新模型都管用（Fluency 的课程介绍）；
- 给每件交给智能体的活写一份“过关”标准，扩大人和智能体之间的信任最快（人机团队第 5 课）。

我自己也还没有数据证明，减了上下文质量不会掉。[T6](https://github.com/Zeeekrom/agent-performance-showcase/blob/main/README.zh-CN.md) 第一轮试了一种裁剪，没证明有好处，有一道题还做差了；样本小，不能当定论。

## 一条方法怎么学

1. **读**原文，用大白话写出来。
2. **用**在一件真事上，用和不用各做一遍。
3. **比**，没起作用的也留着。
4. **留或丢**，写成一页：什么时候用、怎么做、代价、什么时候别用、证据。

## 状态

方法已收集。有几条自己动手比读更明白，打算做成能动手试的短课，还没做。属于 C 系列：[C0 · 代码之外的能力](../README.zh-CN.md)。

哪几条你在工作里用，还缺哪条？[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

方法都是用自己的话概括的，没有搬课程的文字、场景和设计。课程归各自的发布方，它们和本仓库没有关联，也没有认可本仓库；想学请点链接去上。

最后更新于 2026 年 12 月 31 日。© 2026 C0 Beyond Code，保留所有权利，见 [LICENSE](../LICENSE)。
