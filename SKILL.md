---
name: chuke-storytelling-video
description: Build and manage reviewed storytelling-video episodes for the 初刻拍案惊奇 project. Use when the user wants to brainstorm, outline, draft, revise, storyboard, generate image prompts, prepare assets, or compose a short vertical video episode in the project's classical Chinese storyteller style. Also use when the user mentions 上集/中集/下集, 说书体, 旁白审阅, 跑图, 分镜, 即梦提示词, or asks to continue this production workflow.
---

# Chuke Storytelling Video

## Core Rule

Treat this as a reviewed production workflow, not a one-shot generation task.

Always preserve this order:

1. Read relevant prior episode material.
2. Draft or revise the story outline for user review.
3. Draft or revise the narration script for user review.
4. Draft storyboard and image prompts only after the script direction is accepted.
5. Wait for the user to run image generation and provide final images.
6. Compose or quality-check video only after assets are explicitly ready.

Do not jump to rendering, TTS, or video composition while outline/script review is still active.

## Quick Start

When starting or continuing an episode:

1. Inspect `stories/<episode>/` and nearby episode folders.
2. If matching prior narration exists, read it first to learn pacing and voice.
3. Identify the current state: `待梗概`, `待脚本`, `待分镜`, `待跑图`, `待合成`, or `待终审`.
4. Produce only the artifact needed for that state.
5. Save review drafts as versioned files, such as `script_v3_for_review.json`, instead of overwriting production files.

## References

Load these only when needed:

- `references/storyteller-style.md`: Use before writing or revising narration.
- `references/workflow.md`: Use when deciding what step comes next or explaining the production process.
- `references/file-contract.md`: Use before creating JSON files, image prompt files, or composing video from assets.

## Narration Defaults

Prefer a classical storyteller voice with:

- Chapter-opening setup, not a flat summary.
- Phrases such as `看官`, `闲话休题`, `只说`, `再说`, `谁想`, `文言点睛`, and `欲知后事`.
- Alternation between plot, commentator aside, and fate-themed reflection.
- A visible hook at the end of 上集/中集 when the story continues.

For this project, short scripts usually feel too thin. Match the density of the accepted prior episode unless the user asks for a short cut.

## Collaboration Behavior

When the user critiques flavor, length, or rhythm, first re-read the accepted prior script before revising. Explain the difference briefly, then produce a new versioned draft.

When the user says a draft is accepted, move to the next workflow step without re-litigating earlier choices.

When creating assets, keep file names stable and machine-readable. Avoid vague names such as `final2.png` or `new image.png`.
