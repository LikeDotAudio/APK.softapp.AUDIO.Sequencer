# Architecture — AUDIO.Sequencer

## Use
Open **Sequencer & Song** from the APK:OS Launch Pad, or `APK:Softapps/AUDIO/AUDIO.Sequencer/index.html` on any portal (`/APK:Softapps/AUDIO/AUDIO.Sequencer/index.html`). It shows a header ("Sequencer & Song") over an empty `<main id="app-viewport">`. To use the tool the entry is named for, open **AUDIO.Sampler**.

## Files
| File | Role |
|---|---|
| `display.json` | Manifest the Launch Pad reads: `id`, name, icon, group, `kind: web`, `app` path, declared topic `APK.audio/Gui/Display/Sequencer`. |
| `index.html` | Static frame: inline `<style>`, one link to a missing `apkos.css`, no script, no audio context, no bus. |
| `Documentation/` | This wiki. |

## Where the code is
`AUDIO.Sampler/libControl/Sequencer/`: `Sequencer.jsx` (panel), `useSeqScheduler.js` (transport), `oaSongFile.js` (song export/import), `useSeqState.js` (state, published retained under `APK.audio/Gui/Sequencer/<label>/` on a bench with a broker). The Sampler's `build.mjs` compiles it into `dist/app.js` (all 22 files) and `dist/gui.js` (one shared control); APK:OS sound pages load those bundles. Edit there and run that repo's `./build.sh` — nothing in this repository builds, loads or tests it.

## Data flow
None: no input is read, nothing is stored, nothing is sent.
