# SKREEN.

Scratch video like a record. Skreen puts the picture and the sound of a video onto one tape, and a controller moves the needle on it, so when you scratch, the picture jerks back and forth in step with the sound.

**Live at [linglab.org/skreen](https://linglab.org/skreen/)** · works best in Chrome.

## What you can scratch

- **Demo video:** built in, nothing to set up. Vocoded "KAAAHHH" and "FRESHHH" stabs with no beat under them, and a dancer filmed to the same 8-second loop, played in step with the sound, so every scratch is easy to see. (If the video can't load, a drawn picture stands in.)
- **A browser tab:** YouTube or anything else playing in Chrome. Chrome asks which tab to share; keep **Share tab audio** on. The tab's own sound is kept off your speakers, so you hear only the scratch. The share stays on when you switch to that tab to pick a video.
- **A video file:** MP4, QuickTime and so on, on a loop.
- **A camera:** its picture and its microphone. Use headphones.

Sound-only sources from LiveSkratch (an audio interface's inputs, an audio file) still work; there's just no picture.

## How you scratch

- **Mouse or trackpad:** drag across the picture (half its width a second is normal speed), or drag the platter.
- **A HeadacheSounds WOW, a Serato or Traktor timecode turntable, or an SC-1000 / SC-500** through an audio interface, set up exactly as in [LiveSkratch](https://linglab.org/scratcher/), which Skreen is built on: Setup tab, pick the input, calibrate.

Live, Record and Loop work as in LiveSkratch: Live snaps back to the present after a scratch, Record plays on from wherever you leave the needle, Loop holds the tape still. The fader cuts the sound; the picture keeps showing so you can see where you are.

## How it works

The audio engine is LiveSkratch's: live sound is written onto a tape (a ring of samples) and the decoded platter movement drives a needle through it. Skreen adds a second track to that tape:

1. Each new video frame (via `requestVideoFrameCallback`, up to 30 a second) is shrunk to 640×360, kept as a JPEG, and stamped with the audio tape's **write position** at the moment it arrived.
2. The screen shows the frame whose stamp is just before the **needle**. The engine reports both positions 60 times a second; Skreen fills in between.
3. In Loop the tape stops being written, so no new frames are added either. Picture and sound can't drift apart, because they are on the same tape.

At the present (Live, platter at 1×) the screen shows the live picture itself, at full quality. Frames cost about 50 MB for 45 s of tape; longer tapes keep fewer frames a second (20 for 2 min, 10 for 5 min). If the picture looks ahead of or behind the sound, **Feel → Picture offset** shifts it.

## Beat to scratch over

Setup → *Beat to scratch over* (or *＋ Add a beat* under Step 3): another browser tab's sound (Chrome, Edge; it goes quiet and plays through Skreen), a file, or spare interface inputs. It plays straight through at its own level, never on the tape and never through the fader, with Skreen or on its own output pair.

## Invisible Hands: scratch other apps

Skreen has [Invisible Hands](https://linglab.org/invisiblehands/) built in. In the Hands card, start or join a room, then **Send the scratch to…** another app's control: the platter's speed, how hard you're scratching, the platter's angle, direction, how far behind live the needle is, or the fader swings that control around wherever its owner left it.

- **Apps open in the same browser on linglab.org** follow every move directly, frame by frame, without the relay (Invisible Hands' local lane).
- **Apps elsewhere** (another computer, MEGA·CV) follow through the relay, about 20 times a second and a beat later: modulation more than sync.
- **Other apps can scratch Skreen:** a remote hand on the record (with the on-screen platter as the controller; 0.625 is playing at 1×, 0.5 is held still), the cut, Live / Record / Loop, and Now. MEGA·CV's LFOs and envelopes make good robot scratchers.

## Limits

- Tab sharing with sound needs Chrome or Edge on a computer. Safari and phones can't share a tab's sound.
- Protected video (Netflix and the like) shares as a black picture.
- A shared tab keeps sharing while Skreen is hidden (Chrome shows its sharing bar); microphones and cameras are switched off whenever Skreen is hidden.

## Building

`python3 build.py` inlines `src/dsp.js`, `src/worklet.js` and `src/stabs.js` into `src/app.html` → `index.html`.
