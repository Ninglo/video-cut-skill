---
name: video-cut
description: Transcribe, review, and execute publication-ready cuts on a script-led talking-head video using the Ninglo/video-cut toolkit.
---

# Video Cut

Use this skill when the user has a raw talking-head video, a source script, and wants an assistant to turn the recording into a publishable rough cut.

Read `references/setup.md` before running commands if the toolkit is not already installed and configured.

## Inputs

Arguments passed after `/video-cut`:
- First arg: path to the raw video file
- Second arg: path to the source script

If either is missing, ask for it before proceeding.

## Guardrails

- Edit the **text** first and let the video cuts follow from that.
- Prefer the later take when the speaker retries a sentence.
- Bias toward over-cutting instead of leaving obvious filler or restarts.
- After producing review docs, stop and wait for explicit approval before rendering the final output.

## Workflow

### 1. Transcribe

Run from the toolkit checkout:

```bash
python transcribe.py <video> -o /tmp/vc_transcript.json
```

The transcript contains utterances and word-level timestamps in milliseconds.

### 2. Read the script

Use the script as the editorial reference for what the speaker intended to say.

### 3. Create an editing script

Write `/tmp/vc_edit.py` to encode the editorial decisions programmatically. Use a `decisions` mapping like:

```python
decisions = {
    0: "keep",
    1: [(18, 31), (33, 36)],
    2: "cut",
}
```

Decision types:
- `"keep"` — keep the full utterance
- `"cut"` — remove the full utterance
- `[(start_wi, end_wi), ...]` — keep only those word ranges

Cut whole utterances for abandoned tangents, duplicated takes, obvious false starts, and throwaway fragments. Use partial keeps for fillers, stutters, restarts, and trailing fragments.

### 4. Generate review outputs

Have `/tmp/vc_edit.py` produce:
- `/tmp/vc_cuts.json`
- `/tmp/vc_raw_annotated.md`
- `/tmp/vc_kept_content.md`

Ask the user: `Read the kept content — does the flow work? Any sections to adjust?`

### 5. Refine

If the user wants changes, update the decisions dict and re-run the script.

### 6. Execute the cut

Only after approval, run:

```bash
python cut.py <video> --remove /tmp/vc_cuts.json -o <video_basename>_cut.<ext>
```

Report the output filename, total time removed, and the final duration.
