# Superpowers 项目拆解

## 第一个 Skill: [brainstorming](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md)

### 描述
你必须在任何创造性工作之前使用它（新增功能、构建组件等），在实现之前探索用户的意图、需求和设计。

### 目标
将灵感转化结构化的设计和实现规范。禁止在完成设计和规范，并获得用户同意之前，修改任何代码。
特别强调的是，不要因为项目简单而跳过这个流程。

### 检查项
1. 探索项目上下文。
2. 如果涉及到视觉问题，使用独立的视觉信息展示，不要和问题澄清混在一起。
3. 提出澄清问题。一次一个问题，明确目标、限制条件和成果标准。
4. 准备 2-3 套设计方案，并且给出利弊分析和自己的推荐。
5. 展示设计方案，按照复杂度分段展示，每段都需要获得用户的批准。
6. 编写 spec 文档。
7. 自我审查 spec 文档。
8. 请用户审查 spec 文档。
9. 进度到实现阶段，使用 `superpowers:writing-plans` skill。

## 第二个 Skill [writing-plans](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md)

### 描述
当你有了一个多步骤任务的 spec 时，在改代码之前使用它。

### 目标
假设工程师没有任何项目上下文知识、没有设计品味。将一切改动都记录下来（每个任务修改的文件、改动代码、测试用例、文档以及测试方法）。遵循 DRY. YAGNI. TDD 原则，频繁提交。

如果需要在独立的 worktree 环境工作，使用 `superpowers:using-git-worktrees` skill。

特别检查：如果 spec 包含了多个子系统，应该拆分成多个 spec，如果没有这么做，建议拆分成多个 plan。

### 文件结构设计规范
- 设计边界清晰、接口友好的单元，一个文件只有一个职责。
- 偏好小而指责明确的文件。
- 把共同变化的文件放在一起（按照职责而不是技术架构拆分）。
- 如果是已有的仓库，尽量遵循已有的偏好，除非难以管理再尝试将大文件拆小。

### 任务细化

每个步骤对应一个操作

1. 先写失败的测试用例。
2. 执行测试用例，确保它真的失败了。
3. 用最小的代码实现，让测试用例成功。
4. 执行测试用例，确保它真的成功了。
5. 提交。

### 执行选项

完成 plan 后，提供两个选项：
- 子代理驱动，使用 `superpowers:subagent-driven-development`。
- 内联执行，使用 `superpowers:executing-plans`。

## 第三个 Skill [using-git-worktrees](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/SKILL.md)

### 描述
当需要一个独立环境、或者在任务实施前使用。

### 目标
首先检测现有的隔离环境。然后使用原生工具。最后退而求其次使用 Git。永远不要与测试框架作对。

### 步骤
1. 检查是否已经在独立 worktree 中。
2. 创建 worktree。
3. 在新环境初始化项目。
4. 执行单侧确保环境正常。

## 第四个 Skill [subagent-driven-development](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md)

### 描述
当在一个独立的任务中开始实施步骤的时候使用。

### 目标

派发一个 subagent 完成任务，并在任务完成后执行两步检查：是否符合 spec、代码质量。

持续执行：任务执行过程中不要询问，除非遇到了无法继续的问题。

### 模型选择

1. 根据任务难度，选择最简单的模型。
2. 机械性任务使用快速且成本低廉的模型（spec确定后大部分任务都是机械的）。
3. 架构设计和审核，使用最强大的模型。

复杂度判断：
- 涉及 1-2 个文件，且 spec 完整。- 低成本模型
- 涉及多个文件，且集成存在问题。 - 标准模型
- 需要设计判断，或对代码库广泛的了解。 - 最强模型

### 任务执行状态

- DONE，进入规范审查。
- DONE_WITH_CONCERNS，任务已完成但是存在疑虑，需要再次确认。
- NEEDS_CONTEXT，缺乏必要的上下文。
- BLOCKED，任务阻塞：
    - 上下文问题，请补充。
    - 任务复杂度高，请重新指派模型。
    - 任务规模大，请重新拆分。
    - 计划有误，人工处理。
    - 请不要在没有任何修改的情况下重新让子代理重试。