# 贡献指南

感谢你考虑为低GI食谱知识库做出贡献！

## 贡献流程

1. **Fork** 本仓库
2. **新建分支**：`git checkout -b feature/your-feature-name`
3. **修改或添加内容**
4. **提交 Pull Request (PR)**

## 文件规范（OKF 核心要求）

所有知识文件必须遵循以下规范：

### YAML 元数据头

每个 `.md` 文件必须包含 YAML 元数据头：

- `type` — **必须**，例如 `Food`、`Recipe`、`Concept`、`Guide`
- `title` — 推荐
- `description` — 推荐
- `tags` — 推荐，数组格式
- `source` — 推荐，注明信息来源
- `timestamp` — 推荐，ISO 8601 格式

### 示例

```markdown
---
type: "Food"
title: "传统燕麦片 (Rolled Oats)"
description: "未经深加工的传统燕麦片，是典型的低GI主食选择。"
tags: [谷物, 早餐, 低GI, 高纤维]
source: "参考 Open Food Facts 及哈佛大学公共卫生学院数据"
timestamp: 2026-06-21T11:00:00Z
---

# 传统燕麦片
```

## 内容标准

- 引用信息需注明来源
- 鼓励链接到知识库中的相关条目（使用相对路径）
- 保持内容客观、科学、以证据为基础

## Pull Request 要求

- PR 标题清晰描述改动内容
- CI 检查通过后才会合并
- 如有争议性内容，欢迎在 PR 中讨论
