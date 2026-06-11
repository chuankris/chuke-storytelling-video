# Workflow

Use this reference when deciding what to do next in the production flow.

## State Machine

Use these states:

- `待梗概`: Need story outline for user review.
- `待脚本`: Outline accepted; need narration script.
- `待分镜`: Script accepted; need storyboard.
- `待提示词`: Storyboard accepted or can be paired with image prompts.
- `待跑图`: Prompt package ready; user runs image generation.
- `待合成`: User has supplied final images and audio is ready or can be generated.
- `待终审`: Draft video exists; user needs quality review.

## Required Order

1. Outline review.
2. Script review.
3. Storyboard review.
4. Image prompt review.
5. User runs image generation.
6. Asset intake.
7. TTS and composition.
8. Draft review.
9. Final export.

Do not compose video before the user confirms images are ready.

## Parallel Work

When one episode is rendering, use the wait time to prepare the next episode's outline/script/storyboard/prompts. Keep the next episode in review state until the user approves it.

Example:

- 上集渲染中: prepare 中集 outline and script.
- 中集跑图中: prepare 下集 outline and script.

## Review Draft Rules

- Save drafts with explicit version suffixes: `script_v2_for_review.json`, `prompts_v1_for_review.json`.
- Do not overwrite `script.json` until the user accepts a review draft.
- When revising, say what changed in terms of story function: length, voice, hook, reveal, or pacing.

## Human/AI Handoff

AI handles:

- Outline, script, storyboard, prompts.
- Asset checks after user provides images.
- TTS/composition/quality checks when assets are ready.

User handles:

- Creative approval.
- Running image generation.
- Selecting final images when manual judgment is needed.

Every handoff should name the next state plainly.
