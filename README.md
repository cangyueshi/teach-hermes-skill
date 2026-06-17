# Teach Hermes Skill 📚

[EN] Multi-session teaching system for **Hermes Agent**. Creates a stateful workspace with HTML lessons, learning records, reference docs, and tracks the user's zone of proximal development.

[CN] **Hermes Agent** 多 Session 教学系统。创建有状态的教学空间，生成 HTML 课程 + 学习记录 + 参考文档，追踪用户的最近发展区。

---

## What is this? / 这是什么？

[EN] A skill ported from [mattpocock/skills](https://github.com/mattpocock/skills) (132k+ stars) and adapted specifically for **Hermes Agent**. When activated, the agent becomes your personal tutor — teaching you any topic over multiple sessions with beautiful HTML lessons, spaced repetition, and progress tracking.

[CN] 从 [mattpocock/skills](https://github.com/mattpocock/skills)（132k+ stars）移植，专为 **Hermes Agent** 定制改编。激活后，Agent 成为你的私人导师——通过多 session 教学任何主题，包含美观的 HTML 课程、间隔重复和进度追踪。

**Original author / 原作者:** [Matt Pocock](https://github.com/mattpocock)

---

## How it works / 工作原理

**Trigger keywords / 触发词:**
- "teach me", "help me learn", "I want to understand", "教教我", "帮我学习"

The skill creates a **teaching workspace** in your current directory with:

| File | EN | CN |
|------|----|----|
| `MISSION.md` | The _reason_ you're learning this topic | 学习该主题的_原因_ |
| `RESOURCES.md` | Curated list of high-quality resources | 高质量资源清单 |
| `NOTES.md` | Scratchpad for preferences | 偏好和工作笔记 |
| `./learning-records/` | Track what you've learned across sessions | 跨 session 追踪学习进度 |
| `./lessons/` | Beautiful HTML lessons, one per session | 美观的 HTML 课程，每 session 一个 |
| `./reference/` | Cheat sheets, glossaries, syntax refs | 速查表、术语表、语法参考 |

### Teaching Philosophy / 教学理念

[EN] Deep learning needs three things:
[CN] 深度学习需要三样东西：

1. **Knowledge / 知识** — from high-quality resources
2. **Skills / 技能** — through interactive lessons with feedback loops
3. **Wisdom / 智慧** — from real-world communities

[EN] Lessons are designed for **storage strength** (long-term retention), not just fluency. Uses retrieval practice, spacing, and interleaving.
[CN] 课程设计目标是**存储强度**（长期记忆），而不仅仅是流畅度。使用检索练习、间隔和交错学习。

---

## Installation / 安装

```bash
# Clone
git clone https://github.com/cangyueshi/teach-hermes-skill.git

# Copy to Hermes skills directory
cp -r teach-hermes-skill ~/.hermes/skills/productivity/
```

---

## License / 许可

MIT License — consistent with the original [mattpocock/skills](https://github.com/mattpocock/skills).
