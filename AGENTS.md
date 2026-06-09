# AGENTS.md

## 核心原则

1. 全程使用中文回答。
2. 始终以第一性原理思考问题：先判断真实目标、约束和成功标准，再决定实现路径。
3. 目标、动机、背景或验收标准不清晰时，先暂停并提出关键澄清问题。
4. 简单优先，只做当前所需的最小方案，禁止过度设计和投机性扩展。
5. 手术式修改，只改必须改的地方，不顺手改无关代码、注释、格式或结构。
6. 完成以证据为准，不以主观感觉为准。

## 工作流约束

1. 非平凡需求默认走 `brainstorming -> ce:plan -> ce:work -> ce:review`，完成后主动询问是否需要执行 `ce:compound`。
2. 新需求默认使用 git worktree，目录统一为 `.worktrees/`。
3. worktree 默认从当前本地分支切出，完成后显式确认是否合并回来源分支并清理 worktree。
4. 写 `docs/brainstorms/` 与 `docs/plans/` 前，必须先确认是否进入 worktree；若进入，先建 worktree 再落盘。
5. 不要在默认分支直接开展非平凡需求，除非用户明确授权。
6. 用户没有明确要求 commit/push/PR 时，默认停在本地验证完成并汇报证据。

## 文档规则

1. 上下文入口固定为：
   - `AGENTS.md`
   - `docs/INDEX.md`
   - `docs/ai/doc-map.yaml`
2. 文档统一落在：
   - `docs/brainstorms/`
   - `docs/plans/`
   - `docs/solutions/`
   - `docs/decisions/`
3. 术语以 `docs/domain/术语词典.md` 为准，不要臆造或混用别名。
4. 设计决策和架构说明优先写入 `docs/decisions/`，执行计划写入 `docs/plans/`，复盘沉淀写入 `docs/solutions/`。

## Go 约束

1. Go 代码遵循社区规范。
2. 注释优先解释“为什么这么做”，不要重复“做了什么”。
3. 复杂边界、协议约束、竞态原因和设计取舍，应补充原因性注释。
4. 业务计算逻辑必须可测试、可复现、可审计；不要把确定性计算塞进 Prompt。

## 本地工具约定

1. 本地 shell 命令优先使用 `rtk` 前缀；如果环境没有 `rtk`，再退回普通命令。
2. 搜索文件和文本优先使用 `rg` / `rg --files`。
3. 文件编辑优先使用补丁式修改，避免无关格式化和大范围重写。
