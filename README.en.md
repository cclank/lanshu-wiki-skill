# 🌿 LanShu Wiki Skill

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-Skill-orange?style=for-the-badge&logo=anthropic" alt="Claude Code Skill" height="28">
  <img src="https://img.shields.io/badge/Pattern-LLM_Wiki-blue?style=for-the-badge&logo=markdown" alt="LLM Wiki Pattern" height="28">
  <img src="https://img.shields.io/badge/Schema-Built--in-green?style=for-the-badge" alt="Schema Built-in" height="28">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="MIT License" height="28">
  <a href="./README.md"><img src="https://img.shields.io/badge/中文-README-1f6feb?style=for-the-badge" alt="中文 README" height="28"></a>
</p>

<p align="center">
  <strong>Let the LLM be your wiki gardener—you curate and ask, the LLM summarizes, links, and maintains.</strong>
</p>

<p align="center">
  A Claude Code skill that turns <a href="https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f">Karpathy's LLM Wiki pattern</a> into a 5-minute setup.<br/>
  Works for personal knowledge bases and open-source project architecture docs alike.
</p>

> 💡 **This project is entirely based on [Andrej Karpathy's LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (2026)**
>
> Karpathy's 75-line gist proposed the "LLM-maintained persistent wiki" pattern—the core idea, the three-layer architecture (raw / wiki / schema), the three operations (Ingest / Query / Lint), the index.md + log.md design, the "Why this works" argument—**all of it comes from that single piece of writing**.
>
> What this repo does is engineer that abstract idea: turn it into a Skill that Claude Code can execute automatically, plus two production-validated schema templates. **This project would not exist without Karpathy's gist; deepest respect.** We strongly recommend reading [the original](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) first to absorb the idea, then using this skill to ground it.

---

## Why This Exists

Traditional knowledge management has one fatal flaw: maintenance cost scales super-linearly with size, so humans always give up. RAG seems like a fix, but it re-retrieves and re-synthesizes on every query—**knowledge never accumulates, never compounds**.

The LLM Wiki pattern flips this: **compile the wiki, don't interpret it every time**—cross-references pre-built, contradictions pre-flagged, syntheses pre-written. Humans curate sources and ask questions, the LLM does all the summarizing, linking, and archiving.

This skill operationalizes that pattern:

- ✅ **Declarative triggers**—say "add to wiki", "query the wiki", "/wiki ingest" and it activates
- ✅ **Two patterns out of the box**—personal knowledge base + code repo wiki
- ✅ **Schema as truth**—page format, tagging, workflow all defined by schema files, no free-styling
- ✅ **Cross-session continuity**—new sessions auto-read `index.md` + `log.md`, seamless pickup
- ✅ **Traceable**—hard rule: conclusions must come from verified sources

## What It Looks Like

Just say "add this Karpathy gist to the wiki"—

```
You:    add this Karpathy gist to the wiki:
        https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

Claude: Let me check the current wiki state first...
        ✓ Read ~/wiki/CLAUDE.md (schema rules)
        ✓ Read ~/wiki/index.md (12 existing pages)
        ✓ Fetched gist content (2,300 words)

        After analysis, I plan to create/update these pages:
        - sources/llm-wiki-pattern.md (reliability: expert-opinion)
        - entities/andrej-karpathy.md (update existing, add source-id)
        - concepts/llm-wiki-pattern.md (new)
        - concepts/knowledge-management.md (update: add LLM Wiki row)
        - syntheses/rag-vs-llm-wiki.md (new synthesis: you have 3 prior RAG sources)

        Proceed?

You:    yes

Claude: [executes]
        ✓ Original saved to raw/ai/llm-wiki-pattern.md (immutable)
        ✓ 5 wiki pages created/updated
        ✓ index.md updated (3 new / 2 modified)
        ✓ log.md appended

        This ingest touched 5 pages, 2 open questions recorded on relevant pages.
```

Later, ask "is there anything in the wiki about knowledge management"—it reads relevant pages, synthesizes an answer, cites with `[[wikilinks]]`.

Later, run `/wiki lint`—it scans all pages, finds broken links and contradictions, produces a report.

## Case Studies

The skill has been validated on these projects:

| Project | Domain | Size |
|---|---|---|
| [x-algorithm-wiki](https://github.com/cclank/x-algorithm-wiki) | X/Twitter "For You" recommendation algorithm | 34 pages / 6,800+ lines (incl. 11 plain-language guide pages) |
| [Hermes-Wiki](https://github.com/cclank/Hermes-Wiki) | Nous Research hermes-agent | 45 pages / 26 changelogs (tracking v0.10→v0.14) |
| OpenClaw-wiki | OpenClaw multi-channel AI gateway | 41 pages / 21,800+ lines |

Companion: [lanshu-wiki-web](https://github.com/cclank/lanshu-wiki-web) — render any GitHub wiki repo as a polished reader with knowledge graph, full-text search, and Mermaid rendering.

→ [Live Demo](https://lanshu-wiki-web.lank.workers.dev/wiki/cclank/x-algorithm-wiki#index)

---

## Quick Start

### 1. Install the skill

```bash
# Clone this repo
git clone https://github.com/cclank/lanshu-wiki-skill.git ~/code/lanshu-wiki-skill

# Symlink SKILL.md into Claude Code's skills directory
mkdir -p ~/.claude/skills/wiki
ln -sf ~/code/lanshu-wiki-skill/SKILL.md ~/.claude/skills/wiki/SKILL.md
```

### 2. Pick your wiki mode

#### Scenario A: Personal knowledge base

```bash
# Copy the starter skeleton to ~/wiki
cp -r ~/code/lanshu-wiki-skill/examples/wiki-starter ~/wiki

# Drop in the authoritative schema
cp ~/code/lanshu-wiki-skill/schema/wiki-personal-CLAUDE.md ~/wiki/CLAUDE.md
```

Open Claude Code and say "add to wiki <article URL>" or "/wiki ingest <URL>" to begin.

#### Scenario B: Architecture wiki for an open-source project

```bash
# Create a wiki repo near your project
mkdir ~/code/<project>-wiki && cd ~/code/<project>-wiki

# Copy the code-repo schema template
cp ~/code/lanshu-wiki-skill/schema/wiki-code-repo-SCHEMA.md ./SCHEMA.md

# Create necessary skeleton
mkdir concepts entities changelog
echo "# Wiki Index" > index.md
echo "# Wiki Log" > log.md

# Edit SCHEMA.md, fill in your project's Domain description and Tag Taxonomy (search for ⚠️ markers)
```

Then in Claude Code: "Read SCHEMA.md, follow its rules to build an architecture wiki for `<repo>` source code, start with the 5 core modules."

### 3. Daily usage

| Operation | Command | Natural language |
|---|---|---|
| Quick save | `/wiki add <URL>` | "add this to the wiki" |
| Full ingest | `/wiki ingest <URL>` | "ingest this article" |
| Query | `/wiki query <question>` | "is there anything in the wiki about X" |
| Lint | `/wiki lint` | "lint the wiki" |
| Status | `/wiki status` | "what's the wiki state" |
| Inbox | `/wiki inbox` | "what's pending in the wiki" |
| Deprecate page | `/wiki deprecate <page>` | — |
| Retract source | `/wiki retract <page>` | — |
| Merge duplicates | `/wiki merge <A> <B>` | — |

---

## Repository Layout

```
lanshu-wiki-skill/
├── SKILL.md                       # Claude Code skill entry (triggers + command routing)
├── schema/
│   ├── wiki-personal-CLAUDE.md    # Personal KB schema (Karpathy pattern, 5-layer)
│   └── wiki-code-repo-SCHEMA.md   # Code repo wiki schema (3-layer + dual-audience guides)
├── examples/
│   └── wiki-starter/              # Empty wiki skeleton (cp and go)
│       ├── index.md
│       ├── log.md
│       ├── inbox.md
│       ├── CLAUDE.md              # Points to authoritative schema
│       └── {raw,sources,entities,concepts,syntheses,reports,assets,scripts}/
├── LICENSE                        # MIT
├── README.md                      # 中文
└── README.en.md                   # English (you are here)
```

## Two Patterns Compared

| Dimension | Personal KB | Code Repo Wiki |
|---|---|---|
| **Typical path** | `~/wiki/` | `~/code/<project>-wiki/` |
| **Schema file** | `CLAUDE.md` (396-line authoritative schema) | `SCHEMA.md` (compact) |
| **Directory depth** | 5 layers (raw / sources / entities / concepts / syntheses) | 3 layers (concepts / entities / changelog) |
| **Core feature** | reliability tagging (peer-reviewed / official / expert / social) | enforced source `file:line` anchors |
| **Typical use** | Reading notes, cross-domain accumulation | Tracking open-source project architecture evolution |
| **Advanced** | Synthesis pages (cross-source comparison) | Dual-audience guides (plain `guide/` + technical `concepts/`) |

## Core Principles

- **Conclusions must be traceable**—hard rule. Source `file:line` or original URL, otherwise don't write
- **Schema is the authority**—page format, tags, workflow all defined by schema files; no LLM free-styling
- **Read before write**—must read full page before updating, no skimming the index summary
- **Dedup first**—search the index for existing concepts before creating a new page
- **Append, don't overwrite**—`raw/` is immutable, `log.md` is append-only, flag contradictions instead of silently resolving them

## Advanced: Dual-Audience Wiki

The code-repo wiki mode supports a dual-layer structure for two audiences:

- **`guide/` (plain-language)**: zero code, lots of analogies, for product/ops/learners
- **`concepts/` + `entities/` (technical)**: source-level, with `file:line` anchors, for engineers

The two layers are bound by "source attribution" links—plain-language conclusions must trace back to technical pages and source code.

This pattern was first proven in [x-algorithm-wiki](https://github.com/cclank/x-algorithm-wiki): 11 plain pages + 23 technical, one wiki serving both audiences—the key upgrade from "internal engineering doc" to "public-facing material".

## Want a Web Preview?

Companion project [lanshu-wiki-web](https://github.com/cclank/lanshu-wiki-web):

- Input any GitHub wiki repo URL → renders as a reader with sidebar, search, knowledge graph
- Next.js 16 + React 19 + TS 5 + Tailwind 4
- Deploy to Vercel or Cloudflare Workers in minutes

Demo: feed `https://github.com/cclank/x-algorithm-wiki` to [lanshu-wiki-web.lank.workers.dev](https://lanshu-wiki-web.lank.workers.dev/wiki/cclank/x-algorithm-wiki#index).

## Compared to Existing Solutions

| Dimension | This skill | Obsidian | Notion | RAG | Zettelkasten (manual) |
|---|---|---|---|---|---|
| **Who maintains** | LLM (you curate + ask) | You | You | None (live retrieval) | You |
| **Cross-references** | LLM auto-builds | Manual | DB relations | None (re-synthesize each query) | Manual |
| **Contradiction flagging** | Enforced | Not supported | Not supported | Not accumulated | Depends on diligence |
| **Cross-session continuity** | index+log+schema | N/A | N/A | Stateless | N/A |
| **Traceability** | Hard rule: source/URL anchors | Free-form | Free-form | Retrieval source | Depends on habit |
| **Storage** | Plain Markdown | Plain Markdown | Proprietary cloud | Vector DB | Paper or app |
| **Compounding** | High (compiled) | Medium | Medium | **Zero** (interpreted) | High but slow |
| **Maintenance cost** | Near-zero | High | Medium | Zero | Very high |
| **Scale ceiling** | ~2000 pages (LLM context) | Unlimited | Unlimited | Unlimited | ~5000 cards (human brain) |
| **Best for** | Personal KB / project docs | Personal KB | Team collab | FAQ / support | Academic research |

**Key differences**:
- vs **Obsidian**: same file format, but the LLM does the maintenance for you. You can browse this wiki in Obsidian (even use Dataview queries).
- vs **Notion**: Notion is a team workflow tool; wiki is a knowledge base for individuals or small teams.
- vs **RAG**: RAG doesn't accumulate or compound—re-synthesizes every query. Wiki synthesizes once, reuses many times. They can coexist (use the wiki as high-quality corpus to feed RAG).
- vs **Zettelkasten**: same core idea (atomic notes, strong cross-refs), but the LLM fixes the "humans give up maintaining" pain point.

## FAQ

**Q: How is this better than just feeding source code to RAG?**

A: RAG re-retrieves and re-synthesizes on every query; answer quality depends on retrieval recall, and nothing accumulates across queries. This skill is "compiled"—cross-refs, comparisons, contradictions are built once during ingest, then queries just read the result. The two can coexist: use the wiki as high-quality refined corpus feeding RAG.

**Q: What's the scale ceiling? Is 2000 pages a hard limit?**

A: It's an empirical number from Karpathy's original write-up. The bottleneck is `index.md` size—it must fit all page summaries in one LLM read. My largest wiki, [Hermes-Wiki](https://github.com/cclank/Hermes-Wiki) (73 pages + 26 changelogs), has plenty of room. Beyond ~1000 pages, consider splitting into multiple sub-wikis by domain.

**Q: How does multi-person collaboration work?**

A: This skill is optimized for single-person / small team. For multi-person you'd need:
1. **Conflict resolution**—multiple people ingesting the same source creates duplicate `source` pages, requiring later `/wiki merge`
2. **Schema consensus**—everyone must agree on `CLAUDE.md` / `SCHEMA.md`, or each writes differently
3. **Git workflow**—recommend per-person branches for ingest, periodic merge + lint

In practice, [Hermes-Wiki](https://github.com/cclank/Hermes-Wiki) used a "scheduled task creates a daily-sync branch, periodic human merge" workflow that worked well.

**Q: What about sensitive info in a personal wiki?**

A:
- `~/wiki/` is not git-tracked by default (don't `git init`); back up via private git repo or iCloud/Dropbox
- If you must publish a public git repo, tag sensitive pages with `tags: [private]` and write a pre-commit hook to exclude them by frontmatter
- Code-repo wikis are open-source-friendly by default—don't put secrets there

**Q: Can I use this outside Claude Code? Like Codex / Cursor?**

A: The core is the `CLAUDE.md` / `SCHEMA.md` schema, which isn't tied to any IDE. Claude Code's Skill system just makes natural-language triggering smooth. With other tools, paste the schema into the system prompt and it works—just less ergonomic.

**Q: What if the LLM makes mistakes? Misreads source code, writes wrong conclusions?**

A: That's exactly why the schema enforces "Conclusions must be traceable". Every claim carries `file:line`, so `/wiki lint` makes manual spot-checks easy ("this page claims X is at file A line 100, but actually..."—immediate location). For Hermes-Wiki we ran full-coverage lint on 482 source anchors, found ~3 discrepancies, fixed all and logged them in the changelog.

**Q: Is this just reinventing the wheel? Obsidian Copilot, Notion AI, etc. already exist.**

A: Those are "AI added to existing note apps"—AI is an assistant. This skill is "AI as the main maintainer"—the human is curator + asker. We're swapping the division of labor, not the tooling.

## Related Tools

Companion tools recommended in Karpathy's original write-up, adopt as needed:

- **[Obsidian](https://obsidian.md/)** — the natural IDE for browsing the wiki; graph view shows page connections, Dataview plugin queries frontmatter
- **[Obsidian Web Clipper](https://obsidian.md/clipper)** — browser extension that converts web articles to markdown for `raw/`
- **[qmd](https://github.com/tobi/qmd)** — local markdown search engine (hybrid BM25 + vector + LLM re-rank), with CLI + MCP server. Consider integrating when the wiki outgrows what `index.md` can hold
- **[Marp](https://marp.app/)** — markdown slide deck format, render wiki content directly into presentations (Obsidian plugin available)
- **Image localization trick**: in Obsidian Settings → Files and Links, point "Attachment folder path" to `raw/assets/`, then bind "Download attachments for current file" to a hotkey. One-click downloads all images locally after clipping an article, so broken external links don't bite you later

## Credits

- **[Andrej Karpathy](https://github.com/karpathy)** — proposed the [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), handing Memex's unsolved problem ("who does the maintenance") to the LLM. **This project is the engineering implementation of his gist; all core ideas come from him**
- [Vannevar Bush](https://en.wikipedia.org/wiki/Vannevar_Bush) — proposed [Memex](https://en.wikipedia.org/wiki/Memex) in 1945: a private, human-curated knowledge store with associative trails between documents; the intellectual ancestor behind Karpathy's pattern
- Claude Code Skill system — making schema-driven workflows viable

## Contributing

PRs and issues welcome, especially:
- New domain schema templates (game dev, bioinformatics, embedded, etc.)
- Tooling scripts (enhanced lint, auto-archive, etc.)
- Your own wiki built with this skill (we'll add to the case-studies section)

## License

[MIT](./LICENSE)
