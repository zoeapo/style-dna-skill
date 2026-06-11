# Revision Checklist

Use this when a generated image fails or the user asks for a V2/V3 prompt. Do not imply that one prompt guarantees a perfect image; treat each revision as a controlled experiment.

| 问题 | 常见原因 | Prompt 修正句 |
| --- | --- | --- |
| 文字错、乱码、多字 | 文字太多或约束不够硬 | `画面中只出现这段文字：“...”。准确渲染一次，使用大号清晰字体，不要添加其他文字、logo、水印或乱码。` |
| 中文标题不稳 | 字数过多、字号太小、背景太乱 | `将标题减少到 4-8 个字，位于干净留白区域，占画面宽度约 70%，高对比。` |
| 主体不清 | 背景元素抢视线或主体占比太小 | `主体占画面高度约 65%-75%，居中，减少背景物体，边缘清晰，第一眼能看清主体。` |
| 构图混乱 | 没有画幅、重心和层级 | `使用 1024x1536 竖版构图，上方 25% 留白放标题，主体居中偏下，背景保持简洁。` |
| 质感廉价 | 缺少材料、表面和光线描述 | `补充材料和表面：磨砂玻璃/半哑光陶瓷/拉丝金属/纸张微颗粒；使用柔和漫反射光和真实接触阴影。` |
| 产品像塑料 | 材质被模型泛化 | `避免塑料感。强调真实材质、厚度、边缘高光、接触阴影和符合物理的反射。` |
| 色彩跑偏 | 只写了情绪色，没有比例 | `色彩比例固定为 70% [主色]、20% [辅色]、10% [点缀色]，避免 [不想要的色系]。` |
| 画面太花 | 元素数量和背景细节过多 | `背景极简，只保留 1-2 个辅助元素；不要拼贴、不要复杂花纹、不要额外道具。` |
| 动势太强导致糊 | 没有规定清晰区域 | `只允许背景轻微运动模糊，人物脸部/产品/标题必须清晰锐利。` |
| 人手或产品变形 | 同框动作太复杂 | `手部动作自然简单，产品完整露出，不遮挡标签；避免夸张手势和复杂交叉姿势。` |
| 品牌感不稳定 | 没有明确形状语言和色彩资产 | `统一使用 [圆润/锐利/模块化/有机] 形状语言，主色固定为 [颜色]，不要引入额外品牌色。` |
| 输出不像目标平台 | 没有指定平台和画幅 | `面向 [小红书/电商/海报/短视频封面]，使用 [竖版/方图/横版]，主体和文字按该平台首屏阅读设计。` |
| 参考图迁移后太像原图 | 照搬了原主体、logo、文字或独特图案 | `保留参考图的构图、色彩比例和质感逻辑，但替换主体、文字、品牌元素和背景细节；不要复制原图 logo、水印、品牌名或独特图案。` |
| 参考图迁移后不像原图 | 只换了主题，没有保留视觉公式 | `保持参考图的主体占比、标题位置、留白比例、色彩对比和材质光线逻辑，只替换 [主体/标题/品牌色]。` |
| 模板不可复用 | Prompt 写成了一次性描述 | `把主体、标题、品牌色、画幅、背景元素写成 [可替换变量]，再给一版套入当前需求的 filled prompt。` |
| 只像颜色，不像风格 | 只迁移了色彩，没有迁移构图、质感和文字层级 | `迁移参考图的风格目标为 [高级/可爱/专业/促销等]；除色彩外，保留主体占比、留白比例、文字层级、材质光线和视觉节奏。` |
| 风格判断太空泛 | 只写了“高级感/小红书感”，没有说明来源 | `先说明风格成立原因：这个风格由 [低饱和色彩] + [大留白] + [柔和材质] + [克制字体] 共同形成。` |
| 把内容误当风格 | 原图人物、产品或道具被当成必须保留项 | `区分内容和风格：替换 [原人物/原产品/原道具]，只保留其摆放方式、光线方向、构图比例和材质处理。` |
| 字体过大 | 模型把文字当成海报主标题，而不是嵌入式词块 | JSON: `"text_size": "small-to-medium, each word block about 4%-8% of canvas width, never oversized headline text"` |
| 文字位置跑偏 | 文字被排成右侧竖排或整齐标题栏 | JSON: `"placement_rule": "words are embedded into the portrait structure, scattered across face and upper torso, not arranged as a large right-side vertical title stack"` |
| 人物视角跑偏 | 侧脸近景没有被锁定，生成成正脸或半身 | JSON: `"subject_view": "tight side-profile portrait, face looking right", "subject_scale": "head and neck dominate about 70%-80% of canvas height"` |
| 星芒过强 | 放射符号被模型当成主视觉爆炸效果 | JSON: `"motif_position": "over the eye area", "motif_intensity": "visible but restrained; not a large central explosion"` |
| 色彩跑偏到紫色或其他色 | 没有锁定参考图色彩比例和禁止色彩漂移 | JSON: `"palette": ["burnt red-orange", "deep black", "aged off-white"], "color_ratio": "65% red-orange, 25% black, 10% aged white"`；加入 forbidden change: `do not switch the palette to purple unless explicitly requested` |
| 质感太干净 | 没有明确旧纸、丝网印刷和掉墨强度 | JSON: `"print_method": "rough screen print or photocopied punk zine poster", "grain_level": "heavy", "distress_level": "strong paper aging, ink loss, scuffed patches"` |

## V2 Rewrite Pattern

When revising prose prompts, keep what worked and change only the failed variables:

```text
Keep: [保留主体/色彩/质感/构图中成功的部分].
Fix: [明确失败问题].
Revision:
- 形：[只改需要改的形状/主体/姿态]
- 色：[只改色彩问题]
- 字：[只改文字问题]
- 构：[只改构图问题]
- 质：[只改材质/光线问题]
- 动：[只改动势/清晰度问题]
约束：[新增硬约束]
```

## JSON V2 Rewrite Pattern

When style replication fails, output a JSON patch or a revised JSON prompt instead of another loose paragraph:

```json
{
  "failed_output_diagnosis": {
    "provided": true,
    "main_deviations": [
      "text is too large and behaves like headline typography",
      "portrait changed from tight side-profile to front-facing half-body",
      "radial burst became too dominant"
    ]
  },
  "must_preserve_updates": {
    "composition": {
      "subject_view": "tight side-profile portrait, face looking right",
      "subject_scale": "head and neck dominate about 70%-80% of canvas height"
    },
    "typography": {
      "text_size": "small-to-medium, each word block about 4%-8% of canvas width",
      "placement_rule": "scattered word clusters embedded into the portrait, not a right-side title stack"
    },
    "symbolic_detail": {
      "motif_intensity": "restrained eye-area burst, not the main visual subject"
    }
  },
  "forbidden_changes_additions": [
    "no oversized headline text",
    "no front-facing half-body portrait",
    "no purple palette unless explicitly requested"
  ]
}
```

## Expectation Boundary

Use wording like:

```text
这不是保证一张必成的魔法 prompt，而是一个可诊断的 V1。第一张图出来后，优先根据文字、主体、构图、质感四项做 V2。
```
