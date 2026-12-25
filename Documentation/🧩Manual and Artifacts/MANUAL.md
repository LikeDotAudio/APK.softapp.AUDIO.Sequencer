# Manual — Sequencer & Song

This manual uses ASD-STE100 Simplified Technical English.

## Purpose
You program drum patterns in steps and join patterns into a song. The tile `Sequencer & Song` opens the Sampler on this view. The code is in `AUDIO.Sampler`.

![Step sequencer view of the Sampler](../%F0%9F%93%B8Shots/sequencer.png)

*The Sampler on the sequencer view. No pattern is programmed yet.*

## Before you start
* Use a current Chrome or Edge browser. 
* Open the portal that serves `APK:Softapps`. A plain `file://` page does not work.

## Start
1. Open the Launch Pad.
2. Select the tile `Sequencer & Song`.
3. Wait for the Sampler to show the view.

You can also open this address directly: `APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/sequencer`.

## Screen
The PADS and SEQ views show together. The grid has one row for each pad and sixteen step buttons. The bottom bar has REC, PLAY, TAP, Save Pattern and Config.

## Operation

1. Open the tile.
2. Select a step button to set a hit.
3. Select the same step button again to clear it.
4. Press the Space key to start the sequence.
5. Press the Space key again to stop it.
6. Set the tempo and the swing in the Config menu.
7. Select **Save Pattern** to keep the pattern.
8. Open the SONG tab to put patterns in order.
9. Select the export command to download the song as a `.json` file.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| The Space key does nothing | The pointer is in a text field | Select an empty area, then press Space. |
| No sound | The browser blocked audio before the first click | Select any pad one time. |
| The song file has no audio | The file stores names, not audio | Choose the sound folder again on import. |
| The tile is not on the Launch Pad | The portal serves an old image copy | Rebuild `WEB.OsApi` and `WEB.Frontend-Assets` with `up-stack.sh`, then reload. |
| The tile opens a folder, not the panel | `display.json` has no `app` value | Restore the `app` line and run `build_os_manifests.py`. |

## Limits
* The tempo range is 40 to 300 BPM.
* Swing is from 50 (straight) to 75.
* This repository holds no code. Changes to the panel go into `AUDIO.Sampler`.
* The view opens in your browser only. Your settings stay in that browser.
