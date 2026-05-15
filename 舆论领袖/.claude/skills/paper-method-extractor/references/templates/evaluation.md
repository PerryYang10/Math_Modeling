# 评价体系与验证模板

## 模板字段

按以下字段逐一提取。`[必填]` 优先提取，缺失标注 `[未提及]`。

```yaml
evaluation:
  # ── 评价概述 ──
  evaluation_purpose:  # [必填] 评价目的（评价什么？）
    ""

  evaluation_type:     # [必填] 评价类型
    # 选填：indicator_system / comparative_experiment / ablation /
    #       user_study / case_validation / robustness_test /
    #       sensitivity_analysis / statistical_test

  # ── 指标体系 ──
  indicators:          # [必填] 评价指标列表
    - name: ""
      formula: ""      # 计算公式（如有，用LaTeX）
      direction: ""    # 越大越好(benefit) / 越小越好(cost) / 接近目标值(target)
      weight: ""       # 权重（如有赋权方法，注明方法）
      description: ""

  # ── 赋权方法 ──
  weighting_method:    # 指标赋权方法
    ""                 # 如：AHP / 熵权法 / CRITIC / 主成分 / 等权 / 专家打分

  # ── 评价方法 ──
  evaluation_method:   # [必填] 综合评价方法
    ""                 # 如：TOPSIS / 灰色关联 / 模糊综合评价 / 数据包络分析(DEA)

  aggregation_rule:    # 指标聚合方式
    ""                 # 如：加权求和 / 加权积 / 理想点法

  # ── 对比实验 ──
  baseline_methods:    # 对比的基线方法
    - name: ""
      description: ""

  comparison_metrics:  # 对比使用的指标
    - ""

  # ── 数据集 ──
  dataset_used:        # 使用的数据集
    name: ""
    size: ""
    source: ""
    split: ""          # 训练/验证/测试分割比例

  # ── 结果 ──
  best_result:         # 最佳结果
    metric: ""
    value: ""

  statistical_significance: ""  # 统计显著性检验（p值、置信区间等）

  # ── 稳健性 ──
  robustness_check:    # 稳健性检验
    - ""

  sensitivity_analysis:  # 敏感性分析
    parameter: ""
    range: ""
    finding: ""
```

## 提取指引

- `indicators` 在**评价指标体系**章节（通常有表格列出）
- `weighting_method` 在**指标赋权**小节
- `evaluation_method` 在**评价方法/模型**章节
- `baseline_methods` 和 `comparison_metrics` 在**实验设计/对比分析**章节
- 关注公式编号，`indicator.formula` 要从公式提取
- 如果论文使用了标准化/归一化处理，记入 `indicators` 的 `description` 中
