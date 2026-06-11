# Chuke Storytelling Video

English | [中文](#中文)

Codex skill for producing reviewed vertical storytelling videos in the classical `初刻拍案惊奇` style.

This skill helps Codex follow a stable creative workflow: read the prior episode, draft an outline, wait for review, draft narration, prepare storyboards and image prompts, then only compose video after final images are provided.

## What It Does

- Drafts episode outlines for review.
- Writes and revises classical Chinese storyteller narration.
- Keeps the production order strict: outline, script, storyboard, prompts, image generation, composition.
- Prepares image-generation prompt packages.
- Checks handoff readiness before TTS or video composition.
- Preserves review drafts instead of overwriting accepted production files.

## When To Use

Use this skill when working on:

- `初刻拍案惊奇` short-video adaptations.
- 上集 / 中集 / 下集 episode planning.
- 说书体 narration.
- 旁白审阅, 分镜, 跑图, 即梦提示词.
- Video composition after final images are ready.

## Skill Structure

```text
chuke-storytelling-video/
  SKILL.md
  agents/
    openai.yaml
  references/
    file-contract.md
    storyteller-style.md
    workflow.md
```

## Installation

Clone or copy this folder into your Codex skills directory:

```bash
git clone https://github.com/chuankris/chuke-storytelling-video.git ~/.codex/skills/chuke-storytelling-video
```

On Windows, copy or clone it under:

```text
%USERPROFILE%\.codex\skills\chuke-storytelling-video
```

## Core Workflow

1. Read prior episode material.
2. Draft story outline for review.
3. Draft narration script for review.
4. Draft storyboard and image prompts.
5. Wait for the creator to run image generation.
6. Compose only after final images are handed off.
7. Quality-check the draft video.

## Repository

GitHub: https://github.com/chuankris/chuke-storytelling-video

---

# 中文

[English](#chuke-storytelling-video) | 中文

这是一个用于 `初刻拍案惊奇` 漫画视频生产的 Codex skill，重点不是“一次性生成视频”，而是让 Codex 稳定遵守一套带审阅关卡的创作流程。

它会先读上一集旁白，学习口吻，再依次产出故事梗概、旁白脚本、分镜和跑图提示词。只有在图片素材明确交付后，才进入 TTS、合成和质检。

## 能做什么

- 生成并修改分集故事梗概。
- 写作和润色古典说书体旁白。
- 固定执行顺序：梗概、脚本、分镜、提示词、跑图、合成。
- 准备即梦等工具可用的跑图提示词。
- 合成前检查素材交接是否完整。
- 保留 `*_for_review` 审阅稿，避免覆盖已确认文件。

## 什么时候使用

适用于这些场景：

- 改编 `初刻拍案惊奇` 为竖屏漫画视频。
- 制作上集 / 中集 / 下集。
- 调整说书体旁白。
- 做旁白审阅、分镜、跑图提示词。
- 图片交付后接手视频合成和质检。

## Skill 结构

```text
chuke-storytelling-video/
  SKILL.md
  agents/
    openai.yaml
  references/
    file-contract.md
    storyteller-style.md
    workflow.md
```

## 安装

把本仓库 clone 或复制到 Codex skills 目录：

```bash
git clone https://github.com/chuankris/chuke-storytelling-video.git ~/.codex/skills/chuke-storytelling-video
```

Windows 下通常放到：

```text
%USERPROFILE%\.codex\skills\chuke-storytelling-video
```

## 核心流程

1. 读取上一集或相关章节材料。
2. 先出故事梗概供审阅。
3. 梗概通过后，再出旁白脚本供审阅。
4. 脚本通过后，生成分镜和跑图提示词。
5. 等创作者跑图并交付最终图片。
6. 图片交付后才进入合成。
7. 输出草片并进行质检。

## 仓库

GitHub: https://github.com/chuankris/chuke-storytelling-video
