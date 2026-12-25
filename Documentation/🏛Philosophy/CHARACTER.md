# Character — AUDIO.Sequencer

This repository is a signpost. Its personality is in one manifest, one README and its history.

## What it cares about
* It opens the real app. It does not show a promise.
* It keeps one copy of the code. The copy is in `AUDIO.Sampler`.

## Its voice
The manifest description says what it is: `EVENT: SEQUENCER & SONG — a pointer: this tile opens AUDIO.Sampler` (`display.json:6`).

## Odd choices, and their scars
A folder here once held 22 copied source files. Nothing built them. PLAN-3324.01 removed them (commit `3b03e45`), because a grep read the copies as live code.

The folder also held a placeholder page. It said the app was not built. Commit `b64014b` keeps it.
