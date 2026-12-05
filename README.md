# `nsfc-humanizer`

An open-source Agent Skill for **NSFC (National Natural Science Foundation of China / 国自然) grant writing** and **bilingual (Chinese / English) academic manuscript de-AI-ification & polishing**.

Designed for **Antigravity**, **Claude Code**, **Cursor**, **Codex**, and any `SKILL.md`-compatible AI agent.

## Features

- **Dual-Mode Academic Engine**:
  - **Mode A (NSFC Grant Proposals)**: Built-in reviewer 5-question audit, pseudo-innovation detector, 8 fatal-flaw redlines, and anonymized fill-in templates for Title (~25 chars), Chinese & English Abstracts (6-element framework), Rationale (`1.1–1.3`), 5-Step Closed-Loop Hypothesis, Research Contents/Objectives/Key Problems, Research Plan, Feasibility (3-pillar), Features & Innovations (reviewer-quotable style), and Publication-Grade Preliminary Data.
  - **Mode B (Chinese & English Academic Papers / Rebuttals)**: Strips formulaic AI clichés, inflated significance hype, over-claiming verbs, em-dash overuse, mechanical triads, and uniform sentence rhythm while preserving scholarly voice.
- **Strict Factual & Citation Integrity**: Never invents, modifies, or drops numbers, statistical tests, gene/protein names, or citations.
- **Zero-Dependency Mechanical Auditor (`scripts/academic_audit.py`)**: Automatically diffs numbers & citations between original and revised drafts and flags remaining Chinese/English AI patterns and flat sentence rhythm.

## Directory Structure

```text
nsfc-humanizer/
├── SKILL.md                           # Main skill specification & 4-step workflow
├── references/
│   ├── nsfc-grant-playbook.md         # NSFC methodology, redlines & anonymized templates
│   └── de-ai-rules-bilingual.md       # Chinese & English academic de-AI rules
├── scripts/
│   └── academic_audit.py              # Zero-dependency Python 3 mechanical checker
├── LICENSE                            # MIT License
└── README.md
```

## Installation

### Antigravity (Global)
Copy this folder into `~/.gemini/config/skills/nsfc-humanizer/`:

```bash
git clone https://github.com/Dr-Lay/nsfc-humanizer.git ~/.gemini/config/skills/nsfc-humanizer
```

### Claude Code / Cursor / Codex
Copy into `~/.claude/skills/nsfc-humanizer/` (or `.agents/skills/nsfc-humanizer/` inside a project).

## Usage Examples

- **NSFC Grant Audit & Polish**:
  > “请用 `nsfc-humanizer` 帮我审阅并去 AI 味改写这段国自然立项依据/中英文摘要，确保数据和参考文献不变。”
- **English Academic Manuscript Polish**:
  > “Use `nsfc-humanizer` to audit and polish this Discussion section for a biomedical journal, then verify with `academic_audit.py`.”

## Acknowledgments

Inspired by Wikipedia's *Signs of AI writing* taxonomy and the open-source academic humanizer skill community (including `blader/humanizer`, `AIScientists-Dev/academic-humanizer`, `matsuikentaro1/humanizer_academic`, and `redbaronyyyyy-eng/humanizer-zh-academic`). All rules, templates, and scripts in this repository are independently authored and released under the MIT License.
