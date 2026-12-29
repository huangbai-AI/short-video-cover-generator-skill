---
name: short-video-cover-generator
description: 为视频选题或脚本设计有独立创意的封面，支持真人形象、强透视、不同机位构图、局部修订与多画幅延展；仅以高字型标题作为长期视觉约束，按用户本轮指定数量生成。
---

# 短视频封面生成器

从视频内容设计一个可见的事件或关系。每个方案应有独特创意；换服装、背景、配色和手持道具不能代替新概念。阅读 [creative-direction.md](references/creative-direction.md)、[design-system.md](references/design-system.md)，再按 [cover-workflow.md](references/cover-workflow.md) 执行。

唯一长期视觉约束是高字型标题。约2:1仅作字形参考，具体几何服从本期要求。不再默认Q版、大头比例、正面坐姿、固定表情、上半身、顶部标题、固定占比、必须遮挡或人物永远优先。人物更倾向真人自然比例；使用人物、多人、全身、侧面、强动作或无人方案由概念决定。

当前偏好是高而厚实的标题，以及身份行为反差、强透视动作、尺度变化或真实交互形变所形成的视觉冲击。参考池以用户手动筛选后保留的31张为准；按 [reference-selection.md](references/reference-selection.md) 为本期选取相关手法，撤销此前助手8/5/32分级，不从历史文件恢复已删除参考。用户原始肖像只提供身份，不固定姿势。

按 [private-assets.md](references/private-assets.md) 和 [identity-stability.md](references/identity-stability.md) 保留指定人物的可识别五官，不把表情或姿势当固定身份。不要默认加载Q比例素材。

不强制四问。文字方案与实际生图数量分开：只要方案时默认3个文字方向，不生图。同一选题首次实际生图默认一次5张，后续每轮修改或重新生成默认一次3张；用户明确指定数量时优先。每张必须有可辨认的设计差异，不能只换配色或随机种子。只做已选封面的画幅延展时，按指定画幅和数量执行，未指定时每个画幅各1张，不额外乘以5或3。

实际生成或编辑前读取宿主 IMAGE_GENERATION_RULES.md 并使用 clean-remake-image，缺少时参考 [anti-degradation.md](references/anti-degradation.md)。按任务选择生成、局部编辑、重绘或合成方法。检查 [quality-gate.md](references/quality-gate.md)，交付本轮结果与缺陷后停止，等待下一轮授权；不能自动付费重试。脚本仅核对当前任务要求，不套用旧几何模板。

只请求封面时不扩展成文案或发布任务。保留原始文件，不擅自清理或发布。
