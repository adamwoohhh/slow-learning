---
title: Superpowers 到底让 Agent 做了什么？学习日志
type: log
status: active
created: 2026-05-26
updated: 2026-05-26
sources:
  - ../README.md
  - ../Agent.md
  - ../subjects/superpowers-agent/roadmap.md
  - ../subjects/superpowers-agent/sources/index.md
tags:
  - Superpowers
  - Agent
  - 费曼学习法
---

# Superpowers 到底让 Agent 做了什么？学习日志

## 当前状态

本主题已经开始第一站学习：先建立没有 Superpowers 约束时的 Agent 基线行为。

本主题要回答的问题是：Superpowers 这类流程约束和技能系统，究竟怎样改变 Agent 的行动顺序、验证方式、风险控制和最终输出质量。

## 已完成

- 创建主题进度索引：[`logs/index.md`](index.md)
- 创建主题学习路线图：[`subjects/superpowers-agent/roadmap.md`](../subjects/superpowers-agent/roadmap.md)
- 创建主题资料占位文档：[`subjects/superpowers-agent/sources/index.md`](../subjects/superpowers-agent/sources/index.md)
- 更新仓库入口：[`README.md`](../README.md)
- 通过 Web 搜索和本机技能文件检查，补充初始资料索引，并标记真实使用样例为后续缺口。

## 下一次学习会话

下一次学习会话应该从 [`subjects/superpowers-agent/roadmap.md`](../subjects/superpowers-agent/roadmap.md) 的“第一站：先建立 Agent 基线行为”继续。

建议第一个费曼问题：

> 在没有 Superpowers 约束时，你认为 Agent 接到“修一个 bug”任务会怎样行动？请按顺序描述它会先看什么、什么时候改文件、什么时候验证。

如果回答不完整，下一步应补充对比：普通 Agent 的自然行动链条，与 Superpowers 介入后的行动链条有哪些差异。

## 会话记录

### 2026-05-26 初始化

按照 `README.md` 当前唯一主题和 `Agent.md` 仓库规范，建立学习工作区。当前没有生成学习报告，也没有收录外部资料；后续资料需要在学习过程中补充并标注来源。

### 2026-05-26 资料检查

当前资料足够开始第一轮学习，但不够直接生成最终报告。已有资料覆盖 Superpowers 的定义、技能机制、流程约束和 Agent 架构背景；缺口是用户真实会话样例，以及使用 Superpowers 前后的行为对照。

下一步仍从路线图第一站开始。进入第三站前，需要补充至少一段真实对话或操作日志。

### 2026-05-26 第一站问答：普通 Agent 的默认行动链条

问题：在没有 Superpowers 约束时，Agent 接到“修一个 bug”任务后，通常会按什么顺序行动？

用户回答摘要：Agent 会先根据用户输入的 bug 描述定位相关代码；找到代码后按自己的理解直接修改；修改后寻找现成测试或补充测试并执行；如果不通过就继续改。用户认为最容易跳过的是方案设计，用户没有介入评审时机，只能等最终改完后再评估。

反馈：这个回答抓住了普通 Agent 的关键风险：容易从定位代码直接跳到修改代码，缺少明确的根因调查、方案设计、用户评审和验证门禁。需要补充的是，测试如果发生在修改之后，往往只能证明“当前改动能否跑通”，不能证明 Agent 曾经先确认根因，也不能证明测试覆盖的是原始 bug。

下一步：继续对比 Superpowers Agent 会在同一个 bug 修复任务里插入哪些流程约束。
