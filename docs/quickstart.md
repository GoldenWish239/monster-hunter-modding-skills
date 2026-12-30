# Your first check · 第一次使用

[Install · 安装](install.md) · [FAQ · 常见问题](faq.md) · [Evidence · 验证范围](capabilities.md)

## Try it without game files · 无素材练习

Open a fresh session in your test project after installing the skill for your game. Copy **one** prompt. The example data are invented. No game, model, plugin or internet connection is needed for the check itself.

装好所选游戏的技能后，在测试项目里新开会话，复制对应的一条提示。数据均为虚构，练习本身无需游戏、模型、插件或联网检索。

### Rise / Sunbreak · 崛起／曙光

> My Sunbreak weapon ornament looks fine at rest. The approved and candidate meshes use the same bones and the same weight bytes. The approved palette is [Grip, Tip]. The candidate palette is [Tip, Grip]. One vertex has slot 0 with weight 255. Use the installed guides. Name the topic you opened, explain what will move and suggest one offline check. Do not edit files.

> 曙光武器挂饰静止时正常。准样和候选网格的骨骼及权重字节相同，准样调色板是 [Grip, Tip]，候选是 [Tip, Grip]。一个顶点的索引为 0，权重为 255。请查已安装的技能，列出读过的专题，说明这个顶点会跟谁动，并给出一项离线检查。不要改文件。

**Check the answer.** [Rise rig and skin](../skills/mhrise-modding/references/rig-and-skin.md) explains palette lookup. The same slot resolves to Grip in the reference and Tip in the candidate. Rotate only Tip and compare the vertex. A sum of 255 cannot catch a swapped palette.

**核对答案。** [崛起绑定与蒙皮](../skills/mhrise-modding/references/rig-and-skin.md)讲解了索引映射。索引 0 在准样中指向 Grip，在候选中指向 Tip。单独转动 Tip 比较顶点。只看权重和会漏掉这个错误。

### Rise · Layered clothes / 多层服装

> My coat lining flashes through on one turn. The leg test passed. A cuff shares seam vertices with the sleeve, and the lining has its own UVs. What would you check before deleting faces or widening the coat?

> 转身时外套里有一块浅色闪出来，腿部检查全过了。袖口和袖子共享一些接缝顶点，里衬有独立 UV。删面或放宽外套前，先查什么？

**Check your answer.** [Identify the surfaces](../skills/mhrise-modding/references/layered-clothing.md) with diagnostic colors, hide one at a time and inspect the same pose from two angles. A shared seam does not prove duplicate faces. Test lining against shell, preserve the cuff and keep material sorting as a competing explanation.

**核对答案。** 临时分色、单独隐藏各层，从两个角度检查同一姿势。共享缝线不能证明整片重面。单测里衬和外套，保留袖口，并排查材质排序。

### Wilds · 荒野

> My Wilds counter preview works. In one attempt the result samples are false, missing, true, true. Should a success-only overlay fire? Use the installed guides. Name the topic you opened and design one control sequence. Do not edit files or assume the signal was read correctly.

> 荒野的反击提示预览能显示。同一次动作里，结果依次为假、丢失、真、真。只在成功时播放的效果该触发吗？请查已安装的技能，列出读过的专题，设计一组对照。不要改文件，也不要假定采样一定正确。

**Check the answer.** [Wilds action effects](../skills/mhwilds-modding/references/action-effects.md) requires a fresh result. Missing data break continuity. With the same eligible actor, branch and window, false → true → true should produce one cue. Preview alone does not verify detection.

**核对答案。** [荒野动作提示](../skills/mhwilds-modding/references/action-effects.md)要求确认本次动作的新结果。丢失的采样会打断连续性。保持角色、分支和有效窗口一致，假 → 真 → 真应只发一次。预览不能验证自动判定。

## Start your own project · 换成自己的需求

Replace the bracketed parts. Keep the first change small enough to undo. If you only want a plan, stop after the read-only inventory.

替换方括号里的内容。第一次只改一个能回退的部件。如果只想要方案，在只读盘点后停下即可。

> I want [change] in [game and patch] for [equipment, actor or action]. I can supply [authorized material, available tools, reference or symptom]. Preserve [other items or behavior]. First inspect the environment and list missing information. Do the safe offline work in a new folder. Show one passing and one failing check, a rollback and what I should test in game. Do not install or publish.

> 我想在[游戏与补丁]里给[装备、角色或动作]做[具体改动]。我有[获准使用的素材、工具、对照或症状]。请保留[不能影响的内容]，先检查环境并说明缺什么。在新目录完成能做的离线工作，给出一项能通过的对照和一项应当失败的检查，说明如何回退、实机该看什么。不要安装或发布。

For more prompts see the [English overview](../README.md) or [中文示例](../README.zh-CN.md).
