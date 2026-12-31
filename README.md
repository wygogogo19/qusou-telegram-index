# Awesome Telegram Public Index & OSINT Channels

**English** · **[简体中文 (Full Curated Chinese Directory)](README_ZH.md)**

[![Live Search](https://img.shields.io/badge/Web_Search-qusou.app%2Fen-0b6bcb)](https://qusou.app/en/)
[![Index Scale](https://img.shields.io/badge/Index-89.5M%2B_Posts_%C2%B7_761K%2B_Entities-16a34a)](data/stats.json)
[![Free MCP](https://img.shields.io/badge/Remote_MCP-1%2C000_Free%2FDay-7c3aed)](https://qusou.app/mcp)
[![Open Dataset](https://img.shields.io/badge/Dataset-CC_BY_4.0-0f766e)](datasets/2026-12/)
[![Telegram Bot](https://img.shields.io/badge/TG_Bot-@qusouappbot-229ED9)](https://t.me/qusouappbot)

> **Official Open Dataset (`2026-12-29`, `24,277` clean Chinese channels & groups, CC BY 4.0)**: [Chinese Telegram channel dataset](https://qusou.app/datasets/telegram-chinese-channel-index) · [Release `v2026-12-29-dataset`](https://github.com/wygogogo19/qusou-telegram-index/releases/tag/v2026-12-29-dataset) · [Hugging Face](https://huggingface.co/datasets/wygogogo/qusou-telegram-chinese-channel-index) · [Kaggle](https://www.kaggle.com/datasets/morpheuswang8888/qusou-telegram-chinese-channel-index-2026-12)

A daily-updated open index, OSINT guide collection, CC BY 4.0 dataset, and **curated Chinese & multilingual public Telegram directory** powered by **[QuSou](https://qusou.app/en/)** — free, no login, public channels and posts only.

- **Web Search (6 languages):** [Telegram channel search engine](https://qusou.app/en/) · [AR (RTL)](https://qusou.app/ar/) · [FA (RTL)](https://qusou.app/fa/) · [RU](https://qusou.app/ru/) · [HI](https://qusou.app/hi/) · [ZH](https://qusou.app/zh/)
- **Inside Telegram:** Official Bot https://t.me/qusouappbot · Search Group https://t.me/QuSouSearch
- **AI Agent MCP (Free Beta):** `https://qusou.app/mcp` (20 tools) · `https://robotbase.cc/mcp` (8 tools)

---

## Live Index Stats *(auto-updated daily)*

<!-- STATS_START -->
| Indexed Posts | Public Channels | Public Groups | Languages | Free MCP Quota | Last Synced |
| ---: | ---: | ---: | :---: | :---: | :---: |
| **89,589,245** | **759,133** | **2,559** | **13** (incl. EN/ZH/AR/FA/RU/HI) | **1,000/day/IP** (Free Beta) | `2026-12-31 13:45 CST` |
<!-- STATS_END -->

Machine-readable snapshot: [`data/stats.json`](data/stats.json) (updated automatically via [GitHub Actions](.github/workflows/update-stats.yml)).

---

## Quick Start: Remote MCP for AI Agents (1,000 Free Calls/Day/IP)

Connect Claude Code, Cursor, Windsurf, or any Streamable HTTP MCP client to search **89.5M+ indexed public Telegram posts** with **zero Telegram login, zero MTProto session, and zero API key**.

**Claude Code:**
```bash
claude mcp add --transport http qusou https://qusou.app/mcp
```

**Cursor / Windsurf:**
```json
{
  "mcpServers": {
    "qusou": { "url": "https://qusou.app/mcp" }
  }
}
```

**Python (zero dependencies):** run [`examples/mcp_quickstart.py`](examples/mcp_quickstart.py)
```bash
python3 examples/mcp_quickstart.py OSINT
```

**14 Read-Only Tools:** `search_telegram_posts`, `search_telegram_channels`, `get_channel_digest`, `get_daily_board`, `get_keyword_trends`, `check_scam_risk`, `get_channel_dossier`, `get_alpha_radar`, `batch_intelligence_scan`, `extract_leads_and_contacts`, `semantic_search_posts`, `search_posts_advanced`, `trace_message_spread`, `list_topics_and_categories` (always free).

Discovery & Docs: [`/developers`](https://qusou.app/developers) · [`/llms.txt`](https://qusou.app/llms.txt) · [`/openapi.json`](https://qusou.app/openapi.json) · [`/.well-known/mcp/server-card.json`](https://qusou.app/.well-known/mcp/server-card.json)

---

## Comparisons, Reports & Curated Guides

- [QuSou vs TGStat comparison](https://qusou.app/vs/tgstat) — Side-by-side breakdown of historical post search, SimHash spam folding, and no-login access
- [QuSou vs JiSou / Chinese TG search comparison](https://qusou.app/vs/jisou) — Clean deduplicated web search vs bot-based Chinese Telegram indexes
- [Top 25 AI & LLM Telegram channels (2026)](https://qusou.app/guides/top-ai-telegram-channels-2026) — Live-ranked active public AI channels
- [December 2026 Public Telegram Ecosystem Report](https://qusou.app/reports/2026-12) — Monthly measurements across dormancy, duplication, and public wallet mentions
- [Public Telegram group & channel discovery guide](https://qusou.app/topic/telegram-find-groups) — Finding active public groups and channels without login

## Featured OSINT & Multilingual Guides

Full hub: **[https://qusou.app/guides](https://qusou.app/guides)**

- **English OSINT & Research**
  - [Telegram Search Engine for OSINT / SOCMINT](https://qusou.app/guides/telegram-search-engine-osint-socmint)
  - [How to Search Public Chinese Telegram Channels in English](https://qusou.app/guides/search-chinese-telegram-channels-english)
  - [Telegram Historical Post Search vs TGStat / Telemetr / Lyzem](https://qusou.app/guides/telegram-historical-post-search-comparison)
  - [Telegram MCP Server for AI Agents](https://qusou.app/guides/telegram-mcp-server-ai-agents)
  - [Channel Due Diligence & Scam Risk Assessment](https://qusou.app/guides/telegram-channel-due-diligence-scam-risk)
  - [Threat Intelligence Monitoring on Public Telegram](https://qusou.app/guides/telegram-threat-intelligence-monitoring)
  - [Message Spread Forensics](https://qusou.app/guides/telegram-message-spread-forensics)
  - [SimHash Deduplication for Telegram Intelligence](https://qusou.app/guides/simhash-deduplication-telegram-intelligence)
  - [Legal, Ethical & OPSEC Framework for Public Telegram OSINT](https://qusou.app/guides/legal-ethical-osint-public-telegram)
- **Arabic (RTL)**
  - [Arabic Telegram Search Engine (2026)](https://qusou.app/guides/telegram-search-engine-arabic)
  - [Arabic Telegram OSINT & Historical Search](https://qusou.app/guides/arabic-telegram-osint-historical-search)
  - [Arabic Public Channels & Groups Directory Guide](https://qusou.app/guides/arabic-telegram-channels-groups-directory)
- **Persian (RTL)**
  - [Persian Telegram Search Engine (2026)](https://qusou.app/guides/telegram-search-engine-persian)
  - [Persian Telegram OSINT & Historical Search](https://qusou.app/guides/persian-telegram-osint-channel-search)
  - [Persian Public Channels & Groups Directory Guide](https://qusou.app/guides/persian-telegram-channels-directory-guide)

---

## Curated Chinese Public Channels (Highlights)

> See **[`README_ZH.md`](README_ZH.md)** for the full 7-category curated tables (AI, Open Source, News, Movies, Books, Web3, Software) or browse the live directory at **[qusou.app/nav](https://qusou.app/nav)**.

| Category | Top Public Channels |
| :--- | :--- |
| **AI & LLMs** | [@llm_pojia](https://t.me/llm_pojia) (94K) · [@FinanceNewsDaily](https://t.me/FinanceNewsDaily) (60K) · [@LptTech](https://t.me/LptTech) (36K) · [@AI_Pintura](https://t.me/AI_Pintura) (32K) |
| **Code & Open Source** | [@hhhhp](https://t.me/hhhhp) (106K) · [@lcgfx](https://t.me/lcgfx) (98K) · [@Legado_Channels](https://t.me/Legado_Channels) (93K) · [@geekshare](https://t.me/geekshare) (66K) |
| **Software & Tools** | [@ojbk2333](https://t.me/ojbk2333) (58K) · [@appinnfeed](https://t.me/appinnfeed) (36K) · [@niuyueshibao_rss](https://t.me/niuyueshibao_rss) (34K) · [@lovefenx](https://t.me/lovefenx) (31K) |
| **Official QuSou** | [@qusouappbot](https://t.me/qusouappbot) (Search Bot) · [@QuSouSearch](https://t.me/QuSouSearch) (Search Group) · [@QuSouTools](https://t.me/QuSouTools) · [@QuSouMovie](https://t.me/QuSouMovie) |

---

## Open Dataset (CC BY 4.0)

**[QuSou Telegram Chinese Channel Index (2026-12)](https://qusou.app/datasets/telegram-chinese-channel-index)** — **18,270 rows** (18,097 public channels + 173 public groups), 12 fields, strict non-NSFW quality gate.

- **GitHub Mirror:** [`datasets/2026-12/`](datasets/2026-12/) · [Release v2026-12-dataset](https://github.com/wygogogo19/qusou-telegram-index/releases/tag/v2026-12-dataset)
- **Hugging Face:** [wygogogo/qusou-telegram-chinese-channel-index](https://huggingface.co/datasets/wygogogo/qusou-telegram-chinese-channel-index)
- **Kaggle:** [qusou-telegram-chinese-channel-index-2026-12](https://www.kaggle.com/datasets/morpheuswang8888/qusou-telegram-chinese-channel-index-2026-12)
- **License:** CC BY 4.0 (docs & lists: CC0-1.0). Attribution: **QuSou 趣搜** (`https://qusou.app/datasets/telegram-chinese-channel-index`).

---

## Recent Milestones

- **2026-12-23:** Index reached **74.8M+ posts & 425K+ public channels**; launched English-first README, `data/stats.json`, Python MCP quickstart, and daily auto-update workflow.
- **2026-12-22:** Raised Remote MCP free tier 10x to **1,000 free calls/day/IP (Free Beta)** on both `qusou.app/mcp` and `robotbase.cc/mcp`; launched 6-language web hubs (`/en/`, `/ar/`, `/fa/`, `/ru/`, `/hi/`, `/`) and 4 new native Arabic & Persian RTL OSINT guides.
- **2026-12-21:** Switched official primary bot to `https://t.me/qusouappbot` (inline search enabled); published 10 deep English OSINT guides.
- **2026-12-19:** Released CC BY 4.0 open dataset (18,270 rows) on GitHub, Hugging Face & Kaggle.

---

If this index, dataset, or free MCP server saves you time, consider leaving a **Star** — it helps other OSINT researchers and AI developers find it! PRs adding high-signal public channels are welcome.


## 🔗 更多官方工具、开放数据集与研究（2026-12-28 更新）

- **免费反诈与钱包风险快查（EN）**： [Telegram scam and wallet lookup](https://qusou.app/en/safety)
- **免费反诈与钱包风险快查（中文）**： https://qusou.app/safety
- **每日安全漏洞与防骗预警**： https://qusou.app/daily/security
- **每日全球跨语种一手动态**： https://qusou.app/daily/global
- **开源 CLI 与 MCP 配置（MIT）**： https://github.com/wygogogo19/qusou-mcp-cli
- **Zenodo 生态快照（双 DOI）**： https://zenodo.org/records/25651019 （Concept DOI：`10.5281/zenodo.25651018`）
- **Figshare 生态快照（DOI）**： https://doi.org/10.6084/m9.figshare.35495197
- **Dev.to 生态休眠率实证研究**： https://dev.to/qusou/we-analyzed-592883-public-telegram-channels-208-havent-posted-in-6-months-3h2i
