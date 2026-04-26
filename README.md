# AI Data Defense Rules

> **一个真实数据事故引发的数据防御准则** — 从 `random.uniform()` 假数据到完整的数据准确性保障体系

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

---

## 目录

- [缘起：一个真实的教训](#缘起一个真实的教训)
- [问题分析：从 Karpathy 视角](#问题分析从-karpathy-视角)
- [四大原则](#四大原则)
- [防御机制详解](#防御机制详解)
- [使用方式](#使用方式)
- [文件说明](#文件说明)

---

## 缘起：一个真实的教训

### 项目背景

在开发 [early-signal-scanner](https://github.com/Trout-fly/early-signal-web)（一个加密货币资金费率 + OI 监控系统）时，AI 助手在代码中引入了两个严重的数据问题：

#### 问题 1：test-signals 使用 `random.uniform()` 生成假数据

```python
# 原代码
async def test_signals():
    symbols = ["KAT", "APE", "ETH", "SOL", ...]  # KAT 不存在！
    for sym in chosen:
        sig = Signal(
            price=round(random.uniform(0.001, 50000), 4),  # 虚假价格
            funding_rate=round(random.uniform(-0.01, -0.0001), 6),  # 虚假费率
            oi=round(random.uniform(1000000, 50000000000)),  # 虚假 OI
        )
```

**实际影响**：

| 合约 | 假数据价格 | 真实价格 | 差异 |
|------|-----------|---------|------|
| ETHUSDT | $27,112 | ~$2,333 | **11.6x** |
| SOLUSDT | $38,225 | ~$86 | **444x** |
| DOTUSDT | $27,178 | ~$6.5 | **4,181x** |

这些假数据被混入 `signal_history`，与真实数据混在一起，用户完全无法区分。

#### 问题 2：`index_price` 错误地等于 `mark_price`

```python
# 原代码
"mark_price": price,
"index_price": price,  # 错误：两者应该不同
"basis": ((price - price) / price * 100)  # 结果永远 = 0
```

这导致 `basis`（基差）永远为 0，被接受了数月才被发现。

---

## 问题分析：从 Karpathy 视角

### 引用 Karpathy 的观察

> "The models make wrong assumptions on your behalf and just run along with them without checking. They don't manage their confusion, don't seek clarifications, don't surface inconsistencies, don't present tradeoffs, don't push back when they should."

### 对应的问题模式

| Karpathy 描述 | 我们犯的错误 |
|--------------|------------|
| "做隐含假设，不说出来" | `random.uniform()` 就是假设 |
| "不管理自己的困惑" | 不知道 API 端点就用 `price` 填充 |
| "不展示权衡" | 直接上假数据，没权衡过"正确做法" |
| "不验证就运行" | `basis=0` 从没人检查过 |

---

## 四大原则

| 原则 | 解决什么问题 |
|------|------------|
| **Source Before Touch** | 任何数据字段在被使用前必须有声明的来源 |
| **Validate Before Assume** | 使用数据前检查合理性，不要假设"差不多就行" |
| **Isolate Test Data** | 测试数据必须与真实数据物理隔离 |
| **Verify Calculated Results** | 每个计算结果必须经过合理性验证 |

---

## 快速自检清单

完成数据任务前，必须确认：

- [ ] 每个字段有 `source` 声明？
- [ ] 有边界检查？超出时如何处理？
- [ ] 任何非零字段变成 0？立即检查了？
- [ ] 测试数据与真实数据隔离？
- [ ] 用户能识别数据质量？
- [ ] 计算结果与源头 API 验证过？

**任何"否"或"不知道" → 停止，先解决这个问题。**

---

## 使用方式

### Claude Code

```bash
# 新项目
curl -o CLAUDE.md https://raw.githubusercontent.com/Trout-fly/ai-data-defense-rules/main/CLAUDE.md

# 已有项目（追加）
curl https://raw.githubusercontent.com/Trout-fly/ai-data-defense-rules/main/CLAUDE.md >> CLAUDE.md
```

### OpenAI Codex / 其他 Agent

```bash
curl https://raw.githubusercontent.com/Trout-fly/ai-data-defense-rules/main/SYSTEM_PROMPT.md
# 添加到 Agent 系统提示词
```

### Cursor

```bash
mkdir -p .cursor/rules
curl -o .cursor/rules/data-defense.mdc https://raw.githubusercontent.com/Trout-fly/ai-data-defense-rules/main/.cursor/rules/data-defense.mdc
```

---

## 文件说明

```
ai-data-defense-rules/
├── README.md                    # 本文件（综合说明）
├── CLAUDE.md                    # Claude Code 格式
├── SYSTEM_PROMPT.md             # 通用 Agent 系统提示词
├── CURSOR.md                    # Cursor 集成指南
├── LICENSE                      # MIT License
└── .cursor/rules/
    └── data-defense.mdc         # Cursor Rules 格式
```

---

## 灵感来源

1. [Andrej Karpathy - LLM coding pitfalls](https://x.com/karpathy/status/2015883857489522876)
2. [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)
3. early-signal-scanner 项目真实数据事故复盘

---

## License

MIT
