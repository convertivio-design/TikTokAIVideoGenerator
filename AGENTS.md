# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a Python CLI tool that generates short-form vertical videos (TikTok/Reels/Shorts) using an AI pipeline: script generation (Groq/Llama3) -> image prompts (Groq) -> images (Together AI) -> audio (Kokoro/Edge TTS) -> captions (Whisper) -> video composition (MoviePy). Entry point: `python main.py` (interactive).

### External API keys required

Two API keys must be configured in `my_config.json` (copy from `config.json`):
- `groq_api_key` — Groq Cloud API (script + image prompt generation)
- `together_api_key` — Together AI (image generation)

### Non-obvious setup caveats

- **ImageMagick security policy**: Ubuntu's default ImageMagick 6 policy blocks the `@` file-read pattern MoviePy needs for `TextClip`. Fix: `sudo sed -i 's/rights="none" pattern="@\*"/rights="read|write" pattern="@*"/' /etc/ImageMagick-6/policy.xml`
- **ImageMagick path**: `video_composer.py` and `caption_overlay.py` hardcode a Windows ImageMagick path via `change_settings()`. On Linux this path is ignored but doesn't crash — MoviePy falls back when creating `ImageSequenceClip`/`ColorClip` etc. However, `TextClip` (used in `caption_overlay.py`) requires the correct binary. To test caption overlay on Linux, override the setting by calling `change_settings({'IMAGEMAGICK_BINARY': '/usr/bin/convert'})` before using `TextClip`.
- **Whisper build on Python 3.12**: `openai_whisper==20240930` fails to build with pip's default build isolation on Python 3.12 due to a missing `pkg_resources`. Use `pip install --no-build-isolation openai_whisper==20240930`.
- **No automated tests or linter config**: The repository has no test suite, linter, or formatter configuration.
- **Interactive CLI**: `main.py` uses `input()` for all user interaction; pipe values with `echo -e "arg1\narg2\n..." | python main.py` for non-interactive runs.

### How to run

See `README.md` for full instructions. Quick start: `pip install -r requirements.txt` then `python main.py`.
