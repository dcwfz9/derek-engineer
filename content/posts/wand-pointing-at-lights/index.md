---
title: "Controlling My Lights by Pointing at Them"
date: 2026-12-08
draft: false
tags: ["home-assistant", "python", "hardware-in-the-loop", "home-lab"]
description: "Point at a light from the couch, then raise or lower your hand to set it. The tests went well and the data was great, but it wasn't reliable enough to keep."
---

I wanted to control the living room lights from the couch without picking anything up: point at a light, then raise or lower my hand to set it. A webcam and a pose model seemed like enough to try it.

I ran it for about two weeks, first as tests on the couch and then for a week of normal use. The tests went well and produced some really good data, but it wasn't reliable enough to keep, so it's off now. The project is called wand.

## How it works

[MediaPipe's pose model](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) finds 33 points on my body every frame, in the picture and in 3D. wand draws a line from my shoulder through my fingertip and compares it with lines I taught it. Teaching is wand naming each device while I point at it and hold for a second, sitting back and sitting up, with each arm.

To grab something I hold a point still. wand picks the device with the closest taught line (it has to beat the next device by 4°) and says the device's name out loud. After that my hand works as a slider: raising or lowering it dims the donut (an IKEA lamp), with 30° of arm movement covering the full range, and an on/off light switches once my hand passes 12°. The ceiling and kitchen lights are grabbed too high to raise my hand any further, so those flip on a pull down, like a light cord. [Home Assistant](https://www.home-assistant.io/) does the actual switching.

```mermaid
flowchart LR
  cam["Camera"] --> mp["MediaPipe pose\n33 body points"]
  mp --> wand["wand\npick + slider"]
  wand -->|"on, off, dim, volume"| ha["Home Assistant"]
  ha --> lights["Lights and TV"]
  wand -->|"says the name"| spk["Speaker"]
```

## First night

Claude wrote the first version on November 24 and I tested it on the couch that night. The first teach skipped 7 of 15 holds because MediaPipe reads a straight arm anywhere from 110° to 150° at the elbow, so the straight-arm check was too strict. After loosening it, 15 of 15 went in.

The main test from then on was a quiz: wand names a device, I point at it, and it logs what it grabbed. The first quiz got 13 of 20 right with no wrong picks (the other 7 grabbed nothing). The donut worked as a slider in both directions, and the on/off lights switched every time.

## Eye line vs shoulder line

The first version used the line from my eye through my fingertip, since that's how people aim. The shoulder line turned out better. Replaying a full teach, the shoulder line got 26 right, 0 wrong and 4 nothing, and the eye line got 20 right, 3 wrong and 7 nothing. At the TV the eye line's taught points spread 69° depending on which arm I used, vs 26° for the shoulder line.

![Two scatter plots of where each taught point landed, seen from the couch. With the eye-to-fingertip line the TV's points spread 69° wide and overlap the donut and the floor lamp. With the shoulder-to-fingertip line they spread 26° and each device forms its own cluster.](figs/pointing-map.png)

## Two cameras

On day two I added my [Logitech C925e](https://www.logitech.com/en-us/products/webcams/c925e-business-webcam.960-001075.html) at the right end of the TV stand, with the MacBook's camera at the left end, to get real depth.

Claude calibrated the two cameras without a checkerboard by using my body as the target. It found 4,497 moments where both cameras saw me within 10ms of each other (60,636 pairs of matching joints) and solved for both cameras' focal lengths and their positions relative to each other. The median reprojection error was 2.7 pixels. Scaled by my shoulder width, the cameras came out 71 centimeters apart (I'd guessed about a meter) and I was sitting 2.5 meters away.

It then placed each device where the lines from 57 of my pointing holds cross. The lines pass within 7 to 25 centimeters of each device. Depth along the pointing direction is the weakest part: the TV lands about a meter in front of where it actually is.

{{< iframe src="/wand/room3d.html" height="640" title="Wand Room Model" caption="My living room as the two cameras saw it: the devices wand knows, placed where 57 pointing lines cross, with the quiz replayed. Drag to spin. Built from body points only, never pictures." >}}

Real 3D ended up worse than the taught examples. Casting a line from my arm at each device's 3D position got at best 40 right, 3 wrong and 17 nothing over the 60 quiz trials. My pointing line misses the actual device by a median 8 to 10° (up to 25°), and the taught examples already include that error since they're made of my own pointing.

The second camera did help as a second opinion, though. Averaging both cameras' nearest taught examples got 54 right, 1 wrong and 5 nothing on held points, vs 49, 1 and 10 for the MacBook alone, so it halved the misses without adding wrong picks.

Two other findings from that day:

1. The MacBook's camera made my arm lines wobble about twice as much as the Logitech's (13.5° vs 7° in the worst tenth of frames, same five minutes, while I was facing the MacBook).
2. Tilting a camera in place barely matters. Opening the MacBook's lid from 91° to 100° moved MediaPipe's lines by less than 2°, because its 3D points follow the line of sight rather than where the camera points. Moving the camera is what throws things off.

## Quiz by seat

That evening's quiz was 60 trials across three seats, taught only from the middle seat: 49 right, 8 wrong and 3 nothing, plus zero grabs during a free minute where I just sat there. By seat it was 18 of 20 at the left end, 19 in the middle and 12 at the right end, so the seat I hadn't taught from cost more than the camera choice.

## Left arm vs right arm

The 8 wrong picks weren't sloppy grabs. In 7 of them wand grabbed during the stillest half second of the trial, so a wider margin wouldn't have fixed them. The actual cause was my arms: for the same device, my left and right shoulder lines differ by about 30°. The TV sits 4 to 13° to one side on my right arm and 35 to 39° on my left. wand was comparing each point with examples from either arm, so a left-arm point at one device could match a right-arm example of a different one.

The fix was to only compare against examples taught with the same arm, and to start the ceiling zone at 52° instead of 45° (all my real ceiling points were above 56°). Replaying the quiz frame by frame:

| Matching against | MacBook (right / wrong / nothing) | Logitech (right / wrong / nothing) |
|---|---|---|
| Either arm's examples | 48 / 9 / 3 | 40 / 4 / 16 |
| Same arm only | 51 / 3 / 6 | 46 / 3 / 11 |

Before this fix, teaching more seats actually made it worse: adding the other seats' examples dropped it from 49 right to 39, because the other arm's examples crowded every margin.

## Pose models and hands

I let it record ten minutes of video so we could replay the same quiz through MediaPipe's three pose models:

| Model | Right | Wrong | Nothing | Time per frame |
|---|---|---|---|---|
| Lite | 34 | 7 | 19 | 8ms |
| Full | 48 | 8 | 4 | 13ms |
| Heavy | 32 | 9 | 19 | 52ms |

This favors full a bit since the taught examples came from it, but full was clearly good enough. The video was deleted afterward.

I also hoped the shape of my hand could tell a real point from a raised arm. At 2.5 meters my hand is about 24 pixels from wrist to fingertip at 720p. MediaPipe's hand model found a hand in 47% of raised-arm frames, and a pointing hand (index out, the rest curled) in only 5 of 57 real grabs, so that wasn't usable.

## A week of normal use

For the last week I taught it from the middle seat, moved it off the MacBook so it ran on its own, and just used the room normally. I also switched its voice: the Mac's built-in voice sounded like text-to-speech from the 90s, so device names now came from [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M), a small voice model running locally through [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx). And I asked for an undo, so after a switch I could move my hand back the other way to cancel it.

The logs showed a new way for it to fail about every other day:

- **Phone in hand.** Holding a phone puts my elbow at 100 to 120°, which is close enough to straight. On the first day the pendant got grabbed 78 times. Claude raised the bar to 130° and checked it at the moment of the grab instead of only when a point starts. I also took the pendant, floor lamp and donut off the list, since they're my ambient lights and a motion sensor already handles them.
- **Lying down.** On December 3 the kitchen light got grabbed 48 times, with my head about level with my hips.
- **A jacket.** On December 5 I wasn't even in the room. My jacket and backpack on the couch looked like a person pointing at the ceiling, which caused 20 grabs in three minutes and flipped the ceiling light five times. Claude found that when I'm sitting, my eyes are well above my hips in the picture (0.2 to 0.4 of its height), while the jacket's "eyes" were level with its "hips". So wand now only grabs for someone sitting up. Replayed on that week's logs, the rule blocked the jacket and 30 of 33 other grabs that didn't switch anything, and kept all 8 switches I made sitting up.
- **The TV.** On December 6 the TV got grabbed 67 times and its volume changed 981 times.

![Bar chart of grabs per day from December 1 to 7: 244 on the setup day with a phone in hand, 28, 71 lying down, 2, 21 from a jacket on the couch, 71 from the TV, and 1. Fixes went in on December 2 and December 5.](figs/grabs-per-day.png)

Each fix handled the problem it targeted, and then something new came up. Ultimately it didn't match the reliability I need to use it day in, day out, so I turned wand off.

The data was the best part. That week logged about 88,000 arm positions, almost five hours of me with an arm up and not pointing at anything, which is exactly what a smarter version would need.

{{< video src="figs/stick-figure.mp4" caption="What wand kept from the camera: 33 body points a frame, never a picture. About a minute of me pointing, redrawn from the log." >}}

## What I'd try next

1. A small model trained on those logged arm positions to decide whether I'm actually pointing, instead of hand-tuned rules.
2. A confirm step: point, then say a word or give a thumbs up. [Flick](https://github.com/joselcaguilar/flick), the closest project I found, confirms with a thumbs up or down. I didn't find anyone else doing whole-body pointing from across a room outside of research labs.
3. An IR camera for the dark. I never tested lights off for real. In a simulation on 150 photos, MediaPipe found the person in 97% of normal color photos and only 37% of noisy night-time IR.

---

*[How this was built](/how-i-work/): Claude Code wrote wand and everything around it: the picker and slider, the stereo calibration and 3D page, and the replay and bake-off scripts. I came up with the idea and set the method: teach by seat and by arm, quiz every change from the couch, replay every proposed fix on the recorded data before trusting it, add a second camera, and call it when the week of real use said no. I set up and moved the cameras, did all the pointing, and decided what counted as working. Tested: on my couch with a MacBook Air camera and a Logitech C925e (November 24 to 26), then a week of normal use (December 1 to 8). Not tested: lights off, and seats I didn't teach in the final week.*
