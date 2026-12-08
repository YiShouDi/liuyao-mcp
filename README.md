<div align="center">
  <img src="icon.png" alt="LiuYao Neuro-Symbolic MCP Engine" width="128" height="128" />

  <h1>LiuYao Neuro-Symbolic MCP Engine<br/>京房纳甲六爻 · 神经符号确定性推演引擎</h1>

  <p>
    <strong>Zero-Hallucination Jing Fang Na-Jia I Ching (Wen Wang Gua / Six-Lines) Deterministic Charting & Reasoning MCP Server</strong><br/>
    融合宋明清七大六爻典籍体系的高精度天文节气排盘、20 维盘面状态提取与确定性吉凶应期推导（免 API Key 直连）
  </p>

  <p>
    <a href="https://rczamoyurmne.sealoshzh.site"><strong>🌐 Live Interactive Workbench (在线可视化推演工作台)</strong></a>
    ·
    <a href="#quick-start--快速接入"><strong>⚡ Quick Start (快速接入)</strong></a>
    ·
    <a href="#tools--开放工具说明"><strong>🛠 Tools (工具参数)</strong></a>
  </p>
</div>

---

## Why Neuro-Symbolic? / 为什么采用神经符号确定性架构？

General-purpose LLMs are probabilistic token predictors. When asked to cast or interpret classical **Jing Fang Na-Jia I Ching (京房纳甲六爻 / 文王卦)** directly, LLMs routinely hallucinate solar-term boundaries, misassign Six Relatives (六亲) and Use-Gods (用神), fabricate moving lines or empty branches (旬空), and contradict themselves across runs.

**`liuyao-engine`** formalizes the mathematical and spatio-temporal rules of classical Six-Lines divination into a **100% deterministic neuro-symbolic engine**:
- **7 Canonical Classics Synthesized (千年纳甲七典融合)** — Integrates the core lineage across Song, Ming, and Qing dynasties (*Huo Zhu Lin*《火珠林》, *Huang Jin Ce*《黄金策》, *Duan Yi Tian Ji*《断易天机》, *Bu Shi Quan Shu*《卜筮全书》, *Zeng Shan Bu Yi*《增删卜易》, *Bu Shi Zheng Zong*《卜筮正宗》, *Yi Mao*《易冒》), modeled for 17 modern & classical decision scenarios (career, business partnership, investment, relationships, etc.).
- **600+ Regression Benchmarks (严苛基准回归验证)** — Verified against all 64 hexagrams, **428 astronomical solar-term boundary cases (2000–2050)**, and **146+ historical & modern real-world evaluation cases**.
- **Beyond Charting: 20-Dimensional State Graph (`F01~F20`) & Verdict Skeleton** — Computes exact solar-term pillars, Na-Jia stems/branches, World/Response lines, Hidden/Flying Spirits (飞伏神), seasonal strength, true vs. temporary emptiness/month-break (真假空破), dark movement (暗动/日破), advancing/retreating spirits (化进化退), Three-Harmony formations (三合局), and traceable tendency + timing windows (应期).
- **Zero API Key Required (零门槛免密钥远程直连)** — Supports remote **Streamable HTTP** and **SSE** out of the box with zero local dependencies (free public rate limit: 30 requests/min per IP).

---

## Quick Start / 快速接入

No installation or API key is needed. Add either configuration to **Cursor**, **Claude Desktop**, **Cherry Studio**, **Windsurf**, **Cline**, **ModelScope**, or **Alibaba Cloud Bailian**:

### Option 1: Streamable HTTP (Recommended / 推荐)

```json
{
  "mcpServers": {
    "liuyao-engine": {
      "type": "streamable_http",
      "url": "https://rczamoyurmne.sealoshzh.site/mcp"
    }
  }
}
```

### Option 2: SSE (Legacy Clients / 兼容旧版客户端)

```json
{
  "mcpServers": {
    "liuyao-engine": {
      "type": "sse",
      "url": "https://rczamoyurmne.sealoshzh.site/mcp/sse"
    }
  }
}
```

---

## Tools / 开放工具说明

### 1. `paipan` — Deterministic Solar-Term & Na-Jia Charting (高精度天文节气与京房纳甲排盘)

Computes the main hexagram, changed hexagram, four pillars (with near-solar-term boundary detection), Xun-Kong (旬空), World/Response positions (世应), Six Relatives (六亲), Six Spirits (六神), and Hidden/Flying Spirits (伏神/飞神).

| Parameter | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `divination_time` | `string` | Yes | ISO 8601 timestamp (e.g. `"2026-12-08T14:30:00+08:00"`). |
| `yao_values` | `int[]` | One of two | 6 line values from bottom (Line 1) to top (Line 6): `6` = old yin (moving), `7` = young yang, `8` = young yin, `9` = old yang (moving). |
| `hexagram_name` | `string` | One of two | Canonical Chinese hexagram name (e.g. `"天风姤"`, `"乾为天"`), used with `moving_positions` (`1~6`). |
| `moving_positions` | `int[]` | Optional | 1-indexed moving line positions (`1` to `6`), e.g. `[1, 4]`. |
| `day_boundary` | `string` | Optional | Zi-hour day switch boundary: `"23:00"` (default) or `"00:00"`. |

### 2. `analyze` — 20-D Fact Graph (`F01~F20`) & Deterministic Verdict (盘面事实图谱与确定性推演骨架)

Performs full deterministic reasoning: **Charting → Use-God Positioning (incl. dual-appearance disambiguation & hidden-spirit root tracing) → Moving/Changed Interaction Graph (`F01~F20`) → Deterministic Verdict & Timing Candidates**.

| Parameter | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `category` | `string` | Yes | One of 17 scenario categories: `JOB` (求职晋升), `WEALTH` (财运失物), `LOVE_MARRIAGE` (婚恋感情), `COOPERATION` (商业合作), `INVESTMENT` (投资理财), `EXAM` (考试考编), `STUDY` (学业深造), `HEALTH` (健康问疾), `TRAVEL` (出行差旅), `MISSING_PERSON` (寻人归期), `LAWSUIT` (法务官讼), `REAL_ESTATE` (置业家宅), `PREGNANCY` (孕产), `CHILDREN` (子女), `BORROWING` (融资借贷), `LENDING_DEBT` (回款追债), `AGENCY_TRUST` (委托评估). |
| `divination_time` | `string` | Yes | ISO 8601 timestamp. |
| `yao_values` / `hexagram_name` | — | Yes | Same as `paipan`. |
| `asker` | `string` | Optional | `"自占"` (self, default) or `"代占"` (on behalf of another). |
| `target_relation` | `string` | Optional | `"自己"` (default), `"父母长辈"`, `"配偶恋人"`, `"子女晚辈"`, `"兄弟朋友"`, `"他人或对方"`, or `"事务"`. |
| `asker_gender` | `string` | Optional | `"男"` or `"女"` (recommended for `LOVE_MARRIAGE`). |
| `disease_duration` | `string` | Optional | `"近病"` (recent acute illness) or `"久病"` (chronic illness) when `category="HEALTH"`. |
| `question_text` | `string` | Optional | Specific single-intent question description (enforces classical one-matter-per-hexagram discipline and blocks gambling queries). |

---

## Recommended Agent System Prompt / 智能体提示词建议

> When handling I Ching / LiuYao (Six-Lines) divination or decision-timing requests, ALWAYS invoke `liuyao-engine`'s `analyze` (or `paipan`) tool first to obtain the deterministic chart, `F01~F20` fact graph, and Verdict skeleton. Base your natural-language explanation strictly on the returned evidence chain and timing windows; never fabricate hexagrams, moving lines, empty branches, or invert the computed tendency.

---

## Interactive Web Workbench / 在线交互工作台

For interactive coin-casting rituals, line-by-line reasoning highlights, and 7-classic verified citations, visit:
👉 **[https://rczamoyurmne.sealoshzh.site](https://rczamoyurmne.sealoshzh.site)**

## License

MIT License (Connector specification & documentation).
