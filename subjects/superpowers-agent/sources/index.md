---
title: Superpowers 到底让 Agent 做了什么？资料索引
type: source
status: active
created: 2026-05-26
updated: 2026-05-26
sources:
  - ../../../README.md
  - ../../../Agent.md
  - https://github.com/obra/superpowers
  - https://claude.com/plugins/superpowers
  - https://code.claude.com/docs/en/skills
  - https://arxiv.org/abs/2604.14228
tags:
  - Superpowers
  - Agent
  - 学习资料
---

# Superpowers 到底让 Agent 做了什么？资料索引

## 当前资料覆盖判断

当前资料已经足够开始第一轮学习，但还不够支撑最终学习报告。

足够开始的原因：已经有官方插件页、源仓库、Claude Code 技能文档、Claude Code 架构论文，以及本机已安装的 Superpowers 技能文件，可覆盖“Superpowers 是什么”“技能如何触发”“流程门禁如何改变 Agent 行为”等基础问题。

仍然不足的原因：第三站“把流程映射到可观察行为”需要真实会话样例，最好来自用户自己的使用场景。公开资料能解释机制，但不能替代一段真实对话中的前后行为对照。

## 已有本地资料

- [仓库入口](../../../README.md)：记录当前唯一学习主题和下一次学习入口。
- [仓库规范](../../../Agent.md)：规定语言、目录层级、学习流程和页面元数据。
- 本机 Superpowers 技能目录：`/Users/bytedance/.codex/superpowers/skills/`
  - `using-superpowers/SKILL.md`：解释为什么每次任务前要先判断并调用技能。
  - `brainstorming/SKILL.md`：解释为什么复杂任务要先澄清、提出方案、写设计。
  - `test-driven-development/SKILL.md`：解释为什么实现前要先写失败测试。
  - `systematic-debugging/SKILL.md`：解释为什么修 bug 前要先做根因分析。
  - `verification-before-completion/SKILL.md`：解释为什么交付前要先拿到验证证据。

## 已搜集 Web 资料

| 资料 | 来源类型 | 适用阶段 | 推荐理由 | 待确认风险 |
| --- | --- | --- | --- | --- |
| [obra/superpowers GitHub 仓库](https://github.com/obra/superpowers) | 源仓库 | 第二站、第四站 | 直接说明 Superpowers 是由可组合技能和初始指令构成的软件开发方法论，可用于理解整体机制。 | 仓库内容会随版本变化，学习时应以当前安装版本做对照。 |
| [Superpowers 插件页](https://claude.com/plugins/superpowers) | 官方插件说明 | 第二站、第四站 | 概括了 brainstorming、TDD、debugging、subagent development、code review、skill authoring 等能力，适合快速建立全局图。 | 插件页偏产品介绍，需要结合技能源码验证细节。 |
| [Claude Code Skills 文档](https://code.claude.com/docs/en/skills) | 官方文档 | 第二站 | 解释 `SKILL.md`、frontmatter、自动发现、技能位置和触发方式，适合理解“技能”这个载体。 | 文档讲的是 Claude Code 技能机制，不等同于 Superpowers 的具体流程设计。 |
| [Dive into Claude Code: The Design Space of Today's and Future AI Agent Systems](https://arxiv.org/abs/2604.14228) | 论文 | 第一站、第四站 | 提供 Agent 系统架构背景，尤其是工具循环、权限、技能、插件、上下文和子代理等设计空间。 | 论文不是专门研究 Superpowers，需要只引用其中与 Agent 行为机制相关的部分。 |
| [using-superpowers 技能说明镜像](https://claudemarketplaces.com/skills/obra/superpowers/using-superpowers) | 社区镜像 | 第二站 | 适合快速理解 meta-skill 如何强制先做技能判断，解释“为什么 Agent 不再直接 improvising”。 | 非官方镜像，关键内容应回到源仓库或本机技能文件确认。 |

## 待补充资料

- 一段用户自己实际使用 Superpowers 的对话或操作日志。
- 一段没有 Superpowers 约束时的 Agent 行为样例，用来和 Superpowers 版本对照。
- 当前本机 Codex 中 Superpowers 技能的触发记录或可观察片段。
- 学习过程中确认过的术语解释、流程图或引用来源。

## 建议用户自行提供的资料

- 你最近一次让 Agent 修 bug、写功能、做 review 或调试的真实对话记录。
- 如果有的话，同类任务在没有 Superpowers 约束时的对话记录。
- 你觉得 Superpowers 让体验变好或变啰嗦的具体片段。
- 你最关心的判断标准：效率、质量、少犯错、可控性、可审计性，或上下文消耗。

## 收录规则

- 不编造引用；无法追溯来源的主张，要标注为待确认。
- 每条资料应说明它支持路线图中的哪一站。
- 外部资料收录后，应同步更新对应日志和路线图的 `sources` 字段。

## 下一次学习会话

下一次学习会话开始时，先回到 [`roadmap.md`](../roadmap.md) 的“第一站：先建立 Agent 基线行为”。第一轮学习可以先使用本页已有资料；进入第三站前，需要补充至少一段真实使用样例。
