# 模型构建与算法模板

## 模板字段

按以下字段逐一提取。`[必填]` 优先提取，缺失标注 `[未提及]`。

```yaml
modeling-algorithm:
  # ── 模型标识 ──
  model_name:          # [必填] 模型/算法名称
    ""

  model_type:          # [必填] 模型类型
    # 选填以下之一或多个：
    # optimization / prediction / classification / clustering /
    # regression / network_analysis / time_series / simulation /
    # nlp / graph_model / statistical / machine_learning /
    # game_theory / system_dynamics / multi_criteria / hybrid

  model_category:      # 模型大类
    ""                  # 如：监督学习 / 数学规划 / 概率图模型 / 微分方程

  # ── 问题定义 ──
  problem_statement:   # [必填] 模型解决什么问题（一句话）
    ""

  application_domain:  # 应用领域
    ""

  # ── 模型结构 ──
  objective:           # [必填] 目标函数/优化目标（如有公式，用LaTeX）
    ""

  variables:           # [必填] 决策变量/特征变量
    - name: ""
      description: ""
      type: ""         # continuous / discrete / categorical / binary

  parameters:          # 关键参数
    - name: ""
      value: ""        # 论文中设定的值或范围
      description: ""

  constraints:         # 约束条件
    - ""

  assumptions:         # 模型假设
    - ""

  # ── 求解方法 ──
  algorithm:           # [必填] 求解算法/优化器
    name: ""
    type: ""           # exact / heuristic / metaheuristic / gradient / evolutionary
    description: ""

  solver_tool:         # 使用的求解工具/库
    ""                 # 如：CPLEX / Gurobi / scipy.optimize / PyTorch / 自编代码

  convergence_criteria: ""  # 收敛条件

  computational_cost:  # 计算复杂度/时间
    ""

  # ── 输入与输出 ──
  model_input:         # 模型输入
    - ""

  model_output:        # 模型输出
    - ""

  # ── 验证 ──
  validation_method:   # 模型验证方法
    ""

  benchmark_models:    # 对比的基线模型
    - ""
```

## 提取指引

- `model_name` 和 `model_type` 在**摘要和引言**
- `objective`、`variables`、`constraints` 在**模型构建章节**（通常有公式编号）
- `assumptions` 通常在**问题描述/模型假设**小节
- `algorithm` 在**模型求解/算法设计**章节
- `validation_method` 和 `benchmark_models` 在**实验/验证**章节
- 若论文中给出了伪代码，将其核心步骤描述填入 `algorithm.description`
