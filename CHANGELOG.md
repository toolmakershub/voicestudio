# Changelog

All notable changes to Voice Studio. Versions follow MAJOR.MINOR.PATCH (see RELEASING.md).
Add new items under **Unreleased** as you work; they move into a version heading when you release.

## Unreleased

## v0.6.1 — 2026-12-13
- `update.bat` no longer stops with "Could not reach GitHub" when a release tag was moved on GitHub
  (for example v0.5.0, re-tagged when Voice Studio went open source): tags are refreshed with `--force`,
  and a real fetch failure says so.

## v0.6.0 — 2026-12-13
- `POST /api/gpu/release`: frees the graphics card for other programs (ToolMakersHub Studio calls it before
  its local AI model runs). Chatterbox parks in system memory and the Indian-language worker unloads; the next
  generation moves Chatterbox back to the GPU automatically. On a 6 GB laptop GPU this stops Studio's model and
  Chatterbox from both spilling into slow shared memory.
- Open source: AGPL-3.0 licence, CLA, contributing guide, security policy, third-party licence list.

## v0.5.0 — 2026-11-23
- **Voice Studio Lite** (`lite/`): the lightweight Piper desktop app — no GPU, no voice
  cloning, ~100 MB per voice. Includes a Tamil voice (`ta_IN-rasa_male-medium`, CC-BY-4.0),
  sentence-timed SRT subtitles, one file per paragraph, `[pause 1.5]` markers.
- Version number shown in the studio header and returned by `/api/status`
  (read from the new `VERSION` file).
- Release process: changing `VERSION` on `main` creates the `vX.Y.Z` tag and a GitHub Release
  with the changelog entry, a full zip and a Lite zip (`.github/workflows/release.yml`).
- `update.bat` now moves to the latest *released* version instead of only installing
  libraries; it still installs missing libraries and models afterwards.
- Repository renamed to `toolmakershub/voicestudio`.

## v0.4 — 2026-11-12
- Automatic sample transcripts with Whisper large-v3-turbo ("✨ Auto-fill").
- Samples longer than 15 s are cut at a natural pause (IndicF5 uses the first 15 s).
- Indian-language text clean-up: numbers, ₹/Rs amounts, %, dates, times and
  decimals spoken as words in 11 languages (indic-numtowords).
- Pronunciation dictionary (e.g. "YouTube" → "யூடியூப்") + "Preview how it will be read".
- GPU swap: only the active engine stays on the 6 GB GPU (Tamil 13× → ~2.5× real time).
- Fix: default English voice failed after using Tamil.
- Self-restart endpoint + auto-restart loops in run.bat / run_indic.bat.

## v0.3 — 2026-11-12
- Indian-language engine: IndicF5 (AI4Bharat, MIT) as a separate worker process
  in its own Python 3.10 environment (port 7861).
- Language-engine selector, built-in Indic voice, voice transcripts.
- Fix: IndicF5 produced noise when TorchDynamo was disabled.

## v0.2 — 2026-11-12
- Background generation jobs with sentence-by-sentence streaming playback, Stop.
- MP3 export and SRT subtitles. Text limit 20,000 characters.
- Fix: page layout stretched by long history items.

## v0.1 — 2026-11-12
- MVP: offline text-to-speech + voice cloning with Chatterbox (MIT), FastAPI + SQLite,
  voice library, history, WAV download, consent checkbox.
