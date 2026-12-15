<p align="center">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</p>

> **整合说明**：`skill-hygiene` 已合并至工具箱仓库 **[belalee-ai/bela-tools](https://github.com/belalee-ai/bela-tools)**（与 `bela-github-publish` 同包维护），也可直接从本仓库独立安装；完整工作流与零依赖审计脚本均已保留。

# bela-skill-hygiene · Agent Skill 去重与健康体检

让你的 AI Agent Skill 列表保持精简高效：**装前查重、全量重叠审计、目录膨胀告警、安全软归档（随时可恢复）**。

```mermaid
flowchart LR
  A["准备装新 Skill / 定期体检"] --> B["扫描 SKILL.md 描述与目录大小"]
  B --> C{"检测风险"}
  C -->|"关键词重叠 >= 40%"| D["列出冲突 Skill 与合并建议"]
  C -->|"总量 > 50 / 体积 > 10MB"| E["提示上下文膨胀告警"]
  D --> F["移至 .archived-* 安全软归档"]
  E --> F
```

---

## 为什么需要它

每多装一个 Skill，它的 `description` 都会注入系统提示词。超过 50–60 个以后容易出现三个典型问题：
1. **选择混乱**：相似描述让模型猜不准调用哪一个，甚至干脆都不调。
2. **上下文挤占**：60+ 个 Skill 的描述在你还没打字前就会吃掉数千 Token。
3. **静默误触发**：模型悄悄命中了一个沾边的旧 Skill，导致回复风格跑偏。

---

## 快速安装

### 方式一：Skills CLI 安装（推荐，兼容主流 Agent）

```bash
# 从本独立仓库安装
npx skills add belalee-ai/bela-skill-hygiene

# 或从合集工具箱一起安装
npx skills add belalee-ai/bela-tools
```

### 方式二：一句话让 AI 助手帮你安装

```text
请帮我安装 bela-skill-hygiene（https://github.com/belalee-ai/bela-skill-hygiene），
保留 SKILL.md 和 scripts/skill-audit.sh，装好后帮我跑一次全量 Skill 体检。
```

### 方式三：手动克隆到 Claude Code

```bash
git clone https://github.com/belalee-ai/bela-skill-hygiene.git
mkdir -p ~/.claude/skills
cp -r bela-skill-hygiene/skills/skill-hygiene ~/.claude/skills/
```

---

## 核心用法与健康阈值

- **装前查重**：直接告诉助手「我想装一个分镜 skill」，自动与现有 Skill 做词干归一后的关键词重叠对比。
- **全量体检**：输入 `/skill-hygiene audit` 或「跑一下 skill 审计」，输出自定义 Skill 列表、重叠率、总量估算与健康告警。
- **可逆软归档**：`mv ~/.claude/skills/旧skill ~/.claude/skills/.archived-旧skill`，保留目录随时可恢复。

| 体检指标 | 健康（绿） | 注意（黄） | 危险（红） |
| :--- | :---: | :---: | :---: |
| 提示词中 Skill 总量 | `< 30` | `30–50` | `> 50` |
| 两个 Skill 关键词重叠率 | `< 40%` | `40%–69%` | `>= 70%` |
| 单个 Skill 目录大小 | `< 5 MB` | `5–10 MB` | `> 10 MB` |
| 单个 Skill 文件数 | `< 20` | `20–50` | `> 50` |

<details>
<summary><strong>工作原理与可选 Claude Code Hook 自动提醒</strong></summary>

1. 审计脚本 `skill-audit.sh` 纯 Bash 实现（兼容 macOS bash 3 与 Linux bash 4+，零外部依赖），提取各 `SKILL.md` 的 `description` 关键词，去停用词并两遍词干归一后通过 `comm -12` 计算重叠率。
2. 如需在 Claude Code 安装新 Skill 时自动提醒查重，可在 `~/.claude/settings.json` 的 `hooks.PostToolUse` 中配置匹配 `npx skills (add|remove|update)` 的命令提示。
3. **管理策略**：全局只留通用型 Skill，领域型放入项目级配置；形成流水线的 Skill（如编剧 → 分镜 → 动画）即使词汇重叠也无需盲目合并。

</details>

---

## 更新记录

- **2026-12-14（Skill 格式规范化）**：按 Agent Skills 标准将 Skill 目录由 `.claude/skills/skill-hygiene/` 迁至标准 `skills/skill-hygiene/`，移除重复的 `README.zh-CN.md` 与非标准 frontmatter 字段，并通过格式校验、脚本实测与隔离安装回测。
- **2026-12-14**：切换为默认中文 `README.md` 并新增 [README.en.md](./README.en.md)，修复旧仓名 `skill-hygiene` 链接与失效的 `bela-skills` 404 横幅，补充 Mermaid 流程图与多 Agent 安装命令。
- **2026-04-23**：整合至 [bela-tools](https://github.com/belalee-ai/bela-tools) 工具箱，保留本独立仓库。

## 许可协议

[MIT License](LICENSE)
