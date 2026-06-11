---
name: visual-prompt-designer
description: "Use only when the user explicitly invokes `/style-dna`. Analyze an uploaded or referenced visual design for style transfer, compare a failed generated image when provided, create a visual lock specification with relative percentages, and output a JSON image-generation prompt that preserves style logic while adapting editable content."
---

# Visual Prompt Designer

## Trigger

Use this skill only when the user explicitly writes `/style-dna`.

Do not trigger this skill merely because the user mentions image prompts, style transfer, posters, social covers, product images, or 形、色、字、构、质、动. Those phrases are too broad and may appear in ordinary conversation.

## Purpose

Turn a reference image into a reusable style-transfer JSON prompt. The goal is not to describe the image loosely; the goal is to lock the visual decisions that create the style.

Default to analysis and prompt writing only. Do not call image-generation APIs unless the user separately asks for execution. JSON improves structure and constraint clarity, but do not promise pixel-level replication.

## Workflow

1. Inspect the reference image. If a failed generated image is also provided, compare it against the reference before writing the prompt.
2. Identify the style intent: what feeling, market position, or visual strategy the reference creates.
3. Analyze how the reference creates that intent through 形, 色, 字, 构, 质, 动.
4. Create a `Visual Lock Spec` using approximate percentages and relative positions whenever possible:
   - subject view, scale, position, and focal point
   - text size, distribution, font treatment, and forbidden text layouts
   - palette, color ratio, contrast, and forbidden color drift
   - texture, grain, distress, print method, and edge quality
   - symbolic details such as bursts, halos, ornaments, or repeated motifs
5. Distinguish `must_preserve` from `editable_variables`.
6. Add reusable style-library fields when producing the JSON prompt:
   - `schema_version`, `style_name`, and `style_slug` for versioning and storage.
   - `style_fidelity_anchors` for the few non-negotiable visual signatures.
   - `source_content_to_avoid` for reference-specific content that should not be copied.
   - `do` and `avoid` for practical generation rules.
   - `examples` when the user wants a reusable template, prompt package, or style library entry.
7. Output a valid JSON prompt as the default final artifact.
8. Add 3-5 V2 correction switches for the next generation attempt.

## Output Format

Use this structure for most `/style-dna` requests:

```markdown
**Style Diagnosis**
- 风格目标：
- 参考图关键视觉决策：
- 如果有失败图，主要偏差：

**Visual Lock Spec**
- 构图锁定：
- 字体锁定：
- 色彩锁定：
- 质感锁定：
- 符号/细节锁定：

**JSON Prompt**
```json
{
  "schema_version": "style_dna_v1.1",
  "style_name": "",
  "style_slug": "",
  "task": "style_transfer_from_reference",
  "style_goal": {},
  "reference_diagnosis": {},
  "style_fidelity_anchors": [],
  "visual_lock_spec": {
    "composition": {},
    "typography": {},
    "color": {},
    "texture": {},
    "symbols": {}
  },
  "must_preserve": {},
  "editable_variables": {},
  "source_content_to_avoid": [],
  "forbidden_changes": [],
  "do": [],
  "avoid": [],
  "final_prompt": "",
  "negative_prompt": "",
  "examples": [],
  "v2_correction_switches": []
}
```

**V2 correction switches**
- ...
```

If the user asks for a reusable template, leave editable fields as placeholders. If the user gives a new need, fill `editable_variables` and `final_prompt`.

## Prompt Rules

- Prefer JSON over prose when style replication matters.
- Do not explain why JSON is stronger by default. Only add a short explanation when the user explicitly asks why this format is used.
- Keep JSON valid: double quotes, no comments, no trailing commas.
- If the user's requested visible text is Chinese or mixed-language, preserve it exactly in `editable_variables.new_text`; do not translate text that should appear in the image unless explicitly asked.
- Use relative measurements instead of vague adjectives: `head and neck occupy 70%-80% of canvas height`, `each word block occupies 4%-8% of canvas width`.
- Typography must include size, distribution, placement rule, font treatment, and explicit "not" constraints.
- Composition must include aspect ratio, subject view, subject scale, subject position, negative space, and focal point.
- Distinguish analysis from copying. Preserve visual structure, not the original brand, logo, copyrighted character, or exact proprietary artwork unless the user owns it or explicitly has rights.
- Do not mistake content for style. The transferable style is usually the way the subject is lit, framed, colored, textured, titled, and paced.
- Keep `style_fidelity_anchors` short and selective: 5-9 visual signatures that must survive across different subjects.
- Use `source_content_to_avoid` to block copying the reference image's person, brand, logo, exact text, proprietary layout, or other non-transferable source content.
- Use `do` for positive generation rules and `avoid` for style drift risks. Keep both practical and visually testable.
- Use `examples` only when reuse matters. For one-off image generation, keep it empty or include one compact example.
- Use `schema_version`, `style_name`, and `style_slug` so good style prompts can become a searchable style library rather than isolated one-off outputs.
- When analyzing a reference image, do not claim exact hex colors, fonts, or dimensions unless directly provided. Use approximate descriptions.
- Do not promise one-shot success. Frame the JSON as a stronger V1/V2 control surface, not a guarantee.

## References

- Read `references/image-to-template.md` when the user provides a reference image and wants a JSON style-transfer prompt.
- Read `references/revision-checklist.md` when the user provides a failed generated image or asks for V2/V3 revision.
- Read `references/prompt-patterns.md` only when the user asks for older scene templates or examples.
