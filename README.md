<a id="top"></a>
<div align="center">

# Awesome Claude Skills & Plugins [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**A curated, categorised list of the best Claude Skills, Claude Code plugins and plugin marketplaces.**

Official · Company-maintained · Community-built · Live star counts

[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg?style=flat-square)](LICENSE)
[![Last updated](https://img.shields.io/badge/updated-Nov_2026-blue.svg?style=flat-square)](#)
[![GitHub stars](https://img.shields.io/github/stars/avinash201199/awesome-claude-skills-and-plugins?style=flat-square)](https://github.com/avinash201199/awesome-claude-skills-and-plugins/stargazers)

</div>

---

## 🤔 Skills vs Plugins in 30 seconds

| | **Skills** | **Plugins** |
|---|---|---|
| What | A folder with a `SKILL.md` that teaches Claude how to do one kind of task well | A bundle that can ship skills, slash commands, subagents, hooks and MCP servers together |
| Works in | Claude.ai, Claude Code, Claude API / Agent SDK | Claude Code (and Cowork) |
| Loaded | On demand: Claude reads only the short description until the skill is needed | Installed from a **marketplace** (a GitHub repo with a `marketplace.json`) |
| Standard | Open [Agent Skills](https://agentskills.io) format, also used by Codex, Cursor, Gemini CLI and others | Claude Code plugin system |

## ⚡ Quick Install

**Skills in Claude Code**

```bash
# personal (all projects)
git clone https://github.com/<owner>/<repo>.git
cp -r <repo>/skills/<skill-name> ~/.claude/skills/

# or per-project
cp -r <repo>/skills/<skill-name> .claude/skills/
```

**Skills in Claude.ai** — zip the skill folder and upload it under **Settings → Capabilities → Skills**.

**Plugins in Claude Code**

```bash
/plugin marketplace add anthropics/claude-plugins-official   # add a marketplace
/plugin                                                       # browse & install
/plugin install <plugin-name>@<marketplace-name>             # or install directly
```

> ⚠️ **Read before you install.** Skills and plugins can run scripts and hooks on your machine. Check the source, prefer official or well-maintained repos, and consider scanning with [SkillSpector](https://github.com/NVIDIA/SkillSpector).

## 📑 Contents

- [🏛️ Official Anthropic](#official-anthropic) (9)
- [🏢 Official Company Skills](#official-company-skills) (12)
- [🛒 Plugin Marketplaces](#plugin-marketplaces) (12)
- [⚙️ Engineering Workflow Skills](#engineering-workflow-skills) (19)
- [🗺️ Codebase Understanding](#codebase-understanding) (6)
- [🧠 Memory & Context](#memory-context) (5)
- [🧰 Claude Code Quality-of-Life Plugins](#claude-code-qualityoflife-plugins) (9)
- [🎨 Design & Frontend](#design-frontend) (13)
- [🎬 Video, Animation & 3D](#video-animation-3d) (11)
- [📈 Marketing, SEO & Growth](#marketing-seo-growth) (7)
- [💼 Career & Job Search](#career-job-search) (1)
- [🔬 Research & Science](#research-science) (5)
- [🛡️ Security (Defensive)](#security-defensive) (3)
- [☁️ Cloud & DevOps](#cloud-devops) (2)
- [📱 Mobile](#mobile) (2)
- [🎮 Game Development](#game-development) (3)
- [💹 Finance & Trading](#finance-trading) (2)
- [📝 Writing, Docs & Productivity](#writing-docs-productivity) (10)
- [🏗️ Build & Manage Your Own Skills](#build-manage-your-own-skills) (6)
- [📚 Learning Resources](#learning-resources) (3)
- [🌟 Other Awesome Lists](#other-awesome-lists) (10)

<a id="official-anthropic"></a>

## 🏛️ Official Anthropic

Skills, plugins and marketplaces published by Anthropic itself. Start here.

| Repository | What it does | Stars |
|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | The reference Agent Skills repo: document skills (docx, xlsx, pptx, pdf), skill-creator, frontend design, MCP builder and more. | ![](https://img.shields.io/github/stars/anthropics/skills?style=flat-square&label=) |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | Anthropic-managed directory of vetted Claude Code plugins. | ![](https://img.shields.io/github/stars/anthropics/claude-plugins-official?style=flat-square&label=) |
| [anthropics/claude-plugins-community](https://github.com/anthropics/claude-plugins-community) | Community plugin marketplace for Claude Code and Cowork (read-only mirror of submissions). | ![](https://img.shields.io/github/stars/anthropics/claude-plugins-community?style=flat-square&label=) |
| [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Plugins for knowledge workers: sales, finance, legal, support, product and more. | ![](https://img.shields.io/github/stars/anthropics/knowledge-work-plugins?style=flat-square&label=) |
| [anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal) | A suite of plugins for legal workflows. | ![](https://img.shields.io/github/stars/anthropics/claude-for-legal?style=flat-square&label=) |
| [anthropics/defending-code-reference-harness](https://github.com/anthropics/defending-code-reference-harness) | Security skills for threat modeling, scanning, triage and patching, plus an autonomous scanning harness. | ![](https://img.shields.io/github/stars/anthropics/defending-code-reference-harness?style=flat-square&label=) |
| [anthropics/launch-your-agent](https://github.com/anthropics/launch-your-agent) | Skills that walk a founder from an idea to a live Claude Managed Agent. | ![](https://img.shields.io/github/stars/anthropics/launch-your-agent?style=flat-square&label=) |
| [anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review) | GitHub Action that uses Claude to review PRs for security issues. | ![](https://img.shields.io/github/stars/anthropics/claude-code-security-review?style=flat-square&label=) |
| [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action) | Run Claude Code inside GitHub Actions on issues and PRs. | ![](https://img.shields.io/github/stars/anthropics/claude-code-action?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="official-company-skills"></a>

## 🏢 Official Company Skills

Skills and plugins maintained by the teams that build the tools.

| Repository | What it does | Stars |
|---|---|---|
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Vercel's official skills for Next.js, React and deployment. | ![](https://img.shields.io/github/stars/vercel-labs/agent-skills?style=flat-square&label=) |
| [supabase/agent-skills](https://github.com/supabase/agent-skills) | Supabase skills for databases, auth, edge functions and Postgres best practices. | ![](https://img.shields.io/github/stars/supabase/agent-skills?style=flat-square&label=) |
| [hashicorp/agent-skills](https://github.com/hashicorp/agent-skills) | HashiCorp skills for Terraform and infrastructure automation. | ![](https://img.shields.io/github/stars/hashicorp/agent-skills?style=flat-square&label=) |
| [NVIDIA/skills](https://github.com/NVIDIA/skills) | NVIDIA skills and plugins for CUDA, robotics, simulation and RAG. | ![](https://img.shields.io/github/stars/NVIDIA/skills?style=flat-square&label=) |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | Google Stitch skills for UI design with the Stitch MCP server. | ![](https://img.shields.io/github/stars/google-labs-code/stitch-skills?style=flat-square&label=) |
| [WordPress/agent-skills](https://github.com/WordPress/agent-skills) | WordPress blocks, themes and plugin development. | ![](https://img.shields.io/github/stars/WordPress/agent-skills?style=flat-square&label=) |
| [apify/agent-skills](https://github.com/apify/agent-skills) | Web scraping and automation with Apify Actors. | ![](https://img.shields.io/github/stars/apify/agent-skills?style=flat-square&label=) |
| [Kotlin/kotlin-agent-skills](https://github.com/Kotlin/kotlin-agent-skills) | JetBrains' skills for Kotlin projects. | ![](https://img.shields.io/github/stars/Kotlin/kotlin-agent-skills?style=flat-square&label=) |
| [callstackincubator/agent-skills](https://github.com/callstackincubator/agent-skills) | React Native skills from Callstack. | ![](https://img.shields.io/github/stars/callstackincubator/agent-skills?style=flat-square&label=) |
| [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | Agent skills published by Jane Street. | ![](https://img.shields.io/github/stars/janestreet/agent_skills?style=flat-square&label=) |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | Google's plugin for designing and reviewing software with agents. | ![](https://img.shields.io/github/stars/google/elephant-goldfish-model?style=flat-square&label=) |
| [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) | Every's Compound Engineering plugin: plan, build, review, and make each cycle improve the next. | ![](https://img.shields.io/github/stars/EveryInc/compound-engineering-plugin?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="plugin-marketplaces"></a>

## 🛒 Plugin Marketplaces

Add once with `/plugin marketplace add <owner>/<repo>`, then install plugins from inside Claude Code.

| Repository | What it does | Stars |
|---|---|---|
| [wshobson/agents](https://github.com/wshobson/agents) | Huge marketplace of plugins, subagents, skills and commands, generated for several coding agents. | ![](https://img.shields.io/github/stars/wshobson/agents?style=flat-square&label=) |
| [obra/superpowers-marketplace](https://github.com/obra/superpowers-marketplace) | Curated marketplace around the Superpowers skills framework. | ![](https://img.shields.io/github/stars/obra/superpowers-marketplace?style=flat-square&label=) |
| [ccplugins/awesome-claude-code-plugins](https://github.com/ccplugins/awesome-claude-code-plugins) | Slash commands, subagents, MCP servers and hooks as installable plugins. | ![](https://img.shields.io/github/stars/ccplugins/awesome-claude-code-plugins?style=flat-square&label=) |
| [ananddtyagi/cc-marketplace](https://github.com/ananddtyagi/cc-marketplace) | Community marketplace of Claude Code plugins. | ![](https://img.shields.io/github/stars/ananddtyagi/cc-marketplace?style=flat-square&label=) |
| [jeremylongshore/claude-code-plugins-plus-skills](https://github.com/jeremylongshore/claude-code-plugins-plus-skills) | Large plugin marketplace and learning hub with a web browser at tonsofskills.com. | ![](https://img.shields.io/github/stars/jeremylongshore/claude-code-plugins-plus-skills?style=flat-square&label=) |
| [EricGrill/agents-skills-plugins](https://github.com/EricGrill/agents-skills-plugins) | Aggregates plugins from many authors into one marketplace. | ![](https://img.shields.io/github/stars/EricGrill/agents-skills-plugins?style=flat-square&label=) |
| [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | Registry and CLI for agents, commands, skills, hooks, MCPs and settings. | ![](https://img.shields.io/github/stars/davila7/claude-code-templates?style=flat-square&label=) |
| [davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude) | One hub to find skills, agents, commands, hooks and marketplaces. | ![](https://img.shields.io/github/stars/davepoon/buildwithclaude?style=flat-square&label=) |
| [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) | Agents, skills, commands, plugins, hooks and MCP configs in one toolkit. | ![](https://img.shields.io/github/stars/rohitg00/awesome-claude-code-toolkit?style=flat-square&label=) |
| [agent-sh/agentsys](https://github.com/agent-sh/agentsys) | Plugins, agents and skills that automate everything around writing code. | ![](https://img.shields.io/github/stars/agent-sh/agentsys?style=flat-square&label=) |
| [numman-ali/n-skills](https://github.com/numman-ali/n-skills) | Curated plugin marketplace that works with Claude Code and Codex. | ![](https://img.shields.io/github/stars/numman-ali/n-skills?style=flat-square&label=) |
| [fivetaku/gptaku_plugins](https://github.com/fivetaku/gptaku_plugins) | Marketplace aimed at people becoming AI-native. | ![](https://img.shields.io/github/stars/fivetaku/gptaku_plugins?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="engineering-workflow-skills"></a>

## ⚙️ Engineering Workflow Skills

Make Claude plan, test, debug and ship like a senior engineer.

| Repository | What it does | Stars |
|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | The most popular skills framework: brainstorming, planning, TDD, debugging and subagent-driven development. | ![](https://img.shields.io/github/stars/obra/superpowers?style=flat-square&label=) |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Matt Pocock's everyday coding skills, straight from his own setup. | ![](https://img.shields.io/github/stars/mattpocock/skills?style=flat-square&label=) |
| [garrytan/gstack](https://github.com/garrytan/gstack) | Garry Tan's Claude Code setup: tools acting as CEO, designer, eng manager and QA. | ![](https://img.shields.io/github/stars/garrytan/gstack?style=flat-square&label=) |
| [t3dotgg/tstack](https://github.com/t3dotgg/tstack) | Theo's (t3.gg) everyday agent skills. | ![](https://img.shields.io/github/stars/t3dotgg/tstack?style=flat-square&label=) |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Talks in terse "caveman" style plus a local proxy to cut token use sharply. | ![](https://img.shields.io/github/stars/JuliusBrussee/caveman?style=flat-square&label=) |
| [openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc) | Use OpenAI Codex from inside Claude Code to review code or delegate tasks. | ![](https://img.shields.io/github/stars/openai/codex-plugin-cc?style=flat-square&label=) |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Production-grade engineering skills by Addy Osmani. | ![](https://img.shields.io/github/stars/addyosmani/agent-skills?style=flat-square&label=) |
| [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | A single CLAUDE.md built from Andrej Karpathy's notes on LLM coding pitfalls. | ![](https://img.shields.io/github/stars/multica-ai/andrej-karpathy-skills?style=flat-square&label=) |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | "Lazy senior dev" mode: the smallest change that fully solves the task. | ![](https://img.shields.io/github/stars/DietrichGebert/ponytail?style=flat-square&label=) |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | Harness optimization system: skills, instincts, memory and security for Claude Code. | ![](https://img.shields.io/github/stars/affaan-m/ECC?style=flat-square&label=) |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | Persistent markdown planning that survives /clear and compaction. | ![](https://img.shields.io/github/stars/OthmanAdi/planning-with-files?style=flat-square&label=) |
| [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills) | 70+ full-stack developer skills across many frameworks. | ![](https://img.shields.io/github/stars/Jeffallan/claude-skills?style=flat-square&label=) |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | 400+ skills spanning engineering, product, marketing, compliance and ops. | ![](https://img.shields.io/github/stars/alirezarezvani/claude-skills?style=flat-square&label=) |
| [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | Skills for context engineering and multi-agent architectures. | ![](https://img.shields.io/github/stars/muratcankoylan/Agent-Skills-for-Context-Engineering?style=flat-square&label=) |
| [revfactory/harness](https://github.com/revfactory/harness) | Meta-skill that designs domain-specific agent teams and their skills. | ![](https://img.shields.io/github/stars/revfactory/harness?style=flat-square&label=) |
| [rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow) | Self-correcting memory, worktrees and agent teams with battle-tested skills. | ![](https://img.shields.io/github/stars/rohitg00/pro-workflow?style=flat-square&label=) |
| [CloudAI-X/claude-workflow-v2](https://github.com/CloudAI-X/claude-workflow-v2) | Universal workflow plugin with agents, skills, hooks and commands. | ![](https://img.shields.io/github/stars/CloudAI-X/claude-workflow-v2?style=flat-square&label=) |
| [nyldn/claude-octopus](https://github.com/nyldn/claude-octopus) | Runs several models on one task and surfaces where they disagree. | ![](https://img.shields.io/github/stars/nyldn/claude-octopus?style=flat-square&label=) |
| [gemini-cli-extensions/conductor](https://github.com/gemini-cli-extensions/conductor) | Spec-driven development: specify, plan and implement features. | ![](https://img.shields.io/github/stars/gemini-cli-extensions/conductor?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="codebase-understanding"></a>

## 🗺️ Codebase Understanding

| Repository | What it does | Stars |
|---|---|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Turns a codebase, docs and schemas into a queryable knowledge graph. | ![](https://img.shields.io/github/stars/Graphify-Labs/graphify?style=flat-square&label=) |
| [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) | Interactive knowledge graph of any codebase you can explore and question. | ![](https://img.shields.io/github/stars/Egonex-AI/Understand-Anything?style=flat-square&label=) |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | Turns ideas, plans or code into interactive architecture diagrams. | ![](https://img.shields.io/github/stars/tt-a1i/archify?style=flat-square&label=) |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | Plain-English interactive map of how your app fits together. | ![](https://img.shields.io/github/stars/haydenschmitty/floorplan?style=flat-square&label=) |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | Profiles your app and ports only the hot paths to Rust, with equivalence checks. | ![](https://img.shields.io/github/stars/EL4CTEO/fast-anything?style=flat-square&label=) |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | Reverse-engineer, rebuild and improve any app. | ![](https://img.shields.io/github/stars/Jakeschincariol/replica-skill?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="memory-context"></a>

## 🧠 Memory & Context

| Repository | What it does | Stars |
|---|---|---|
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | Persistent memory across sessions: captures, compresses and re-injects context. | ![](https://img.shields.io/github/stars/thedotmack/claude-mem?style=flat-square&label=) |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | Keeps bulky tool output out of the context window via a local sandbox and search. | ![](https://img.shields.io/github/stars/mksglu/context-mode?style=flat-square&label=) |
| [zilliztech/memsearch](https://github.com/zilliztech/memsearch) | Unified long-term memory for agents backed by Markdown and Milvus. | ![](https://img.shields.io/github/stars/zilliztech/memsearch?style=flat-square&label=) |
| [agenticnotetaking/arscontexta](https://github.com/agenticnotetaking/arscontexta) | Builds a personal second brain as markdown files from conversation. | ![](https://img.shields.io/github/stars/agenticnotetaking/arscontexta?style=flat-square&label=) |
| [tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction) | Replaces compaction summaries with scored keep/drop decisions on tool calls. | ![](https://img.shields.io/github/stars/tamaratran/fast-jev-compaction?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="claude-code-qualityoflife-plugins"></a>

## 🧰 Claude Code Quality-of-Life Plugins

| Repository | What it does | Stars |
|---|---|---|
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) | Status HUD: context usage, active tools, running agents and todo progress. | ![](https://img.shields.io/github/stars/jarrodwatts/claude-hud?style=flat-square&label=) |
| [kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net) | Blocks destructive git and filesystem commands before they run. | ![](https://img.shields.io/github/stars/kenryu42/cc-safety-net?style=flat-square&label=) |
| [ZeframLou/call-me](https://github.com/ZeframLou/call-me) | Lets Claude Code call you on the phone when it needs you. | ![](https://img.shields.io/github/stars/ZeframLou/call-me?style=flat-square&label=) |
| [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | Puts the answer first. ADHD-friendly output. | ![](https://img.shields.io/github/stars/ayghri/i-have-adhd?style=flat-square&label=) |
| [zenbu-labs/terminal-browser](https://github.com/zenbu-labs/terminal-browser) | A real browser inside your terminal. | ![](https://img.shields.io/github/stars/zenbu-labs/terminal-browser?style=flat-square&label=) |
| [jordanrendric/claude-video-vision](https://github.com/jordanrendric/claude-video-vision) | Lets Claude watch and understand videos via frames and audio. | ![](https://img.shields.io/github/stars/jordanrendric/claude-video-vision?style=flat-square&label=) |
| [nykooi1/vibe-wise](https://github.com/nykooi1/vibe-wise) | Teaches you how to build while the AI writes the code. | ![](https://img.shields.io/github/stars/nykooi1/vibe-wise?style=flat-square&label=) |
| [YishenTu/claudian](https://github.com/YishenTu/claudian) | Embeds Claude Code in Obsidian as a vault collaborator. | ![](https://img.shields.io/github/stars/YishenTu/claudian?style=flat-square&label=) |
| [viticci/shortcuts-playground-plugin](https://github.com/viticci/shortcuts-playground-plugin) | Build, validate and remix Apple Shortcuts in natural language. | ![](https://img.shields.io/github/stars/viticci/shortcuts-playground-plugin?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="design-frontend"></a>

## 🎨 Design & Frontend

| Repository | What it does | Stars |
|---|---|---|
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | Anti-AI-slop design skill for pages that look designed, not generated. | ![](https://img.shields.io/github/stars/Nutlope/hallmark?style=flat-square&label=) |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Design intelligence for professional UI/UX on web and mobile. | ![](https://img.shields.io/github/stars/nextlevelbuilder/ui-ux-pro-max-skill?style=flat-square&label=) |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | Gives agents taste: art direction, references and a browser check against generic pages. | ![](https://img.shields.io/github/stars/Leonxlnx/taste-skill?style=flat-square&label=) |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | Beautiful web slide decks built with frontend skills. | ![](https://img.shields.io/github/stars/zarazhangrui/frontend-slides?style=flat-square&label=) |
| [Motionsites-AI/claude-skill](https://github.com/Motionsites-AI/claude-skill) | Cinematic, award-style landing pages. | ![](https://img.shields.io/github/stars/Motionsites-AI/claude-skill?style=flat-square&label=) |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | Clone any website's look with one command. | ![](https://img.shields.io/github/stars/JCodesMore/ai-website-cloner-template?style=flat-square&label=) |
| [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills) | Lighthouse and Core Web Vitals optimization skills. | ![](https://img.shields.io/github/stars/addyosmani/web-quality-skills?style=flat-square&label=) |
| [heydamir/unslop](https://github.com/heydamir/unslop) | Turns vibecoded, AI-looking UI into a designed interface. | ![](https://img.shields.io/github/stars/heydamir/unslop?style=flat-square&label=) |
| [nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft) | Premium scroll-driven, immersive websites. | ![](https://img.shields.io/github/stars/nateherkai/scroll-craft?style=flat-square&label=) |
| [Manavarya09/design-extract](https://github.com/Manavarya09/design-extract) | Extracts any website's design system into tokens with one command. | ![](https://img.shields.io/github/stars/Manavarya09/design-extract?style=flat-square&label=) |
| [plugin87/ux-ui-agent-skills](https://github.com/plugin87/ux-ui-agent-skills) | Design-system skills with tokens, WCAG checks and build gates. | ![](https://img.shields.io/github/stars/plugin87/ux-ui-agent-skills?style=flat-square&label=) |
| [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) | HTML-native design: prototypes, slides, infographics and animations. | ![](https://img.shields.io/github/stars/alchaincyf/huashu-design?style=flat-square&label=) |
| [wilwaldon/Claude-Code-Frontend-Design-Toolkit](https://github.com/wilwaldon/Claude-Code-Frontend-Design-Toolkit) | Roundup of skills, plugins and MCPs for better-looking frontends. | ![](https://img.shields.io/github/stars/wilwaldon/Claude-Code-Frontend-Design-Toolkit?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="video-animation-3d"></a>

## 🎬 Video, Animation & 3D

| Repository | What it does | Stars |
|---|---|---|
| [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | Cinematic product promo videos with Remotion. | ![](https://img.shields.io/github/stars/Vincentwei1021/video-shotcraft?style=flat-square&label=) |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | Agentic video production: 12 pipelines and 700+ skill files. | ![](https://img.shields.io/github/stars/OpenMontageInc/OpenMontage?style=flat-square&label=) |
| [latent-spaces/brag](https://github.com/latent-spaces/brag) | One command turns your project into a short launch video. | ![](https://img.shields.io/github/stars/latent-spaces/brag?style=flat-square&label=) |
| [mromidev/claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) | Animated story shorts with three.js and Remotion. | ![](https://img.shields.io/github/stars/mromidev/claude-animated-shorts?style=flat-square&label=) |
| [elvarofficial/teardown](https://github.com/elvarofficial/teardown) | Turns any machine into a 3D simulator you can take apart. | ![](https://img.shields.io/github/stars/elvarofficial/teardown?style=flat-square&label=) |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 99 film styles made in code, plus a way to make your own. | ![](https://img.shields.io/github/stars/lemomo-ai/lemo-opuscar?style=flat-square&label=) |
| [cth9191/animate](https://github.com/cth9191/animate) | Procedural canvas animation with storyboard check-ins. | ![](https://img.shields.io/github/stars/cth9191/animate?style=flat-square&label=) |
| [kaomei/stickman-video-director](https://github.com/kaomei/stickman-video-director) | Turns scripts into animated stickman videos for YouTube and Shorts. | ![](https://img.shields.io/github/stars/kaomei/stickman-video-director?style=flat-square&label=) |
| [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) | 244 pixel-art effects and a skill to make more. | ![](https://img.shields.io/github/stars/patch-gg/pixelfx?style=flat-square&label=) |
| [viettranx/3dviz-pro-max](https://github.com/viettranx/3dviz-pro-max) | Creative 3D scenes with Three.js and Blender. | ![](https://img.shields.io/github/stars/viettranx/3dviz-pro-max?style=flat-square&label=) |
| [scottstts/Threejs-Awesome-Graphics-Agent-Skills](https://github.com/scottstts/Threejs-Awesome-Graphics-Agent-Skills) | Three.js skills for great-looking scenes and games. | ![](https://img.shields.io/github/stars/scottstts/Threejs-Awesome-Graphics-Agent-Skills?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="marketing-seo-growth"></a>

## 📈 Marketing, SEO & Growth

| Repository | What it does | Stars |
|---|---|---|
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | CRO, copywriting, SEO, analytics and growth engineering skills. | ![](https://img.shields.io/github/stars/coreyhaines31/marketingskills?style=flat-square&label=) |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | Full SEO toolkit: technical SEO, schema, GEO/AEO, backlinks and local SEO. | ![](https://img.shields.io/github/stars/AgriciDaniel/claude-seo?style=flat-square&label=) |
| [AgriciDaniel/claude-ads](https://github.com/AgriciDaniel/claude-ads) | Paid-media audits across Google, Meta, LinkedIn, TikTok and more. | ![](https://img.shields.io/github/stars/AgriciDaniel/claude-ads?style=flat-square&label=) |
| [zubair-trabzada/geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) | GEO-first SEO: optimize for AI search engines. | ![](https://img.shields.io/github/stars/zubair-trabzada/geo-seo-claude?style=flat-square&label=) |
| [Ryze-AI-Adgent/open-seo-mcp-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-skills) | SEO MCP server and skills on your real GSC/GA4 data. | ![](https://img.shields.io/github/stars/Ryze-AI-Adgent/open-seo-mcp-skills?style=flat-square&label=) |
| [nowork-studio/notfair-plugin](https://github.com/nowork-studio/notfair-plugin) | SEO, GEO and ads skills for agents. | ![](https://img.shields.io/github/stars/nowork-studio/notfair-plugin?style=flat-square&label=) |
| [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) | Skills for running an Instagram account: Reels hooks, captions and research. | ![](https://img.shields.io/github/stars/Jakeschincariol/instagram-agent-skill?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="career-job-search"></a>

## 💼 Career & Job Search

| Repository | What it does | Stars |
|---|---|---|
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | Scans job boards, scores roles against your CV, tailors resumes and cover letters, tracks applications. | ![](https://img.shields.io/github/stars/career-ops-hq/career-ops?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="research-science"></a>

## 🔬 Research & Science

| Repository | What it does | Stars |
|---|---|---|
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 177 validated skills and 100+ databases for biology, chemistry and medicine. | ![](https://img.shields.io/github/stars/K-Dense-AI/scientific-agent-skills?style=flat-square&label=) |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | Research → write → review → revise pipeline for academic work. | ![](https://img.shields.io/github/stars/Imbad0202/academic-research-skills?style=flat-square&label=) |
| [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) | AI research and ML engineering skills (training, serving, evals). | ![](https://img.shields.io/github/stars/Orchestra-Research/AI-Research-SKILLs?style=flat-square&label=) |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | Markdown-only skills for autonomous ML research loops. | ![](https://img.shields.io/github/stars/wanshuiyin/Auto-claude-code-research-in-sleep?style=flat-square&label=) |
| [Master-cai/Research-Paper-Writing-Skills](https://github.com/Master-cai/Research-Paper-Writing-Skills) | ML/CV/NLP paper-writing skills. | ![](https://img.shields.io/github/stars/Master-cai/Research-Paper-Writing-Skills?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="security-defensive"></a>

## 🛡️ Security (Defensive)

| Repository | What it does | Stars |
|---|---|---|
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | Scans skills for prompt injection, exfiltration and supply-chain risks before you install them. | ![](https://img.shields.io/github/stars/NVIDIA/SkillSpector?style=flat-square&label=) |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 800+ security skills mapped to MITRE ATT&CK and NIST CSF. | ![](https://img.shields.io/github/stars/mukul975/Anthropic-Cybersecurity-Skills?style=flat-square&label=) |
| [BagelHole/DevOps-Security-Agent-Skills](https://github.com/BagelHole/DevOps-Security-Agent-Skills) | DevOps, infra hardening and compliance (SOC2/ISO27001) skills. | ![](https://img.shields.io/github/stars/BagelHole/DevOps-Security-Agent-Skills?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="cloud-devops"></a>

## ☁️ Cloud & DevOps

| Repository | What it does | Stars |
|---|---|---|
| [itsmostafa/aws-agent-skills](https://github.com/itsmostafa/aws-agent-skills) | AWS skills for agents. | ![](https://img.shields.io/github/stars/itsmostafa/aws-agent-skills?style=flat-square&label=) |
| [data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development) | Power BI and Microsoft Fabric skills, agents and hooks. | ![](https://img.shields.io/github/stars/data-goblin/power-bi-agentic-development?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="mobile"></a>

## 📱 Mobile

| Repository | What it does | Stars |
|---|---|---|
| [twostraws/Swift-Agent-Skills](https://github.com/twostraws/Swift-Agent-Skills) | Curated Swift and Apple-platform skills by Paul Hudson. | ![](https://img.shields.io/github/stars/twostraws/Swift-Agent-Skills?style=flat-square&label=) |
| [new-silvermoon/awesome-android-agent-skills](https://github.com/new-silvermoon/awesome-android-agent-skills) | Modern Android: Kotlin and Jetpack Compose. | ![](https://img.shields.io/github/stars/new-silvermoon/awesome-android-agent-skills?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="game-development"></a>

## 🎮 Game Development

| Repository | What it does | Stars |
|---|---|---|
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | Turns Claude Code into a game studio with 49 agents and 75 skills. | ![](https://img.shields.io/github/stars/Donchitos/Claude-Code-Game-Studios?style=flat-square&label=) |
| [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 79 game-dev skills for Godot, Unity, Unreal, Roblox and more. | ![](https://img.shields.io/github/stars/gamedev-skills/awesome-gamedev-agent-skills?style=flat-square&label=) |
| [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder) | Skills and tools for modding PC games you own. | ![](https://img.shields.io/github/stars/rehan-remade/universal-modder?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="finance-trading"></a>

## 💹 Finance & Trading

| Repository | What it does | Stars |
|---|---|---|
| [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | Market analysis, charting, screeners and strategy development. | ![](https://img.shields.io/github/stars/tradermonty/claude-trading-skills?style=flat-square&label=) |
| [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill) | Chart scanning, news tracking and backtesting skills. | ![](https://img.shields.io/github/stars/Jakeschincariol/day-trader-skill?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="writing-docs-productivity"></a>

## 📝 Writing, Docs & Productivity

| Repository | What it does | Stars |
|---|---|---|
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | Local AI office suite plus a skill to create real .docx/.xlsx/.pptx files. | ![](https://img.shields.io/github/stars/genspark-ai/genoffice?style=flat-square&label=) |
| [blader/humanizer](https://github.com/blader/humanizer) | Removes the tell-tale signs of AI-generated writing. | ![](https://img.shields.io/github/stars/blader/humanizer?style=flat-square&label=) |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | Official Obsidian skills: Markdown, Bases and JSON Canvas. | ![](https://img.shields.io/github/stars/obsidianmd/obsidian-skills?style=flat-square&label=) |
| [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) | Popular content-creation skill collection. | ![](https://img.shields.io/github/stars/JimLiu/baoyu-skills?style=flat-square&label=) |
| [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill) | Distills how a person thinks into a reusable skill. | ![](https://img.shields.io/github/stars/alchaincyf/nuwa-skill?style=flat-square&label=) |
| [titanwings/distilly](https://github.com/titanwings/distilly) | Distill a colleague's way of working into a skill. | ![](https://img.shields.io/github/stars/titanwings/distilly?style=flat-square&label=) |
| [nidhinjs/prompt-master](https://github.com/nidhinjs/prompt-master) | Writes accurate prompts for any AI tool. | ![](https://img.shields.io/github/stars/nidhinjs/prompt-master?style=flat-square&label=) |
| [Nanako0129/sepia](https://github.com/Nanako0129/sepia) | De-AI writing skill for fiction and professional prose. | ![](https://img.shields.io/github/stars/Nanako0129/sepia?style=flat-square&label=) |
| [teng-lin/notebooklm-py](https://github.com/teng-lin/notebooklm-py) | Programmatic NotebookLM access as a skill. | ![](https://img.shields.io/github/stars/teng-lin/notebooklm-py?style=flat-square&label=) |
| [GarethManning/education-agent-skills](https://github.com/GarethManning/education-agent-skills) | 165 evidence-based skills for teachers and EdTech builders. | ![](https://img.shields.io/github/stars/GarethManning/education-agent-skills?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="build-manage-your-own-skills"></a>

## 🏗️ Build & Manage Your Own Skills

| Repository | What it does | Stars |
|---|---|---|
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) | Converts docs sites, GitHub repos and PDFs into skills. | ![](https://img.shields.io/github/stars/yusufkaraaslan/Skill_Seekers?style=flat-square&label=) |
| [microsoft/SkillOpt](https://github.com/microsoft/SkillOpt) | Microsoft's optimizer that trains and improves SKILL.md files. | ![](https://img.shields.io/github/stars/microsoft/SkillOpt?style=flat-square&label=) |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | Turns a technical book PDF into a Claude Code skill. | ![](https://img.shields.io/github/stars/virgiliojr94/book-to-skill?style=flat-square&label=) |
| [MoizIbnYousaf/ai-agent-skills](https://github.com/MoizIbnYousaf/ai-agent-skills) | Universal skill installer for 12+ agent runtimes. | ![](https://img.shields.io/github/stars/MoizIbnYousaf/ai-agent-skills?style=flat-square&label=) |
| [FrancyJGLisboa/agent-skills-platform](https://github.com/FrancyJGLisboa/agent-skills-platform) | Build, test, version and distribute skills through your own marketplace. | ![](https://img.shields.io/github/stars/FrancyJGLisboa/agent-skills-platform?style=flat-square&label=) |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) | Validated, security-checked skill registry. | ![](https://img.shields.io/github/stars/tech-leads-club/agent-skills?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="learning-resources"></a>

## 📚 Learning Resources

| Repository | What it does | Stars |
|---|---|---|
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) | 45+ practical Claude Code tips, plus a dx plugin. | ![](https://img.shields.io/github/stars/ykdojo/claude-code-tips?style=flat-square&label=) |
| [diet103/claude-code-infrastructure-showcase](https://github.com/diet103/claude-code-infrastructure-showcase) | Real-world example of skill auto-activation, hooks and agents. | ![](https://img.shields.io/github/stars/diet103/claude-code-infrastructure-showcase?style=flat-square&label=) |
| [https-deeplearning-ai/sc-agent-skills-files](https://github.com/https-deeplearning-ai/sc-agent-skills-files) | Course files for DeepLearning.AI's Agent Skills with Anthropic. | ![](https://img.shields.io/github/stars/https-deeplearning-ai/sc-agent-skills-files?style=flat-square&label=) |

[⬆ back to top](#top)

<a id="other-awesome-lists"></a>

## 🌟 Other Awesome Lists

Big directories worth bookmarking.

| Repository | What it does | Stars |
|---|---|---|
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | Huge curated list of Claude skills and app integrations. | ![](https://img.shields.io/github/stars/ComposioHQ/awesome-claude-skills?style=flat-square&label=) |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | The classic guide to the Claude Code ecosystem. | ![](https://img.shields.io/github/stars/hesreallyhim/awesome-claude-code?style=flat-square&label=) |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | 1000+ skills from official dev teams and the community. | ![](https://img.shields.io/github/stars/VoltAgent/awesome-agent-skills?style=flat-square&label=) |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 3,000+ installable skills with a local catalog CLI. | ![](https://img.shields.io/github/stars/sickn33/agentic-awesome-skills?style=flat-square&label=) |
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | Curated Claude Skills list focused on Claude Code. | ![](https://img.shields.io/github/stars/travisvn/awesome-claude-skills?style=flat-square&label=) |
| [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) | Categorized list of Claude Skills. | ![](https://img.shields.io/github/stars/BehiSecc/awesome-claude-skills?style=flat-square&label=) |
| [composio-community/awesome-claude-plugins](https://github.com/composio-community/awesome-claude-plugins) | Curated list of Claude Code plugins. | ![](https://img.shields.io/github/stars/composio-community/awesome-claude-plugins?style=flat-square&label=) |
| [quemsah/awesome-claude-plugins](https://github.com/quemsah/awesome-claude-plugins) | Auto-crawled index of plugins with adoption metrics. | ![](https://img.shields.io/github/stars/quemsah/awesome-claude-plugins?style=flat-square&label=) |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | Tutorials, guides and skill directories. | ![](https://img.shields.io/github/stars/heilcheng/awesome-agent-skills?style=flat-square&label=) |
| [hashgraph-online/awesome-ai-plugins](https://github.com/hashgraph-online/awesome-ai-plugins) | Plugins across Claude Code, Codex, Gemini and more. | ![](https://img.shields.io/github/stars/hashgraph-online/awesome-ai-plugins?style=flat-square&label=) |

[⬆ back to top](#top)

## 🤝 Contributing

Found a great skill or plugin? Open a PR. Read [CONTRIBUTING.md](CONTRIBUTING.md) first — it takes one minute.

## 💙 Maintained by

[Avinash Singh](https://github.com/avinash201199) · [X / Twitter](https://x.com/AvinashSingh_20) · Founder of [Let's Code](https://lets-code.co.in) — free placement prep for 100K+ engineers.

If this list saved you time, **⭐ star the repo** so more developers find it.

## 📄 License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

To the extent possible under law, the maintainer has waived all copyright to this list. Each linked project keeps its own license.
