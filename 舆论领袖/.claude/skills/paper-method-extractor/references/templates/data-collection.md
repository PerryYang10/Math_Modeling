# 数据采集与预处理模板

## 模板字段

按以下字段逐一提取。`[必填]` 优先提取，缺失标注 `[未提及]`。

```yaml
data-collection:
  # ── 研究主题与范围 ──
  topic:              # [必填] 研究主题列表
    - "主题1"
    - "主题2"

  research_question:   # [必填] 论文试图回答的研究问题（一句话）
    ""

  # ── 数据来源 ──
  platforms:           # [必填] 数据采集平台
    - "平台名"

  data_type:           # 数据类型：文本/图片/视频/数值/混合
    ""

  data_scale:          # 数据规模（样本量、时间跨度）
    sample_count: 0
    time_span: ""

  # ── 采集方法 ──
  collection_method:   # [必填] 采集方法
    - "keyword_search"       # 关键词搜索
    - "hashtag_tracking"     # 话题追踪
    - "repost_network"       # 转发网络
    - "api_official"         # 官方API
    - "crawler_custom"       # 自建爬虫
    - "manual_collection"    # 人工采集
    - "survey_questionnaire" # 问卷调研

  keywords:            # 检索关键词/筛选词
    - ""

  filter_rules:        # 筛选/过滤规则（如：去重方式、语言过滤、最低互动阈值）
    - ""

  time_window:         # 时间窗口
    start: ""
    end: ""
    default: ""        # 如 "30d"

  # ── 预处理 ──
  preprocessing:       # 数据预处理步骤
    - "步骤描述"

  annotation_method:   # 标注方法（如有标注）
    ""
  annotator_count: 0   # 标注人数
  inter_annotator_agreement: ""  # 标注一致性指标

  # ── 伦理与限制 ──
  ethical_considerations:  # 伦理考量（隐私、合规等）
    - ""
  data_availability:   # 数据可获取性声明
    ""
```

## 提取指引

- `topic` 和 `research_question` 通常在**摘要和引言**中找到
- `platforms` 和 `collection_method` 在**数据来源/研究方法**章节
- `keywords` 和 `filter_rules` 在**数据采集细节**部分
- `preprocessing` 在**数据预处理/清洗**章节
- 如果论文使用了公开数据集而非自采数据，collection_method 填 `public_dataset`，并在 data_availability 注明来源
