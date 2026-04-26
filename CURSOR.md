# Data Defense Rules — Cursor 集成指南

## 简介

本项目包含为 Cursor IDE 配置的数据防御规则。使用 `.cursor/rules/data-defense.mdc` 文件，让 Cursor 在处理数据相关任务时自动遵循这些规则。

## 安装

### 方法 1: 复制到项目（推荐）

```bash
mkdir -p .cursor/rules
curl -o .cursor/rules/data-defense.mdc https://raw.githubusercontent.com/Trout-fly/ai-data-defense-rules/main/.cursor/rules/data-defense.mdc
```

### 方法 2: 全局规则（所有项目生效）

1. 打开 Cursor → Settings → Rules
2. 添加新规则，粘贴 `.cursor/rules/data-defense.mdc` 内容

## 验证安装

在 Cursor 中打开一个数据处理任务，检查：

1. Cursor 是否在编辑前询问数据来源？
2. 计算结果是否为 0 时，Cursor 是否主动检查？
3. 测试数据是否被标记为 test？

## 与 Claude Code 的区别

| 特性 | Cursor | Claude Code |
|------|--------|-------------|
| 规则格式 | `.mdc` | `CLAUDE.md` |
| 生效方式 | Project Rules / Global Rules | Plugin / CLAUDE.md |
| 规则语法 | Markdown + Cursor directive | Markdown |
| 追加方式 | 独立文件 | 追加到项目 CLAUDE.md |

## 自定义

编辑 `.cursor/rules/data-defense.mdc` 中的规则，或添加项目特定规则：

```markdown
---
description: 项目特定数据规则
---

# 项目特定规则

## 额外约束

- 所有价格数据必须保留 8 位小数
- OI 数据必须以 USDT 为单位
```

## License

MIT
