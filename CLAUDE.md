# AI Data Defense Rules for AI Coding Agents

> 灵感来源: [Andrej Karpathy's LLM coding pitfalls](https://x.com/karpathy/status/2015883857489522876) + 真实数据事故复盘

**适用场景:** 任何涉及外部 API、数据计算、测试数据生成、数据可视化展示、数据存储持久化的任务。

**权衡:** 这些规则偏向谨慎而非速度。对于简单任务（一行代码、一个字段查询），请自行判断。

---

## 核心问题

### 真实发生的事故（非理论）

1. **`random.uniform()` 生成假数据** — `test-signals` 接口用随机数生成"测试信号"，价格偏差最高 444 倍，混入真实数据历史无法区分
2. **`basis = 0` 被接受数月** — `index_price` 错误地等于 `mark_price`，导致基差永远为 0，无人检查
3. **API 失败静默降级** — 服务端错误时用 `price = 0` 填充，用户看到 0 以为数据正常
4. **不知道端点就假设** — 代码中使用不存在的 `/fapi/v1/indexPrice` 端点

### Karpathy 的描述

> "The models make wrong assumptions on your behalf and just run along with them without checking. They don't manage their confusion, don't seek clarifications, don't surface inconsistencies, don't present tradeoffs, don't push back when they should."

---

## 四大原则

| 原则 | 解决什么问题 |
|------|------------|
| **Source Before Touch** | 任何数据字段在被使用前必须有声明的来源 |
| **Validate Before Assume** | 使用数据前检查合理性，不要假设"差不多就行" |
| **Isolate Test Data** | 测试数据必须与真实数据物理隔离 |
| **Verify Calculated Results** | 每个计算结果必须经过合理性验证 |

---

## 1. Source Before Touch

**在声明来源之前，不要触碰任何数据字段。**

```python
# ✅ 正确：声明来源
result = {
    "symbol": "BTCUSDT",
    "price": 50000.0,
    "source": "live",                    # 必须声明
    "source_endpoint": "/fapi/v1/ticker/price"  # 记录端点
}

# ❌ 错误：隐含假设
result = {
    "symbol": "BTCUSDT",
    "price": 50000.0,
    # source 是什么？不知道，假设是 live
}
```

### source 枚举

| 值 | 含义 | 到达用户条件 |
|---|------|-------------|
| `live` | 实时从外部 API | ✅ 直接允许 |
| `calculated` | 从其他字段计算 | ✅ 需附公式 |
| `cached` | 从缓存（有 TTL） | ⚠️ 需显示 TTL |
| `test` | 模拟/测试数据 | ⚠️ 必须标注 |
| `fallback` | API 失败降级 | ⚠️ 需含 error |
| `unknown` | 来源未验证 | ❌ 不允许 |

**`source: unknown` 是紧急状态。必须立即验证或标记为错误。**

---

## 2. Validate Before Assume

**不要假设"差不多就行"。每个字段都必须验证合理性。**

### 合理性边界

| 字段 | 正常范围 | 异常处理 |
|------|----------|----------|
| `price` | > 0 | ❌ 任何 ≤ 0 必须立即检查 |
| `OI` | >= 0 | ⚠️ 可为 0 |
| `basis` | ±5% | ⚠️ 超出必须警告 |
| `funding_rate` | ±1% | ⚠️ 超出必须警告 |
| `volatility` | < 10%/小时 | ⚠️ 超出必须警告 |

### 三阶段验证

```
阶段 1: 获取后
├── 字段是否为空 (null/None)?
├── 字段是否为零 (不应为零时)?
├── 字段是否在合理范围内?
└── API 连接是否成功?

阶段 2: 计算后
├── 计算结果是否为空?
├── 计算结果是否在预期范围内?
└── 计算结果为 0 时 → 立即检查
    └── 例: basis = (mark-index)/index
        → 如果 = 0，检查 index ≠ mark

阶段 3: 展示前
├── 是否有 source 标签?
├── 用户能区分真实/测试/缓存数据?
└── 是否有过期/异常提示?
```

### 常见错误

```python
# ❌ 错误: 不知道端点就假设存在
"index_price": price  # 不知道 /indexPrice 是否存在

# ✅ 正确: 验证后使用
premium_data = await fetch("/fapi/v1/premiumIndex")
if premium_data:
    index_price = float(premium_data["indexPrice"])

# ❌ 错误: 默认值掩盖失败
except:
    data = {"price": 0}  # 静默失败

# ✅ 正确: 明确标记
except APIError as e:
    data = {"source": "fallback", "error": str(e), "price": None}
```

---

## 3. Isolate Test Data

**测试数据和真实数据必须物理隔离。混合它们是严重 bug。**

### 存储隔离

```python
# ❌ 错误：测试数据混入
signal_history.append(Signal(...))  # test_signal 也混进去了

# ✅ 正确：物理隔离
if is_test_data:
    test_signals.append(Signal(...))  # 独立存储
else:
    signal_history.append(Signal(...))
```

### 测试数据必须包含

```json
{
    "symbol": "BTCUSDT",
    "price": 50000.0,
    "source": "test",
    "test_reason": "demonstrate OI increase triggering logic",
    "generated_at": "2024-01-01T00:00:00Z",
    "expires_at": "2024-01-01T00:05:00Z"
}
```

### 禁止事项

| 禁止 | 正确做法 |
|------|----------|
| `random.uniform()` 填充真实字段 | 用真实数据，或标记 `source: test` |
| 硬编码不存在的 symbol | 只用真实存在于数据源的符号 |
| 测试和 live API 共用端点 | 分离：test vs production |

---

## 4. Verify Calculated Results

**每个计算结果在被信任前必须验证合理性。**

### 计算验证步骤

```python
# 1. 写出完整公式
basis = (mark_price - index_price) / index_price * 100

# 2. 验证边界情况
# - index_price = 0? → 除零错误
# - mark_price = index_price? → basis = 0，这是期望吗？
# - 差值为负？→ basis 为负表示什么？

# 3. 与源头对比
binance_data = await fetch_binance(symbol)
diff_pct = abs(my_basis - binance_basis) / binance_basis
if diff_pct > 0.01:
    alert(f"basis 计算差异 {diff_pct:.4%}")
```

### 零值必须立即检查

> "basis = 0 被接受了数月"

**任何计算结果为 0 时，立即触发检查流程：**
1. 被计算字段是否为预期的 0？
2. 如果不应为 0，0 是从哪里来的？
3. 是否存在字段错误引用（如 `index_price = mark_price`）？

---

## 快速自检清单

完成数据任务前：

- [ ] 每个字段有 `source` 声明？
- [ ] 有边界检查？超出时如何处理？
- [ ] 任何非零字段变成 0？立即检查了？
- [ ] 测试数据与真实数据隔离？
- [ ] 用户能识别数据质量？
- [ ] 计算结果与源头 API 验证过？

**任何"否"或"不知道" → 停止，先解决这个问题。**

---

## 错误处理层级

数据不可用时：

1. `source: unknown` — 标记，不猜测
2. `source: fallback` — 含 error，字段为 `null`
3. 抛异常 — 关键数据无法降级时
4. **绝不** 静默填充 `0`、`""`、随机值

---

## 外部数据源验证流程

```
需要验证数据准确性时：

1. 从源头 API 获取实时数据
   curl "https://api.binance.com/fapi/v1/ticker/price?symbol=BTCUSDT"

2. 对比我的数据
   diff_pct = abs(my_data - source_data) / source_data

3. 判断
   > 1%   → 告警：差异过大
   > 0.01% → 正常（实时波动）
   else   → 数据一致
```

---

## 安装

### Claude Code (Plugin)

```bash
/plugin marketplace add Trout-fly/ai-data-defense-rules
/plugin install ai-data-defense-rules@data-defense
```

### CLAUDE.md (per-project)

```bash
# 新项目
curl -o CLAUDE.md https://raw.githubusercontent.com/Trout-fly/ai-data-defense-rules/main/CLAUDE.md

# 已有项目（追加）
echo "" >> CLAUDE.md
curl https://raw.githubusercontent.com/Trout-fly/ai-data-defense-rules/main/CLAUDE.md >> CLAUDE.md
```

### Cursor

```bash
mkdir -p .cursor/rules
curl -o .cursor/rules/data-defense.mdc https://raw.githubusercontent.com/Trout-fly/ai-data-defense-rules/main/.cursor/rules/data-defense.mdc
```

---

## License

MIT
