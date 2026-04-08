# Business Proposal & Academic Project Assistant (商业计划书与学术大创助手)

[![OpenCode Skill](https://img.shields.io/badge/OpenCode-Skill-blue.svg)](https://opencode.ai)

> A powerful AI-driven workflow skill designed for crafting, reviewing, and refining **Business Proposals (商业计划书)**, **Innovation Projects (大创项目)**, and **Academic Papers**.

This skill provides a structured set of specialized agents and commands to automate market research, proposal drafting, slide generation, and expert review using a "Plan-First" workflow.

## 🌟 Features / 核心功能

- **Market Research & Ideation**: Automated competitor analysis and brainstorming for project ideas.
- **Proposal Generation**: Draft business proposals section by section with an expert "Red-Blue Team" iterative loop.
- **Slide Generation (Pitch Deck)**: Extract core logic from proposals to automatically generate standalone HTML slides.
- **Expert Review Loop**: Dedicated specialized agents (e.g., `@project-reviewer`, `@proofreader`, `@slide-auditor`) for rigorous quality gates.
- **Scoring & Verification**: Built-in verification protocols and scoring rubrics for business plans and applications.

## 🤖 Available Agents / 内置专家助手

- `@project-reviewer`: 专家评审 - Scrutinizes innovation, feasibility, business models, and pain points.
- `@proofreader`: 校对助手 - Checks grammar, tone, and ensures professional business language.
- `@slide-auditor`: 视觉审查 - Audits presentation layouts, spacing, and visual quality.
- `@verifier`: 物理验证 - Compiles files and tests code/layout build status.

## 🛠️ Commands / 快捷命令

- `/market-research`: Conduct structured market research & competitor analysis (市场调研与竞品分析)
- `/project-ideation`: Generate project ideas and lean canvas (大创项目创意与选题)
- `/generate-outline`: Create project outlines with expert iteration (生成项目大纲并迭代)
- `/draft-proposal`: Draft proposal section by section (逐节生成商业计划书正文)
- `/revise-proposal`: Revise drafts using an expert loop (专家级评审并生成修订稿)
- `/generate-slides`: Generate standalone HTML pitch slides (自动生成路演 PPT)
- `/review-application`: Score and review applications (商业计划书/大创申报书评审打分)
- `/proofread`: Typos and formatting check (排版与语病校对)

## 📂 Project Structure / 目录结构

```text
.
├── .opencode/                  # Agents, commands, rules configurations
│   ├── agents/                 # Specialized reviewer agents (md prompts)
│   ├── commands/               # Reusable workflow commands
│   └── rules/                  # Auto-loading rules for the project
├── AGENTS.md                   # Project constitution and workflow rules
├── MEMORY.md                   # AI memory for learning and corrections
├── opencode.json               # OpenCode Skill configuration file
└── quality_reports/            # Output folder for plans, logs, and reports
```

## 🚀 Usage / 如何使用

1. Install this skill in your OpenCode-compatible IDE or workspace.
2. Initialize your workspace by invoking any command like `/project-ideation [your topic]`.
3. Follow the generated plan, using `@agent-name` to request specific expert reviews before finalizing documents.
4. Export your final proposals and slides!

---
*Generated and structured for academic and business excellence.*
