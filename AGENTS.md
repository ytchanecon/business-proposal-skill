# AGENTS.md - Academic Paper Writing Workflow

**Project:** Research Paper Development  
**Workflow:** OpenCode Academic Template  
**Branch:** main

---

## Core Principles

1. **Plan first** - Use todo lists and plan mode before non-trivial tasks; save plans to `quality_reports/plans/`
2. **Verify after** - Compile/render and confirm output at the end of every task
3. **Single source of truth** - Source `.tex` or `.md` is authoritative; derived formats follow from it
4. **Quality gates** - Nothing ships below 80/100 score
5. **[LEARN] tags** - When corrected, save `[LEARN:category] wrong → right` to MEMORY.md

---

## Folder Structure

```
.
├── AGENTS.md                    # This file - project constitution
├── opencode.json               # OpenCode configuration
├── .opencode/                  # Agents, commands, rules
│   ├── agents/                 # Specialized reviewer agents
│   ├── commands/               # Reusable workflow commands
│   └── rules/                  # Auto-loading rules
├── sections/                    # Paper sections (.tex or .md)
├── figures/                     # Generated figures
├── bibliography.bib            # Centralized bibliography
├── quality_reports/            # Plans, session logs, merge reports
│   ├── plans/                  # Saved plans
│   ├── session_logs/           # Session logs
│   └── merges/                 # Merge reports
└── templates/                  # Session log, quality report templates
```

---

## Commands

```bash
# LaTeX compilation (3-pass for bibliography)
cd sections && xelatex -interaction=nonstopmode file.tex
bibtex file
xelatex -interaction=nonstopmode file.tex
xelatex -interaction=nonstopmode file.tex

# Quarto render
quarto render paper.qmd
```

---

## Quality Thresholds

| Score | Gate | Meaning | Action |
|-------|------|---------|--------|
| 80+ | Commit | Good enough to save | `git commit` allowed |
| 90+ | PR | Ready for submission | Prepare for submission |
| 95+ | Excellence | Aspirational | Exceptional quality |

---

## Available Commands

| Command | What It Does |
|---------|-------------|
| `/lit-review [topic]` | Literature search + synthesis |
| `/research-ideation [topic]` | Research questions + strategies |
| `/review-paper [file]` | Manuscript review |
| `/proofread [file]` | Grammar/typo check |
| `/data-analysis [dataset]` | End-to-end Python analysis |

---

## Available Agents

Call agents with `@agent-name`:

| Agent | Specialty |
|-------|-----------|
| `@proofreader` | Grammar, typos, overflow, consistency |
| `@domain-reviewer` | Field-specific substance review |
| `@pedagogy-reviewer` | Narrative, notation, pacing |
| `@slide-auditor` | Visual layout, spacing |
| `@verifier` | Compilation, rendering checks |
| `@python-reviewer` | Python code quality |

---

## Workflow Patterns

### 1. Plan-First Development

For any non-trivial task:
1. Create a todo list
2. Break down the task into specific steps
3. Get user approval on the plan
4. Execute step by step
5. Verify at each checkpoint

### 2. Contractor Mode

Once plan is approved:
1. Implement the steps
2. Verify compilation/rendering
3. Run appropriate review agents
4. Apply fixes
5. Re-verify
6. Score against quality gates
7. Report summary

### 3. Quality Assurance

Before completing any task:
- Check compilation/rendering works
- Run proofreader for text files
- Verify quality score >= 80
- Update session log

---

## Customization

### For LaTeX Papers:
- Add custom environments to preamble
- Configure citation style in bibliography setup

### For Markdown/Quarto Papers:
- Use Quarto YAML header for metadata
- Configure output formats (PDF, HTML, DOCX)

### For Your Domain:
- Customize `.opencode/agents/domain-reviewer.md`
- Add field-specific checks
- Configure notation registry

---

## Current Project State

| Section | Status | Key Content |
|---------|--------|-------------|
| 1: Introduction | Planned | Setup and motivation |
| 2: Literature Review | Planned | Related work |
| 3: Methods | Planned | Methodology |
| 4: Results | Planned | Findings |
| 5: Discussion | Planned | Implications |
| 6: Conclusion | Planned | Summary |

---

## Memory

See `MEMORY.md` for:
- Project facts and configurations
- [LEARN] tags from corrections
- Notation registry
- Approved design decisions
