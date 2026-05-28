# 外部Skill观察记录

## Skill名称
web-research-skill

## 主要用途
对指定URL进行内容提取、总结、引用来源。

## 触发条件
description中包含"research""web page""summarize"。

## 组成部分
- 元信息: name, description, version
- 工作流程: 1. 获取HTML 2. 使用Readability提取正文 3. 生成摘要并标注引用
- 资源文件: scripts/readability.js, references/dom_selectors.md
- 校验方式: 检查URL是否以http开头，拒绝file://

## 可直接复用的部分
- 正文提取的流程设计
- 引用来源的格式（[1] 标题 + URL）

## 需要改造的部分
- 将JavaScript脚本替换为Python的`requests+BeautifulSoup`（用于本实验环境）
- 增加对中文时间的识别模块

## 风险与注意事项
- 可能会抓取需要登录的页面（需在Skill中增加禁止规则）
- 原脚本没有速率限制，可能被网站封IP
