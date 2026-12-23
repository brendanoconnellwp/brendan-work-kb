# AI Video Production Workflow

> Pick the tool by what drives the timeline: speech, screen actions or designed motion. Then measure sync and review the rendered file, because a clean-looking project can still export badly.

## Overview

"Edit my video with AI" hides three different jobs. In a talking head, the words decide the cuts. In a tutorial, actions on screen have to land on the narration. In motion graphics, there's no footage to protect, so the storyboard is the edit.

I've used five tools across those jobs since July 2026. The model did decent editorial work in all of them. The failures were mostly mechanical: audio drifting behind lips, two microphones playing at once, graphics leaving too early. Those are checkable, so the workflow should check them.

## Key Concepts

### What each tool is for

| Tool | What it is | Reach for it when |
|---|---|---|
| **video-use** | Open-source skill: transcribes, cuts from the transcript, renders with ffmpeg | You have raw speech and want a scripted, repeatable cut |
| **HyperFrames** | Renders video from HTML compositions | The piece is mostly designed motion, or you need overlays |
| **GreenLight Dash** | Desktop board and video editor an agent can drive through a local API | You want a repeatable branded template with takes, cards and captions |
| **Tesseract** | Agent skills plus a CLI around an editable project file | You want native, editable layers for footage and graphics together |
| **Borumi** | Desktop recorder and editor with an MCP server | You record screen and camera, then want agent edits you can adjust by hand |

These overlap. The deciding question is **who touches the timeline last**. If a person will nudge clips, use an editor with a visible timeline. If the output must be rebuilt from files, use a code-first tool.

### Choose the production path

**Talking head.** Transcribe word by word, choose takes from text, cut on word boundaries, then add graphics only where they explain something. My preferred layout gives the graphic most of the frame and puts the camera in a rounded inset.

**Tutorial.** Write the script, record the narration first, then drive the screen recording to match it. My tutorial pipeline gives each action a short cue phrase from the script. The click fires when that phrase is spoken. This is far easier than stretching a finished screen capture around a voice-over. Probe the real interface before scripting; an agent's memory of an app's menus is unreliable.

**Motion graphics.** Approve a storyboard before animation: each frame's message, spoken line, duration and focal point. It's cheap to change a sentence there and expensive to rebuild a finished scene.

A screen recording with a permanent camera inset and side cards is technically complete and dull. My feedback on that version was to cut between full camera, screen and explanatory graphics depending on what was being discussed.

### The sync bug

I cut a 16-minute screen-and-camera video into 102 segments with video-use. By 6:16 the sound was 0.82 seconds behind the picture. There were two separate faults.

1. **Extra audio.** Each segment was encoded separately, then joined without re-encoding. Encoder padding built up at the joins. The audio decoded to 990.17 seconds when the file claimed 987.27.
2. **Stretched video timing.** Each join added about 2 ms. The average frame rate was 59.988 instead of 60, even though the nominal rate still read `60/1`.

Trimming didn't help, because the timestamps themselves were wrong. Forcing a constant frame rate made it worse by duplicating frames to honour the bad timing.

The fix was to rebuild audio from the source on the video's frame grid. At 60 fps and 48 kHz, one frame is exactly 800 samples, so there's no rounding drift. Then rewrite the video timestamps by frame number:

```bash
ffmpeg -i cut.mp4 -i rebuilt.wav -map 0:v -map 1:a \
  -filter:v "setpts=N/60/TB" -fps_mode:v passthrough \
  -c:v libx264 -crf 20 -pix_fmt yuv420p -c:a aac -b:a 192k out.mp4
```

Replace 60 with the real frame rate. After this, sync stayed within 33 ms from start to finish and no frames were lost.

### Measure sync, don't infer it

Two rounds of my checks said "verified" while the lips were visibly wrong. They compared audio with a predicted timeline and assumed the picture followed it. Measure both streams independently:

1. Pick source moments near the start, middle and end, inside long segments.
2. Find the matching output frame. Crop to the moving face, since a static screen matches everywhere.
3. Find the matching audio by cross-correlating a slice of about three seconds.
4. Sync error is the audio offset minus the video offset.
5. Discard weak audio matches. I used 0.9 confidence as the floor.

One reading catches an offset. Several across the file catch drift.

### Separate recordings and doubled voices

Camera and screen recorders start at different moments. Mine were about 95 ms and 107 ms apart on two recordings. Both files carried the same microphone, so correlating their audio gives the offset.

It also creates a trap: play both tracks and the voice sounds hollow. My "audio is bad" complaint came from this plus badly set levels. Mute one track. In Borumi, zero means full volume, not silence. Confirm the export has one correlation peak, because a loudness meter won't reveal a doubled voice.

## Review Loop

1. **Approve the plan** in plain language before any cut.
2. **Render a cheap draft.**
3. **Agent checks the draft:** every join, first and last seconds, captions, overlays, sync and privacy.
4. **Watch once at normal speed** and note timestamps.
5. **Fix by category:** facts, sync, pacing, then polish.
6. **Render the final and check that file too.**

Pacing feedback works best when it's specific. "It feels fast" became "add a short pause between frames." After that change the captions were out of sync, so any timing edit has to regenerate everything downstream. Useful prompts are: hold this graphic until the sentence ends, cut the wait, show the result sooner, leave a breath here.

Listen to generated speech all the way through. One synthetic voice sounded natural and spoke gibberish several times. A stray word also survived at the very end of another render.

## Windows Problems

- **`UnicodeEncodeError` from Python helpers:** an arrow in a log message crashed the render under the default code page. Set `PYTHONIOENCODING=utf-8`.
- **"Video not found" for a file that exists:** the path was too long. Use a short project folder.
- **Skill link not recognised:** Git Bash `ln -s` didn't create a real link. Use a directory junction.
- **HyperFrames desktop stalled on launch**, including after a reinstall. I have no confirmed fix; the CLI is the fallback.
- **Borumi transcription failed instantly:** an update had lost a bundled speech-detection file. Local Whisper transcription worked as a substitute.

## For Agents

- Inventory every source with `ffprobe`. Identify camera and screen by looking at frames, not filenames.
- Never cut before the plan is approved. Never overwrite source footage.
- Cut on word boundaries and add short audio fades at each join.
- After any join of separately encoded segments, compare decoded audio length, container length and `avg_frame_rate`.
- Measure sync at three or more points. Stop if the error grows or exceeds about 45 ms with audio early, or 125 ms with audio late.
- Allow exactly one active copy of the microphone.
- Regenerate captions and overlays after any timing change.
- Check blurred areas frame by frame around scrolls.
- Inspect the exported file, not the editor preview.
- Keep music, logos and footage to material the owner may use.

## Version Notes (as of December 2026)

- The drift was measured on a September 2026 checkout of video-use. Retest before applying the repair. Its README covers macOS-style setup, and its transcription needs an ElevenLabs key.
- HyperFrames asks for Node.js 22.19 or later and FFmpeg. It's Apache 2.0.
- My Tesseract install used CLI v0.6.0. The project supports Windows, macOS and Linux.
- Borumi runs on Windows and macOS and needs a paid licence to export.
- I found no public GreenLight Dash documentation, so its description comes only from the installed app's own skill and my use.

## Connections

- [[HyperFrames]] - composition and rendering details
- [[Building a Personal Scriptwriting Skill]] - produces the script this workflow records
- [[Human-Agent Interface Patterns]] - where approval steps belong
- [[Working Effectively with Coding Agents]] - the same draft, check and correct loop

## Open Questions

- Has video-use changed its join method upstream? I haven't confirmed it.
- Do heavily animated edits hold viewers better than a simple cut? I have a preference, not evidence.

## Sources

- [video-use](https://github.com/browser-use/video-use)
- [HyperFrames](https://github.com/heygen-com/hyperframes)
- [Tesseract](https://github.com/mirage-hq/Tesseract)
- [Borumi](https://borumi.com/)
- [FFmpeg formats documentation](https://ffmpeg.org/ffmpeg-formats.html)
- First-hand project notes, July-December 2026

---
tags: [tooling, video, ai-agents, workflow, youtube]
last_updated: 2026-12-22
