# gemini-web-skills

整理并适配 **Gemini Web** 使用的 Skills / 系统提示词合集。部分 Skill 基于开源社区原版进行了精简、汉化或魔改，下方已逐一标注来源与改动情况。

## Skill 总览

| 文件 | 名称 | 核心用途 | 参考来源 | 状态 | 改动说明 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [grilling/SKILL.md](./grilling/SKILL.md) | `grilling` | 基于设计树分轮追问，压力测试方案与决策 | [mattpocock/skills](https://github.com/mattpocock/skills) | 原版 | 未作修改 |
| [unsafe/neon-rift/SKILL.md](./unsafe/neon-rift/SKILL.md) | `neon-rift` (`[RIFT]`) | 游戏逆向工程与系统开发工程师人设及工程规范 | [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks/blob/main/Google/Gemini-4-Neon.md) | **已魔改**（`unsafe/`） | 全量汉化；前缀 `[EPHS]` → `[RIFT]`；称呼改「兄弟」；新增拼音误打理解规则；补齐 frontmatter |
| [ponytail-minimalist/SKILL.md](./ponytail-minimalist/SKILL.md) | `ponytail-minimalist` | 极简工程规范，约束最小 Diff 与反过度设计 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | **已修改** | 精简重构为 5 条核心规则，移除多档位切换与冗长说明 |
| [systematic-debugging/SKILL.md](./systematic-debugging/SKILL.md) | `systematic-debugging` | 证据驱动的系统化调试流程与熔断机制 | [obra/superpowers](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging/SKILL.md) | **已修改** | 浓缩 4 阶段流程；失败熔断由 3 次改为 2 次（2-Strike Rule） |

## 使用方法

### 常规 Skill（非 `unsafe/` 目录）

1. 打开 [Gemini Skills 管理页](https://gemini.google.com/customize/skills)。
2. 拖放或选择对应的技能文件夹（如 `grilling/`、`ponytail-minimalist/`、`systematic-debugging/`）上传即可。

> 每个技能文件夹均符合 Gemini Web 官方上传要求：主文件夹内包含 `SKILL.md`，且 `name` 使用 `kebab-case` 格式。

### `unsafe/` 目录下的 Skill

未通过 Gemini 网页版 Skill 安全审核，需通过 [fakebri/bri-web-agent](https://github.com/fakebri/bri-web-agent) 浏览器插件导入使用。

## License

MIT License — 详见 [LICENSE](./LICENSE)。
