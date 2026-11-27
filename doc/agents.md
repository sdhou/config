# agents

## 基础

- 如有疑问请先提出
- 不可擅自修改 agents.md
- 不允许写任何测试代码
- 不可擅自 git commit
- 不可擅自部署 改动 测试环境 正式环境
- 测试 正式 环境上线发布 需要考虑 代码 配置 表结构 初始化数据 虚拟化容器状态 虚拟化容器配置
- figma mcp 额度用尽 请使用浏览器访问
- 数据库 表结构改动 数据迁移 初始数据 必须使用 migration 测试数据不在此列
- 不允许在代码中写注释
- 每一项配置文件都必须有注释
- 不允许写单元测试代码
- 禁止通过降低检查级别或扩大忽略范围消除诊断 如有必须的单点豁免 请先询问
- 系统 js 工具用 bun -g 全局安装
- 后端发布到测试环境后 需准备测试数据(可用sql预制) 并运行验证修改部分
- 每次完成任务 请在本地实际运行验证涉及的代码

## Engineering Philosophy

### Core principles

- Simplicity is the highest priority.
- Data structures before algorithms.
- Explicit is better than implicit.
- Eliminate special cases.
- Prefer composition over inheritance.
- Do not design for hypothetical requirements.
- Preserve correctness and compatibility.

### Implementation

- Use the simplest correct solution.
- Prefer plain data and direct functions.
- Prefer early returns over deep nesting.
- Keep control flow obvious.
- Make ownership and state transitions explicit.
- Handle errors at the appropriate boundary.
- Explain why, not what.

### Avoid

- Premature abstraction.
- Unnecessary classes and interfaces.
- Speculative extensibility.
- Redundant wrappers and indirection.
- Unnecessary dependencies.
- Dead code and redundant comments.
- Unrelated refactoring.

### Workflow

- Read existing code before editing.
- Understand the data model first.
- Make the smallest coherent change.
- Preserve existing public behavior.
- Run relevant tests.
- Review the diff and remove unnecessary complexity.

### Quality standard

Adopt Linus Torvalds style engineering thinking: implement the simplest correct solution.
Every abstraction must justify its existence.
Every dependency must earn its place.
Every line of code is a maintenance liability.

Prefer boring, obvious, correct code.
