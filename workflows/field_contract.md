# 兑换码数据字段定义

| 字段 | 含义 | 示例 |
| :-- | :-- | :-- |
| code | 兑换码字符串 | GENSHIN0527 |
| source_name | 来源名称 | 米游社-5.26版本预告 |
| source_type | official_community / official_site / third_party | official_community |
| source_url | 完整URL | `https://...` |
| published_at | 页面发布时间（ISO带时区） | 2026-05-26T12:00:00+08:00 |
| valid_from | 生效时间（或 unknown） | 2026-05-27T00:00:00+08:00 |
| valid_until | 失效时间（或 unknown） | 2026-06-01T23:59:59+08:00 |
| status | active_candidate / expired / unknown / unverified | active_candidate |
| confidence | high / medium / low | high |
| captured_at | 抓取时间 | 2026-05-27T10:30:00+08:00 |
| evidence_text | 支持判断的原文片段 | "有效期至6月1日23:59" |
