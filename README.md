# why-studio-video-tw

A Claude skill for making ~3-minute, 16:9, 1080p AI stick-figure explainer videos with **Taiwan Mandarin** narration, word-by-word subtitles and keyword animations.

## Overview

This is the **Taiwan Mandarin edition** of `ai2cash-why-studio:make-video`. It delivers a finished MP4 with:

- Taiwan Mandarin voiceover (Google AI Studio TTS, voice: Sulafat)
- Word-by-word highlighted subtitles (Noto Sans CJK TC)
- Keyword animations (tag, source, versus, count, stamp, chips, title)
- Thumbnail and YouTube publish pack
- Overlay placement rules that never cover the main character

## Tools Used

- **Google Flow** (Veo Lite 720p) for video clip generation
- **Google AI Studio** for TTS speech generation
- **faster-whisper** for word-level alignment
- **Playwright** + HTML/GSAP for overlay rendering
- **ffmpeg** for compositing and final output

## File Structure

```
SKILL.md                          # Main skill instructions (Taiwan Mandarin edition)
references/
  style-bible.md                  # Character design rules (flat 2D stick figures)
  script-formula.md               # 13-section, 23-clip script structure
  video-prompts.md                # Multi-shot video prompt format
  thumbnail-and-title.md          # Question-style title and thumbnail rules
  generators.md                   # Video/image generation tool instructions
  branding.md                     # YouTube channel branding guide
tools/
  align.py                        # Voiceover-to-script alignment tool
  assemble.py                     # Video assembly pipeline
original-skills/
  make-video-SKILL.md             # Original make-video skill (for reference)
  plan-video-SKILL.md             # Original plan-video skill (for reference)
```

## Usage

Install as a Claude skill, then invoke with a topic:

```
/why-studio-video-tw
```

The skill runs straight through 10 stages: topic & facts, script, cast, video prompts, voiceover & alignment, character references, clips, thumbnail, base cut + overlays, and publish pack.

## Credits

Based on the [AI2Cash Why Studio](https://github.com/AI2Cash) plugin by Divine Okwong.
