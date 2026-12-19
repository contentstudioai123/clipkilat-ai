# ClipKilat AI Studio v1.0.1 — Frontend

Upload `index.html` to the root of the `clipkilat-ai` GitHub repository and commit. GitHub Pages serves this root `index.html`.

Fixes in v1.0.1: automatic splitting skips a final fragment shorter than one second instead of showing a false invalid-range error; invalid/unknown metadata gets a clearer warning; preview frame aspect/crop follows the selected export ratio; subtitle preview sizing, font family/weight, position, and karaoke highlight color are aligned more closely with FFmpeg output.

Existing functionality retained: video upload/preview, automatic and manual clip ranges, Whisper transcription + word timestamps, transcript-based highlight suggestions, editable subtitle text/timing, 8 subtitle presets, SRT download, FFmpeg MP4 export, progress polling, and ZIP download. Project JSON save/restore is retained; reselect the source video after reopening a project.

Backend URL defaults to the existing Railway deployment. Keep `GROQ_API_KEY` only in Railway Variables.
