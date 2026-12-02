# Skreen: working rules

Skreen is LiveSkratch's web app (samuelling/scratcher) with a video track added to the tape. Forked at scratcher eb78ee2.

## Shared with LiveSkratch: keep in step

- `src/dsp.js`, `src/worklet.js` and `src/stabs.js` are LiveSkratch's. A fix to the DSP, the decoders, the WOW switching or the stabs in one repo goes into the other in the same piece of work, or say plainly why not. Skreen's only change to `src/worklet.js` is adding `w` (tape write position) and `play` (needle) to the `state` message; carry that if you copy the file across.
- The video layer is all in `src/app.html` ("SKREEN: video on the same tape as the audio"): frames stamped with the tape's write position, shown at the needle.
- Settings are stored under `skreen.` (not `scratcher.`), since both apps live on linglab.org.

## Beat to scratch over

A second source (another tab's sound, a file, or spare interface inputs) that plays straight through at its own level, never on the tape or through the fader. Same code as LiveSkratch's web app (`routeBeat`, `pickBeatTab`, `beatUI`): a change to one goes into the other. Its shared tab is separate from the video's shared tab, and stays shared when the page is hidden; device inputs stop.

## Invisible Hands

`invisible-hands.js` is a copy of the library from samuelling/invisiblehands (with its local lane). Refresh it from there when the library changes. Skreen's outputs, controls and cables are in `src/app.html` ("Invisible Hands: the scratch moves other apps"). Cables are saved by app slug and control id, not peer id. Send to peers on the local lane every frame; throttle everything else to 20 a second. LiveSkratch has the same block (without the video): a change to one goes into the other.

## Never listen in the background

When the page is hidden, stop every microphone, audio-interface input and camera, and suspend audio. A shared browser tab is the one exception (it isn't a microphone, and Chrome can only share again after a click); say so in the help.

## Main view is the guided flow

Step 1 what to scratch, Step 2 how you scratch, Step 3 start. The Setup and Feel tabs are the full controls. Keep new features reachable from the steps where it makes sense.

## Tests

- `python3 build.py`, then load `index.html` in headless Chrome (Playwright, with `--use-fake-device-for-media-stream`) and check for page errors.
- Demo, video file and camera: start, scratch back with `simHand` messages, and check the frame shown matches the needle (the frame's stamp within a frame of `w - play`).

## Commits

End commit messages with the attribution lines given in the session.
