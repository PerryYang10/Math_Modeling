# 案例分析与应用模板

## 模板字段

按以下字段逐一提取。`[必填]` 优先提取，缺失标注 `[未提及]`。

```yaml
case-study:
  # ── 案例标识 ──
  case_name:           # [必填] 案例名称
    ""

  domain:              # [必填] 应用领域
    ""                 # 如：舆情分析 / 供应链 / 交通规划 / 医疗健康 / 教育

  # ── 背景与问题 ──
  background:          # [必填] 案例背景（一段话概括）
    ""

  problem_to_solve:    # [必填] 该案例要解决的具体问题
    ""

  stakeholders:        # 利益相关方
    - ""

  # ── 数据 ──
  data_source:         # [必填] 数据来源
    - ""

  data_description:    # 数据描述
    variables_count: 0
    time_range: ""
    geographic_scope: ""

  # ── 方法应用 ──
  applied_methods:     # [必填] 案例中应用的方法/模型
    - name: ""
      purpose: ""      # 这个方法用来解决哪个子问题
      adaptation: ""   # 方法在案例中的适应性改进

  workflow:            # 应用流程（步骤）
    - step: 1
      description: ""
    - step: 2
      description: ""

  # ── 结果与发现 ──
  key_findings:        # [必填] 关键发现
    - ""

  quantitative_results:  # 量化结果
    - metric: ""
      value: ""

  # ── 启示 ──
  practical_implications:  # 实践启示
    - ""

  limitations:         # 局限性（论文自述）
    - ""

  generalizability:    # 方法的可推广性
    ""
```

## 提取指引

- `case_name` 和 `background` 在**案例介绍/背景**章节
- `data_source` 在**案例数据/实证数据**部分
- `applied_methods` 在**方法应用/案例分析**章节
- `key_findings` 在**结果分析/讨论**章节
- `limitations` 和 `generalizability` 通常在**结论/讨论**的最后部分
- 如果案例中引用了其他论文的方法，标注 `[引用]`
