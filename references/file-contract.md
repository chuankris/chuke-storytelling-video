# File Contract

Use this reference before creating project files or composing an episode.

## Episode Layout

Expected layout:

```text
stories/
  ep1_up/
  ep1_mid/
  ep1_down/
```

Common files:

```text
script.json
script_v*_for_review.json
storyboard.json
storyboard_v*_for_review.json
prompts.json
prompts_v*_for_review.json
assets/images/
audio/
subtitles/
output/
```

## Script Shape

Line-based draft:

```json
{
  "episode_id": "ep1_mid",
  "title": "第一章（中）| ...",
  "target_duration_sec": 170,
  "tone": "storyteller_classical",
  "lines": [
    { "line_id": "line_001", "text": "..." }
  ]
}
```

Scene-based draft:

```json
{
  "episode_id": "ep1_up",
  "title": "第一章（上）| ...",
  "tone": "storyteller_classical",
  "scenes": [
    {
      "scene_id": "scene_00",
      "name": "...",
      "approx_duration_sec": 72,
      "narration_lines": ["..."]
    }
  ]
}
```

Prefer the shape already used by the target episode unless there is a clear reason to migrate.

## Image Naming

Use stable names that map to script/storyboard IDs:

- Scene-based: `assets/images/scene_00.png`
- Shot-based: `assets/images/shot_001.png`

Avoid temporary names in final handoff:

- `final.png`
- `new.png`
- `final2.png`
- `image (1).png`

## Composition Readiness

Before composing video, verify:

- Accepted script exists.
- Storyboard maps every line or scene to an image.
- Final images exist with stable names.
- Audio exists or TTS credentials/process are available.
- Output directory can be created.

If any item is missing, report the missing item and stay in the correct workflow state.
