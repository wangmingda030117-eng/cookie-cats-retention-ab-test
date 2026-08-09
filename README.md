# Cookie Cats 关卡门槛 A/B 测试：玩家留存分析

> A decision-oriented A/B test of gate placement in Cookie Cats, covering data QA, retention analysis, confidence intervals, hypothesis testing, sensitivity analysis, and a rollout recommendation.

![Cookie Cats retention comparison](outputs/retention_comparison.png)

[查看完整、可复现的分析 Notebook](notebooks/cookie_cats_ab_test.ipynb)

## 一句话结论

在随机分流与实验数据完整性成立的前提下，将首个等待门槛从第 30 关推迟到第 40 关后，D7 留存率由 **19.02% 降至 18.20%**，下降 **0.82 个百分点**，相对下降 **4.31%**。差异的 95% 置信区间约为 **[-1.33, -0.31] 个百分点**，p = **0.0016**。

因此，本项目**不建议将 `gate_40` 全量上线，建议保留 `gate_30`**。按点估计换算，每 10,000 名新玩家采用 `gate_40`，约减少 82 名第 7 天回访玩家；该数字用于说明业务量级，不代表未来结果必然如此。

## 业务背景

Cookie Cats 是一款休闲消除类手游。玩家推进关卡时会遇到等待门槛，需要等待一段时间或进行付费才能继续游戏。

- `gate_30`：首个等待门槛设置在第 30 关（对照组）
- `gate_40`：首个等待门槛推迟至第 40 关（实验组）

要回答的业务问题是：

> 将等待门槛从第 30 关推迟到第 40 关，能否改善玩家留存，并支持新版本全面上线？

## 指标设计

| 指标角色 | 指标 | 用途 |
|---|---|---|
| 主指标 | D7 留存率 | 更接近中期玩家价值，决定是否上线 |
| 辅助指标 | D1 留存率 | 观察版本对短期回访的影响 |
| 探索指标 | 前 14 天累计游戏局数 | 观察参与深度与异常值敏感性 |

`sum_gamerounds` 是实验后的行为结果，且时间窗口与 D7 留存重叠，不能直接作为留存变化的因果解释。

## 数据与方法

数据来源：[Kaggle — Mobile Games A/B Testing: Cookie Cats](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats)

数据包含 **90,189 名玩家**，主要字段为 `userid`、`version`、`sum_gamerounds`、`retention_1` 与 `retention_7`。

分析步骤：

1. 预先明确主指标、辅助指标与决策原则
2. 检查缺失值、重复玩家、字段类型、实验分组与异常记录
3. 计算两组 D1/D7 留存率、绝对差异与相对变化
4. 构造独立比例差的 95% 置信区间
5. 使用 2×2 列联表 Pearson 卡方检验判断版本与留存是否相关
6. 对游戏局数最大记录做保留/暂时排除的敏感性分析
7. 将统计结果转化为上线建议，并记录限制与待验证机制

显著性水平为 `α = 0.05`，卡方检验为双侧检验且不使用 Yates 连续性校正。

## 数据质量

- 缺失值：0
- 重复 `userid`：0
- `version` 仅包含 `gate_30` 与 `gate_40`
- `gate_30`：44,700 人
- `gate_40`：45,489 人

公开资料没有披露目标分流比例，因此不能仅凭人数差异认定发生了 SRM。真实业务中需要向实验平台确认原计划分流比例、纳入规则与埋点完整性。

`sum_gamerounds` 的最大值为 49,854，远高于 99% 分位数 493。该记录位于 `gate_30`：

| 版本 | 包含最大记录的均值 | 暂时排除后的均值 |
|---|---:|---:|
| gate_30 | 52.46 | 51.34 |
| gate_40 | 51.30 | 51.30 |

没有日志证据时，不能武断认定这条记录一定错误。本项目保留原始数据，只将暂时排除结果作为敏感性分析。排除后两组平均局数的描述性差异很小，因此不根据原始均值声称 `gate_30` 提高了游戏局数。

## 实验结果

| 指标 | gate_30 | gate_40 | 差异（40−30） | 95% CI | 相对变化 | p-value |
|---|---:|---:|---:|---:|---:|---:|
| D1 留存 | 44.82% | 44.23% | -0.59 pp | [-1.24, 0.06] pp | -1.32% | 0.0744 |
| D7 留存 | 19.02% | 18.20% | -0.82 pp | [-1.33, -0.31] pp | -4.31% | 0.0016 |

### D1 留存

区间包含 0，p = 0.0744。在 5% 显著性水平下证据不足，不能认定两个版本的 D1 留存存在差异。“未显著”不等于两个版本完全相同。

### D7 留存

区间整体位于 0 以下，p = 0.0016。`gate_40` 的 D7 留存出现统计显著且方向不利的下降。

## 业务决策

本项目将 D7 留存设为主指标。由于 `gate_40` 的 D7 留存显著下降，因此：

> **不建议将等待门槛从第 30 关全面迁移至第 40 关，建议保留 `gate_30`。**

如果业务仍希望探索更晚的门槛位置，可以设计新的小流量实验，例如测试第 35 关，或同时调整等待时长、奖励反馈和付费提示方式，但不建议直接全量采用 `gate_40`。

## 机制假设与后续分析

一种待验证假设是：第 30 关门槛为玩家提供自然休息点，降低连续游玩疲劳并形成回访动机；门槛推迟后，部分玩家可能在更长的连续游玩过程中提前疲劳或流失。当前数据不能直接证明这一机制。

建议补充：

- 第 30、40 关到达率
- 门槛曝光率、退出率及付费/等待行为
- 门槛前后回访率
- 每日游戏局数、单次游戏时长与连续失败次数
- 按渠道、设备、地区与付费状态分层的实验结果

## 分析限制

- 公开数据没有实验时间、目标分流比例、随机化方法和埋点文档
- 无法核实实验期间是否存在其他版本更新、活动或渠道结构变化
- 缺少渠道、设备、地区与付费状态，无法做完整的平衡性与异质性检查
- `sum_gamerounds` 是实验后的结果，不能直接作为留存下降的因果机制
- 结论依赖随机分流、数据完整及两组除门槛外保持一致等实验有效性前提

## 项目结构

```text
cookie-cats-retention-ab-test/
├── data/
│   └── README.md
├── notebooks/
│   └── cookie_cats_ab_test.ipynb
├── outputs/
│   └── retention_comparison.png
├── .gitignore
├── README.md
└── requirements.txt
```

## 如何复现

```powershell
git clone https://github.com/wangmingda030117-eng/cookie-cats-retention-ab-test.git
cd cookie-cats-retention-ab-test
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

从 Kaggle 下载数据，将 `cookie_cats.csv` 放入 `data/`，然后在 VS Code 或 Jupyter 中打开 `notebooks/cookie_cats_ab_test.ipynb` 并执行全部单元格。

也可以在终端中运行：

```powershell
cd notebooks
jupyter nbconvert --to notebook --execute --inplace cookie_cats_ab_test.ipynb
```

## 项目展示的能力

- 游戏留存指标设计与决策框架
- A/B 测试与假设检验
- 置信区间与业务量级解读
- 数据质量与异常值敏感性分析
- pandas / SciPy / Matplotlib
- 将统计证据转化为上线建议
- 对因果边界和数据限制进行诚实说明
