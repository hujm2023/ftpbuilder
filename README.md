# ftpbuilder

ftpbuilder 是一个面向骑行训练数据分析和训练建议生成的项目。当前仓库处于初始化阶段，只沉淀协作规则、文档骨架和技术方案，尚未创建业务代码或 Go module。

## 文档入口

- `AGENTS.md`：Agent 协作规则、工作流约束和本地工具约定。
- `docs/INDEX.md`：文档总入口。
- `docs/ai/doc-map.yaml`：给 Agent 使用的结构化文档索引。
- `docs/domain/术语词典.md`：项目术语标准来源。
- `docs/decisions/cycling-agent-eino-technical-design.md`：骑行训练分析 Agent 技术方案。

## 工作流约定

新需求默认使用 `.worktrees/` 下的 git worktree 隔离开发。非平凡需求默认先做需求澄清和计划，再进入实现、评审和复盘沉淀。
