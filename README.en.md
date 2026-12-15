<p align="center">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

> **Repository Note**: `skill-hygiene` has been consolidated into **[belalee-ai/bela-tools](https://github.com/belalee-ai/bela-tools)** alongside `bela-github-publish`, and remains installable directly from this standalone repository as well.

# bela-skill-hygiene · Keep Your Agent Skills Lean

Keep your AI Agent skill list sharp and lightweight: **pre-install duplicate checks**, **full overlap & bloat audits**, **health alerts**, and **reversible soft archiving**.

```mermaid
flowchart LR
  A["Before Installing / Periodic Audit"] --> B["Scan SKILL.md Descriptions & Sizes"]
  B --> C{"Check Health Thresholds"}
  C -->|"Keyword Overlap >= 40%"| D["Report Conflicts & Merge Advice"]
  C -->|"Count > 50 / Size > 10MB"| E["Warn on Context Bloat"]
  D --> F["Move to .archived-* (Reversible)"]
  E --> F
```

---

## Why It Matters

Every installed skill injects its description into your agent's system prompt. Past 50–60 skills, three silent failure modes appear:
1. **Selection confusion**: Overlapping descriptions make the model guess poorly — picking the wrong skill or skipping skills altogether.
2. **Context overhead**: 60+ skill descriptions can consume thousands of tokens before your first message.
3. **Silent misfires**: An unrelated legacy skill fires quietly and skews output quality.

---

## Quick Install

### Option 1: Skills CLI (Recommended)

```bash
# Install standalone
npx skills add belalee-ai/bela-skill-hygiene

# Or install the full toolbox (includes bela-github-publish)
npx skills add belalee-ai/bela-tools
```

### Option 2: Paste One Prompt to Your AI Agent

```text
Please install bela-skill-hygiene from https://github.com/belalee-ai/bela-skill-hygiene
(keeping SKILL.md and scripts/skill-audit.sh), then run a full skill audit on my environment.
```

### Option 3: Manual Clone for Claude Code

```bash
git clone https://github.com/belalee-ai/bela-skill-hygiene.git
mkdir -p ~/.claude/skills
cp -r bela-skill-hygiene/skills/skill-hygiene ~/.claude/skills/
```

---

## Usage & Health Thresholds

- **Pre-install check**: Tell your agent "I want to install a storyboard skill" to check keyword overlap before adding it.
- **Full audit**: Run `/skill-hygiene audit` or ask for a "skill audit" to inspect skill count, pairwise overlap, folder size, and missing descriptions.
- **Soft archive (reversible)**: `mv ~/.claude/skills/old-skill ~/.claude/skills/.archived-old-skill`.

| Metric | Healthy | Warning | Critical |
| :--- | :---: | :---: | :---: |
| Total active skills in prompt | `< 30` | `30–50` | `> 50` |
| Pairwise keyword overlap | `< 40%` | `40%–69%` | `>= 70%` |
| Single skill folder size | `< 5 MB` | `5–10 MB` | `> 10 MB` |
| Files inside a single skill | `< 20` | `20–50` | `> 50` |

<details>
<summary><strong>How It Works & Optional Auto-Reminder Hook</strong></summary>

- Pure Bash (`skill-audit.sh`, macOS bash 3 & Linux bash 4+ compatible, zero external dependencies): extracts `description` terms from `SKILL.md`, strips stop-words, applies two-pass stemming, and computes pairwise overlap via `comm -12`.
- Keep universal workflow skills global and domain skills project-scoped; pipeline skills (e.g., script → storyboard → animation) intentionally share vocabulary and should not be merged blindly.

</details>

---

## Changelog

- **2026-12-14 (Agent Skills Standardization)**: Moved the skill from `.claude/skills/skill-hygiene/` to standard `skills/skill-hygiene/`, removed duplicate `README.zh-CN.md` and non-standard frontmatter keys, and verified with `quick_validate`, sandbox script execution, and CLI install.
- **2026-12-14**: Switched to Chinese-default `README.md` with English `README.en.md`, fixed outdated `skill-hygiene` URLs and broken 404 `bela-skills` banner, added Mermaid workflow diagram and multi-agent install guide.
- **2026-04-23**: Consolidated into [bela-tools](https://github.com/belalee-ai/bela-tools) while keeping this repository accessible.

## License

[MIT License](LICENSE)
