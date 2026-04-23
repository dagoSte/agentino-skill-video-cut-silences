# video-cut-silences

> **Remove silence gaps from a video with inaudible crossfades at every cut. Pure ffmpeg, no LLM, no cloud.**

An Agentino skill that takes a local video or audio file, detects (or accepts) silence windows, and writes a re-encoded MP4 with those windows cut out and a configurable micro-fade at every boundary so the result has zero clicks or pops.

Designed to chain directly from [`video-brief`](https://github.com/agentino-os/agentino-skill-video-brief): pass `video-brief.silence_gaps` straight to this skill's `silence_gaps` input and skip the re-probe. Standalone mode auto-detects silences via `ffmpeg silencedetect`.

## Install

Requires [Agentino](https://github.com/dagoSte/agentino) ≥ `1.2.0-rc.1` and a local `ffmpeg` install.

```bash
brew install ffmpeg                                                    # macOS
# sudo apt install ffmpeg                                              # Debian / Ubuntu

agentino marketplace install agentino-os/agentino-skill-video-cut-silences
agentino skill show video-cut-silences
```

## Use

### Standalone (auto-detect silences)

```bash
agentino skill exec video-cut-silences \
  -i path=/path/to/talk.mp4 \
  -i min_silence_s=0.6 \
  -i silence_threshold_db=-30
```

The result is written next to the source as `<name>.cut.mp4` unless `output_path` overrides.

### Chained with `video-brief`

```bash
# 1. produce the brief (includes silence_gaps)
BRIEF=$(agentino --json skill exec video-brief -i path=talk.mp4)

# 2. pass the gaps straight through — no re-detection
agentino skill exec video-cut-silences --input-json "$(echo "$BRIEF" | jq '{
  path: .data.output.path,
  output_path: "talk.cut.mp4",
  silence_gaps: .data.output.silence_gaps
}')"
```

Or use the one-shot pipeline [`video-auto-trim`](https://github.com/agentino-os/agentino-pipeline-video-auto-trim) which wires both together for you.

### Example output

```json
{
  "input_path": "/path/to/talk.mp4",
  "output_path": "/path/to/talk.cut.mp4",
  "input_duration_s": 1634.21,
  "output_duration_s": 1328.77,
  "removed_seconds": 305.44,
  "removed_pct": 18.7,
  "segments_kept": [
    { "start_s": 0.0,    "end_s": 412.3 },
    { "start_s": 415.1,  "end_s": 1206.8 },
    …
  ],
  "gaps_cut": [
    { "start_s": 412.3, "end_s": 415.1 },
    …
  ]
}
```

## Use with agentino run

```bash
agentino run "remove silences from /tmp/talk.mp4 to /tmp/talk.cut.mp4"
```

The LLM planner picks this skill on phrases like "trim silence", "cut pauses", "remove dead air" — the source and destination paths are parsed from the prose itself.

## Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `path` | string | **required** | Absolute path to the source video / audio. |
| `output_path` | string | `<source>.cut.<ext>` | Destination for the rendered output. Parent directory created if missing. |
| `silence_gaps` | object | `[]` (auto-detect) | Pre-detected silence windows to cut. Accept `video-brief` output verbatim. Each entry is `{start_s, end_s}`. |
| `silence_threshold_db` | integer | `-30` | Silence detection threshold in dBFS. Only used when `silence_gaps` is empty. |
| `min_silence_s` | number | `0.6` | Minimum silence duration to cut. Only used when `silence_gaps` is empty. |
| `keep_padding_s` | number | `0.15` | Leave this many seconds of audio / video on both sides of every cut so trailing consonants aren't lost. |
| `crossfade_ms` | integer | `30` | Audio crossfade length at every cut boundary. `0` = hard cut. `30 ms` is inaudible but kills clicks. |

## Outputs

Structured JSON with:

- **`input_path`**, **`output_path`** — source and destination filesystem paths.
- **`input_duration_s`**, **`output_duration_s`** — float seconds from `ffprobe`.
- **`removed_seconds`**, **`removed_pct`** — how much the skill cut.
- **`segments_kept`** — list of `{start_s, end_s}` windows that made it into the output.
- **`gaps_cut`** — list of `{start_s, end_s}` windows that were removed, after padding + merging.

## How it works

1. **Probe** `ffprobe` the source to read its total duration and catch missing files early.
2. **Resolve silence list** — either use the caller-supplied `silence_gaps` or run `ffmpeg silencedetect` with the configured threshold and min length.
3. **Pad + merge** every gap by `keep_padding_s` on both sides, clamp to the duration, and merge overlapping windows.
4. **Invert** the gap list into a "keep" list so the renderer has a concrete segment plan.
5. **Render in one ffmpeg pass** — a single `filter_complex` with `trim`/`atrim` per kept segment, `afade` in/out at `crossfade_ms`, `concat` to glue the pieces, then `libx264` CRF 20 + AAC 192 kbps + `+faststart` for the final MP4.
6. **Re-probe** the output for final duration + sanity-check.

## Safety

- `sandbox_level: none` because `ffmpeg` typically lives outside the minimal Agentino sandbox `PATH`. The skill resolves `ffmpeg` + `ffprobe` via `shutil.which` and refuses to hard-code paths.
- `network_access: false`.
- `file_access: read-write` — reads the source, writes the rendered output next to it (or where `output_path` points).
- `agentino skill exec skill-security-check -i path=skill.yaml` → zero findings.

## License

MIT — see [`LICENSE`](./LICENSE).
