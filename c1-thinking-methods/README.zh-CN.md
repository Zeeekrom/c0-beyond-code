# C1 · AI 时代的思维方法

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**学怎么问、怎么怀疑、怎么设计、怎么决定，再拿真事检验**

> [!IMPORTANT]
> **受邀资料室：这个项目的完整介绍。** 有本页没放的设计说明、取舍、数据和样例。第一次来请先申请，获批的邮箱才收得到登录验证码。
>
> [![申请查看](https://img.shields.io/badge/%E7%94%B3%E8%AF%B7%E6%9F%A5%E7%9C%8B-f0b44c?style=for-the-badge)](https://invite.evanh.dev/zh/request/) [![已获批准？登录 →](https://img.shields.io/badge/%E5%B7%B2%E8%8E%B7%E6%89%B9%E5%87%86%EF%BC%9F%E7%99%BB%E5%BD%95%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/zh/c1/)

## 想法

AI 工具每个月都在变，用好它的思维变得慢得多：怎么提问题，答案信几分，怎么做出不会悄悄出错的东西，什么交出去、什么留在手里。这些都不用写代码，却天天用得上。

C1 把这些方法收到一处，用自己的话写，再拿自己的项目检验。首先是为了让我自己学会；分享在后，互动课是分享的一种形式。

## 方法从哪来

| 来源 | 用了什么 |
|---|---|
| **官方课程** | Claude Academy（Anthropic）：[AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations)、[AI 的能力与局限](https://academy.claude.com/courses/ai-capabilities-and-limitations)、[人机协作团队](https://academy.claude.com/courses/building-effective-human-agent-teams)、[给开发者的 AI Fluency](https://academy.claude.com/courses/ai-fluency-for-builders)、[AI 原生软件开发手册](https://academy.claude.com/courses/ai-native-sdlc-playbook)。[OpenAI Academy](https://academy.openai.com/)：公开的讲义和指南；要登录的课还没读 |
| **自己的实战** | P、T 项目里做对和做错的事 |
| **其他公开资料** | 有用的陆续加 |

第一遍是 2026 年 12 月 1 日在 AI 协助下整理的。12 月 18 日对照 Claude Academy 的原文核了一遍，改了九条的说法或出处；OpenAI 那几条还没核。

## 目前收了哪些

五类十八条。十五条在我的项目里有真事，三条还没试。另有一条候选，刚用过一次。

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
| **17 先提、先看、再批** | 没人看过之前，不发、不改、不分享 | [开发手册](https://academy.claude.com/courses/ai-native-sdlc-playbook/hooks-as-approval-gates)；[OpenAI](https://academy.openai.com/public/resources/skill-lab-handout-managing-daily-work) | P1、P9、T5：智能体不能批准、不能合并 |
| **18 自己担着** | “AI 写的”不是理由。说清查过什么、没查什么 | [Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations/a-closer-look-at-diligence)；[Builders](https://academy.claude.com/courses/ai-fluency-for-builders/stand-behind-what-you-build) | 每个项目的页面都列出没做的 |

第 18 条的“没查什么”是我自己加的：课里要求说明查过什么、AI 做了什么，没要求写没查的。

### 候选：先要地图，再问路

| 方法 | 一句话 | 从哪学的 | 我自己的事 |
|---|---|---|---|
| **19 先要地图，再问路** | AI 只答你问的；不知道有这个概念，就问不出来。先要一张名词清单，再决定往哪走 | 自己的实战 | C2：改 AI 雷达的推荐之前，先列了三十来个名词。“点了有用就多推”我想到了；“少推这类”和“排在上面的本来就更容易被点”，是清单上才看到的 |

怎么做：

1. 先自己想一会儿，写下来，免得被 AI 带着走。
2. 让 AI 查别人的经验、课程和公开资料，**只列专有名词**。
3. 每个名词配一句解释、一个自己项目里的案例。
4. 一个个聊过去，和第 1 步写的对照，多出来的就是这次学到的。
5. 想得差不多了再动手。
6. 用完回头看：哪些真用上了。

第一次走到第 3 步。走完六步，再决定收不收进正式的清单。

## 先不当真的说法

批判性思考也要用在课程身上。下面两句听着有道理，读到的课文里没给数据：

- 一套用 AI 的框架，换什么新模型都管用（Fluency 的课程介绍）；
- 给每件交给智能体的活写一份“过关”标准，扩大人和智能体之间的信任最快（人机团队第 5 课）。

我自己也还没有数据证明，减了上下文质量不会掉。这件事归 T6 去查。

## 一条方法怎么学

1. **读**原文，用大白话写出来。
2. **用**在一件真事上，用和不用各做一遍。
3. **比**，没起作用的也留着。
4. **留或丢**，写成一页：什么时候用、怎么做、代价、什么时候别用、证据。

## 一种表现形式：互动课

有些方法，自己动手比读更明白。这些我打算做成短课，让你先猜结果、切换规则、再把同一件事用和不用这个方法各跑一遍。这种形式叫**可探索式讲解**（explorable explanation）[1]。

### 互动课打算怎么做（设计思路）

动工写代码前，先拆解了几套公开课程和经典交互讲解的做法：[Claude Academy](https://academy.claude.com)（用小型团队模拟、逐项开关能力、先描述再挑刺的压力测试，以及把自评汇总成可带进对话框的提示词）、[OpenAI Academy](https://academy.openai.com) 的公开 Skill Labs 与讲义（统一示例数据包、工作流工作表和分享前核查清单），以及 Bret Victor 的 *Explorable Explanations*（把控制参数嵌进论证里，改一处数字实时重算）。

对比之后，C1 的互动课定了三条原则：

1. **小样例直接联动大总数（抽象阶梯）。** 只点按钮换两句文案没有用。每节课都要把具体的单条样例操作，实时映射到整体结果上：在样例上改一条口径，旁边的全局数字立刻跟着变。
2. **先猜，再看结果。** 纯动画看一遍很容易滑过去。每节课开头先让读者凭直觉选一个预期结果，再用他自己设定的规则算出来对比，制造一次“预期落差”。
3. **对照两种合理做法，带走一句能用的话。** 工作里的问题很少只有一个标准答案。互动里并排展示两种真实视角，结尾附一道新场景的迁移判断，并生成一段可直接复制去工作里用的提示词或核对清单。

每节课按 **先猜 → 动手试 → 并排对照 → 检验与带走** 四步设计，用纯静态前端逻辑运行（不接后端也不调大模型 API），并严格把来自真实项目的记录数字和模拟步骤分开标明。

### 计划中的互动课

| 课 | 方法 | 你做什么 | 原型设计方案 |
|---|---|---|---|
| **先定义，再提问** | 1 | 先猜一致率，再给几对虚构地址定口径，看 P8 真实 36,578 条记录的总数怎么跳 | [第 1 课方案](prototype-lesson-01.zh-CN.md) |
| **谁来检查检查者** | 8、9 | 逐项开关各道检查（AI 自写测试、自动检查、人工审查、独立测试），看每一道为什么会一起漏掉 | 计划中 |
| **叮嘱，还是护栏** | 10 | 把规矩在提示词和代码之间挪动，同一批请求再发一遍 | 计划中 |

真实记录和模拟的结果会分开标。

## 状态

方法已收集，并对照 Claude Academy 原文核过一遍；互动设计思路已整理，第 1 课原型方案已写好（尚未开始做代码）。属于 C 系列：[C0 · 代码之外的能力](../README.zh-CN.md)。

哪几条你在工作里用，还缺哪条？[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

方法都是用自己的话概括的，没有搬课程的文字、场景和设计。课程归各自的发布方，它们和本仓库没有关联，也没有认可本仓库；想学请点链接去上。互动形式的灵感来自 Bret Victor 的 *Explorable Explanations*。

[1] Bret Victor, *Explorable Explanations*, 2011. https://worrydream.com/ExplorableExplanations/

最后更新于 2026 年 12 月 19 日。© 2026 C0 Beyond Code，保留所有权利，见 [LICENSE](../LICENSE)。
