# C1 · AI 时代的工程思维

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**可探索式互动课：同一件事，两种做法**

## 想法

怎么用好 AI 的建议，听着都对，转头就忘。这些课让你自己动手：用某个方法做一遍，再不用它做一遍，看结果怎么变。

这种形式有名字，叫**可探索式讲解**（explorable explanation）[1]：一段可以拖、可以切换、可以重跑的文字，读的人能自己检验它说得对不对。

## 一课怎么上

| 步 | 你做什么 | 专业叫法 |
|---|---|---|
| **试** | 用和不用这个方法，并排各做一遍 | what-if 模拟 |
| **拆** | 拿掉一个部分，看哪里先出错 | 消融（ablation） |
| **用** | 带走一段提示词或一张清单，用到自己的工作里 | 迁移练习 |
| **证据** | 看真项目里发生过什么，附出处 | 真实记录 |

## 前三课

| 课 | 方法 | 你做什么 | 真事 |
|---|---|---|---|
| **1 · 先定义，再提问** | 问题定义 | 把几对虚构的地址分成“一样、不一样、说不准”，你的分法会套到全部记录上，旁边是另一个人的分法 | **P8**：36,578 个地址点里，完全一致的占 88.46%；只是单元号或门牌区间写法不同的也算一致，就是 95.63%。真不一样的 4.37%，哪边对不知道。[Parallax](https://github.com/Zeeekrom/parallax-showcase/blob/main/README.zh-CN.md) |
| **2 · 谁来检查检查者** | 批判性评估 | 逐项开关：AI 写的测试、自动检查、人工审查、独立测试 | **P9**：一个错误通过了前三道，代码和测试是同一个模型写的。**T3**：另一轮独立测试查出两个别的缺陷。[Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine/blob/main/README.zh-CN.md) |
| **3 · 叮嘱，还是护栏** | 工程判断 | 把每条规矩放进提示词或代码，同一批请求再发一遍 | **P9**：AI 审查员说服自己放行了一份测试没全过的草稿，更严的提示词没拦住，在代码里重跑测试拦住了。**P1**：第一轮攻击里，59 条被动过手脚的请求有 20 条成了草稿，现在有一条规则把它们交给人。[Rivulet LocalOps](https://github.com/Zeeekrom/rivulet-localops/blob/main/README.zh-CN.md) |

先做第 1 课：里面的数字全是真实记录，要你分的地址是虚构的。第 2、3 课，项目只记录过其中一些组合，其余会标成模拟。

## 每课留下什么

一张一页的方法卡：名字、什么时候用、怎么做、代价、什么时候别用、证据。目标是把卡片带回 P、T 项目，当做事的规矩。

## 状态

计划中，还没有做出来的课。属于 C 系列：[C0 · 代码之外的能力](../README.zh-CN.md)。

哪一课适合你的团队，或者你要的那一课不在里面？[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

## 参考

[1] Bret Victor, *Explorable Explanations*, 2011. https://worrydream.com/ExplorableExplanations/

最后更新于 2026 年 12 月 1 日。© 2026 C0 Beyond Code，保留所有权利，见 [LICENSE](../LICENSE)。
