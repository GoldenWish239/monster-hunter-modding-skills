# Contributing · 贡献指南

[English](#english) · [简体中文](#简体中文)

## English

This preview contains Markdown only. Review the [license and scope](docs/rights.md). Only offer text you may share under CC BY 4.0, identify sources and note adaptations. Use the templates below to prepare a local draft.

When proposing text for inclusion, confirm that you offer that text under CC BY 4.0. State how you want to be credited. Keep personal details out of examples. A private report about a rights concern is not a documentation contribution.

1. **Choose a directory.** Put shared workflows in [`skills/mh-modding-core/`](skills/mh-modding-core/SKILL.md), Rise and Sunbreak details in [`skills/mhrise-modding/`](skills/mhrise-modding/SKILL.md), and Wilds details in [`skills/mhwilds-modding/`](skills/mhwilds-modding/SKILL.md). Put topic details in the skill’s `references/` and update its `SKILL.md` if readers need a new route. Use `docs/` for project-wide guidance and evidence.
2. **Make the evidence reproducible.** Name the target, game build, relevant tool versions and exact steps. State the expected and observed results. For a new check, pair one passing control with the smallest failing case. For example, a synthetic material passes a texture-reference check, while the same material with one path pointing to a missing texture fails it. Label findings as **Offline**, **In-game**, **Failure** or **Hypothesis**. Name the scene for an in-game observation and state what remains untested. A log confirms only its recorded event. [Capabilities and evidence](docs/capabilities.md)
3. **Check sharing rights and redact.** Verify permission to adapt and to redistribute separately. Describe original or synthetic test inputs in Markdown. Keep binary fixtures outside the repository. Keep extracted game files, third-party tools, private sources and any material without sharing permission in your local workspace. Remove account names, IDs, absolute paths and unrelated text from logs and screenshots.
4. **Review the change.** Re-run the steps in a separate local folder and record the commands or actions and results. Open the changed Markdown, follow relative links, and check terminology and claims against the relevant skill and the evidence table. Keep the change to one topic so a reviewer can repeat the check and see its limits.

### Issue draft

~~~text
Title:
Skill or document:
Target, game build and tool versions:
Minimal reproduction and passing control (if available):
Expected and observed results, evidence label and untested cases:
~~~

### Pull request draft

~~~text
Title:
Problem and changed paths:
Verification steps and passing/failing results:
Evidence labels and remaining gaps:
Sharing rights and redaction checked:
CC BY 4.0 confirmation and preferred credit:
~~~

## 简体中文

当前预览仅收录 Markdown。请先读[许可与适用范围](docs/rights.md)。只提供有权按 CC BY 4.0 分享的文字，注明来源及改编情况。可用下方模板准备本地草稿。

提议收录文稿时，请确认同意以 CC BY 4.0 授权该文稿，并注明希望使用的署名。示例中不要放个人资料。私下报告权利问题不视为文稿贡献。

1. **选择目录。** 跨游戏工作流放在 [`skills/mh-modding-core/`](skills/mh-modding-core/SKILL.md)，《崛起／曙光》专属内容放在 [`skills/mhrise-modding/`](skills/mhrise-modding/SKILL.md)，《荒野》专属内容放在 [`skills/mhwilds-modding/`](skills/mhwilds-modding/SKILL.md)。专题细节放进对应技能的 `references/`，需要新增入口时更新 `SKILL.md`。项目级说明和验证范围放在 `docs/`。
2. **提供可复现的证据。** 写明目标、游戏版本、相关工具版本、具体步骤、预期和实际结果。新增检查时，提供一个通过的对照和一个最小可复现负例。例如，合成材质通过贴图引用检查，只把其中一条路径指向缺失的贴图后，检查应失败。用**离线（Offline）**、**实机（In-game）**、**失败（Failure）**或**假设（Hypothesis）**标记结论。写明实机观察的场景和未测项。日志只证明所记录的事件。[能力与验证范围](docs/capabilities.md)
3. **核实分享权限并脱敏。** 分别核实改编和再分发权限。用文字描述自制或合成样本，二进制测试文件留在仓库之外。提取的游戏文件、第三方工具、私人源文件和未获分享许可的材料留在本地。清理日志和截图中的账号名、ID、绝对路径和无关文字。
4. **检查改动。** 在独立本地目录重新执行步骤，记录命令或操作及结果。打开改动的 Markdown，逐一检查相对链接，按对应技能和验证表核对术语及结论。每次只改一个主题，方便审阅者复跑并确认检查范围。

### Issue 草稿

~~~text
标题：
涉及的技能或文档：
目标、游戏版本和工具版本：
最小复现步骤和通过的对照（如有）：
预期与实际结果、证据标签和未测项：
~~~

### Pull request 草稿

~~~text
标题：
问题和改动路径：
验证步骤及通过／失败结果：
证据标签和未测项：
分享权限和脱敏检查：
CC BY 4.0 授权确认和署名方式：
~~~
