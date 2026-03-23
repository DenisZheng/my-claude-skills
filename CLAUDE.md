# Claude Code Skills

这个仓库存放个人的 Claude Code skills。

## 目录结构

```
skills/
├── vue-i18n/          # Vue3 i18n配置skill
└── ...                # 更多skill将添加
```

## 如何使用Skills

1. 将skills复制到 `~/.claude/skills/` 目录
2. Claude Code 会自动识别这些skills
3. 当任务匹配时，skills会自动触发

## Skill格式

每个skill包含:
- `SKILL.md` - 必需，包含YAML frontmatter和内容
- 其他支持文件 - 可选

### SKILL.md格式

```markdown
---
name: skill-name
description: Use when [触发条件]
---

# Skill Name

## Overview
...

## When to Use
...
```
