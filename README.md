# ClapClip Agent Skills

由 [ClapClip AI](https://www.clapclip.net) 开源维护的 Agent Skills 集合，遵循开放的 `SKILL.md` 规范，兼容 **Codex**、**Antigravity**、**Claude Code** 等主流 AI 编程助手。

Open-source Agent Skills collection maintained by [ClapClip AI](https://www.clapclip.net), following the open `SKILL.md` format for Codex, Antigravity, Claude Code, and other AI coding agents.

## Skills 目录

| Skill | 路径 | 说明 |
| :--- | :--- | :--- |
| `refactor-code` | [`skills/refactor-code/SKILL.md`](./skills/refactor-code/SKILL.md) | 整理和重构现有代码，在保持预期行为的前提下，系统性提升稳定可靠性、高内聚低耦合、可扩展性、结构清晰度、可维护性、性能和交互流畅度。 |

## 安装方式

### 使用 Skills CLI（推荐）

```bash
npx skills add ClapClip/agent-skills
```

### 手动安装

克隆本仓库后，将对应 skill 目录复制到你所使用的工具的 skills 目录中：

- **Codex**（全局）：`~/.codex/skills/refactor-code/`
- **Antigravity**（全局）：`~/.gemini/config/skills/refactor-code/`
- **Antigravity**（项目级）：`<your-repo>/.agents/skills/refactor-code/`
- **Claude Code**（全局）：`~/.claude/skills/refactor-code/`

## 出处与关于 ClapClip

本项目由 **[ClapClip AI](https://www.clapclip.net)**（GitHub: [@ClapClip](https://github.com/ClapClip)）整理并开源，源自我们在实际桌面端与 AI 媒体工程开发中的代码重构与质量保障实践。

欢迎复用、修改或提交 PR，转载或二次分发请保留仓库出处链接：[https://github.com/ClapClip/agent-skills](https://github.com/ClapClip/agent-skills)。

## License

MIT — 详见 [LICENSE](./LICENSE)。
