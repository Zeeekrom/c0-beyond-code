# C0 · 代码之外的能力

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**思考和做事的方法：从课程学，从公开资料学，从实战学，再拿真项目检验。** 整个系列都在这一个仓库里，包括 C1 和 C2。

> [!IMPORTANT]
> **想看完整的项目材料？** 各个项目的设计说明、结构图、数据和关键代码都在里面。如果你有我的简历，点简历里的“Project notes”就能直接查看；也可以留个邮箱，我给你开通。
>
> [![找我要项目材料](https://img.shields.io/badge/%E6%89%BE%E6%88%91%E8%A6%81%E9%A1%B9%E7%9B%AE%E6%9D%90%E6%96%99-f0b44c?style=for-the-badge)](https://invite.evanh.dev/zh/request/) [![已经开通？登录 →](https://img.shields.io/badge/%E5%B7%B2%E7%BB%8F%E5%BC%80%E9%80%9A%EF%BC%9F%E7%99%BB%E5%BD%95%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/zh/)

<a href="images/poster.zh.jpg"><img src="images/poster.zh.jpg" width="300" alt="一页海报"></a>

**一页海报** · [English](images/poster.en.jpg)

## 这是什么

有了 AI，写代码、写文字、出主意都变便宜了。难的还是三件事：问什么，答案信不信，看到的好东西怎么用起来。这个系列做的就是这三件事。

C1 讲思维：怎么问、怎么怀疑、怎么设计、怎么决定。C2 讲怎么把每天看到的东西用起来。主角是想法，以及人和 AI 怎么分工。用得上技术的地方也会谈，深入弄懂技术归 T 系列。

头两个从 AI 入手，因为我每天都在用。整个系列不限于 AI：组织怎么做决定、怎么把一件事讲给人听、规则要求什么，都在范围里。

编号：**C0** 就是这个总入口。**P** 是我的产品项目，总入口是 **P0** [p0-projects](https://github.com/Zeeekrom/p0-projects/blob/main/README.zh-CN.md)。**T** 是技术研究，总入口是 **T0** [t0-tech-lab](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。三个系列在 [evanh.dev](https://evanh.dev) 都有介绍。

## 系列里有什么

| 编号 | 研究 | 要回答的问题 | 进度 | 取材 | 查看 |
|---|---|---|---|---|---|
| **C1** | AI 时代的思维方法 | 怎么问得好、怀疑得对，怎么设计才能让错误露出来，什么该交给 AI？ | 收了十八条方法，十五条有真事对照 | Anthropic 的课程、OpenAI 的公开讲义、P 和 T 项目 | [C1](c1-thinking-methods/README.zh-CN.md) |
| **C2** | AI 雷达 | 每天都有好想法。怎么找到、怎么试、怎么决定用还是不用？ | 雷达和人来挑在用，其余计划中 | AI 雷达、T1、T3、P 系列 | [C2](c2-ai-radar/README.zh-CN.md) |
| **C3** | AI Training Session | — | 筹划中：和他人合作，我担任讲师（tutor），其余待定 | — | 领英 [SoftGenius Club](https://www.linkedin.com/company/softgenius-club/) · 网站 [softgeniusclub.com.au](https://www.softgeniusclub.com.au/) |

### C1 · AI 时代的思维方法

非技术课程里教的批判性思考、提问、工程思维、和 AI 怎么协作，用自己的话写出来，再和我项目里发生过的事对照。Anthropic 的官方课程和 OpenAI 的公开讲义是一个重要入口，自己的实战是另一个。

### C2 · AI 雷达

一个 AI 雷达，后面接着一条内循环：我来挑，AI 把想法连到项目，我来批，拿不准的 T1 先试，站得住的用进 P 项目，结果再告诉雷达下一次找什么。

## P、T、C 怎么互相用

```mermaid
flowchart LR
  C2["C2 · AI 雷达找想法"] -- "拿不准的" --> T["T · 弄懂一项技术"]
  C2 -- "核实过的" --> P["P · 从实际需求做出的系统"]
  T -- "站得住的" --> P
  C1["C1 · 思维方法"] -- "做事方法" --> P
  P -- "案例和教训" --> C1
  P -- "结果、卡住的问题" --> C2
```

T 到 P 这一步已经在用，用在哪里见 [T0](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。C1 已经在用 P 的案例，其余和 C 相连的几步还在计划。

## 这个系列守的规矩

- **真实记录和模拟分开标。** 一个数字要么来自真实运行，要么写明是模拟。
- **由人决定。** AI 可以筛、可以连、可以提；不批准、不发布、不改自己的规则。
- **“没帮上忙”也是结果。** “没有联系”也是。
- **先做小的。** 一次只做一课，或者只试一条。

## 联系、状态和条款

如果你在工作里碰到过同样的问题，我想听听你怎么处理：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

C1、C2 都在用。最后更新于 2026 年 12 月 31 日。C3 和他人合作；C1、C2 是个人的独立研究，和任何机构、厂商没有关联，也没有得到它们的认可。关于 P、T 项目的数字出自那些项目自己的公开页面。

© 2026 C0 Beyond Code，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
