# Install the skills · 安装指南

[English](../README.md) · [简体中文](../README.zh-CN.md) · [Try a task · 快速开始](quickstart.md)

Start in a separate project you control. Choose one game skill and optionally `mh-modding-core`. Copy each **whole folder** from this repository's `skills/` into the project directory below. These are project-relative paths. Keep skills out of the game, Fluffy and REFramework folders.

在自己控制的独立项目中安装。选一个游戏技能，按需加上 `mh-modding-core`。从本仓库 `skills/` 下把每个**完整技能文件夹**复制到表格所列的项目相对路径。不要复制到游戏、Fluffy 或 REFramework 目录。

| Client · 客户端 | Project directory · 项目目录 | Verification · 验证范围 |
|---|---|---|
| [Codex CLI](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/` | Local discovery tested · 本机列表发现已测 |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | Documented, untested · 仅核对文档 |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.gemini/skills/` or `.agents/skills/` | Documented, untested · 二选一，未实测 |
| [OpenCode](https://opencode.ai/docs/skills/) | `.opencode/skills/` | Documented, untested · 仅核对文档 |
| Cursor and other Markdown clients | Open the skill file directly · 直接打开技能文件 | Native discovery unverified · 自动发现未核实 |

## Check the layout · 核对目录

For Codex with core and Wilds, open `my-project` as the workspace. For another client replace the discovery directory above the skill folders. Avoid an extra `skills/skills/` level. Copying only the entry file loses the references.

以下示例在 Codex 中打开 `my-project`。换客户端时只替换技能目录上层的发现路径。避免多套一层 `skills/`，也不要漏掉 `references/`。

~~~text
my-project/
  .agents/
    skills/
      mh-modding-core/
        SKILL.md
        references/
      mhwilds-modding/
        SKILL.md
        references/
~~~

## Open a fresh session · 开新会话

The examples assume Wilds is installed. For Rise use `mhrise-modding` instead. A listed skill proves discovery only. Use the [read-only example](quickstart.md) to check actual reading.

以下假设安装了荒野技能。崛起请换成 `mhrise-modding`。列表中有条目只能证明被发现，请用[只读练习](quickstart.md)核对实际读取。

- **Codex CLI** — Launch from the project root. Use `/skills` to inspect the list or type `$mhwilds-modding` in the prompt. The local test used the CLI's skill-list interface. Automatic selection and desktop UI remain untested.  
  在项目根目录启动，用 `/skills` 查看，或在提示里输入 `$mhwilds-modding`。仅实测 CLI 列表接口，未测模型自动选择与桌面界面。
- **Claude Code** — Open the repository containing `.claude/skills/`. Type `/mhwilds-modding` followed by the task. If missing, check the exact directory name and project permissions.  
  打开含 `.claude/skills/` 的项目，输入 `/mhwilds-modding` 后接任务。找不到时核对目录名与项目权限。
- **Gemini CLI** — Use `/skills reload` then `/skills list`. Describe the task and review any activation prompt. At the same scope `.agents/skills/` takes precedence over `.gemini/skills/`. If [folder trust](https://geminicli.com/docs/cli/trusted-folders/) is enabled, review the workspace before trusting it.  
  依次执行 `/skills reload`、`/skills list`，描述任务并核对激活时的授权提示。同一范围内 `.agents/skills/` 优先，避免重复安装。若启用了目录信任，先审查项目。
- **OpenCode** — Ask the agent to load the skill ID `mhwilds-modding` with its skill tool and open the relevant topic. Check the case-sensitive folder ID, any namesake in another discovery directory and the selected agent's skill permissions.  
  让 Agent 用技能工具按 ID `mhwilds-modding` 加载并打开专题。核对目录大小写、其他发现目录的同名项和当前 Agent 的技能权限。
- **Cursor or manual reading** — Open the folder containing [Rise](../skills/mhrise-modding/SKILL.md), [Wilds](../skills/mhwilds-modding/SKILL.md) or [core](../skills/mh-modding-core/SKILL.md). Add its `SKILL.md` to the chat context. Ask the agent to follow one relevant link relative to that file. If it cannot read siblings, supply the linked Markdown file too.  
  在 Cursor 或普通 Markdown 客户端里打开技能目录，将 `SKILL.md` 加入对话上下文，让 Agent 按入口文件的相对路径读取一篇专题。若无法访问同目录文件，再提供该专题。这只能验证手动加载。

## Update or remove · 更新与移除

Review new instructions before using them. Save any local edits outside the discovery directories. Replace the entire selected skill folder to avoid stale references. To uninstall, remove only the folder you copied and reopen the project. This leaves game mods and tools untouched. If the agent still finds an old copy, inspect parent and personal skill directories before changing permissions.

更新前审查新指令，把自行修改的内容另存到发现目录之外。整目录替换所选技能，避免残留旧专题。卸载时只移除自己复制的技能文件夹，重新打开项目。游戏 Mod 与工具不会因此改变。仍出现旧版时，先查上层目录和个人技能目录中的同名项。
