---
name: oms-model-collection-fill
description: >-
  Create, refresh, and verify GlobalGPT model-family collection drafts in OMS
  Search Collection (Research pages). Use for 填写 OMS、更新模型集合页、
  新建 Research 集合草稿 and collection preview QA. Standalone Hub articles
  and Feature pages are separate workflows.
metadata:
  short-description: 填写和验收 GlobalGPT 模型集合页
---

# OMS 模型集合页填写

把模型入口、已上线文章、Feature、事实表和 FAQ 组织成可预览的英文集合页。适用于 ChatGPT、Claude、Grok、Perplexity、Seedance、Veo、Sora，也适用于后续系列。按用户指定的环境、页面、工作范围和团队授权执行。

## 1. 打开正确的页面

- 优先使用团队配置的 OMS MCP。先检查可用工具和身份，确认生产或测试环境。用 `search_collection_list` 按 slug 和语言定位页面；编辑前用 `search_collection_get` 读完整草稿、发布快照和版本。查不到时检查分页和筛选。新建前查重，已有同名页面时核实它是目标还是不同页面。
- `search_collection_schema` 是当前字段约定。现有生产 schema 可能仍叫 v1，同时支持 12 个模块、FAQ 和 3 个附加比较表。用实际 schema 与预览验证，别从名称或旧线上页推断功能缺失。
- 用当前草稿作为编辑基线，保留稳定 ID、语言、编辑署名、无关内容和现有链接参数。只有用户授权的新增字段和改动进入差异。完整的操作参数、字段检查和失败处理见 [OMS 填写与验收清单](references/qa-checklist.md)。

## 2. 核实资料，再填字段

- 联网打开厂商官网、发布公告、价格和文档，以及 GlobalGPT 的真实模型入口。分别核对发布日、可用性、接入范围、价格口径和跑分条件；官方产品、官方 API 与 GlobalGPT 是不同入口。HTTP 200 只能证明请求成功，需核正文与模型；既无可信数据又无法验证的说法应省略。保留官方链接及核验日期。
- 用 Hub 管理端的已发布记录和线上 Hub sitemap 查近期文章、查重。两份库存可能覆盖不同文章，必要时逐个打开。用已发布的英文正文与元数据填写卡片，过时教程标清版本或历史状态；新写和优化选题可交付给内容表，未上线文章不填成 live 卡片。
- 模型上新要检查联动：Hero 文案、选择器和 CTA，当前卡与历史归档，摘要计数，时间线日期／顺序／current，任务对比、API、订阅、Benchmark、FAQ、SEO 和 Sources。只同步受影响的字段；旧型号、旧 URL 和旧跑分按原版本保留。
- 桌面时间线最多 5 个节点，最多 1 个 current。按真实事件排序，最新里程碑放末端；确需腾位置就合并早期节点。换型号时核官方日期，不能仅替换名称。日期、标题、描述都用短单行文案，桌面预览确认节点仍在同一条横线上。没有可信时间线时可留空。
- 任务、API、订阅、Benchmark 分开。Benchmark 优先做多个型号的同测试横向比较，同一列对应同一测试版本和评分口径，并说明档位、子集、工具条件和来源。条件有差异要明示。分数缺失时缩小比较范围或分开成有出处的组，不能补造分数、拼总榜或把厂商评测写成本平台实测。
- Blog 分组至少 2 篇真实相关文章。首卡必须有标题、摘要、发布方、有效链接、可显示封面和 alt；次卡也要有标题、摘要、有效链接。能核实 4 个相关 Feature 时填至少 4 张，卡片需有标题、说明、分类、发布方、CTA、有效链接、可显示图片和 alt。可核实入口不足时记录缺口，避免填空卡或把通用工具说成某模型专属。
- SEO 标题、Meta、关键词、H1、首屏图和 CTA 保持一致。FAQ 使用独立模块，完整页通常 6 问，并验证排序。多语言可读文案要写完整标题和 alt，让翻译有可翻译的描述，同时保留品牌、型号、分数及 URL。Research 区块按任务范围取舍，不把集合页路径 `/research/` 当成必须编写原创研究的要求。

## 3. 校验、预览与保存

1. 构建本地候选并比较字段差异。跑 `search_collection_validate`。查看部署预览的桌面时间线、比较表标签、Blog 分类、Feature、FAQ、图片解码和关键链接。发布级校验报错先修；任务只能交付未完成草稿时，如实列出仍缺什么。
2. 保存前核对用户授权和团队实际审批要求。草稿保存与发布分别授权。更新使用最新 `expectedVersion` 和本次操作的 `idempotencyKey`。遇到版本冲突先重读、合并并重新校验；保存超时先读回，避免重复写入。
3. 保存后独立 `get`，对比完整草稿、版本与发布快照。分别报告已保存／已发布、已验证的预览与仍未验证之处。若只有本地候选或预览没跑通，要明确说明。
