# Architecture Notes & Technical Specs — AUDIO.Sequencer

## 🛠 Technical Specifications & Integration
`index.html` is a static frame: a header and an empty `<main id="app-viewport">`. It loads no
script, opens no audio context and touches no bus. `display.json` declares the topic
`APK.audio/Gui/Display/Sequencer`; nothing in this repository publishes or subscribes to it.

The engine and panel this entry is named for are `AUDIO.Sampler/libControl/Sequencer/`, compiled by
that repository's `build.mjs` into `dist/app.js` (all 22 files) and `dist/gui.js` (one shared control from that folder).
