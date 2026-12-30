# FAQ · 常见问题

[Install · 安装](install.md) · [First task · 快速开始](quickstart.md) · [Rights · 许可](rights.md)

### Do I need all three skills? · 必须全装吗？

One game skill is enough for its own topics. Add core for deeper checks, cross-game planning or archive review. Keep just one copy of each skill per client.

专项任务可只装对应游戏的技能。需要深入验证、跨作规划或审查压缩包时再加通用技能。避免同一客户端重复发现多个副本。

### Why can the agent see a skill but miss its instructions? · 为什么列表里有，回答却没用到？

Discovery, selection and reading a reference are separate steps. Try an explicit invocation. Ask which relative file the agent opened and what observation would change its answer. If it cannot open the file, check the workspace root and the installed `references/` folder.

列表发现、选中技能、读取专题是三个环节。试着显式调用，让 Agent 说出读到的相对文件名和能推翻结论的证据。读不到时核对工作区根目录及 `references/` 是否完整。

### Can I start without Blender or the game? · 没装 Blender 或游戏能做什么？

Start with the [synthetic exercises](quickstart.md), a file listing or sanitized readbacks. Those can establish path conflicts and some dependency errors. Native export, visual checks and game loading each need their own suitable environment. The [tool guide](../skills/mh-modding-core/references/offline-audit.md) explains how to test a local converter.

可先做[模拟练习](quickstart.md)，或给出文件清单和脱敏的读回记录，检查路径冲突和部分依赖错误。原生导出、画面检查和游戏加载需要各自的环境。如何试用本机转换器见[工具指南](../skills/mh-modding-core/references/offline-audit.md)。

### Can I rename a Rise mesh for Wilds? · 跨作可以直接改后缀吗？

A filename cannot convert the internal layout. Start from the target game's own authorized reference. Verify the internal version and companion resources before choosing a writer. Even a successful read may omit data that the game needs.

更名不会转换内部布局。先用目标游戏获准使用的对照，确认内部版本及配套资源再选写入器。解析成功也可能遗漏游戏需要的数据。

### An effect is invisible. What should I send? · 特效看不见，怎么反馈？

Give the game and build, active component version, a short reproduction and the expected visible moment. For a scripted overlay, compare manual preview and automatic triggering. Include only the relevant status or redacted log lines. For a crash, restore the last working combination and identify the first failing change. Do not reinstall a known crashing build solely for evidence.

说明游戏和版本、生效组件、复现动作与预期出现的时刻。脚本叠加效果请分别说明手动预览与自动触发情况。只附相关状态或脱敏日志片段。若闪退，先恢复最后可用的组合并标出首次出错的改动，无需专门重装崩溃包。

### Can I share a converted MMD model? · MMD 移植能分享吗？

Prefer local use within the creator's terms. An MMD-only restriction may exclude a game port even on your own computer. Check before sending a copy to a friend. Free distribution and credit do not replace permission. The publisher is responsible for clearing rights to everything shared. If unsure, keep the files out of shared packages and use an original substitute.

建议在作者允许的范围内本机自用。仅限 MMD 使用的条款也可能排除本机游戏移植。私下发给朋友同样要看授权，免费和署名都不能代替许可。公开发布者负责核实所分享内容的权利并承担相应责任。不确定时，分享包里先去掉相关文件，换成原创素材。

### Does CC BY 4.0 apply to my mod? · 我的 Mod 也得用 CC BY 4.0 吗？

Following a method generally does not impose the guide's license on your work. Reusing the guide's text is a separate matter. See the [scope and credit example](rights.md).

只使用文档里的方法，通常不会让自己的作品自动适用文档许可。转载或改编指南文字时，请看[授权范围与署名示例](rights.md)。
