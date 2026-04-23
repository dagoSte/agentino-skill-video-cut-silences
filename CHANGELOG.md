# Changelog

All notable changes to the `video-cut-silences` Agentino skill are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this skill adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] — 2026-04-23

First public release for the Agentino marketplace.

### Added

- `agentino skill exec video-cut-silences` removes silence windows from a video:
  - Accepts pre-detected windows via `silence_gaps` (pass `video-brief.silence_gaps` verbatim) or auto-detects via `ffmpeg silencedetect`.
  - Applies symmetric padding (`keep_padding_s`) so trailing consonants aren't lost at cut boundaries.
  - Merges overlapping windows after padding.
  - Renders in a single ffmpeg pass with `filter_complex` (`trim` / `atrim` / `afade` / `concat`), `libx264` CRF 20 + AAC 192 kbps + `+faststart`.
  - Reports `input_duration_s` / `output_duration_s` / `removed_seconds` / `removed_pct` / `segments_kept` / `gaps_cut`.
- Config knobs: `output_path`, `silence_threshold_db`, `min_silence_s`, `keep_padding_s`, `crossfade_ms`.
- `sandbox_level: none` (required for `ffmpeg` discovery across platforms), `network_access: false`, `file_access: read-write`.

### Tested

- 15 s synthetic clip with a 4 s silence at t = 5 s → 11.35 s output, 3.7 s removed (24.7 %), boundaries padded to `cut 5.15 → 8.85 s` from the declared `gap 5.0 → 9.0 s`.
- End-to-end chain with `video-brief` verified: brief stage emits `silence_gaps`, cut stage consumes them without re-probing.
- Zero findings from `agentino skill exec skill-security-check -i path=skill.yaml` (fail-on = high).

### Requires

- Agentino ≥ 1.2.0-rc.1
- `ffmpeg` (and `ffprobe`) on `PATH` — `brew install ffmpeg` / `apt install ffmpeg`
