# Development ideas — AUDIO.Sequencer

These ideas are visible in the files and the history. This page is not a plan. Roadmap items are only in the root `roadmap.htm`.

## The clock moved to the audio thread
The scheduler comment says the clock ticks come from an AudioWorklet (`AUDIO.Sampler/libControl/Sequencer/useSeqScheduler.js:13`). A browser timer can be delayed. The audio thread cannot.

## A song carries every effect
Each plugin declares its own save function, so a new effect goes into the song file (`AUDIO.Sampler/libControl/Sequencer/oaSongFile.js:77`).

## The pointer can reverse
Add an `index.html` here and point `app` at it. Then the tile opens this repository. Nothing in the Launch Pad code needs a change.

## Why the code did not move here
The Sampler compiles all its panels into one bundle and tests that bundle. A separate repository for one panel needs a versioned module boundary. Nothing needs that boundary yet.
