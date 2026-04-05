# Auto-Researcher 知识库

本目录由 `auto-researcher` skill 自动维护，是一个持续成长的技术知识图谱。

## 核心文件

| 文件 | 作用 |
|------|------|
| `_knowledge_graph.md` | 全局知识图谱索引，记录所有节点和关联关系 |
| `_search_log.md` | 每次研究的搜索过程日志 |
| `{topic-slug}_{YYYYMMDD}.md` | 各主题的研究报告（含架构建议、风险评估、技术成熟度）|

## 如何使用已有研究

Agent 在开始新研究前，应先读取 `_knowledge_graph.md`：

- 若目标 topic 已有研究文件 → 读取后判断是否需要增量更新
- 若发现相关 tag 的已有研究 → 载入作为分析背景
- 若无任何关联 → 从头开始研究，完成后建立新节点
