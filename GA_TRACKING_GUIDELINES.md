# Google Analytics (GA4) Tracking Guidelines

This document outlines the Google Analytics implementation for the oh-my-claudecode website.

## 🆕 2026-12-17 Sync to OMC v5.10.0

**Version**: OMC v5.8.10 → **v5.10.0** (v5.9.0 and v5.10.0 were both released 2026-12-16). Updated the EN hero badge, the KO hero badge and the KO footer (stars 41,383; fallbacks 41k / 41,000+ kept). Agentty is still v0.4.16. Agent and skill directory counts are unchanged (19 / 86). **Hidden article count**: unchanged at 253. No new GA labels; the existing `hero_version_badge` / `ko_hero_version_badge` are reused.

**New tagline**: "Simplified surface & deprecations · lighter Worker-run hooks · RALPLAN gate for ralph: · Lean in statechart" (KO translated). This covers v5.9.0, a simplification release with 239 PRs (deprecations listed in docs/MIGRATION.md, hooks run in the trusted Worker, colloquial autopilot/ultrathink triggers dropped, team/herdr fixes), and v5.10.0, which runs Lean inside the statechart command and fixes hooks.

**Resources**: none added. No new articles were found; the search surfaced only release pages, newreleases.io, followagents.com (rejected before) and the outdated oh-my-claudecode.dev docs.

## 🆕 2026-12-16 Agentty v0.4.16

**Version**: no new OMC release since v5.8.10 (stars 41,370 — fallbacks 41k / 41,000+ kept). The Agentty badge moved v0.4.15 → **v0.4.16** (EN + KO). **Hidden article count**: unchanged at 253. No new GA labels.

**Rejected**: claudecowork.im/resources/oh-my-claudecode (thin install listing, about 570 words); gist senrecep "Claude Code ↔ OpenCode setup" (a generic setup playbook, not about OMC); Medium @tentenco "Everything Claude Code" (a different project); hublens.pages.dev, skillselion, pkgstats, claudepluginhub forks (directories and mirrors); shipwithai.io toolkit (rejected before). Every other hit (agentkit.best, vibecodinghub, deepakkarkala, mcpmarket, omc.vibetip, GPTers ×2, cmaven, ice-ice-bear, a2a-mcp, rywalker, chihhung, weihaoqu) is already on the site or was rejected earlier.

## 🆕 2026-12-14 1 New Resource

**Version**: no new OMC release since v5.8.10 (stars 41,349 — fallbacks 41k / 41,000+ kept); Agentty still v0.4.15. **Hidden article count**: 252 → **253**.

**New label** (same on EN and KO; hidden grid on EN, curated grid on KO):
- `betterdesign_omc_install_modes_cost` — better-design.com "Oh My Claude Code: Install, Modes, Cost and Uninstall (2026)". About 2.4k words, published 2026-08-11 and updated 2026-12-10, checked on v5.8.10. It covers install and npm paths, config/state locations, autopilot vs ralph vs team, token cost, update and clean uninstall, safety, and native Claude Code vs OMC.

**Rejected**: CSDN aicoding/damodev OMC tutorials (low-quality aggregator reposts); chenzhenyang.github.io (mirror of the docs); repodepot.quetzals.ai (directory listing); DEV "oh-my-zsh for Claude Code" (a different project). Every other hit (vibecodinghub, cmaven, ice-ice-bear, a2a-mcp, GPTers, brunch @ainote, rywalker, Yuki Furuta DEV, dedupedai DEV, chihhung handbook, weihaoqu wiki) is already on the site or was rejected earlier.

## 🆕 2026-12-09 1 Restored Resource

**Version**: no new OMC release since v5.8.10 (stars 41,266 — fallbacks 41k / 41,000+ kept); Agentty still v0.4.15. **Hidden article count**: 251 → **252**.

**Restored label** (same on EN and KO; hidden grid on EN, curated grid on KO):
- `medium_clairebluepark_migration` — Medium / ClairePark: "OpenCode에서 Oh My ClaudeCode로…" (Korean, Jan 2026, free to read). The label was first added in the v4.1.8 update, and the card was dropped in the editorial redesign (`50ef03b`). It now comes back under the same label so the GA history continues.

**Rejected**: aboutcorelab.com/oh-my-claudecode (page removed — the site was relaunched); Threads @githubprojects post (social post, not an article). Every other hit (GPTers, brunch @ainote, TILNOTE, soliloquiess, jeongil.dev, ROBOCO, vibecodinghub, ice-ice-bear, Yuki Furuta DEV, note AIタロウ / まさお, a2a-mcp) is already on the site.

## 🆕 2026-12-08 Agentty v0.4.15 + 1 New Resource

**Version**: no new OMC release since v5.8.10 (stars 41,253 — fallbacks 41k / 41,000+ kept). **Hidden article count**: 250 → **251**.
**Agentty section**: badge v0.4.13 → **v0.4.15** on both pages (Remote mode split tabs, remote branch menu, file drop/paste to the other computer, faster remote echo). Tile copy unchanged.

**New label** (same on EN and KO; hidden grid on EN, curated grid on KO):
- `seongokryu_oh_my_star_review` — Seongok Ryu's blog: "oh-my-* — When One AI Agent Isn't Enough, Build a Team", a 9-minute review of oh-my-claudecode / oh-my-codex / oh-my-gemini (Apr 2026). It finds the design sound and says OMC is overkill for single-file fixes but worth it for feature-level work.

**Rejected**: slashdot.org software listing (directory); besthub.dev (still unreachable). Every other hit (note まさお, aiforautomation, aitoolly, zhcinstitute, Yuki Furuta DEV, TopDigg, AgentKit) is already on the site.

## 🆕 2026-12-07 Agentty v0.4.13

**Version**: no new OMC release since v5.8.10 (stars 41,240 — fallbacks 41k / 41,000+ kept). **Hidden article count** unchanged at 250. No new labels.
**Agentty section**: badge v0.4.12 → **v0.4.13** on both pages (Remote mode over Tailscale, PR status on workspace cards, panes follow the agent's folder). Tile copy unchanged.

**Rejected**: besthub.dev "Master Oh My Claude Code" (site unreachable — DNS/timeouts, unverifiable). Every other search hit (GPTers, cmaven, ice-ice-bear, a2a-mcp, Zenn yamitake/53able, Qiita y-morimatsu, note AIタロウ, Dev Genius, chihhung) is already on the site; the rest are forks or install/registry listings.

## 🆕 2026-12-03 v5.8.10 Sync + 1 New Resource

**Version**: v5.8.9 → **v5.8.10** (EN hero badge; KO hero + footer). Tagline: "Opt-in session & 5-hour limit guards · team workers on alternative providers · reframe skill" (KO: "opt-in 세션 & 5시간 한도 가드 · 다른 제공자로 팀 워커 실행 · reframe 스킬").
**Counts**: `skills/` 84 → 85 (new `reframe`), still "80+" on the site; agents unchanged at 19. Stars 41,170 — fallbacks 41k / 41,000+ kept. Agentty still v0.4.12. **Hidden article count**: 249 → **250**.

**New label** (same on EN and KO; hidden grid on EN, curated grid on KO):
- `devgenius_ezekiel_njuguna_omc_workflow` — Medium / Dev Genius, Ezekiel Njuguna: "How to Build a Real Multi-Agent Engineering Workflow With oh-my-claudecode" (Apr 2026, members-only — marked on the card).

**Rejected**: Qiita "oh-my-claudecode入門" (already on site as `qiita_backendnotes_omc_intro`); weihaoqu learnAIDoc wiki (personal notes, March data); clauder-navi.com (HTTP 403, unverifiable); juejin, x-cmd, tessl, skills.sh, claudepluginhub (low-quality or listings).

## 🆕 2026-12-01 3 New Resources

**Version**: no new OMC release since v5.8.9 (stars 41,141 — fallbacks 41k / 41,000+ kept); Agentty still v0.4.12. **Hidden article count**: 246 → **249**.

**New labels** (same label on EN and KO; hidden grid on EN, curated grid on KO):
- `topdigg_omc_comprehensive_guide` — TopDigg: "oh-my-claudecode: A Comprehensive Guide…" — 19 agents, 3-tier model routing, skills, 5-stage Team Pipeline (Aug 2026).
- `agentkit_goon_nguyen_omc_workflows` — AgentKit Blog / Goon Nguyen: "Oh My Claude Code: Mastering multi-agent development workflows", 18-min guide (Sep 2026).
- `chihhung_omc_handbook_zh_tw` — Eric Cheng (TW): "oh-my-claudecode 教學手冊(完整版)", 7,500-word Traditional Chinese handbook on v4.15.1 (Jul 2026).

**Rejected**: shipwithai.io/toolkit (tool directory with ratings); CSDN write-ups (undated / low quality, as before); x-cmd.com, tessl.io, skills.sh (install/registry listings).

## 🆕 2026-11-27 Agentty v0.4.12 + 1 New Resource

**Version**: no new OMC release since v5.8.9 (stars 41,084 — fallbacks 41k / 41,000+ kept). **Hidden article count**: 245 → **246**.
**Agentty section**: badge v0.4.9 → **v0.4.12** on both pages (v0.4.10 rebindable shortcuts with a VS Code preset, v0.4.11 macOS update fix, v0.4.12 mini sidebar + plugin right-click menu). Tile copy unchanged.

**New label** (same label on EN and KO):
- `cmux_docs_omc_integration` — cmux Docs: "cmux omc" integration page — runs OMC teams through a tmux shim so worker panes and the HUD become native cmux splits (Nov 2026). EN links `/docs/…`, KO links `/ko/docs/…`. Hidden grid (EN) / curated grid (KO).

**Rejected**: vibecodinghub.org/blog review (same publisher and content as the existing `vibecodinghub_omc_review` card); followagents.com, seeaifirst.com (directory listings).

## 🆕 2026-11-26 v5.8.9 Sync + 4 New Resources

**Version**: v5.7.30 → **v5.8.9** (EN hero badge, KO hero + footer). Tagline: "Jev effort routing · pstack skill suites · Bedrock/Vertex model routing" (v5.8.0 effort routing + pstack suites; v5.8.8–5.8.9 Bedrock/Vertex named-model routing).
**Skill count**: `skills/` 47 → 84 (pstack suites and others) → site copy 45+ → **80+** (EN: JSON-LD ×2, FAQ ×2, stats, install demo; KO: stats, footer). Agents unchanged at 19.
**Star fallback**: `data-count` 40531 → 41069; static fallbacks 40k / 40,000+ → 41k / 41,000+ on both pages (live GH API still overrides). **Hidden article count**: 241 → **245**.
**Agentty section**: badge v0.2.10 → v0.4.9; "In-app browser" tile mentions the v0.3 code editor, "Plugins & session sync" tile mentions v0.4 multi-account (no label changes).
**Breaking upstream change noted**: v5.8.0 removed the `oh-my-claude-sisyphus/team` MCP bridge (use the `team` skill / `omc team`). The site never referenced it.

### New Resource Labels (4 added — all mirrored on `ko/index.html`)
- `brunch_ainote_plugin_install_audit_ko` — Brunch / AINOTE (KO): superpowers·OMC install security audit (2026-11-15). Placed right after the velog card in the KO grid.
- `devto_dedupedai_autopilot_feature` — DEV / dedupedai: Build a feature with one /autopilot command (2026-11-06)
- `zenn_53able_omc_v55` — Zenn / 53able (JA): OMC deep-dive rewritten for v5.5.0 (updated 2026-09-30)
- `note_kishida_ai_omc_19_agents` — note / AI駆動開発レポート (JA): long-form OMC essay (2026-05-15)

### Bilingual note
Every label above appears on both pages with the identical value.

### Rejected during this pass
- joseparreogarcia.substack.com agent-teams guide — generic, site already has ~15 agent-teams guides.
- followagents.com, seeaifirst.com, claudepluginhub, claudemarketplaces, imaifox — directory/listing pages.
- medium techtrends "Cut your Claude Code bill by up to 95%" — April 2026, not OMC-focused.
- zhihu article — HTTP 403, unverifiable; CSDN/juejin pieces — undated / low quality.

---

## 🆕 2026-11-03 Sync to v5.7.30

Copy-only sync, no new GA labels.

- Version badge v5.6.0 -> v5.7.30 (EN hero, KO hero + footer). The tagline now reads quality gates (v5.7.22), HUD effort level (v5.7.0), and mission board across sessions (v5.7.20).
- Star fallback 39,496 -> 40,531 (39k/39,000+ -> 40k/40,000+). The live GitHub API still overrides it.
- EN install demo: "32 agents registered" -> "19 agents registered". Upstream has 19 agents and 48 skills, so the site copy stays at 45+.
- No resources were added. Candidates were rejected: horadecodar.com.br (PT, still describes retired `ulw`), ohmyharness.com (directory listing), vibecodinghub.org/tools (near-duplicate of the existing review).

## 🆕 2026-10-01 v5.6.0 Sync + 3 New Resources

**Version**: v5.5.0 → **v5.6.0** (EN hero badge, KO hero + footer). Tagline: "omc ralph verify & afk · software factory closed loop · token budget guard".
**Skill count**: `skills/` 43 → 47 (`map`, `refit`, `pr`, `tdd`) → site copy 40+ → **45+** (EN: JSON-LD ×2, FAQ ×2, stats, install demo; KO: stats, footer). Agents unchanged at 19.
**Star fallback**: `data-count` 39439 → 39496. **Hidden article count**: 238 → **241**. KO grid 86 → 89.
**Agentty section**: badge v0.2.8 → v0.2.10 (no label changes).

### New Resource Labels (3 added — all mirrored on `ko/index.html`)
- `velog_jade95_omx_omc_summary_ko` — velog / jade_95 (KO): OMX와 OMC 요약 정리 (Jun 2026). Third card in the KO grid.
- `duet_skills_complete_guide` — Duet Team: Claude Code Skills complete guide (updated May 2026)
- `stationx_claude_code_september2026` — StationX / Nathan House: Claude Code Updates, September 2026 (2026-09-11)

### Bilingual note
Every label above appears on both pages with the identical value.

### Rejected during this pass
- lilys.ai video-summary note — derivative of the Boaz YouTube video already on site (`watch?v=gCwsX8UwiwI`).
- addyosmani.com/blog/claude-code-agent-teams, byteiota — already on site.
- morphllm.com skills-vs-MCP guide — HTTP 429, could not verify.
- am-will/swarms (233★) — no license, last push Apr 2026.
- arXiv SwarmBench and outage news — off-topic for the resources grid.

---

## 🆕 2026-09-30 Resource Refresh + Agentty v0.2.8

**Version**: v5.5.0 (unchanged; 19 agents / 43 skills). **Star fallback**: 39396 → 39439.
**Hidden article count**: 231 → **238**. KO curated grid 79 → 86 cards.
**Agentty section**: badge v0.2.7 → v0.2.8; worktree tile notes the Files-panel worktree list and "Resolve with AI" (no label changes).

### New Resource Labels (7 added — all mirrored on `ko/index.html`)
- `github_jongfeel_bookreview_omc_chapter_ko` — reader notes for **Chapter 4 "오 마이 클로드 코드(OMC)"** of the Korean book 『클로드 코드 제대로 시작하기』 (주홍철 · 황진성, 길벗, 2026-08-05). Links the public notes issue, not the store page. **First card** in the KO grid.
- `paasup_omc_single_to_team_ko` — PAASUP IDEAS (KO): Oh-My-ClaudeCode, 단일 AI에서 AI 팀으로 (May 2026). Second card in the KO grid.
- `fastio_multi_agent_workflows` — Fast.io / Derek Labian: orchestrating multi-agent workflows (subagents, teams, worktrees), Sep 2026
- `hidekazu_features_settings_reference` — Hidekazu Konishi: features & settings reference 2026 (May 2026). Fourth Hidekazu label; different URL from skills/hooks/subagents/plugins guides.
- `genaiunplugged_skills_hooks_agents` — GenAI Unplugged / Dheeraj Sharma: skills vs hooks vs agents vs CLAUDE.md (Mar 2026)
- `alexop_claude_code_explained` — alexop.dev / Alexander Opalic: Claude Code explained, MCP/skills/subagents/hooks/plugins (Nov 2025). Third alexop label.
- `qiita_koukyosyumei_programmable_orchestration` — Qiita / Hideaki Takahashi (JP): programmable orchestration with h5i-orchestra (Jul 2026)

### Bilingual note
Every label above appears on both pages with the identical value. `_ko` suffixes denote content language.

### Rejected during this pass
- hinakira.com — aggregator copy of the Zenn yamitake article already on site.
- infohiroki.com multi-agent journey (JP, Feb 2026) — unbylined, predates agent teams.
- eesel.ai complete guide — already on site (`eesel_multiagent_guide`).
- code.claude.com "What's new", releasebot — changelog/index pages.

---

## 🆕 2026-09-29 Agentty Section Rebuilt from the Open-Source Repo

**Version**: v5.5.0 (unchanged; 19 agents / 43 skills). **Star fallback**: 39378 → 39396. No resource changes (hidden count stays 231).

The Agentty section (`#agentty`, EN + KO) was rewritten from https://github.com/empty-user77/Agentty (Apache-2.0, Rust/GPUI, v0.2.7 on 2026-09-28): six feature tiles (every agent one window · know who needs you · Session Flow · parallel worktrees + AgentGit · in-app browser/databases/Docker · plugins & session sync), the list of 18 detected CLI agents, a Homebrew install block, and the README's privacy note. KO copy follows the official README.ko wording.

### Labels — `agentty_click` (existing event)
| Label | Element | Change |
|-------|---------|--------|
| `agentty_logo` | logo → agentty.run | unchanged |
| `agentty_cta_download` | primary button → agentty.run | unchanged |
| `agentty_github_releases` | secondary button → github.com/empty-user77/Agentty | text now "Star on GitHub" / "GitHub 에 ★ 달기"; label kept |
| `agentty_docs` | **new** tertiary link → agentty.run/docs | added 2026-09-29 |

### New label — `copy_code` event
- `agentty_copy_brew` — the Copy button on the Homebrew block. EN: fired once by `copyToClipboard()` (the button deliberately has **no** `data-ga-category`, so the global click handler does not double-fire the way the install-step buttons do). KO: fired once by the global `[data-ga-category="copy_code"]` handler (the KO `.copy-btn` handler itself does not track). Same label, one event per click on both pages.

### Bilingual note
All five labels identical on both pages. `section_view` for `agentty` unchanged.

### Rejected during this pass
- GitHubDaily/Chimin Medium "This Terminal Built for Claude Code Is Now Open Source" — it is about cmux, not Agentty.

---

## 🆕 2026-09-28 Agentty Open-Source Refresh + 6 New Resources

**Version**: v5.5.0 (unchanged — no upstream release since 2026-09-22; 19 agents / 43 skills unchanged)
**Hidden article count**: 225 → **231**
**Star fallback**: `data-count` 39295 → 39378 (live GitHub API still overrides)

### Agentty section (no label changes)
- Version badge v0.1.14 → **v0.2.4**; platform line now "… free · open source (Apache-2.0)"; description notes per-terminal in-app browsers (v0.2); footnote carries the Homebrew cask.
- Agentty went open source on 2026-09-25 (v0.2.0) at https://github.com/empty-user77/Agentty. The secondary button (`agentty_click` / `agentty_github_releases`) now points to that source repo (its Releases tab hosts v0.2.x) instead of the old `agentty-releases` mirror; button text "Source & releases on GitHub" / "GitHub 소스 & 릴리스". **Label kept** so the GitHub-button click series stays continuous — note the target change when reading data before/after 2026-09-28.

### New Resource Labels (6 added — all mirrored on `ko/index.html`)
- `anthropic_build_plugins_portal` — Anthropic (official): Build plugins for Claude, directory submission portal (2026-09-25). Distinct from `anthropic_plugins_blog` (claude.com/blog/claude-code-plugins).
- `note_aitaro_omc_32_team` — note.com / AIタロウ (JP): summoning a 32-agent team into Claude Code (Apr 2026). Distinct from `note_masao_omc_guide`.
- `lowcode_subagents_guide` — LOW/CODE / Jesus Vargas: subagents orchestration guide (updated 2026-09-24)
- `cloudzero_agents_cost` — CloudZero / Lyne Carolyne: what parallel sessions actually cost (May 2026)
- `medium_shashank_skills_subagents_hooks_plugins` — Shashank Mishra: skills, subagents, hooks, plugins practical overview (Apr 2026)
- `smartscope_advanced_best_practices` — SmartScope: 11 advanced techniques for hooks/subagents/context (Jul 2026)

### Bilingual note
Every label above appears on both `index.html` and `ko/index.html` with the identical value. No `_ko` variants.

### Rejected during this pass
- arXiv papers (TheBotCompany, ClawArena-Team) — academic, not Claude Code plugin content.
- lowcode.agency "What is Claude Code", sidbharath complete guide, claudecodehq blog index — generic intros / index pages.
- Threads post by the OMC author — social post.

---

## 🆕 2026-09-22 v5.5.0 Sync + Agentty Body Section + KO Event Tracking

**Version**: v5.4.0 → **v5.5.0** (EN hero badge, KO hero + footer). Tagline: "jev judgment points · architecture-survey, diagram & intent skills · sharper deep-interview".
**Skill count**: `skills/` 39 → 43 (architecture-survey, diagram, intent, minimal-prose-discipline) → site copy 35+ → **40+** (EN: JSON-LD ×2, FAQ ×2, stats, install demo; KO: stats, footer).
**Star fallback**: `data-count` 39234 → 39295 (live GitHub API still overrides).
**Hidden article count**: 224 → **225**. Visible featured cards: 10 → **9** (Agentty card removed — moved into the body).

### 🆕 New event: `agentty_click` (site-owner request — dedicated section, dedicated event)
Agentty (https://www.agentty.run/) now has its own body section (`<section id="agentty">`) between **Install** and **Resources** (EN) / **Install** and **Korean Community** (KO), with the official logo (`/assets/agentty-logo.png`, 192px PNG downsized from agentty.run/logo.png). The resource card added on 2026-09-18 (`resource_click` / `agentty_ai_native_terminal`) was **removed from both pages** — that label is retired after 4 days of data.

| Clickable | `data-ga-category` (= GA4 event name) | `data-ga-label` | Target |
|-----------|---------------------------------------|-----------------|--------|
| Logo image | `agentty_click` | `agentty_logo` | https://www.agentty.run/ |
| Primary button "Download Agentty" / "Agentty 다운로드" | `agentty_click` | `agentty_cta_download` | https://www.agentty.run/ |
| Secondary button "Releases on GitHub" / "GitHub 릴리스" | `agentty_click` | `agentty_github_releases` | https://github.com/empty-user77/agentty-releases |

- Impressions: `section_view` with `event_label = "agentty"` (registered in `sectionNames` as "Agentty Companion Terminal" on both pages) → CTR = `agentty_click` ÷ `section_view[agentty]`.
- **Where to look in GA4**: Reports → Engagement → Events → `agentty_click`; add secondary dimension `event_label` to split logo / download / releases. `page_location` splits EN vs KO (identical labels on both pages by design).
- Same labels on both pages; no `_ko` variants.

### ⚠️ KO page: event tracking was missing until now
`ko/index.html` had the gtag config tag but **no** `[data-ga-category]` click handler and **no** `section_view` observer — every `data-ga-*` attribute on the Korean page (nav, CTAs, mode tabs, 70+ resource cards) was inert. This pass adds both (namespaced `omcTrack` / `omcSectionNames` / `omcSectionObserver` inside the main `<script>`), with the same event/param shape as EN (`event_category`, `event_label`, `link_url`, `link_text`). **Expect KO event volume to appear from 2026-09-22 onward; earlier KO clicks were never recorded.** KO `section_view` ids: why, features, modes, agents, testimonials, install, agentty, community, faq.

### New Resource Label (1 added — mirrored on `ko/index.html`)
- `jadecon_omc_harness_review_ko` — jadecon (Substack, KO): "어떻게 클로드코드를 써야 똑똑할까? — OMC Harness Review (autopilot & team)", Apr 2026.

### Rejected during this pass
- Threads post by @bellman.pub (the OMC author) — social post, not an article.
- releasebot / claudskills changelog mirrors — directory pages.

---

## 🆕 2026-09-18 Agentty Featured + Terminal Context

**Version**: v5.4.0 (unchanged — no upstream release since 2026-09-11)
**Visible featured cards**: 10 (unchanged) — Agentty added at position 1, Zen van Riel moved to the hidden grid
**Hidden article count**: 222 → **224** (+1 moved from featured, +1 new)
**Star fallback**: `data-count` 39188 → 39234 (live GitHub API still overrides via `data-gh-stars`)

### New Labels (2 added — both mirrored on `ko/index.html`)
- `agentty_ai_native_terminal` — **Related Project, requested by the site owner.** https://www.agentty.run/ — "The real terminal for the AI Native era": 17MB Rust-native macOS terminal for running Claude Code, Codex, Gemini CLI etc. side by side, live agent status, session search, context sharing. By Yong Lee (GitHub `empty-user77`, releases repo public since 2026-09-16, v0.1.8 on 2026-09-18). Free; source "to be open-sourced". **First visible card** in the EN featured grid and **first card** in the KO curated grid.
  - ⚠️ Not to be confused with agentty.org / `1ay1/agentty` (a C++ coding agent) or `coder/agent-tty` (a PTY driver). Only agentty.run is linked.
- `qjc_agent_terminal_apps_ko` — Quantum Jump Club / 정상록 (KO): 에이전트 터미널 앱 비교 2026 (iTerm2·Ghostty·cmux·orca), Jul 2026. Context piece for the "agent-native terminal" category. Hidden grid (EN) / curated grid (KO).

### Moved label (no rename)
- `zenvanriel_swarms` — moved from the visible featured grid (position 10) to the top of `#more-articles` so the visible count stays at 10. Label value unchanged; GA history continues. Markup converted to the single-line hidden-card format.

### Bilingual note
Both labels appear on `index.html` and `ko/index.html` with the identical value. `_ko` on `qjc_agent_terminal_apps_ko` denotes content language.

### Rejected during this pass
- agentsroom.dev "Best terminal for agentic coding 2026" — undated author, ranks its own product.
- claudcod.com agent-teams guide (Mar 2026) — generic; the site already carries ~15 agent-teams guides.
- aicodingdaily substack (Jan 2026) — no OMC mention, newsletter roundup.
- claudepluginhub.com — directory listing of a fork.

---

## 🆕 2026-09-16 Resource Refresh

**Version**: v5.4.0 (unchanged — no upstream release since 2026-09-11)
**Hidden article count**: 216 → **222**
**Star fallback**: `data-count` 39138 → 39188 (static 39k / 39,000+ copy unchanged; live GitHub API still overrides via `data-gh-stars`)
**Agent/skill counts**: unchanged (19 agents, 39 skills → "35+")

Theme of this batch: **international OMC coverage** (1 KO + 3 JP OMC-specific pieces) plus two extensibility guides.

### New Resource Labels (6 added — all mirrored on `ko/index.html`)
- `gpters_omc_setup_team_mode_ko` — GPTers / 지피터스 강지인 (KO): OMC install + Team mode, install-failure fixes, CLI vs slash commands (Aug 2026). Sibling of the two existing `gpters.org/dev/post/...` cards — different URL.
- `qiita_backendnotes_omc_intro` — Qiita / backend-notes (JP): oh-my-claudecode入門, agent lanes + model routing (Apr 2026). Sibling of `qiita_backendnotes_omc_vs_omx` — different URL.
- `zenn_dk_superpowers_vs_omc` — Zenn / dk_ (JP): superpowers vs oh-my-claudecode, choosing by philosophy (Mar 2026)
- `note_masao_omc_guide` — note.com / まさお (JP): OMC how-to and explainer (Mar 2026)
- `vmobify_uiux_plugins_skills` — Vmobify / Amol Pomane: 18 UI/UX plugins & skills evaluated (Sep 2026)
- `ofox_hooks_subagents_skills_guide` — Ofox: hooks, subagents & skills complete guide (Apr 2026, updated Jun 2026)

### Bilingual note
Every label above appears on both `index.html` and `ko/index.html` with the identical value. The `_ko` suffix on `gpters_omc_setup_team_mode_ko` denotes content language (as with `youtube_kist_omc_talk_ko`), not a KO-page variant.

### Rejected during this pass
- amux.io "Best Multi-Agent Coding Orchestrators 2026" — undated vendor comparison that ranks its own product; no OMC mention.
- claudefa.st "6 Frameworks vs ClaudeFast Code Kit" — undated, unattributed vendor pitch; no OMC mention.
- Medium / Claudio Novaglio agent-teams piece — already on site as `novaglio_agent_teams`.
- bswen oh-my-pi vs Claude Code — about a different tool (oh-my-pi).

---

## 🆕 2026-09-14 v5.4.0 Sync + 8 New Resources

**Version**: v5.3.0 → **v5.4.0** (EN hero badge, KO hero + footer badge). Tagline now "Shipyard harbor intake gate · agent-doc-discipline · pre-flight danger scan".
**Hidden article count**: 208 → **216**
**Star fallback**: `data-count` 39049 → 39138 (static 39k / 39,000+ copy unchanged; live GitHub API still overrides via `data-gh-stars`)
**Agent/skill counts**: unchanged — 19 agents; `skills/` grew 37 → 39 (`harbor`, `agent-doc-discipline`), still within "35+".

### New Resource Labels (8 added — all mirrored on `ko/index.html`)
- `zenn_yamitake_omc` — Zenn / JJ yamitake (JP): OMC turns Claude Code into a multi-agent dev environment (Apr 2026)
- `youtube_kist_omc_talk_ko` — YouTube / KIST channel (KO): "Claude Code Plugin : Oh My Claude Code / 260611", 2h22m recorded live session (Jun 2026)
- `youtube_devskingdom_omc_visualize` — YouTube / DevsKingdom: visualize multi-agent orchestration with one prompt, 11 min (Apr 2026)
- `hidekazu_plugins_guide` — Hidekazu Konishi: plugins complete guide, bundling skills/hooks/agents/MCP (Jun 2026). Sibling of `hidekazu_skills_guide` / `hidekazu_hooks_guide` / `hidekazukonishi_subagents_guide` — different URLs.
- `totalum_skills_guide` — Totalum / Francesc: skills vs hooks vs subagents vs MCP (Aug 2026). Sibling of `totalum_subagents_playbook` — different URL.
- `claudelessons_skills_plugins` — Claude Lessons: skills and plugins explained (Jul 2026)
- `serenitiesai_agent_teams_setup` — Serenities AI / Nishant Lamichhane: agent teams complete setup guide (Feb 2026)
- `meanceo_claude_code_news_september2026` — Mean CEO: Claude Code News September 2026, Startup Edition (published 2026-09-06). Follows the `meanceo_claude_code_news_{month}2026` pattern (note the August one is `meanceo_news_august_2026`).

### Bilingual note
Every label above appears on both `index.html` and `ko/index.html` with the identical value. No `_ko` variants; the `_ko` suffix on `youtube_kist_omc_talk_ko` denotes content language, as with `roboco_korean` / `iceicebear_omc_deepdive_korean`.

### Rejected during this pass
- midego1/claude-orchestrate — 8★, too early to feature.
- beginnersinai.org hooks & plugins guide — no author, generic.
- wikidocs.net Claude Code 완벽 가이드 (KO) — does not mention OMC; generic Claude Code intro.
- gradually.ai / newreleases.io / releasebot changelog mirrors — directory pages.

---

## 🆕 2026-09-08 v5.3.0 Sync + 8 New Resources

**Version**: v4.15.10 → **v5.3.0** (hero badge on both pages, KO footer badge)
**Hidden article count**: 201 → **208** (`show_more_articles_button` static label updated; `syncArticleCount()` still self-corrects)
**Star fallback**: `data-count` 38512 → 39049; static copy 38k/38,000+/36k → 39k/39,000+ (live GitHub API still overrides via `data-gh-stars`)
**Agent/skill counts**: 32 → **19** specialists, 40+ → **35+** skills, on both pages (hero, stats, features, agents grid, FAQ, JSON-LD, meta/og/twitter, footer).
Upstream README has said "19 specialized agents (with tier variants)" since v4.x and `agents/` holds 19 files; `skills/` holds 37 after the v5.0.0 retirement of 14 skills. The EN agents grid now lists the real 19 (dropped stale names such as ux-researcher, api-reviewer, product-manager, dependency-expert).

### Mode Tab Label Change (⚠️ breaks historical data — second time, see 2026-04 note below)
- `mode_tab_ultrawork` → **`mode_tab_execute`** (EN) and `ko_mode_tab_ultrawork` → **`ko_mode_tab_execute`** (KO)
  - Reason: v5.0.0 removed `ultrawork`/`ultrapilot`/`swarm`/`pipeline` outright (no aliases). `/execute` is the documented replacement; `/team` covers coordinated parallel workers.
  - `data-mode`/`data-panel` values also changed from `ultrawork` to `execute`; the tab-switching JS is generic and needed no change.
  - Related copy updated: FAQ ("Autopilot vs Execute vs Team vs Ralph"), JSON-LD FAQPage entry, meta keywords, hero terminal typewriter phrase (`ulw …` → `/execute "…"`), KO FAQ keyword list (`ulw` → `/execute`).

### New Official Docs Bar Label (EN docs bar + KO curated grid, same label)
- `official_migration_guide` — docs/MIGRATION.md, v4 → v5 workflow retirement replacement table

### New Resource Labels (7 added — all mirrored on `ko/index.html`)
- `github_oh_my_codex` — Yeachan-Heo/oh-my-codex (OMX), same orchestration for OpenAI Codex CLI (33k★)
- `github_gajae_code` — Yeachan-Heo/gajae-code, lighter SDK-based sibling project (2.7k★, beta)
- `qiita_ymorimatsu_omc` — Qiita / Yuki Morimatsu (JP): deep-interview → ralplan → autopilot MVP build (Apr 2026)
- `qiita_backendnotes_omc_vs_omx` — Qiita / backend-notes (JP): why OMC and OMX diverged in design (Apr 2026)
- `chenguangliang_orchestration_plugins_compared` — Gerald Chen: Ruflo / Maestro / Claude Octopus / Codex Peer Review compared (May 2026)
- `saascity_skills_plugins_guide` — SaaSCity / ghosty: skills vs plugins, safe installs, authoring (Jun 2026)
- `origami_claude_code_august2026` — Origami: What's New in Claude Code, August 2026 (`/design`, Concise style, auto-mode permissions)

### Bilingual note
Every label above appears on both `index.html` and `ko/index.html` with the identical value. No `_ko` variants.
(`ko_mode_tab_*` remain the one pre-existing KO-prefixed family; they were already split before this pass.)

### Rejected during this pass
- CSDN / Zhihu / Bilibili OMC write-ups — blocked automated fetch (HTTP 403/412/521), so title/author/date could not be verified.
- dev.to "best way to do agentic development in 2026" — covers oh-my-**opencode**, not OMC.
- claudeskills.info OMC listing — directory page pinned to stale v4.15.4 metadata.
- skillsllm.com compare page, SourceForge mirror — low-signal directory pages.

---

## 🆕 2026-08-05 16 New Resources + Star Count Refresh

**Version check**: repo latest release is still **v4.15.7** (2026-07-23, published before this refresh) — site hero badge, footer, and JSON-LD `softwareVersion` already in sync on both pages. No agent/skill/keyword/mode changes needed.

**Star count refresh**: upstream is at **38,343** stars (was displayed as 36,000+ / 35984). Updated on both pages: `36,000+` → `38,000+`, JSON-LD `ratingCount` `35984` → `38343`, `data-count` and the `36k` stat → `38k`. These are the static fallbacks behind the `data-gh-stars` live-fetch attributes.

**⚠️ Hidden article counter corrected**: the static `#more-articles-count` span had drifted out of sync with the real card count — it read `(152)` while the `#more-articles` grid actually held **163** anchors. The counter is hardcoded (`toggleArticles()` does not recompute it), so it silently drifts whenever cards are added without updating it. Set to the true post-refresh count: **175**. Re-verify with:
> `awk 'NR>START && NR<END' index.html | grep -c '<a href='` over the `#more-articles` block.

### New Labels on Main `index.html` (12 added, hidden `#more-articles` grid; count 163 → 175)
- `skillsllm_omc_listing` — SkillsLLM directory profile for oh-my-claudecode (OMC-specific)
- `ko_res_tobycodex` — codex.epril.com "oh-my-claudecode 개발 가이드" (KR, OMC-specific) — **shared label with KO page**
- `developersdigest_agent_teams_playbook` — Developers Digest "Agent Teams, Subagents, and MCP: The 2026 Playbook"
- `alexop_tasks_to_swarms` — alexop.dev "From Tasks to Swarms: Agent Teams in Claude Code"
- `tembo_subagents_guide` — tembo.io "Claude Code Subagents: A 2026 Practical Guide"
- `nimbalyst_subagents_guide` — nimbalyst.com "Claude Code Subagents: A Practical 2026 Guide"
- `designrevision_skills_best_practices` — designrevision.com "Claude Code Skills Best Practices" (Jul 2026)
- `designrevision_awesome_skills` — designrevision.com "Awesome Claude Code Skills: The Curated List" (Jul 2026)
- `taskade_best_skills` — taskade.com "Best Claude Code Skills in 2026 (Tested + How to Build)" (Jul 2026)
- `claudedirectory_worktrees_guide` — Claude Directory "Worktrees Guide: Parallel Agents Without Conflicts"
- `nxcode_beginners_guide` — nxcode.io "Claude Code Tutorial 2026: Complete Beginner's Guide"
- `claudeworld_zero_to_hero` — claude-world.com "Claude Code Complete Guide 2026: From Zero to Hero"

### New Labels on `/ko/index.html` (4 added, Korean curated grid; count 19 → 23)
- `daleseo_subagents` — daleseo.com "클로드 코드 서브 에이전트: AI에게 일을 시키는 AI"
- `hyperithm_claude_guides` — tech.hyperithm.com "Claude Code 심화 활용법" (Hyperithm engineering blog)
- `medium_ihwoo_skill_subagent_teams` — Medium/ihwoo "Claude Code 도입기 — Skill, SubAgent, Teams로 AI 개발 자동화하기"
- `tilnote_subagents_guide` — tilnote.io "Claude Code 서브에이전트 완전 정리"

### Bilingual note
`ko_res_tobycodex` is the only label shared across both pages in this batch. The card already
existed on `ko/index.html` under that label; the EN page reuses the **identical existing label**
rather than minting `epril_omc_dev_guide_korean`, so GA4 keeps one continuous event for the URL
and no history is orphaned. The other 11 EN additions are English-language and stay EN-only; the
4 KO additions are Korean-language and stay KO-only — per the standing rule that the KO page
curates Korean-language resources and defers the full catalog to EN.

### Near-duplicate labels — do not confuse
These pairs point at **different URLs** on the same domain and are intentionally separate events:
- `tembo_multiagent_guide` (`/blog/claude-code-multi-agent-orchestration`) vs `tembo_subagents_guide` (`/blog/claude-code-subagents`)
- `nimbalyst_plugins_guide` (`/blog/claude-code-plugins-guide/`) vs `nimbalyst_subagents_guide` (`/blog/claude-code-subagents-guide/`)
- `designrevision_code_review` vs `designrevision_skills_best_practices` vs `designrevision_awesome_skills`
- `claudedirectory_best_plugins` vs `claudedirectory_workflow_builder` vs `claudedirectory_worktrees_guide`
- `claudeworld_what_is_workflow` (`/what-is-a-workflow-multi-agent-orchestration/`) vs `claudeworld_zero_to_hero` (`/claude-code-complete-guide-2026/`)
- `developersdigest_dynamic_workflows` vs `developersdigest_agent_teams_playbook`
- `alexop_deterministic_workflows` (`/claude-code-workflows-deterministic-orchestration/`) vs `alexop_tasks_to_swarms` (`/from-tasks-to-swarms-agent-teams-in-claude-code/`)
- `tilnote_omc_korean` (page `6983c9b4…`) vs `tilnote_subagents_guide` (page `695a1c6d…`)

### Rejected as duplicates during this pass
- yukifuruta.hashnode.dev swarm-orchestration post — cross-post of the already-tracked `devto_yukifuruta_gamechanger`
- Existing KR coverage re-surfaced by search and skipped: soliloquiess, kwag93, gpters, roboco, hwani, gyuha
- Existing EN coverage re-surfaced and skipped: totalum, firecrawl (both), florianbruniaux, shipyard, halallens, addyosmani, byteiota, seankim, medevel, cmaven, a2a-mcp, openclawapi, vibetip

---

## 🆕 2026-07-28 3 New Resources

**Version check**: repo latest release is still **v4.15.7** (2026-07-23) — site already in sync, no version/stats/agents/keywords changes needed.

### New Labels on Main `index.html` (3 added, hidden `#more-articles` grid; count 149 → 152)
- `similarlabs_claude_code_guide` — similarlabs.com "How to Use Claude Code in 2026: The Ultimate Tutorial & Guide" (Mar 2026)
- `devto_ayyazzafar_beginners_2026` — DEV.to Ayyaz Zafar "Claude Code Tutorial for Beginners 2026: From Installation to Your First Project" (Jan 2026)
- `systemprompt_best_plugins_2026` — systemprompt.io "Best Claude Code Plugins 2026" curated guide (Mar 2026)

> All three are English-language articles — EN page only, per the standing rule that the KO page curates Korean-language resources and defers the full catalog to EN.

## 🆕 2026-07-23 v4.15.7 Sync + 5 New Resources

**Version bump**: v4.15.4 → **v4.15.7** (hero badge, footer, JSON-LD `softwareVersion` on EN; hero badge + footer on KO). v4.15.7 is a bug-fix release (tmux-safe session names, worktree fail-closed, jira-cli `--raw`, Windows timeout split) — no feature/agent/keyword section changes needed.

### New Labels on Main `index.html` (5 added, hidden `#more-articles` grid; count 144 → 149)
- `tembo_multiagent_guide` — tembo.io "Claude Code Multi-Agent Orchestration: 2026 Guide" (Jul 2026)
- `meanceo_claude_code_news_july2026` — Mean.ceo Claude Code News July 2026 (Startup Edition)
- `designrevision_code_review` — designrevision.com "Claude Code for Code Review: Best Plugins & Skills" (Jul 2026)
- `halallens_agentic_coding` — halallens.no "Agentic Coding in 2026" complete guide (Jun 2026)
- `gpters_agent_selection_guide` — gpters.org AI 코딩 에이전트 선택 가이드, hands-on comparison (KR, shared label with KO page)

### New Labels on `/ko/index.html` (1 added)
- `gpters_agent_selection_guide` — same card mirrored into the Korean curated list (shared label, no `_ko` variant)

> The four English-language articles are EN page only — the KO page curates Korean-language resources and defers the full catalog to EN.

## 🆕 2026-06-22 Related Project: Oh My Clawd

Repo unchanged (v4.14.7 / 36.7k stars, live-fetched). Added one related-project card (companion UI built on OMC) to the EN page only — language-neutral, but KO has no related-projects section and defers the full catalog to EN, so no KO mirror.

### New Labels on Main `index.html` (1 added)
- `ohmyclawd_companion_ui` — oh-my-clawd.cc, MIT-licensed companion UI built on top of oh-my-claudecode (Jun 2026)

## 🆕 2026-06-18 Chinese-language Guide

Repo unchanged (v4.14.7 / 36.6k stars, live-fetched). Added one international (Chinese) community guide to the EN page only — the KO page curates Korean-audience resources and defers the full international catalog to EN, so no KO mirror for this card.

### New Labels on Main `index.html` (1 added)
- `weiruyi_omc_guide_zh` — weiruyi.github.io (Lance/RuyiWei) "oh-my-claudecode 插件指南", in-depth Chinese guide to OMC skills (Jun 2026)

## 🆕 2026-06-14 EN + KO Resource Refresh

Repo already synced to v4.14.6 / 36k+ stars (star counts auto-fetch live via GitHub API, `data-gh-stars`). This pass added curated resources to both pages.

### New Labels on Main `index.html` (1 added)
- `marc0_200_agent_swarm` — marc0.dev "Claude Opus 4.8 /ultracode: I Ran a 200-Agent Swarm" (featured, visible grid)

### New Labels on `/ko/index.html` (3 added)
- `ko_res_roboco` — roboco.io "Claude Code 를 '팀'으로 쓰는 플러그인" (정도현, KR)
- `ko_res_cmaven` — cmaven.github.io OMC multi-agent orchestration work notes (KR)
- `ko_res_tobycodex` — codex.epril.com "oh-my-claudecode 개발 가이드" (Toby's Codex, KR)

## 🆕 2026-05-28 Korean Landing Page (`/ko/`) + Language Toggle

**New page**: `/ko/index.html` — dedicated Korean landing page using Pretendard typography, asymmetric grid, and Korean-market copy (maker spotlight on Yeachan-Heo, curated KR resources).
**Hreflang**: bidirectional `en` / `ko` / `x-default` `<link rel="alternate">` on both pages.
**Main nav**: new `KO` toggle (label `en_to_ko`) sits before the GitHub star badge.

### New Event Category
- `language_switch` — fires when users switch between English and Korean pages

### New Labels on Main `index.html` (1 added)
- `en_to_ko` — main nav KO toggle (category: `language_switch`)

### New Labels on `/ko/index.html` (41 added)
All Korean page labels are prefixed with `ko_` to keep reports cleanly segmentable.

**Language switch (3)**
- `ko_to_en` — nav EN toggle
- `ko_footer_to_en` — footer English link
- `ko_to_en_resources` — community section link to main resources

**Navigation (8)**
- `ko_nav_logo`, `ko_nav_why`, `ko_nav_features`, `ko_nav_modes`, `ko_nav_agents`, `ko_nav_community`, `ko_nav_faq`, `ko_nav_github_stars`

**Hero (5)**
- `ko_hero_version_badge`, `ko_hero_author_link`, `ko_hero_cta_install`, `ko_hero_cta_github`, `ko_nav_install`

**Mode tabs (4)**
- `ko_mode_tab_autopilot`, `ko_mode_tab_execute` (was `ko_mode_tab_ultrawork` until 2026-09-08), `ko_mode_tab_team`, `ko_mode_tab_ralph`

**Install steps (3)**
- `ko_install_step_1`, `ko_install_step_2`, `ko_install_step_3`

**Community section (2)**
- `ko_maker_github`, `ko_community_discussions`

**Curated Korean resources (8)**
- `ko_res_iceicebear` — ice-ice-bear.github.io OMC deep dive (KR)
- `ko_res_seankim` — blog.imseankim.com Team Mode analysis (KR)
- `ko_res_jeongil` — jeongil.dev agent ecosystem overview (KR developer)
- `ko_res_sonim1` — sonim1.com "Legal Doping" essay
- `ko_res_alexkerber` — alexkerber.com Korea-focused outside perspective
- `ko_res_minnews` — min.news beginner guide
- `gyuha_omc_intro` — gyuha.com OMC intro walkthrough (KR, shared label with EN page)
- `hwani_omc_intro` — hwani.net OMC architecture intro (KR, shared label with EN page)
- `velog_sammy_200guide` — velog.io/@sammy0329 spec-kit vs Everything Claude Code vs OMC guide (KR, shared label with EN page, Feb 2026)
- `gpters_omc_week_review` — gpters.org 윤누리 week-long hands-on with OMC's 4 core modes (KR, shared label with EN page, Apr 2026)
- `soliloquiess_omc_guide` — soliloquiess.github.io 17-section OMC orchestration reference (KR, shared label with EN page, Jun 2026)
- `ko_res_a2amcp` — a2a-mcp.org Korean OMC explainer (KO page only; EN page has the English original as `a2amcp_what_is_omc`, Apr 2026)

**English archive additions (EN page only)**
- `vibecodinghub_omc_review` — vibecodinghub.org OMC review (Jun 2026)
- `cmaven_omc_review` — cmaven.github.io "Oh My Claude (omc)" hands-on working notes (Mar 2026; KR page has its own earlier card as `ko_res_cmaven`)
- `marktechpost_25features` — marktechpost.com "Claude Code Guide 2026: 25 Features" (Jun 2026)
- `mollick_what_comes_next` — oneusefulthing.org Ethan Mollick "Claude Code and What Comes Next" (Jan 2026)
- `eesel_multiagent_guide` — eesel.ai "Claude Code Multiple Agent Systems: Complete 2026 Guide" (features OMC by name, Jun 2026)

**Testimonials (shared labels with EN page)**
- The `/ko/` testimonials section reuses `testimonial_joe_njenga`, `testimonial_addy_osmani`, `testimonial_alex_kerber`, and `testimonial_see_all` so analytics aggregate across both languages.

**Final CTA (2)**
- `ko_final_cta_install`, `ko_final_cta_github`

**Footer (8)**
- `ko_footer_features`, `ko_footer_modes`, `ko_footer_agents`, `ko_footer_install`, `ko_footer_github`, `ko_footer_releases`, `ko_footer_discussions`, `ko_footer_maker`

### Why a separate page rather than client-side i18n?
- SEO: dedicated URL with `lang="ko"`, Korean OG/Twitter meta, and `inLanguage: ko-KR` JSON-LD ranks better in Korean SERPs.
- Performance: only one font payload per visitor — Pretendard for `/ko/`, no penalty on `/`.
- Copy quality: lets Korean copy diverge from a literal translation (different headlines, different proof points, dedicated maker/community section).

---

## 🆕 2026-05-19 Star Bump

**Version**: v4.14.0 (unchanged)
**Star count**: 34,100 → **34,200**

No new resource labels — minor star refresh only.

---

## 🆕 2026-05-18 v4.14.0 Release + Star Bump

**Version bump**: v4.13.7 → **v4.14.0** (Durable Multi-Goal Workflow via `omc ultragoal` CLI, released May 15)
**Star count**: 33,700 → **34,100**

No new resource labels this round — focused on version sync.

---

## 🆕 2026-05-14 Star Bump + Beginner Guide

**Version**: v4.13.7 (unchanged)
**Star count**: 33,600 → **33,700**

### New Resource Labels (1 added, 123 total hidden articles)
- `codewithmukesh_beginners_guide` — codewithmukesh.com Complete 2026 beginner guide to Claude Code

---

## 🆕 2026-05-13 Star Bump + 3 New Resources

**Version**: v4.13.7 (unchanged)
**Star count**: 33,300 → **33,600**

### New Resource Labels (3 added, 122 total hidden articles)
- `a2amcp_what_is_omc` — a2a-mcp blog beginner explainer of OMC
- `github_florianbruniaux_ultimate_guide` — Florian Bruniaux Claude Code ultimate guide on GitHub
- `youtube_full_beginners_2026` — FULL Claude Code Tutorial for Beginners 2026 YouTube video

---

## 🆕 2026-06-12: Dynamic Workflows Coverage

**Version**: v4.14.6 (unchanged)
**Star count**: live-fetched via GitHub API (unchanged)

### New Resource Labels (3 added)
- `anthropic_dynamic_workflows` — official Anthropic blog on dynamic workflows in Claude Code
- `infoq_dynamic_workflows` — InfoQ news on dynamic workflows for parallel agent coordination
- `zyte_agentic_setup` — Zyte engineering practitioner agentic coding setup walkthrough

> All three are English-language resources — not mirrored into `ko/index.html` (Korean page curates Korean-language resources only).

---

## 🆕 2026-06-11: June News Roundup

**Version**: v4.14.6 (unchanged)
**Star count**: live-fetched via GitHub API (unchanged)

### New Resource Labels (1 added)
- `meanceo_claude_code_news_june2026` — Mean.ceo Claude Code News June 2026 (Startup Edition)

> English-language news roundup — not mirrored into `ko/index.html` (Korean page curates Korean-language resources only).

---

## 🆕 2026-06-10 v4.14.6 + Orchestration Guides

**Version bump**: v4.14.5 → **v4.14.6** (tmux CLI workers — claude / codex / gemini / grok)
**Star count**: 36.1k (live-fetched via GitHub API)

### New Resource Labels (2 added)
- `alexop_deterministic_workflows` — alexop.dev deep dive on deterministic multi-agent workflow orchestration
- `hidekazukonishi_subagents_guide` — hidekazu-konishi.com guide on Claude Code subagents & orchestration

> Korean page (`ko/index.html`) mirrored the version bump only — its resource section curates Korean-language resources, so these two non-Korean guides have no matching home there. Same GA labels are reused (no `_ko` variants).

---

## 🆕 2026-05-11 Late: 2 More Community Resources

**Version**: v4.13.7 (unchanged)
**Star count**: 33,300 (unchanged)

### New Resource Labels (2 added, 119 total hidden articles)
- `iceicebear_omc_deepdive_korean` — Korean OMC deep-dive on ice-ice-bear.github.io
- `github_mazenyasser_fork` — Mazen Yasser community fork on GitHub

---

## 🆕 2026-05-11 v4.13.7 + Visual Guide Resources

**Version bump**: v4.13.6 → **v4.13.7** (Pre-flight Workflow Setup & Ownership Scope)
**Star count**: 32,800 → **33,300**

### New Resource Labels (2 added, 117 total hidden articles)
- `github_luongnv89_claude_howto` — luongnv89 visual Claude Code guide on GitHub
- `vibetip_omc_docs` — OMC community docs hub at omc.vibetip.help/docs

---

## 🆕 2026-05-07 Star Bump + May 2026 Resources

**Version**: v4.13.6 (unchanged)
**Star count**: 32,600 → **32,800**

### New Resource Labels (3 added, 115 total hidden articles)
- `simonwillison_code_w_claude_2026` — Simon Willison live blog of Code w/ Claude 2026 conference
- `meanceo_claude_code_news_may2026` — Mean.ceo May 2026 startup edition news roundup
- `devto_muhammadmoeed_skills_guide` — Muhammad Moeed practical Claude Code skills guide

---

## 🆕 2026-05-06 v4.13.6 + Opus 4.7 Resources

**Version bump**: v4.13.5 → **v4.13.6** (Reliability & Opus 4.7 Agent Upgrades)
**Star count**: 32,400 → **32,600**

### New Resource Labels (3 added, 112 total hidden articles)
- `anthropic_opus47_best_practices` — Anthropic official Opus 4.7 best practices for Claude Code
- `substack_karozieminski_opus47_review` — Karo Zieminski Opus 4.7 review for builders
- `claudefast_opus47_best_practices` — ClaudeFast Opus 4.7 best practices guide

---

## 🆕 2026-05-04 v4.13.5 + Resource Refresh

**Version bump**: v4.13.1 → **v4.13.5** (HUD Stability & Ralph PRD Fixes)
**Star count**: 30,300 → **32,400**

### New Resource Labels (5 added, 108 total hidden articles)
- `starlog_omc_pipelines` — Starlog: orchestrating multi-agent teams with staged pipeline workflows (May 2026)
- `andrewooo_omc_review` — andrew.ooo OMC multi-agent review (Apr 2026)
- `codex_danielvaughan_ecosystem` — Daniel Vaughan multi-agent ecosystem (Apr 2026)
- `mejba_top10_skills_plugins` — Engr Mejba Ahmed top 10 plugins/skills/CLIs (2026)
- `redwerk_best_plugins` — Redwerk 7 best Claude Code plugins (2026)
- `firecrawl_top10_plugins` — Firecrawl top 10 Claude Code plugins (2026)

---

## 🆕 2026-07-21 Resource Refresh

**Version**: v4.15.4 (unchanged — upstream CHANGELOG still shows v4.15.4, maintenance-only release)
**Hidden article count**: 136 → **144**

### New Resource Labels (8 added)
- `kwag93_omc_onboarding_guide` — Korean Claude Code onboarding course, OMC chapter — **also used on `ko/index.html`**
- `firecrawl_best_skills` — Firecrawl "Best Claude Code Skills to Try in 2026" (Jul 2026)
- `openaitoolshub_workflow_examples` — Jim Liu, workflows across 12 repos (May 2026)
- `atcyrus_swarm_explained` — Connor Turland, swarm/agent teams explained (Feb 2026)
- `claudedirectory_workflow_builder` — Claude Directory workflow builder skill (Jul 2026)
- `github_matrixy_swarm_orchestration` — MaTriXy/claude-swarm-orchestration repo
- `gist_kieran_swarm_skill` — Kieran Klaassen swarm orchestration skill gist
- `github_alirezarezvani_claude_skills` — alirezarezvani/claude-skills (345 skills)

### Near-duplicate labels — do not confuse
These pairs point at **different URLs** on the same domain and are intentionally separate events:
- `firecrawl_top10_plugins` (`/blog/best-claude-code-plugins`) vs `firecrawl_best_skills` (`/blog/best-claude-code-skills`)
- `claudedirectory_best_plugins` (`/blog/...`) vs `claudedirectory_workflow_builder` (`/skills/...`)
- `gist_multiagent_system` (gist `d2b3556…`) vs `gist_kieran_swarm_skill` (gist `4f2aba8…`)

### Bilingual note
`kwag93_omc_onboarding_guide` is the only label shared across both pages in this batch —
identical on `index.html` and `ko/index.html` so GA4 aggregates the two languages.

---

## 🆕 2026-08-12 Resource Refresh

**Version**: v4.15.10 (unchanged — no upstream release since the last refresh)
**Hidden article count**: 188 → **201**
**Star fallback**: `data-count` 38460 → 38512 (live GitHub API still overrides via `data-gh-stars`)

Theme of this batch: **skill authoring and hooks** — the extensibility layer OMC's 40+ built-in
skills are written against, plus context-engineering changes that landed with Claude 5.

### New Resource Labels (13 added — all mirrored on `ko/index.html`)
- `anthropic_agent_skills_docs` — Agent Skills, official Claude Platform documentation
- `hidekazu_skills_guide` — Hidekazu Konishi: skills complete guide, create/test/distribute (Jun 2026)
- `hidekazu_hooks_guide` — Hidekazu Konishi: hooks complete guide, all 30 lifecycle events (Jun 2026)
- `developersdigest_context_engineering` — New rules of context engineering for Claude 5 models (Jul 2026)
- `kimi_agent_teams_guide` — Kimi: Claude Code agent teams comprehensive guide (Jul 2026)
- `kdnuggets_skills_building` — KDnuggets / Shittu Olumide: Anthropic's complete skills-building guide (Jun 2026)
- `medium_tort_mario_skills` — Tort Mario: skills guide from an Anthropic engineer (Apr 2026)
- `gist_skill_authoring_guide` — lipex360x gist: skill authoring best practices
- `aifordevelopers_skills_guide` — AI For Developers: complete guide to creating and using skills (Apr 2026)
- `developersdigest_best_skills_2026` — Developers Digest: curated skills directory (Jun 2026)
- `claudedirectory_hooks_guide` — Claude Directory: hooks automation guide (Mar 2026)
- `techsy_hooks_guide` — TECHSY: hooks examples & setup, 7 production configs (Apr 2026)
- `github_hermes_agency_orchestrator` — Sakshxm1/hermes-agency-orchestrator, agent workflows + cost analysis (157★)

### Bilingual note
As in the 2026-08-10 batch, **every** label appears on both `index.html` and `ko/index.html`
with the identical value. No `_ko` variants.

### Counter note
The `(201)` static label is now self-correcting — `syncArticleCount()` overwrites it on load
from the live card count, and `toggleArticles()` recomputes on collapse (fixed 2026-08-10).
Update the static value anyway so the pre-JS render is accurate.

---

## 🆕 2026-08-10 Resource Refresh

**Version**: v4.15.7 → **v4.15.10** (hero badge + KO footer badge)
**Hidden article count**: 175 → **188**
**Star fallback**: `data-count` 38343 → 38460 (live GitHub API still overrides via `data-gh-stars`)

### New Resource Labels (13 added — all mirrored on `ko/index.html`)
- `medium_chimin_tmux_worktrees` — Agent Teams via tmux + worktrees (May 2026)
- `promptshelf_orchestration_patterns` — The Prompt Shelf, 6 orchestration patterns (Jun 2026)
- `developersdigest_worktrees_playbook` — Git Worktrees + Claude Code 2026 playbook (Jun 2026)
- `digitalapplied_orchestration_patterns` — Digital Applied, 5 patterns that work (May 2026)
- `claudecodeguides_swarm_coordination` — Claude Code Guides, swarm coordination (Apr 2026)
- `aakashx_parallel_agents` — Parallel agents without breaking your repo (May 2026)
- `devto_javatarz_multiagent_workflows` — DEV, multi-agent development workflows (May 2026)
- `medium_hightower_teams_worktrees` — Towards AI, agent teams and worktrees (May 2026)
- `codewithmukesh_worktrees` — Git worktrees parallel sessions setup guide (2026)
- `developersdigest_july_agent_controls` — Codex & Claude Code July 2026 agent controls
- `alirezarezvani_best_plugins` — Best Claude Code plugins & skills companion guide (2026)
- `meanceo_news_august_2026` — Claude Code News August 2026 (Startup Edition)
- `yowuwiki_omc_tips_ko` — YOWU DEV WIKI Korean OMC field-tips roundup

### Bilingual note
Unlike previous batches, **every** label in this refresh appears on both `index.html` and
`ko/index.html` with the identical value, so GA4 aggregates EN + KO traffic under one event
per resource. No `_ko` variants were created.

### Counter bug fix (affects `show_more_articles` label copy only)
`toggleArticles()` previously hard-coded `(103)` in the collapse branch, so the button label
silently reverted to a stale count after a user expanded and re-collapsed. The count is now
derived at runtime from `container.querySelectorAll('a.resource-card').length`, and an
on-load `syncArticleCount()` IIFE keeps the initial static label honest. The
`show_more_articles` event itself (category `engagement`, label `expand`) is unchanged.

---

## 🆕 2026-07-20 Resource Refresh

**Version**: v4.15.4 (unchanged — site already matched upstream CHANGELOG)
**Hidden article count**: 126 → **136**

### New Resource Labels (10 added)
- `rywalker_omc_research` — Ry Walker analyst profile of OMC (Jun 2026)
- `tilnote_omc_korean` — TILNOTE Korean OMC automation guide (Feb 2026) — **also used on `ko/index.html`**
- `totalum_subagents_playbook` — Totalum subagents production playbook (Jun 2026)
- `claudefast_teams_best_practices` — ClaudeFast agent teams best practices & troubleshooting
- `mindstudio_workflows_vs_teams` — Dynamic Workflows vs Agent Teams vs Sub-Agents (Jun 2026)
- `developersdigest_dynamic_workflows` — Developers Digest dynamic workflows complete guide
- `claudeworld_what_is_workflow` — ClaudeWorld "What Is a Workflow?" explainer
- `blakecrosley_cli_complete_guide` — Claude Code CLI complete guide (hooks, MCP, skills)
- `ayautomate_best_plugins` — ayautomate 10 best Claude Code plugins (2026)
- `nimbalyst_plugins_guide` — Nimbalyst Claude Code plugins 2026 guide

### Bilingual note
`tilnote_omc_korean` is the only label shared across `index.html` and `ko/index.html` in this
batch. Per policy the Korean page reuses the **identical** label so GA4 aggregates both
languages under one event — do not create a `_ko` variant.

---

## 🆕 2026-04-21 README Alignment Update

**Version bump**: v4.13.0 → **v4.13.1** (Cursor IDE Support & Bug Fixes)
**Star count**: 30,100 → **30,300**

### Mode Tab Label Change (⚠️ breaks historical data)
- `mode_tab_ultrapilot` → **`mode_tab_ultrawork`**
  - Reason: Ultrapilot is deprecated per README. Ultrawork is the correct parallel mode.
  - GA4 reports for Ultrapilot will stop; new `mode_tab_ultrawork` event replaces it.

### New Resource Labels (4 added, 103 total hidden articles)
- `youtube_joe_njenga_howto` — How to Use OMC Properly (YouTube video)
- `github_techdufus_ultrawork` — TechDufus/oh-my-claude ultrawork prompts
- `github_frankbria_ralph` — frankbria/ralph-claude-code Ralph loop
- `github_zephyrpersonal_ultrawork` — zephyrpersonal Ultrawork fork

### Syntax corrections (not GA, but noted for copy_code tracking)
- `/team 3 "..."` → `/team 3:executor "..."` (role suffix required)
- `/oh-my-claudecode:omc-setup` → `/omc-setup` (shorter form per README)

---

## 🆕 2026-04-20 Redesign: New Event Taxonomy

The v2 site introduces rich engagement tracking across all sections. **143 GA data points** (up from 108).

### New Event Categories
| Category | Fires On | Use For |
|----------|----------|---------|
| `cta_click` | Hero/Final/Nav CTAs | Conversion funnel |
| `testimonial_click` | Community quote cards | Social proof impact |
| `mode_tab_click` | Autopilot/Execute/Team/Ralph tabs | Feature interest |
| `agentty_click` | Agentty companion section (logo / download / releases) | Partner referral clicks (added 2026-09-22) |
| `copy_code` | Install step copy buttons | Install intent |
| `section_view` | Section visibility (once/session) | Content engagement |
| `scroll_depth` | 25/50/75/100% milestones | Page depth |
| `time_on_page` | 30/60/120/300s milestones | Dwell time |
| `faq_expand` | FAQ item opens | Question interest |
| `terminal_demo_complete` | Hero terminal cycle completes | Hero engagement |
| `show_more_articles` | Expand 99 hidden resources | Deep interest |
| `engagement` | Miscellaneous interactions | Granular tracking |

### Key Conversion Labels (Watch These!)
- `hero_cta_install` — Primary hero CTA (top of funnel)
- `hero_cta_github` — Secondary hero CTA (star the repo)
- `nav_install` — Sticky nav install button
- `nav_github_stars` — Nav star counter click
- `final_cta_install` — Bottom of page install CTA
- `final_cta_github` — Bottom of page GitHub CTA
- `install_step_1` / `install_step_2` / `install_step_3` — Copy buttons per step
- `mode_tab_autopilot` / `mode_tab_execute` / `mode_tab_team` / `mode_tab_ralph` — Which mode users explore (`mode_tab_ultrapilot` → `mode_tab_ultrawork` in 2026-04, → `mode_tab_execute` in 2026-09)
- `testimonial_joe_njenga` / `testimonial_addy_osmani` / `testimonial_alex_kerber` — Testimonial drives
- `show_more_articles_button` — Resources deep dive

### Funnel to watch in GA4 Reports
1. `section_view:install` impressions
2. `copy_code:install_step_1` (intent signal)
3. `cta_click:final_cta_install` (final push)
4. Outbound to GitHub (star conversion)

---



## Setup

**Measurement ID:** `G-DY1SMZBQT0`

The GA4 tracking code is loaded in the `<head>` section of `index.html`:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-DY1SMZBQT0"></script>
<script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'G-DY1SMZBQT0');
</script>
```

---

## Event Types

### 1. Resource Clicks (Outbound Links)

**Event Name:** `resource_click`

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `event_category` | Always `resource_click` |
| `event_label` | Unique identifier for the resource |
| `link_url` | Full URL of the clicked link |
| `link_text` | Text content of the link (truncated to 100 chars) |

**Implementation:**
Add `data-ga-category` and `data-ga-label` attributes to any clickable resource:

```html
<a href="https://example.com/article"
   class="resource-card"
   data-ga-category="resource_click"
   data-ga-label="unique_article_id">
   Article Title
</a>
```

**Current Labels:**
- `medium_joe_njenga` - Joe Njenga's Medium article
- `roboco_korean` - ROBOCO Korean analysis
- `medium_recep_sen` - Recep Şen's Medium guide
- `devto_beginners_tutorial` - DEV Community tutorial
- `builderio_tips` - Builder.io tips article
- `codewithmukesh_guide` - CodeWithMukesh guide
- `bearblog_experience` - Sankalp's experience blog
- `github_45_tips` - ykdojo's 45 tips repo
- `github_awesome_plugins` - Awesome Claude Plugins repo
- `firecrawl_top10` - Firecrawl top 10 plugins
- `github_claude_flow` - claude-flow project
- `gist_swarm_guide` - Swarm orchestration gist
- `paddo_hidden_swarm` - Hidden multi-agent system article
- `hackernews_swarm` - Hacker News discussion
- `theunwindai_multiagent` - The Unwind AI multi-agent article
- `medium_piercelamb` - Pierce Lamb's plugin development article
- `aibit_multiagent` - AIBit multi-agent automation article
- `roboco_comparison` - ROBOCO enterprise comparison (Korean)
- `shipyard_multiagent` - Shipyard multi-agent orchestration guide
- `skywork_largecodebase` - Skywork AI large codebase best practices
- `medium_clairebluepark_migration` - OpenCode to OMC migration (Korean)
- `vibesparking_steroids` - Vibe Sparking AI review
- `eeselai_multiagent_guide` - eesel.ai complete multi-agent guide
- `github_awesomeccplugins` - ccplugins/awesome-claude-code-plugins
- `github_awesomeclaudecode` - hesreallyhim/awesome-claude-code
- `github_wshobson_agents` - wshobson/agents framework
- `github_claudeorchestration` - mbruhler/claude-orchestration
- `official_reference_docs` - Official reference documentation
- `official_changelog` - Official changelog
- `official_releases` - Official releases page
- `addyosmani_swarms` - Addy Osmani's Claude Code Swarms article
- `zenvanriel_swarms` - Zen van Riel's multi-agent AI coding article
- `datanorth_guide` - DataNorth complete Claude Code guide
- `sonim1_legal_doping` - Sonim1 "Legal Doping for Claude Code" practical guide
- `rosmur_best_practices` - Claude Code Best Practices community guide
- `medium_piercelamb_trilogy` - Pierce Lamb's Deep Trilogy plugins article
- `medium_vinay_chatbox` - Vinay Bhaskarla's non-technical Claude Code guide
- `hackceleration_review` - Hackceleration Claude Code 2026 review
- `devgenius_plugin_stack` - JP Caparas plugin starter stack for web devs
- `datacamp_build_plugins` - DataCamp step-by-step plugin building guide
- `wasp_fullstack_essentials` - Wasp fullstack development essentials
- `medium_benyamin_codereview` - Benyamin Salimi's interactive code review
- `claudepluginsdev_registry` - Claude Plugins community registry
- `github_shanraisshan_bestpractice` - shanraisshan/claude-code-best-practice
- `claudecoderun_agentrooms` - Claude Code Agentrooms workspace
- `github_claudecodebyagents` - baryhuang/claude-code-by-agents
- `lenny_claude_code` - Lenny Rachitsky's "Everyone should be using Claude Code more"
- `oreilly_auto_review` - O'Reilly Radar auto-reviewing Claude's code
- `creatorsai_practical_tips` - The Creator's AI practical plugin & swarm tips
- `alexop_tasks_to_swarms` - alexop.dev agent teams coordination patterns
- `perrotta_swarm_mode` - perrotta.dev swarm mode deep dive
- `official_agent_teams_docs` - Official Anthropic agent teams documentation
- `github_ohmyclaude_dotnet` - stefandevo/oh-my-claude .NET port
- `composio_top_plugins` - Composio top 10 Claude Code plugins ranking
- `prismic_claude_code` - Prismic "Why Claude Code Changed My Mind"
- `apiyi_swarm_guide` - Apiyi.com Claude Swarm Mode complete guide
- `atcyrus_swarm_explained` - Cyrus Claude Code swarm feature explainer
- `github_wesammustafa_guide` - wesammustafa/Claude-Code-Everything-You-Need-to-Know
- `jeongil_agent_ecosystem` - Jeongil Jeong's AI coding agent ecosystem article
- `brightcoding_plugins_plus` - BrightCoding 270+ Claude Code plugins directory
- `boristane_howto` - Boris Tane's "How I Use Claude Code" guide
- `codingnexus_swarms` - Coding Nexus multi-agent teams article
- `claudefast_agent_teams` - ClaudeFast agent teams complete guide
- `medium_darasoba_teams` - Dára Sobaloju agent teams setup guide
- `producttalk_features` - Product Talk Claude Code features guide
- `theneuron_guide` - The Neuron's complete Claude Code beginner-to-power-user guide
- `official_subagents_docs` - Official Claude Code custom subagents documentation
- `vscode_multiagent` - VS Code multi-agent development blog post
- `anthropic_c_compiler` - Anthropic engineering building a C compiler with Claude Code
- `medium_kargar_agent_sdk` - Isaac Kargar agent teams with Claude Agent SDK
- `marc0_agent_teams` - marc0.dev practical agent teams setup guide
- `anthropic_security` - Anthropic official security best practices documentation
- `aitoolanalysis_plugins_review` - AI Tool Analysis 9,000+ plugins comprehensive review
- `cuttlesoft_macos_teams` - Cuttlesoft macOS agent teams setup guide
- `devto_opencode_teams` - Ugo Enyioha porting agent teams to OpenCode
- `devto_oikon_changelog` - oikon's Claude Code CHANGELOG reflections
- `github_quemsah_metrics` - quemsah/awesome-claude-plugins adoption metrics
- `devto_felixchan_plugin_teams` - FelixChan building plugins for agent teams
- `geekygadgets_50tips` - Geeky Gadgets 50 Claude Code tips and tricks
- `sshh_every_feature` - Shrivu Shankar using every Claude Code feature
- `jangwook_openclaw_teams` - Jangwook Lee agent teams with OpenClaw guide
- `byteiota_swarms_discovered` - ByteIota hidden multi-agent swarms feature
- `github_ruflo_orchestration` - ruflo enterprise agent orchestration platform
- `adambernard_swarm_orchestration` - Adam Bernard's OMC agent swarm orchestration guide
- `sitepoint_agent_teams` - SitePoint agent teams setup guide
- `medium_cobusgreyling_teams` - Cobus Greyling's agent teams article
- `turingcollege_agent_teams` - Turing College agent teams guide
- `anthropic_plugins_blog` - Official Anthropic plugins blog post
- `freekdev_claude_setup` - Freek Van der Herten's Claude Code setup
- `github_claudeswarm_hackathon` - affaan-m/claude-swarm hackathon project
- `deepakkarkala_omc_guide` - Deepak Karkala's comprehensive oh-my-claudecode framework guide
- `medium_danavila_teams` - Daniel Avila's agent teams in Claude Code article
- `medium_habib_teams` - Michael Habib's experience trying Claude Code Teams
- `github_bruniaux_ultimate_guide` - FlorianBruniaux/claude-code-ultimate-guide
- `lobehub_omc_setup` - OMC omc-setup skill on LobeHub Skills Marketplace
- `medium_leogodin_great` - Leo Godin's "Claude Code is Great" practical guide
- `rockcyber_zerg_orchestration` - Rock Cyber Musings parallel orchestration deep dive
- `scottspence_swarm_unlock` - Scott Spence's swarm mode unlock guide
- `similarlabs_tutorial_guide` - SimilarLabs ultimate Claude Code tutorial 2026
- `anthropic_code_review_blog` - Anthropic official Code Review launch blog post
- `techcrunch_code_review` - TechCrunch coverage of Claude Code Review launch
- `thenewstack_code_review` - The New Stack multi-agent code review deep-dive
- `aicorner_code_review` - The AI Corner analysis of Code Review capabilities
- `claudeworld_complete_guide` - ClaudeWorld "From Zero to Hero" complete guide 2026
- `devto_umesh_code_review` - Umesh Malik's Code Review setup & pricing guide
- `thesys_code_review` - Thesys Code Review features, pricing & setup guide
- `uxplanet_top7_plugins` - UX Planet top 7 Claude Code plugins (Nick Babich)
- `analyticsvidhya_claude_flow` - Analytics Vidhya Claude Flow orchestration framework
- `turbodocx_best_plugins` - TurboDocx best plugins, skills & MCP servers directory
- `dataconomy_code_review` - Dataconomy AI-powered Code Review launch coverage
- `nxcode_beginners_guide` - NxCode Claude Code beginner tutorial 2026
- `nxcode_agent_teams` - NxCode Opus 4.6 agent teams parallel setup guide
- `serenitiesai_agent_teams` - Serenities AI agent teams documentation
- `github_workflow_orchestration` - barkain/claude-code-workflow-orchestration plugin
- `substack_karozieminski_cowork` - Karo Zieminski's 50+ tested tips on plugins, skills & memory
- `medium_unicodeveloper_skills` - unicodeveloper's 10 must-have skills for Claude
- `sabrinadev_concepts_explained` - sabrina.dev's Claude Code concepts for beginners
- `geekygadgets_cli_plugins` - Geeky Gadgets 10 CLI plugins for workflows
- `atalupadhyay_ultimate_guide` - Atal Upadhyay's ultimate Claude Code 2.0 guide
- `mindwiredai_essential_skills` - MindWired AI 5 must-know Claude Code skills
- `paddo_one_year` - paddo.dev one year of Claude Code retrospective
- `devto_chand1012_agentic` - DEV Community best way to do agentic development in 2026
- `devto_claude_vs_codex` - DEV Community Claude Code vs Codex 2026 Reddit survey
- `github_plugins_plus_skills` - jeremylongshore/claude-code-plugins-plus-skills marketplace
- `github_shinpr_workflows` - shinpr/claude-code-workflows production workflows
- `hackernews_sisyphus` - HN discussion "Sisyphus Now Lives in Oh My Claude"
- `claudedirectory_best_plugins` - Claude Directory best plugins for every stack ranking
- `github_cmux` - craigsc/cmux tmux-based worktree manager for Claude Code
- `github_ohmyopenagent` - code-yeongyu/oh-my-openagent universal agent harness
- `github_manaflow_cmux` - manaflow-ai/cmux native macOS terminal for AI agents
- `github_matrixy_swarm` - MaTriXy/claude-swarm-orchestration TeammateTool patterns
- `medium_heeki_teams` - Heeki Park's collaborating with agent teams in Claude Code
- `novaglio_agent_teams` - Claudio Novaglio's agent teams multi-agent orchestration paper
- `maecapozzi_orchestrator` - Mae Capozzi's building a multi-agent AI system with Claude Code
- `medium_kapil_workspace` - CodeToDeploy "Claude Code Stopped Being a Tool and Became the Workspace"
- `medium_joe_code_review` - Joe Njenga's Claude Code Review workflow article
- `medium_mohit_opencode_block` - Mohit Aggarwal's Claude Code vs OpenCode January 2026 block analysis
- `devto_jandedobbeleer_posh` - Oh My Posh ❤️ Claude Code integration guide
- `medium_tihomir_simplify` - Tihomir Manushev's /simplify skill replaces self-review article
- `github_composio_awesome_skills` - ComposioHQ/awesome-claude-skills curated skills list
- `github_alirezarezvani_skills` - alirezarezvani/claude-skills personal skills collection
- `devto_tessak_laravel_overnight` - Laravel backend rebuild overnight with 18 parallel multi-agents
- `devto_matkarimov_12_subagents` - How to split Claude Code into 12 specialized sub-agents for React
- `devto_tsekatm_agent_memory` - Layered markdown memory architecture for multi-agent systems
- `medium_alirezarezvani_teams_leap` - From subagents to agent teams: Claude Code's multi-agent leap
- `devto_plugin_agent_teams_service` - Building a plugin and service for Claude Code agent teams
- `substack_johnkim_30tips` - John Kim's 30 tips for Claude Code agent teams
- `seankim_teammode_march2026` - Sean Kim's TeammateTool and swarm mode March 2026 update
- `pillitteri_march2026_updates` - Pasquale Pillitteri's Claude Code March 2026 all updates roundup
- `byteiota_omc_review` - ByteIota review: oh-my-claudecode trending #1 on GitHub, 3-5x speedup
- `aitoolly_omc_teams` - AIToolly: oh-my-claudecode multi-agent orchestration for teams (Mar 29, 2026)
- `shipyard_multiagent_2026` - Shipyard: multi-agent orchestration for Claude Code in 2026 (Mar 18, 2026)
- `aitoolly_multiagent_teams` - AIToolly: oh-my-claudecode new multi-agent orchestration tool for team collaboration (Mar 29, 2026)
- `devto_raxxo_best_plugins` - DEV Community (Raxxo Studios): Best Claude Code Skills & Plugins 2026 Guide
- `medium_guljabeen_top10` - Medium (Gul Jabeen): Top 10 Claude Code Plugins That Actually Changed How I Build Software in 2026 (Feb 2026)
- `buildtolaunch_plugins_review` - Substack (Jenny Ouyang): Best Claude Code Plugins 2026 - 10 Tested 4 Worth Keeping (Mar 2026)
- `corpwaters_skills_guide` - Substack (Mikhail Shcheglov): The Ultimate Guide to Claude Code Skills (Mar 2026)
- `medium_joe_swarm_discovery` - Medium (Joe Njenga): I Discovered This Claude Code Agent Swarm Mode You Don't Know Exists (Jan 2026)
- `medium_joe_agent_teams` - Medium (Joe Njenga): I Tried New Claude Code Agent Teams And Discovered New Way to Swarm (Feb 2026)
- `medium_buzzgrewal_swarm` - Medium (Abdullah Grewal): I Gave My Code to a Swarm of AI Agents and Here's What Happened (Feb 2026)
- `aitoolly_team_solution` - AIToolly: Oh-My-ClaudeCode New Multi-Agent Orchestration Solution for Team-Based Workflows (Mar 31, 2026)
- `aitoolly_team_framework` - AIToolly: oh-my-claudecode Multi-Agent Orchestration Framework for Team-Based Claude Code (Apr 2, 2026)
- `medevel_omc_review` - MEDevel: oh-my-claudecode Review - Turn Claude Code Into a Coordinated Agent System
- `mindstudio_q1_roundup` - MindStudio: Claude Code Q1 2026 Update Roundup - Every Feature That Actually Matters
- `medevel_master_guide` - MEDevel (Hazem Abbas): Master Claude Code in 2026 Ultimate Guide featuring OMC
- `builderio_50tips` - Builder.io (Vishwas Gopinath): 50 Claude Code Tips and Best Practices For Daily Use
- `vibetip_omc_hub` - VibeTip: Oh My ClaudeCode community hub for multi-agent orchestration tips
- `emelia_omc_32agents` - Emelia.io: oh-my-claudecode turn Claude Code into a full 32-agent development team
- `freecodecamp_handbook` - freeCodeCamp: The Claude Code Handbook - Professional introduction to AI-assisted dev
- `sanity_staff_engineer_journey` - Sanity.io: First Attempt Will Be 95% Garbage - Staff engineer's 6-week Claude Code journey
- `aihero_real_engineers` - AI Hero (Apr 2026): Claude Code for Real Engineers cohort course featuring OMC workflows
- `devto_yukifuruta_gamechanger` - DEV Community (Yuki Furuta): oh-my-claudecode is a Game Changer — local AI swarm orchestration experience (Apr 2026)
- `medium_rickhightower_daily_os` - Medium (Rick Hightower): Claude Code 2026 as the daily operating system top developers use (Apr 2026)
- `selfmd_best_plugins` - self.md: Best Claude Code Plugins 2026 ranking featuring OMC as top orchestration pick
- `mcpmarket_omc_help_skill` - MCP Market: oh-my-claudecode interactive help skill and guide listing
- `scriptbyai_resource_list` - ScriptByAI: The Ultimate Claude Code Resource List 2026 Edition featuring OMC
- `htdocs_conductor_orchestrator` - htdocs.dev: From Conductor to Orchestrator practical multi-agent coding guide (Apr 2026)
- `claudefast_agent_teams_guide` - ClaudeFast: Claude Code Agent Teams setup & usage guide 2026
- `botmonster_agent_teams` - Botmonster Tech: orchestrating multiple AI sessions as agent teams
- `lushbinary_agent_teams` - Lushbinary: Claude Code Agent Teams multi-agent development guide
- `releasebot_april2026` - Releasebot: Claude Code April 2026 release notes auto-tracked changelog
- `gist_multiagent_system` - Kieran Klaassen gist: Claude Code Multi-Agent Orchestration System reference
- `devopsdaily_plugins_2026` - DevOps Daily: Best Claude Code plugins for DevOps engineers in 2026
- `agensi_marketplace_guide` - Agensi: Claude Code Plugin Marketplace complete guide 2026
- `openclawapi_32_agents` - OpenClaw API: oh-my-claudecode deployment & tips with 32 specialized agents (Mar 2026)
- `paulgp_researcher_setup` - Paul Goldsmith-Pinkham Substack: Getting Started with Claude Code researcher setup
- `specterops_secure_reviews` - SpecterOps: Leveling Up Secure Code Reviews with Claude Code (Mar 2026)
- `addyosmani_code_orchestra` - Addy Osmani: The Code Agent Orchestra multi-agent coding patterns (Mar 2026)
- `anthropic_managed_agents` - Anthropic Engineering: Scaling Managed Agents architecture deep-dive (2026)
- `alexkerber_korea_stars` - Alex Kerber: What +100K Stars in 24 Hours tells about AI Coding and OMC (Apr 2026)
- `medium_chimin_tmux_worktrees` - Chimin: Agent Teams — running Claude in parallel with tmux + worktrees (May 2026) — **also on `ko/index.html`**
- `promptshelf_orchestration_patterns` - The Prompt Shelf: Claude Code multi-agent orchestration, 6 patterns (Jun 2026) — **also on `ko/index.html`**
- `developersdigest_worktrees_playbook` - Developers Digest: Git Worktrees + Claude Code 2026 parallel agents playbook (Jun 2026) — **also on `ko/index.html`**
- `digitalapplied_orchestration_patterns` - Digital Applied: Multi-Agent Orchestration, 5 patterns that work in 2026 (May 2026) — **also on `ko/index.html`**
- `claudecodeguides_swarm_coordination` - Claude Code Guides: agent swarm coordination strategies (Apr 2026) — **also on `ko/index.html`**
- `aakashx_parallel_agents` - Aakash Ahuja: parallel Claude Code agents without breaking your repo (May 2026) — **also on `ko/index.html`**
- `devto_javatarz_multiagent_workflows` - Karun Japhet (DEV): multi-agent development workflows with Claude Code (May 2026) — **also on `ko/index.html`**
- `medium_hightower_teams_worktrees` - Rick Hightower (Towards AI): agent teams and worktrees, one Claude is not enough (May 2026) — **also on `ko/index.html`**
- `codewithmukesh_worktrees` - Mukesh Murugan: Git worktrees in Claude Code for parallel sessions (2026) — **also on `ko/index.html`**
- `developersdigest_july_agent_controls` - Developers Digest: Codex and Claude Code in July 2026, agent controls are the feature — **also on `ko/index.html`**
- `alirezarezvani_best_plugins` - Alireza Rezvani: Best Claude Code plugins & skills companion guide (2026) — **also on `ko/index.html`**
- `meanceo_news_august_2026` - Violetta Bonenkamp: Claude Code News August 2026 (Startup Edition) — **also on `ko/index.html`**
- `yowuwiki_omc_tips_ko` - YOWU DEV WIKI: Oh My ClaudeCode field-tips roundup, Korean (2026) — **also on `ko/index.html`**
- `anthropic_agent_skills_docs` - Anthropic: Agent Skills official platform documentation — **also on `ko/index.html`**
- `hidekazu_skills_guide` - Hidekazu Konishi: Claude Code skills complete guide, create/test/distribute (Jun 2026) — **also on `ko/index.html`**
- `hidekazu_hooks_guide` - Hidekazu Konishi: Claude Code hooks complete guide, all 30 lifecycle events (Jun 2026) — **also on `ko/index.html`**
- `developersdigest_context_engineering` - Developers Digest: new rules of context engineering for Claude 5 models (Jul 2026) — **also on `ko/index.html`**
- `kimi_agent_teams_guide` - Kimi: Claude Code agent teams comprehensive guide (Jul 2026) — **also on `ko/index.html`**
- `kdnuggets_skills_building` - KDnuggets / Shittu Olumide: Anthropic's complete guide to Claude skills building (Jun 2026) — **also on `ko/index.html`**
- `medium_tort_mario_skills` - Tort Mario: skills for Claude Code, guide from an Anthropic engineer (Apr 2026) — **also on `ko/index.html`**
- `gist_skill_authoring_guide` - lipex360x gist: skill authoring guide, best practices for high-quality skills — **also on `ko/index.html`**
- `aifordevelopers_skills_guide` - AI For Developers: complete guide to creating and using Claude skills (Apr 2026) — **also on `ko/index.html`**
- `developersdigest_best_skills_2026` - Developers Digest: best Claude Code skills curated directory (Jun 2026) — **also on `ko/index.html`**
- `claudedirectory_hooks_guide` - Claude Directory: Claude Code hooks workflow automation guide (Mar 2026) — **also on `ko/index.html`**
- `techsy_hooks_guide` - TECHSY: Claude Code hooks guide with 7 production-ready configs (Apr 2026) — **also on `ko/index.html`**
- `github_hermes_agency_orchestrator` - Sakshxm1/hermes-agency-orchestrator: agent workflows guide + orchestration framework (157★) — **also on `ko/index.html`**

---

### 2. Section Impressions (Visibility Tracking)

**Event Name:** `section_view`

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `event_category` | Always `engagement` |
| `event_label` | Section ID |
| `section_id` | HTML ID of the section |
| `section_name` | Human-readable section name |

**Tracked Sections:**
| Section ID | Section Name |
|------------|--------------|
| `install` | Quick Start |
| `features` | Execution Modes |
| `agents` | Specialized Agents |
| `resources` | Resources & Articles |
| `faq` | FAQ |

**Implementation:**
Automatically tracked for all `<section>` elements with an `id` attribute. Triggered when 30% of the section is visible. Each section is only tracked once per page load.

---

### 3. CTA Button Clicks

**Event Name:** `cta_click`

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `event_category` | Always `cta` |
| `event_label` | `github_link` or `get_started` |
| `button_text` | Text content of the button |
| `destination` | URL destination |

**Automatically Tracked:**
- All links to `#install` (Get Started buttons)
- All links to `github.com` (GitHub buttons)

---

### 4. Copy Actions

**Event Name:** `copy_code`

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `event_category` | Always `engagement` |
| `event_label` | `install_command`, `setup_command`, or `example_code` |
| `code_snippet` | First 100 characters of copied code |

**Tracked Automatically:**
When users click copy buttons on code blocks.

---

### 5. Navigation Clicks

**Event Name:** `navigation_click`

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `event_category` | Always `navigation` |
| `event_label` | Link text |
| `link_type` | `internal` or `external` |
| `destination` | URL destination |

**Tracked Automatically:**
All links within the `<nav>` element.

---

### 6. FAQ Interactions

**Event Name:** `faq_expand`

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `event_category` | Always `engagement` |
| `event_label` | First 50 chars of question |
| `faq_question` | Full question text |

**Tracked Automatically:**
When users expand FAQ accordion items.

---

### 7. Scroll Depth

**Event Name:** `scroll_depth`

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `event_category` | Always `engagement` |
| `event_label` | `25%`, `50%`, `75%`, or `100%` |
| `percent_scrolled` | Numeric percentage (25, 50, 75, 100) |

**Milestones:** 25%, 50%, 75%, 100%

---

### 8. Time on Page

**Event Name:** `time_on_page`

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `event_category` | Always `engagement` |
| `event_label` | `30s`, `60s`, `120s`, or `300s` |
| `seconds_on_page` | Numeric seconds |

**Milestones:** 30s, 60s, 120s (2 min), 300s (5 min)

---

## Adding New Tracking

### For New Resource Cards

```html
<a href="https://new-resource.com"
   target="_blank"
   class="resource-card"
   data-ga-category="resource_click"
   data-ga-label="descriptive_unique_label">
   Resource Title
</a>
```

### For New Sections

Simply add an `id` attribute to the section:

```html
<section id="new-section" class="py-20 px-4">
    <!-- Content -->
</section>
```

Then update the `sectionNames` object in JavaScript:

```javascript
const sectionNames = {
    // ... existing sections
    'new-section': 'New Section Name'
};
```

### For Custom Events

Use the `trackEvent` helper function:

```javascript
trackEvent('custom_event_name', {
    event_category: 'category',
    event_label: 'label',
    custom_param: 'value'
});
```

---

## GA4 Reports to Monitor

1. **Realtime** - Live visitor activity
2. **Engagement > Events** - All custom events
3. **Engagement > Pages and screens** - Page views
4. **Acquisition > Traffic acquisition** - Traffic sources
5. **User > Demographics** - User location and devices

---

## Best Practices

1. **Unique Labels:** Always use unique, descriptive labels for tracking
2. **Consistent Categories:** Use existing categories when possible
3. **No PII:** Never track personally identifiable information
4. **Test First:** Verify events in GA4 DebugView before deploying
5. **Document Changes:** Update this file when adding new tracking

---

## Debugging

Enable GA4 DebugView:
1. Install [Google Analytics Debugger](https://chrome.google.com/webstore/detail/google-analytics-debugger/jnkmfdileelhofjcijamephohjechhna) Chrome extension
2. Enable the extension
3. Open GA4 > Configure > DebugView
4. Interact with the site to see events in real-time

Or add `?debug_mode=true` to the URL.

---

## Contact

For questions about analytics implementation, contact the repository maintainers.

---

### Ukrainian page language switch (2026-12-17)

`uk/index.html` is a Ukrainian mirror of the English page. Every `data-ga-label` on it is identical to `index.html`, except these new `language_switch` labels:

- `en_to_uk` — EN header **UA** button
- `ko_to_uk` — KO header **UA** button
- `ko_footer_to_uk` — KO footer **Українська** link
- `uk_to_en`, `uk_to_ko` — UK header **EN** / **KO** buttons
