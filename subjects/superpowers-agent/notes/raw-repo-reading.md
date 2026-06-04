# Superpowers 项目阅读笔记

## 1. [brainstorming](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md)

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

## 2. [writing-plans](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md)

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

## 3. [using-git-worktrees](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/SKILL.md)

### 描述
当需要一个独立环境、或者在任务实施前使用。

### 目标
首先检测现有的隔离环境。然后使用原生工具。最后退而求其次使用 Git。永远不要与测试框架作对。

### 步骤
1. 检查是否已经在独立 worktree 中。
2. 创建 worktree。
3. 在新环境初始化项目。
4. 执行单侧确保环境正常。

## 4. [subagent-driven-development](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md)

### 描述
在当前会话中，实施包含独立任务的实施计划时使用。

### 目标

派发一个 subagent 完成任务，并在任务完成后执行两步检查：是否符合 spec、代码质量。

使用独立上下文，而不是继承当前当前会话历史或者上下文。

持续执行：任务执行过程中不要询问，除非遇到了无法继续的问题。

### 与 `ececuting-plans` skill 的区别

- 同一个会话，不需要切换上下文。
- 每个任务都使用新的代理（sub-agent）。
- 每个任务完成后会进行两段审查：是否符合 spec、代码质量。
- 任务执行中无需人工介入。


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

## 5. [requesting-code-review](https://github.com/obra/superpowers/blob/main/skills/requesting-code-review/SKILL.md)

### 描述

在完成任务、实现主要功能、或者合并前使用，用于验证工作是否符合要求。

派遣一个代码审查的子代理，需要为子代理精准构建必须的上下文，而不是继承当前会话历史。

### 原则

- 尽早审查
- 频繁审查

### 什么时候审查

必须触发：
- 在子代理完成任务后
- 完成主要功能后
- 合并到主分支前

建议触发：
- 遇到困难，寻找新的视角
- 重构前
- 修复复杂错误后

### 如何执行

1. 获取审查范围，使用 Git SHAs 表示。
2. 使用 prompt 模板派生一个 sub-agent。包含：
    - 描述，简单总结下你构建了什么。
    - 要求，你希望做什么、达到什么目的。
    - 起始的 commit
    - 结束的 commit
3. 根据反馈执行：
    - 立刻修复关键问题。
    - 在继续之前修复重要问题。
    - 记录次要问题。
    - 如果审查者判断错误则驳回（附上理由）。

## 6. [finishing-a-development-branch](https://github.com/obra/superpowers/blob/main/skills/finishing-a-development-branch/SKILL.md)

### 描述

当完成实现、通过所有测试、需要决定如何整合时使用。

### 目标

提供选项，根据选项执行流程，完成开发流程。

核心原则：通过测试 -> 检测环境 -> 提供选项 -> 执行流程 -> 完成清理。

### 执行流程

1. 通过测试：执行仓库的单测命令（npm test）查看是否通过，如果测试通过，继续步骤2，否则停止。
2. 检查工作区状态，根据状态展示菜单选项。
    - 普通仓库，4个选项
    - 名称分支，4个选项
    - 游离分支，3个选项（没有合并的选项）
3. 确定基础分支。
4. 展示选项（本地合并到主分支、推送到远程并创建pr、保持现状稍后处理、放弃改动）。
5. 执行步骤。
6. 清理工作区，只有本地合并、放弃改动这两个选项需要清理工作区，其他情况不动。


## 7. [test-driven-development](https://github.com/obra/superpowers/blob/main/skills/test-driven-development/SKILL.md)

### 描述

在编写代码之前使用，包括实现新功能或修复错误。先编写测试，确认它执行失败，再使用最少的代码让它通过。

原则：如果你没有亲眼看到测试用例失败，就无法知道它是否验证了正确的内容。

### 使用时机

始终遵守：
- 新功能
- 错误修复
- 重构
- 行为变更

例外情况（询问人类伙伴）：
- 一次性代码
- 生成的代码
- 配置文件

## 8. [dispatching-parallel-agents](https://github.com/obra/superpowers/blob/main/skills/dispatching-parallel-agents/SKILL.md)

### 描述

当需要处理多个独立任务（不需要共享状态、没有顺序依赖）时使用。

为每个 sub-agent 设计独立的上下文。

### 使用时机

适用场景：
- 3+ 个测试文件因为不同的原因失败。
- 多个子系统独立损坏。
- 每个问题的结局，都不需要其他问题的背景信息。
- 每个调查之间不需要共享信息。

不适用场景：
- 失败之间互相关联，修复一个，另一个可能也好了。
- 需要了解完整的系统状态。
- 代理的任务会互相干扰。

### 执行流程

1. 识别独立领域。
2. 创建聚焦的任务。
3. 派生并行的 sub-agent。
4. 审查执行结果并合并。

## 9. [executing-plans](https://github.com/obra/superpowers/blob/main/skills/executing-plans/SKILL.md)

### 描述

当已经有一份写好的计划，需要在单独的会话中执行并设置检查点时使用。

阅读计划，审核计划内容，执行计划中的任务，并最后完成报告。

这个 skill 主要是为了支持不支持 sub-agent 模式的 agent 工具，如果是类似 Claude Code、Codex 这种，更优的方式是选择 `superpowers:subagent-driven-development`。

### 执行流程

1. 加载并审查计划，如果计划有疑问，在执行之前和人类伙伴确认。
2. 执行计划。
3. 完成开发，给出通知，并执行 `superpowers:finishing-a-development-branch`。

何时停止：
1. 遇到阻塞问题。
2. 计划存在关键缺口，无法启动。
3. 不理解某个指令。
4. 验证反复失败。

何时回顾之前的步骤：
1. 人类搭档根据你的反馈更新了计划。
2. 基本方法需要重新思考。

## 10. [receiving-code-review](https://github.com/obra/superpowers/blob/main/skills/receiving-code-review/SKILL.md)

### 描述

## 11. [systematic-debugging](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging/SKILL.md)

## 12. [using-superpowers](https://github.com/obra/superpowers/blob/main/skills/using-superpowers/SKILL.md)

## 13. [verification-before-completion](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md)

## 14. [writing-skills](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md)