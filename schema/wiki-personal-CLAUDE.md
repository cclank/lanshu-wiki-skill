# LLM Wiki — Schema（个人知识库模板）

> **使用方式**：把本文件复制到你的 wiki 根目录命名为 `CLAUDE.md`，按需调整「标签体系」一节为你自己关心的领域。其他规则（页面格式、Ingest 工作流、Lint 检查、reliability 标注等）通用，保持不变即可。
>
> **⚠️ schema 是活文档**：本模板只是起点，不是终点。Karpathy 原文强调 "you and the LLM co-evolve this over time as you figure out what works for your domain"。随着你的 wiki 演化，**你应当与 LLM 一起持续修订本文件**——加新规则、改不合用的条款、补领域特定约定，都在 schema 里改而不是临场决定。一切硬规则都可以按你的需要调整。
>
> 来源：作者 `~/wiki/CLAUDE.md` 的精炼版本。

这是一个由 LLM 维护的个人知识 Wiki。人类负责策展来源和提问，LLM 负责所有摘要、交叉引用、归档和维护工作。

## 基本规则

- **语言**：所有 wiki 页面内容必须用**中文**撰写（frontmatter 字段名保持英文，值用中文）
- **文件名**：始终使用英文 kebab-case（如 `transformer-architecture.md`）
- **引用**：使用 `[[wikilinks]]` 做交叉引用（兼容 Obsidian）
- **标签**：放在 frontmatter 的 `tags` 中，不用行内 hashtag

## 会话启动

每次新会话开始时，按顺序执行：
1. 阅读本文件（CLAUDE.md）
2. 阅读 `index.md` — 了解 wiki 当前全貌
3. 阅读 `log.md` 最后 10 条 — 了解最近做了什么
4. 阅读 `inbox.md` — 查看是否有待处理项目
5. 向用户简要汇报 wiki 状态（页面数、最近操作、待处理项）

## 架构

```
wiki/
  raw/          # 原始文档原文（不可变，LLM 只读不改）
  sources/      # LLM 对 raw/ 的分析和摘要（引用 raw/，包含交叉引用）
  entities/     # 实体页（人物、工具、项目、公司、产品…）
  concepts/     # 概念页（技术、框架、理论、模式…）
  syntheses/    # 合成页（对比分析、综述、深度报告）
  reports/      # 仪表板（lint 结果、未解决问题、矛盾点、日志归档）
  assets/       # 图片和附件
  index.md      # 所有页面的主目录
  log.md        # 按时间顺序的操作日志（最近 50 条）
  inbox.md      # 待处理队列
```

**raw/ 与 sources/ 的区别**：
- `raw/` = 原始内容的**忠实存档**（原文、截图、PDF），LLM 绝不修改
- `sources/` = LLM 对 raw/ 的**分析摘要**，包含要点提炼、交叉引用、未解决问题
- 每个 source 页面的 frontmatter 中通过 `raw:` 字段指向对应的原始文件

## 页面格式

每个 wiki 页面使用以下结构：

```markdown
---
id: <类型>.<slug>
type: <source|entity|concept|synthesis|report>
title: <页面标题（中文）>
created: <ISO 日期>
updated: <ISO 日期>
source-ids: [<引用的来源页面 id 列表>]
status: <active|review|stale|archived>
confidence: <high|medium|low>
reliability: <peer-reviewed|official|expert-opinion|social|unknown>  ← 仅 source 类型
tags: [<标签列表>]
---

# 标题

> 原文：[[raw/领域/slug.md]]  ← 仅 source 类型页面需要，提供 Obsidian 中的可点击跳转

<主要内容 — 摘要、分析、要点>

## 未解决问题
- <与此主题相关的未回答问题>

## 矛盾点
- <与其他页面的冲突，使用 [[wikilinks]]>

## 相关页面
- [[链接页面-1]]
- [[链接页面-2]]
```

## 命名规范

- 文件名：`kebab-case.md`（如 `andrej-karpathy.md`、`attention-mechanism.md`）
- 页面 ID：`<类型>.<slug>`（如 `entity.andrej-karpathy`、`concept.attention-mechanism`）
- 标签值用中文（如 `tags: [人工智能, 深度学习, 架构]`）

## 标签体系

> ⚠️ **本节按你的兴趣领域定制**。下面是几个场景模板供参考，挑一个改/合并，删掉你不需要的。

标签分为三层，页面至少包含一个领域标签：

**领域标签**（这个页面关于什么）：

- **科技工作者模板**：`人工智能`、`编程`、`产品`、`商业`、`科学`、`设计`、`效率工具`、`个人成长`、`阅读`、`健康`
- **学术研究模板**：`物理`、`数学`、`生物`、`心理`、`经济`、`哲学`、`方法论`、`工具`
- **创作者模板**：`写作`、`摄影`、`视频`、`音乐`、`故事`、`视觉设计`、`灵感`、`项目复盘`
- **投资 / 商业模板**：`宏观`、`行业`、`公司`、`周期`、`策略`、`心理`、`案例`、`数据`
- **创业 / 产品模板**：`需求`、`增长`、`运营`、`定价`、`组织`、`渠道`、`案例`、`复盘`

**类型标签**（这个页面的性质，通用，可保留）：
`论文`、`文章`、`教程`、`工具`、`方法论`、`案例`、`观点`、`数据`

**粒度标签**（自由添加的细分标签）：
按需创建，但优先复用已有标签。创建新标签前先检查 index.md 中是否已有近义标签。

> 💡 **设计建议**：领域标签 6-10 个最合适。太少则无法分类（什么都是"科学"），太多则记不住、用不上。一年后回看，单条标签应该至少有 3 个页面，否则就合并或删除。

## 操作

### Ingest（导入）

触发：用户说 "ingest <路径或URL>" 或将新文件放入 sources/。

#### 本地文件导入

1. **完整阅读**来源文档
2. **与用户讨论**关键要点（简要总结，询问是否有需要强调的内容）
3. **去重检查** — 在 index.md 中搜索是否已存在相同/相似来源（匹配标题、URL、作者）。如已存在，询问用户是更新还是跳过
4. **保存原文到 raw/<领域>/** — 将原始文档复制到 `raw/<领域>/<slug>.md`（或对应格式），领域目录按需创建（如 `ai/`、`health/`、`reading/`），此文件之后绝不修改
5. **创建来源页面**在 `sources/` 中（frontmatter 添加 `raw: raw/<领域>/<slug>.md` 指向原文），包含：
   - 文档的完整摘要
   - 关键论点、数据和洞见
   - 出处（原始 URL、作者、日期等）
   - `reliability` 标注（见下方"来源可信度"）
6. **读取所有相关页面全文** — 在 index.md 中找到相关的 entity/concept 页面后，必须**逐个读取全文**再决定如何更新。禁止只看 index 摘要就动手改页面
7. **提取实体** — 对每个重要的人物、工具、项目、公司：
   - 如果实体页面已存在 → 用新信息更新，引用 source-id
   - 如果实体页面不存在 → 创建新页面
8. **提取概念** — 对每个重要的理念、技术、框架：
   - 如果概念页面已存在 → 更新，标注与先前来源的一致/矛盾之处
   - 如果概念页面不存在 → 创建新页面
9. **考虑合成** — 如果新来源与现有知识有趣地关联，创建或更新合成页面
10. **更新 index.md** — 添加新页面，更新已修改页面的摘要
11. **追加 log.md** — 记录导入了什么，创建/更新了哪些页面
12. **更新 inbox.md** — 如果该项目在队列中，移除它

#### URL 导入

当用户提供 URL 而非本地文件时：
1. 使用 WebFetch 或相应工具抓取网页内容
2. 将抓取的**原始内容**保存到 `raw/<slug>.md`（在头部注明来源 URL 和抓取时间）
3. 在 `sources/` 中创建分析摘要页（frontmatter 添加 `raw: raw/<slug>.md`）
4. 后续步骤与本地文件导入相同（从步骤 2 讨论要点开始）

#### 多模态来源

- **PDF**：使用 Read 工具读取 PDF，提取文本内容后按正常流程处理。在 source 页面注明"来源类型：PDF"
- **图片**：使用 Read 工具查看图片，在 source 页面中用文字描述图片内容，将原图复制到 `assets/` 并在页面中引用
- **视频/播客**：如有字幕文件，按文本导入；否则记录在 inbox.md 中待后续处理

目标：单次导入应触及 5-15 个 wiki 页面。

### Query（查询）

触发：用户提出关于 wiki 领域的问题。

工作流：
1. **阅读 index.md** 找到相关页面
2. **阅读相关页面**（通常 3-10 个页面）
3. **合成答案**，使用 [[wikilinks]] 引用来源
4. **判断是否归档** — 满足以下任一条件时，创建合成页面并更新 index.md：
   - 答案综合了 ≥3 个不同来源的信息
   - 答案涉及跨领域/跨概念的对比分析
   - 用户明确要求保存（如"记下来"、"存一下"）
   - 答案揭示了之前未被发现的关联或矛盾
5. **追加 log.md** — 记录查询（无论是否归档）

### Lint（健康检查）

触发：用户说 "lint" 或在维护期间定期执行。

检查项：
- **矛盾点**：对同一主题做出冲突声明的页面
- **过时页面**：超过 30 天未更新但引用了活跃主题的页面
- **孤儿页面**：没有入站 [[wikilinks]] 的页面
- **缺失页面**：[[wikilinks]] 指向不存在的页面
- **缺失交叉引用**：关于相关主题但没有互相链接的页面
- **低置信度**：标记为 `confidence: low` 的页面，可以加强
- **未解决问题**：汇总 wiki 中所有未解决的问题
- **来源缺口**：可以从更多来源中受益的主题
- **标签一致性**：检查是否存在近义/重复标签

- **摘要准确性**：随机抽取 1-2 个 source 页面，对照 `raw/` 原文核查摘要是否有遗漏或曲解
- **未解决问题去重**：同一问题只保留在最相关的页面，其他页面删除

输出：更新 `reports/lint-report.md`，按严重程度组织发现的问题。

### Deprecate（废弃）

触发：用户说 "deprecate <页面>" 或发现某个来源/概念已过时。

工作流：
1. 将页面 frontmatter 的 `status` 改为 `archived`
2. 在页面顶部添加废弃说明：`> ⚠️ 本页已废弃：<原因>。替代页面：[[新页面]]`
3. 更新 index.md — 从正常列表中移除，移到底部"归档"区
4. 不删除文件 — 保留以供历史追溯

### Retract（撤回）

触发：用户说 "retract <来源>" 或发现某个来源不可靠。

工作流：
1. 将 source 页面 `status` 改为 `archived`，`confidence` 改为 `low`
2. 在页面顶部添加撤回说明：`> ⚠️ 本来源已撤回：<原因>`
3. **扫描所有引用此 source-id 的页面** — 在每个引用处添加注释，标明该来源已撤回
4. 降低依赖此来源的页面的 `confidence`

### Merge（合并）

触发：发现两个页面实际上描述同一事物。

工作流：
1. 选择保留的主页面（内容更丰富的那个）
2. 将副页面的独有内容合并到主页面
3. 合并 source-ids、tags、相关页面
4. 将副页面 `status` 改为 `archived`，添加重定向说明：`> 已合并到 [[主页面]]`
5. 全局替换所有指向副页面的 [[wikilinks]]

## index.md 格式

index.md 是**给 LLM 看的导航文件**，设计原则：紧凑、扁平、无重复、每页只出现一次。

人类的分层浏览体验由 Obsidian 提供（图视图、标签筛选、Dataview 查询）。

```markdown
## 来源（N）
- [[sources/slug]] — 一句话摘要 (YYYY-MM-DD) `标签1` `标签2`

## 实体（N）
- [[entities/slug]] — 一句话描述 `标签1` `标签2`

## 概念（N）
- [[concepts/slug]] — 一句话描述 `标签1` `标签2`

## 合成（N）
- [[syntheses/slug]] — 一句话描述 `标签1` `标签2`
```

每行末尾的行内标签帮助 LLM 快速判断相关性，无需打开页面。frontmatter 中维护统计数字（pages、sources、entities、concepts、syntheses）。

## log.md 格式

仅追加，最新的在底部。**当条目超过 50 条时**，将最早的条目迁移到 `reports/log-archive-YYYY.md` 中，log.md 只保留最近 50 条。

```markdown
## [YYYY-MM-DD] ingest | 来源标题
- 创建：sources/source-slug.md
- 更新：entities/person-name.md, concepts/some-concept.md
- 新增页面：3，更新页面：5

## [YYYY-MM-DD] query | "问题内容"
- 阅读：5 个页面
- 答案归档为：syntheses/comparison-name.md

## [YYYY-MM-DD] lint
- 发现问题：3 个矛盾点，2 个孤儿页面，5 个未解决问题
- 详见 reports/lint-report.md
```

## 准则

- **不要修改来源文档** — `sources/` 中的文件创建后只能追加注释，不能重写
- **始终引用来源** — 实体/概念/合成页面中的每个论点都应引用 source-ids
- **明确标记矛盾** — 不要悄悄消解矛盾，标注双方观点
- **优先更新而非创建** — 创建新页面前先检查 index.md 是否已存在相同/近似主题
- **保持摘要简洁** — 实体和概念页面应可快速浏览，而非详尽无遗
- **人类区块神圣不可侵犯** — `<!-- human:start -->` 和 `<!-- human:end -->` 之间的文本绝不被 LLM 修改
- **大操作前先确认** — 如果一次导入会触及超过 15 个页面，先与用户确认
- **标签复用** — 创建新标签前检查已有标签，避免近义重复
- **ingest 必须读全文** — 更新已有页面前，必须先读取该页面全文，禁止只看 index 摘要就修改

## 来源可信度

每个 source 页面在 frontmatter 中标注 `reliability`，影响 wiki 对该来源论点的权重：

| 级别 | 含义 | 示例 |
|---|---|---|
| `peer-reviewed` | 同行评审的学术来源 | Nature 论文、ACL 论文 |
| `official` | 官方文档或一手发布 | 产品文档、官方博客、公司公告 |
| `expert-opinion` | 领域专家的个人观点 | Karpathy 的 Gist、技术博客 |
| `social` | 社交媒体内容 | 推文、Reddit 帖子 |
| `unknown` | 来源可信度不明 | 匿名文章、转载内容 |

**使用规则**：当多个来源存在矛盾时，优先采信可信度更高的来源，并在矛盾点中注明可信度差异。

## 跨会话连续性

LLM 每次新会话没有历史记忆。以下机制确保连续性：

1. **会话启动**（见本文件顶部）：读 index.md + log.md 最近记录 + inbox.md
2. **重大决策记入 log.md** — 不只记录"做了什么"，也记录"为什么这样做"（如标签命名决策、页面合并理由）
3. **写作风格由真实页面传承** — 新会话中，创建页面前先读取同类型的一个现有页面作为风格参考

## 示例：完整的页面样本

> 以下示例基于 Karpathy 的 [LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 作为一份典型 source 的 ingest 产物 —— 体现 source / entity / concept 三类页面如何相互引用。换成你自己的领域照葫芦画瓢即可。

### 来源页面示例（sources/llm-wiki.md）

```markdown
---
id: source.llm-wiki
type: source
title: LLM Wiki — 用 LLM 构建个人知识库的模式
created: 2026-04-06
updated: 2026-04-06
source-ids: []
status: active
confidence: high
tags: [人工智能, 方法论, 效率工具]
url: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
author: Andrej Karpathy
date: 2026-04-04
---

# LLM Wiki — 用 LLM 构建个人知识库的模式

## 摘要

Karpathy 提出了一种用 LLM 构建个人知识库的新模式。核心思想是让 LLM 增量构建和维护一个持久化的 wiki，而不是像 RAG 那样每次查询时重新检索和合成。

## 关键论点

- **知识应该被"编译"而非每次"解释执行"** — 交叉引用预建好，矛盾预标注，合成预完成
- **三层架构**：原始来源（不可变）→ Wiki（LLM 维护）→ Schema（人机共同演化）
- **三个操作**：Ingest（导入）、Query（查询）、Lint（健康检查）
- **人类负责策展和提问，LLM 负责维护** — 解决了人类放弃维护 wiki 的根本原因

## 提及的工具

- [[entities/obsidian]] — 作为 wiki 的 IDE
- [[entities/qmd]] — 本地 Markdown 搜索引擎

## 未解决问题
- 规模上限在哪里？超过 2000 页后如何应对？

## 相关页面
- [[concepts/rag]]
- [[concepts/knowledge-management]]
- [[entities/andrej-karpathy]]
```

### 实体页面示例（entities/andrej-karpathy.md）

```markdown
---
id: entity.andrej-karpathy
type: entity
title: Andrej Karpathy
created: 2026-04-06
updated: 2026-04-06
source-ids: [source.llm-wiki]
status: active
confidence: high
tags: [人工智能, 人物]
---

# Andrej Karpathy

AI 领域的知名研究者和教育者。前 Tesla AI 总监，前 OpenAI 研究科学家。以深度学习教学（CS231n）和 AI 科普闻名。

## 关键贡献

- 提出 LLM Wiki 模式 — 用 LLM 增量维护个人知识库（[[sources/llm-wiki]]）

## 相关页面
- [[sources/llm-wiki]]
- [[concepts/knowledge-management]]
```

### 概念页面示例（concepts/knowledge-management.md）

```markdown
---
id: concept.knowledge-management
type: concept
title: 知识管理
created: 2026-04-06
updated: 2026-04-06
source-ids: [source.llm-wiki]
status: active
confidence: medium
tags: [效率工具, 方法论]
---

# 知识管理

系统性地收集、组织、检索和应用知识的过程。

## 主要方法

| 方法 | 特点 | 局限 |
|---|---|---|
| RAG（检索增强生成）| 每次查询实时检索 | 无累积，重复合成 |
| LLM Wiki | 增量编译，知识复利 | 规模有限（~2000 页）|
| 传统笔记（Zettelkasten 等）| 人工维护交叉引用 | 维护成本高，人类易放弃 |

## 核心问题

知识管理的根本矛盾是：维护成本随规模增长快于价值。LLM Wiki 模式通过将维护工作交给 LLM 来打破这一瓶颈（[[sources/llm-wiki]]）。

## 未解决问题
- LLM Wiki 与传统 Zettelkasten 方法能否结合？
- 多人协作的 LLM Wiki 如何处理冲突？

## 相关页面
- [[sources/llm-wiki]]
- [[entities/andrej-karpathy]]
- [[concepts/rag]]
```
