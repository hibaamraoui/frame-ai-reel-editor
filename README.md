# Frame — AI Reel Editor

A browser based editing prototype for assembling animated 9:16 reels. Open `index.html` directly in a modern browser; no build step is needed.

## Included in this prototype

- Import video, image, and audio files into the media bin; click a media item or drag it to a timeline track.
- Includes 21 supplied sound and music assets in `assets/sfx/`; they appear in the Audio filter and play from the audio track during preview.
- A multitrack timeline with clip selection, dragging, edge trimming, splitting at the playhead, delete, ripple delete, zoom, transport controls, undo, and redo.
- Inspector controls for text, timing, speed, volume, color, and animation choice.
- A chat panel that applies a small set of English and Arabic/Darija editing commands to the same timeline, and an edit log that can undo an individual request.
- FCPXML timeline export and a browser video recording export. The browser records MP4 where its MediaRecorder supports it, and falls back to WebM in browsers that do not.

## Current prototype boundaries

- Chat commands are handled by local phrase matching. A model service and secure API backend are not connected.
- Browser file access does not reveal original disk paths. FCPXML uses `__FRAME_RELINK__` placeholder media paths; relink those imported files in Resolve.
- The browser recording is a visual preview render and does not yet mix timeline audio into the export. Use the editable timeline export as the Resolve handoff.
- Animated text is previewed in the editor; FCPXML title and animation fidelity varies across Resolve versions.
- Speech-to-text, frame analysis, and voice generation are not included.
