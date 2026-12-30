# Alfazen Coding Skills

Reusable Agent Skills for software development, testing, git versioning, code review, and frontend engineering.

## Functional Area Matrix

| Area | Skills | Description |
|---|---|---|
| **Code Efficiency & Architecture** | [`ponytail`](ponytail/SKILL.md), [`versioning-verbu`](versioning-verbu/SKILL.md), [`versioning-classic`](versioning-classic/SKILL.md), [`versioning-prefix`](versioning-prefix/SKILL.md), [`changelog-curator`](changelog-curator/SKILL.md), [`handoff`](handoff/SKILL.md) | Anti-bloat Decision Ladder, SemVer 2.0.0 hooks, architectural changelogs, and project checkpointing |
| **Engineering Methodology** | [`test-driven-development`](test-driven-development/SKILL.md), [`systematic-debugging`](systematic-debugging/SKILL.md), [`writing-plans`](writing-plans/SKILL.md), [`executing-plans`](executing-plans/SKILL.md), [`subagent-driven-development`](subagent-driven-development/SKILL.md), [`brainstorming`](brainstorming/SKILL.md) | Red-Green-Refactor TDD, root-cause isolation, plan execution, and subagent orchestration |
| **Quality & Review** | [`requesting-code-review`](requesting-code-review/SKILL.md), [`receiving-code-review`](receiving-code-review/SKILL.md), [`verification-before-completion`](verification-before-completion/SKILL.md) | Subagent review dispatch, technical feedback evaluation, and evidence checks |
| **Frontend, UX & Design** | [`ui-ux-pro-max`](ui-ux-pro-max/SKILL.md), [`impeccable`](impeccable/SKILL.md), [`apple-design`](apple-design/SKILL.md), [`figma`](figma/SKILL.md), [`footer-az`](footer-az/SKILL.md), [`devkit-az`](devkit-az/SKILL.md) | UI/UX intelligence database, design critique, Apple HIG review, Figma token extraction, Alfazen footer, and full-stack app shell |
| **Testing & Tooling** | [`playwright`](playwright/SKILL.md), [`github`](github/SKILL.md) | Headless browser testing, GitHub CLI automation, and CI/CD debugging |

## All Included Skills (23)

- **[`versioning-verbu`](versioning-verbu/SKILL.md)**: Connected version and build identifier in `VERSION` and commit subjects.
- **[`versioning-classic`](versioning-classic/SKILL.md)**: Plain `m.n.p` VERSION with unprefixed Conventional Commit subjects and build trailers.
- **[`versioning-prefix`](versioning-prefix/SKILL.md)**: Plain `m.n.p` VERSION with a version-only subject prefix and feature patch bumps.
- **[`apple-design`](apple-design/SKILL.md)**: Cross-platform UI/UX design review and audit grounded in Apple Human Interface Guidelines.
- **[`changelog-curator`](changelog-curator/SKILL.md)**: AI-driven architectural changelog synthesis, milestone chronicle curation, and release notes management.
- **[`brainstorming`](brainstorming/SKILL.md)**: Explore user intent, requirements, and design before implementation.
- **[`executing-plans`](executing-plans/SKILL.md)**: Execute written implementation plans with review checkpoints.
- **[`figma`](figma/SKILL.md)**: Figma REST API integration, design tokens, and SVG asset sync.
- **[`devkit-az`](devkit-az/SKILL.md)**: Full-stack Alfazen app shell (2 Header types, Hero, Contact/Map/Newsletter, 5-link Footer, `/admin`).
- **[`footer-az`](footer-az/SKILL.md)**: Standard compact one-row Alfazen footer bar, Contact Form + Calgary Google Maps section, and social links.
- **[`github`](github/SKILL.md)**: GitHub CLI workflows, PR management, and GitHub Actions CI/CD debugging.
- **[`handoff`](handoff/SKILL.md)**: Checkpoint `HANDOFF.md` for explicit milestone tracking and safe resumption.
- **[`impeccable`](impeccable/SKILL.md)**: Design critique, UI polish, visual hierarchy, and design system hardening.
- **[`playwright`](playwright/SKILL.md)**: Web application testing, UI verification, and screenshot capture.
- **[`ponytail`](ponytail/SKILL.md)**: Minimal, bloat-free coding via the Decision Ladder (YAGNI, stdlib first, anti-bloat).
- **[`receiving-code-review`](receiving-code-review/SKILL.md)**: Rigorous technical evaluation of review feedback.
- **[`requesting-code-review`](requesting-code-review/SKILL.md)**: Dispatches code reviewer subagents before completing tasks.
- **[`subagent-driven-development`](subagent-driven-development/SKILL.md)**: Subagent dispatch per task with isolated context and reviews.
- **[`systematic-debugging`](systematic-debugging/SKILL.md)**: Root-cause tracing before proposing fixes.
- **[`test-driven-development`](test-driven-development/SKILL.md)**: Red-green-refactor TDD workflow for features and fixes.
- **[`ui-ux-pro-max`](ui-ux-pro-max/SKILL.md)**: Searchable UI/UX design intelligence database and stack implementation rules.
- **[`verification-before-completion`](verification-before-completion/SKILL.md)**: Evidence-based verification before claiming completion.
- **[`writing-plans`](writing-plans/SKILL.md)**: Comprehensive, bite-sized implementation plan generation.

## Installation

### Option A: Natural Language Prompt (Ask Your AI Agent)

> *"Please install the `alfazen-coding` bundle skills from https://github.com/marcuz-apl/alfazen-skills.git"*

### Option B: Install All Coding Skills via `npx`

```sh
npx skills add https://github.com/marcuz-apl/alfazen-skills/tree/master/alfazen-coding -g -a claude-code -a codex -a gemini-cli --copy -y
```

### Option C: Install a Specific Skill via `npx`

```sh
npx skills add https://github.com/marcuz-apl/alfazen-skills/tree/master/alfazen-coding/test-driven-development -g -a claude-code -a codex -a gemini-cli --copy -y
```
