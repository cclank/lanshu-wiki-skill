# Wiki Schema —— 代码仓库 Wiki 模板

> **使用方式**：clone 后把本文件复制到你的 wiki 仓库根目录命名为 `SCHEMA.md`，按本模板的 ⚠️ 标记填入你项目特定的 Domain 描述与 Tag Taxonomy。
>
> **⚠️ schema 是活文档**：本模板只是起点，不是终点。Karpathy 原文强调 "you and the LLM co-evolve this over time as you figure out what works for your domain"。随着你 wiki 的演化，**应当与 LLM 一起持续修订本文件**——例如发现某类源码模式频繁出现就加新页面类型、上游引入新子系统就加新标签维度、某条硬规则不合用就改。schema 是活的，不是一次性合约。
>
> 参考实现：
> - [x-algorithm-wiki/SCHEMA.md](https://github.com/cclank/x-algorithm-wiki/blob/master/SCHEMA.md) —— 推荐算法
> - [Hermes-Wiki/SCHEMA.md](https://github.com/cclank/Hermes-Wiki/blob/master/SCHEMA.md) —— AI Agent 框架

## Domain

⚠️ **填写你的项目领域描述**：

> 示例：基于 `<owner>/<repo>` 开源项目源码（commit `<hash>`，YYYY-MM-DD release）的深度架构知识库。覆盖<核心子系统列表>。

## Conventions

- 文件名：小写 + 连字符，无空格（如 `tool-registry.md`）
- 每个 wiki 页面必须以 YAML frontmatter 开头
- 使用 wiki 双向链接（如 `[[tool-registry]]`）连接页面；每页正文至少 2 个出站链接
- 更新页面时必须更新 frontmatter 的 `updated` 日期
- 新页面必须添加到 `index.md` 对应分类下
- 每个操作必须追加到 `log.md`
- **结论只来自已核验源码**，未验证的内容不写入页面；不确定处明确标注
- 源码引用使用项目仓库相对路径（如 `path/to/module.py:123`），尽量附行号或关键函数/结构体名
- 正文用中文；代码、标识符、文件路径保持原文

## Frontmatter

```yaml
---
title: 页面标题
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | guide | changelog
tags: [来自下方分类法]
sources: [path/to/source_file.py, path/to/other.rs]
---
```

- `sources` 列出该页面主要依据的源码文件路径（仓库相对路径）

## Tag Taxonomy

⚠️ **按你的项目领域设计标签体系**。建议覆盖以下维度，每个维度填入项目特定的标签：

- **架构**: architecture, module, component, interface, framework, overview
- **数据流**: data-flow, pipeline, ingestion, retrieval, processing
- **存储**: storage, cache, database, in-memory, persistence
- **网络**: api, rpc, grpc, http, websocket, messaging
- **并发**: concurrency, async, parallel, lock-free, scheduling
- **可靠性**: reliability, fault-tolerance, retry, fallback, circuit-breaker
- **安全**: security, auth, isolation, sandbox, validation
- **性能**: performance, optimization, caching, batching
- **配置**: configuration, profile, plugin, extension
- **可观测性**: logging, metrics, tracing, debugging
- **Meta**: changelog, guide, overview, glossary, faq

参考已有项目的标签设计（如 [x-algorithm-wiki](https://github.com/cclank/x-algorithm-wiki/blob/master/SCHEMA.md)）做领域特化。

## Page Thresholds

- **创建页面**：当某个实体/概念是一个子系统的核心，或在多个源码文件中出现
- **更新已有页面**：当源码细节涉及已覆盖的内容时
- **不创建页面**：对于偶然提及、次要细节或超出领域的内容
- **拆分页面**：超过 ~700 行时拆分为子主题并交叉链接
- **归档页面**：内容被完全取代时移至 `_archive/`，从 index 中移除

## Entity Pages

针对具体代码构件（结构体/类/关键函数/可运行入口）。每个实体一页，包括：
- 概述/是什么
- 关键事实（文件路径、类型/结构体定义、关键函数签名、常量值）
- 与其他实体/概念的关系（使用 wiki 双向链接）
- Mermaid 图（流程或结构，适用时）
- 设计决策（决策点/选择/理由 表格）
- 源码锚点（文件路径 + 行号或关键函数名）
- 相关页面（语义化交叉引用，作为最后一章）

## Concept Pages

针对一个架构概念/子系统/机制。每个概念一页，包括：
- 定义/该页回答什么问题
- 核心结论
- 已验证结构（架构、数据流、关键模块）—— 配实际代码片段、真实常量值
- Mermaid 图（辅助说明复杂流程）
- 设计决策（决策点/选择/理由 表格）
- FAQ（复杂页面，2-4 条，可选）
- 源码锚点（文件路径 + 行号或关键函数名）
- 相关页面（语义化交叉引用，作为最后一章）

## Guide Pages

面向"快速理解"的白话页，位于 `guide/`。**不替代** concept/entity 技术页，而是作为通俗入口层。每页：
- 用大白话与类比讲清，**不放代码、不放公式**
- 配 Mermaid 图（适用时）
- 关键处链接到对应的 concept/entity 技术页，供读者深入
- **核心结论须可追溯**：`sources` frontmatter 列出主要依据的源码文件；正文末尾设「出处」一节，把核心结论对应到技术页与源码文件（精确行号见技术页的「源码锚点」）
- 白话页不得引入技术页之外、未经核验的新结论
- frontmatter `type: guide`

> Guide 模式是 [x-algorithm-wiki](https://github.com/cclank/x-algorithm-wiki) 首创的双层范式，解决"技术页给工程师看 + 白话页给产品/运营看"的双受众问题。

## Changelog Pages

按时间组织的源码更新摘要，位于 `changelog/`，文件名格式 `YYYY-MM-DD-summary.md`。每个 changelog：
- 跟踪源码自上一次 changelog 以来的变化（commits 范围、版本号）
- 总结新增功能、breaking change、修复
- 关联相关 concept/entity 页面的更新

适用于**长期跟踪**型 wiki（如 [Hermes-Wiki](https://github.com/cclank/Hermes-Wiki) 的 26 期 changelog 覆盖 v0.10→v0.14）。

## Update Policy

当新信息与已有内容冲突时：
1. 检查日期 —— 较新源码通常覆盖旧源码
2. 如果确实矛盾，同时记录两种说法并注明来源
3. 在 frontmatter 中标记：`contradictions: [page-name]`
4. 在 `log.md` 中记录供审核

## Lint Checks

定期运行 `/wiki lint` 检查：
- 悬空链接（`[[xxx]]` 指向不存在的页面）
- 孤儿页面（没有入站链接）
- 缺失交叉引用（相关主题之间未互链）
- 源码锚点失效（文件已删除、行号错位）
- 标签近义重复
- frontmatter 不完整
- 摘要准确性（随机抽页对照源码核验）

---

## 从 0 到 Wiki：五步实战指南

下面以一个虚拟项目 `acme/widget-engine`（假设是一个开源 GraphQL 引擎）为例，走完整流程。

### Step 1 · 立项 + 锁定源码版本

```bash
# 新建 wiki 仓库
mkdir ~/code/widget-engine-wiki && cd $_
git init

# 拉一份要研究的源码到本地（指定 commit/tag，确保后续 ingest 的"源码真相"不漂移）
git clone https://github.com/acme/widget-engine /tmp/widget-engine
cd /tmp/widget-engine && git checkout v2.4.0 && cd -

# 复制本 SCHEMA.md 模板到 wiki 根目录
cp ~/code/lanshu-wiki-skill/schema/wiki-code-repo-SCHEMA.md ./SCHEMA.md
```

### Step 2 · 填 SCHEMA 的两个 ⚠️ 字段

打开 `SCHEMA.md` 编辑：

```yaml
## Domain
基于 acme/widget-engine 开源项目源码（commit a1b2c3d，v2.4.0，2026-05-20 release）
的深度架构知识库。覆盖：查询解析层、执行引擎、订阅系统、连接池、模式缓存。

## Tag Taxonomy
- **架构**: architecture, query-parser, execution-engine, subscription
- **数据流**: ast, validation, planning, execution, batching
- **存储**: cache, connection-pool, schema-cache
- **网络**: graphql, subscription-ws, http
- **可观测性**: tracing, metrics
- **Meta**: changelog, guide
```

写完 SCHEMA 立刻 commit，此后改 SCHEMA 是大事件，要写 changelog。

### Step 3 · 建骨架 + 产首批页面

```bash
mkdir concepts entities changelog
echo "# Wiki Index" > index.md
echo "# Wiki Log" > log.md
```

打开 Claude Code，说：

> 读 `SCHEMA.md`，按它的规则给 `/tmp/widget-engine` 源码做架构 wiki。
> 从最核心的 5 个模块开始：查询解析、执行引擎、订阅、连接池、模式缓存。
> 每个结论必须带 `文件:行号` 锚点，覆盖不到的就不写。

LLM 通常一次产出 5-10 页 concept + 2-5 页 entity，约 2,000-5,000 行。

### Step 4 · Lint 全量核对

```
你：/wiki lint
```

会扫出：悬空链接、源码锚点失效、frontmatter 缺字段、标签近义。**修完一遍**再继续，否则后续每次 ingest 都会复制错误模式。

特别检查：**随机抽 2-3 页对照源码全文核验**——这是发现"LLM 把 A 模块和 B 模块的细节搞混"这类隐性错误的唯一办法。

### Step 5 · 双层导览（可选但推荐）

如果你想给非技术受众看（产品、运营、新人入职），加 `guide/` 目录：

```bash
mkdir guide
```

然后让 LLM 基于已写好的 concepts 产出几个白话页：

> 读 `concepts/`，给非技术读者写几页白话导览，放 `guide/`：
> - how-it-works（端到端流程类比）
> - the-five-modules（五大模块速览）
> - faq（常见疑问）
> 不放代码、不放公式，但每条结论要在「出处」表里标注来自哪个 concept 页 + 源码文件。

参考 [x-algorithm-wiki](https://github.com/cclank/x-algorithm-wiki) 看双层导览的完整样子。

### 持续维护

- **每周一次** `/wiki lint`，处理新出现的悬空链接和孤儿页
- **每月一次** 拉上游最新源码，对照看有没有破坏性变更，写新的 `changelog/YYYY-MM-DD-update.md`
- **长期跟踪型 wiki**（如 [Hermes-Wiki](https://github.com/cclank/Hermes-Wiki) 跟踪 hermes-agent v0.10→v0.14）可考虑用定时任务自动 sync
