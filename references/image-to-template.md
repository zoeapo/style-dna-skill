# Image To JSON Template Workflow

Use this file when the user uploads a reference image, screenshot, poster, product image, cover, or visual example and wants to transfer its style to a new need.

## Core Principle

The goal is style transfer, not element copying. Extract a reusable visual system and express it as JSON:

- Style intent: the feeling, market position, or visual strategy the image creates.
- Evidence: how shape, color, text, composition, texture, and motion produce that style.
- Visual lock spec: approximate percentages, relative positions, typography behavior, color ratios, texture intensity, and focal details.
- Editable variables: what the user may change without breaking the style.
- Forbidden changes: what caused previous outputs to drift.

JSON does not guarantee pixel-perfect replication, but it gives the image model a clearer hierarchy of constraints than a loose paragraph prompt.

## Analysis Steps

1. Reference image diagnosis:
   - 形: subject, silhouette, geometry, proportion, pose.
   - 色: palette, contrast, brightness, saturation, color ratio.
   - 字: exact text, typography, size, distribution, placement, readability.
   - 构: aspect ratio, subject scale, position, negative space, focal path.
   - 质: print method, material, grain, distress, ink loss, paper aging.
   - 动: static moment, direction, burst, motion cue, blur rule.
2. Failed-output comparison, if provided:
   - Identify what changed from reference to failed image.
   - Focus on large style-breaking deviations: subject view, scale, typography, palette, texture, focal detail.
3. Visual Lock Spec:
   - Quantify relative layout whenever possible.
   - Include positive rules and forbidden alternatives.
4. JSON Prompt:
   - Keep fields valid and copyable.
   - Fill editable variables if the user gave a new need.
   - Preserve visible text exactly as the user wrote it, including Chinese or mixed-language text.

## JSON Schema

Use this as the default output artifact:

```json
{
  "task": "style_transfer_from_reference",
  "style_goal": {
    "name": "",
    "one_sentence": "",
    "style_should_feel_like": []
  },
  "reference_diagnosis": {
    "shape": "",
    "color": "",
    "text": "",
    "composition": "",
    "texture": "",
    "motion": ""
  },
  "failed_output_diagnosis": {
    "provided": false,
    "main_deviations": []
  },
  "must_preserve": {
    "composition": {
      "aspect_ratio": "",
      "subject_view": "",
      "subject_scale": "",
      "subject_position": "",
      "negative_space": "",
      "focal_point": ""
    },
    "typography": {
      "text_size": "",
      "text_distribution": "",
      "font_style": "",
      "letter_treatment": "",
      "placement_rule": ""
    },
    "color": {
      "palette": [],
      "color_ratio": "",
      "contrast_rule": ""
    },
    "texture": {
      "print_method": "",
      "grain_level": "",
      "distress_level": "",
      "edge_quality": ""
    },
    "symbolic_detail": {
      "required_motif": "",
      "motif_position": "",
      "motif_intensity": ""
    }
  },
  "editable_variables": {
    "new_subject": "",
    "new_text": "",
    "new_palette_if_needed": "",
    "new_platform_or_size": ""
  },
  "forbidden_changes": [],
  "final_prompt": ""
}
```

## JSON Rules

- If style replication matters, prefer JSON over prose.
- Use approximate quantitative constraints: `70%-80%`, `4%-8%`, `upper third`, `center-left`, `near eye area`.
- Preserve visible text in its original language and exact characters.
- Do not translate `editable_variables.new_text`, title text, labels, or words that should appear in the generated image unless the user explicitly asks.
- Typography must include:
  - size
  - distribution
  - placement
  - font treatment
  - what layout is forbidden
- Composition must include:
  - subject view
  - subject scale
  - subject position
  - negative space
  - focal point
- Distinguish `must_preserve` from `editable_variables`.
- Use `forbidden_changes` aggressively when a previous generation drifted.

## Poster Portrait Example Constraints

For a distressed portrait poster like the user's test case, lock these details:

```json
{
  "must_preserve": {
    "composition": {
      "aspect_ratio": "vertical poster, close to 4:5 or 3:4",
      "subject_view": "tight side-profile portrait, face looking right",
      "subject_scale": "head and neck dominate about 70%-80% of canvas height",
      "subject_position": "head centered-left, face extending toward the right edge",
      "negative_space": "minimal open space; text is embedded across face and background",
      "focal_point": "small radial burst over the eye area, not a large central explosion"
    },
    "typography": {
      "text_size": "small-to-medium, each word block about 4%-8% of canvas width, never oversized headline text",
      "text_distribution": "scattered across the face and upper torso in separate short word clusters",
      "font_style": "rough white uppercase sans-serif, worn ink edges, slightly uneven baseline",
      "letter_treatment": "distressed white ink with dark shadow or dirty edge from print wear",
      "placement_rule": "words are embedded into the portrait structure, not arranged as a large right-side vertical title stack"
    },
    "color": {
      "palette": ["burnt red-orange", "deep black", "aged off-white"],
      "color_ratio": "about 65% red-orange field, 25% black portrait mass, 10% aged white text and worn paper",
      "contrast_rule": "high contrast black silhouette against red-orange, with dirty off-white text"
    },
    "texture": {
      "print_method": "rough screen print or photocopied punk zine poster",
      "grain_level": "heavy grain and speckled ink noise across the whole canvas",
      "distress_level": "strong paper aging, ink loss, scuffed patches, imperfect registration",
      "edge_quality": "soft broken ink edges, not clean vector edges"
    },
    "symbolic_detail": {
      "required_motif": "thin radial starburst centered near the eye",
      "motif_position": "over the eye area of the side-profile face",
      "motif_intensity": "visible but restrained; it should not become the main subject"
    }
  },
  "forbidden_changes": [
    "do not change the side-profile close-up into a front-facing half-body portrait",
    "do not make the text large headline typography",
    "do not stack the words in a clean vertical column on the right",
    "do not switch the palette to purple unless the user explicitly asks",
    "do not make the radial burst oversized or bright enough to dominate the poster",
    "do not clean up the print texture"
  ]
}
```

## Final Prompt Field

The `final_prompt` should summarize the JSON as one instruction for the image model, while still pointing back to the locked fields:

```text
Generate an image following the JSON style lock spec. Preserve the side-profile close-up, small scattered distressed word blocks, red-orange/black/off-white screen-print palette, heavy aged paper grain, and small eye-centered radial burst. Replace only the editable variables. Follow all forbidden_changes.
```

## What To Ask Only If Missing

Ask only when the missing detail changes the prompt:

- 新主体/产品是什么？
- 新标题文字是什么？
- 要保留参考图的哪一点：构图、色彩、质感、字体、动势，还是整体感觉？
- 要避开什么：原品牌、原文字、原人物、某些颜色、某种风格？
- 新需求是要靠近原图的哪种风格目标：高级、可爱、促销、专业、电影感，还是其他？

If the user already supplied a new need, do not ask; make reasonable assumptions and label them.
