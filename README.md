# ClipKilat AI Studio v1.0 — Frontend

Upload `index.html` to the root of the `clipkilat-ai` GitHub repository and commit. GitHub Pages serves this root `index.html`.

Features carried forward from the tested 0.5.x workflow: video upload/preview, automatic duration-based splitting, manual clip ranges, Whisper transcription + word timestamps, transcript-based highlight suggestions, editable subtitle text/timing, 8 subtitle presets, SRT download, FFmpeg MP4 export, progress polling, and ZIP download.

New in this release: responsive studio visual refresh and JSON project save/restore (the source video is not embedded; reselect the same source when reopening).

Backend URL defaults to the existing Railway deployment. Keep `GROQ_API_KEY` only in Railway Variables.
