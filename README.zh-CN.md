# ClapClip Agent Skills

[English](./README.md) | 简体中文

由 [ClapClip AI](https://www.clapclip.net) 开源维护的 Agent Skills 集合，遵循开放的 `SKILL.md` 规范，兼容 **Codex**、**Antigravity**、**Claude Code** 等主流 AI 编程助手。

## Skills 目录

| Skill | 语言 | 路径 | 说明 |
| :--- | :--- | :--- | :--- |
| `refactor-code` | 简体中文 | [`skills/refactor-code/SKILL.md`](./skills/refactor-code/SKILL.md) | 整理和重构现有代码，在保持预期行为的前提下，系统性提升稳定可靠性、高内聚低耦合、可扩展性、结构清晰度、可维护性、性能和交互流畅度。 |
| `refactor-code-en` | English | [`skills/refactor-code-en/SKILL.md`](./skills/refactor-code-en/SKILL.md) | Refactor and clean up existing code while preserving expected behavior, systematically improving reliability, cohesion/coupling, extensibility, clarity, maintainability, performance, and UX smoothness. |

## 安装方式

### 使用 Skills CLI（推荐）

```bash
npx skills add ClapClip/agent-skills
```

### 手动安装

克隆本仓库后，将对应 skill 目录（`refactor-code` 或 `refactor-code-en`）复制到你所使用的工具的 skills 目录中：

- **Codex**（全局）：`~/.codex/skills/<skill-name>/`
- **Antigravity**（全局）：`~/.gemini/config/skills/<skill-name>/`
- **Antigravity**（项目级）：`<your-repo>/.agents/skills/<skill-name>/`
- **Claude Code**（全局）：`~/.claude/skills/<skill-name>/`

## 出处与关于 ClapClip

本项目由 **[ClapClip AI](https://www.clapclip.net)**（GitHub: [@ClapClip](https://github.com/ClapClip)）整理并开源，源自我们在实际桌面端与 AI 媒体工程开发中的代码重构与质量保障实践。

欢迎复用、修改或提交 PR，转载或二次分发请保留仓库出处链接：[https://github.com/ClapClip/agent-skills](https://github.com/ClapClip/agent-skills)。

## License

MIT — 详见 [LICENSE](./LICENSE)。
