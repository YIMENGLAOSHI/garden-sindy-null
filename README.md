# I6 符号回归（SINDy）的代理数据零模型对照协议 · 千界花园（I 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-sindy-null/commits/main) · **千界花园 I6 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

物理规律发现的自欺点：把过拟合项当物理项。本仓把 SINDy 判据制度化为**代理数据对照**：打乱代理（破坏时间结构）与相位随机化代理（保留功率谱、破坏非线性相位关系）上运行同一发现流程，若同样「发现」出相同数量的物理项，则判 null。

**文档**：docs/立项说明书.md、docs/数据纪律.md、docs/复用矩阵.md、templates/、ledger/。**专利**：patents/ 专利判定：可立方法模板 —— 「符号回归发现的代理数据对照判 null 方法」：突出代理构造（谱保持/相位随机化）与判据机械化的技术特征；智力规则风险由代理人评估

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 符号回归（SINDy）的代理数据零模型对照协议 |
| 所属体系 | 千界花园 I6 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 15 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `patents/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `tools/` | `surrogate.py`：shuffle 代理与 FFT 相位随机化代理生成器 |
| `docs/` | 立项说明书、数据纪律、复用矩阵等治理文档 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 自测（与 CI 一致）
python3 tools/surrogate.py
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-null-registry](https://github.com/YIMENGLAOSHI/garden-null-registry) | null 结果输出 |
| [garden-leakcheck](https://github.com/YIMENGLAOSHI/garden-leakcheck) | 数据可信前置门 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
