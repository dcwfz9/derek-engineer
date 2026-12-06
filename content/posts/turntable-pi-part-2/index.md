---
title: "The Turntable Pi, Part 2: Click Maps, a Smoke Alarm Listener and a USB Bug"
date: 2026-12-05
draft: false
tags: ["raspberry-pi", "home-assistant", "python", "home-lab", "claude-code", "hardware-in-the-loop"]
series: ["Turntable Pi"]
specs:
  device: "Audio-Technica AT-LP120XUSB, a Raspberry Pi 3, a CM108 USB mic, a combination smoke and CO alarm"
  tools: "Python, NumPy, SciPy, ALSA, usbmon, MQTT, Home Assistant, Claude Code"
description: "The Pi that listens to my turntable now keeps the audio and maps the clicks and pops on each record. Then the USB mic I added for the smoke alarm broke the recordings."
---

The Pi from [part 1](/posts/spare-pi-listens-to-my-turntable/) has heard every record I've played since October.

I wanted to see where the bad spots on a record are before I clean it, and whether cleaning does anything. The Pi also had a USB mic plugged in that was too weak for a voice assistant, and my smoke alarm has no way to tell Home Assistant it's going off, so the mic got that job.

![Two maps of the same record side seen from above: dark discs with blue and orange dots for clicks and grey rings where songs start. Left, with fuzz on the stylus: dense dots and two lines marking clicks that repeat once a revolution. Right, after brushing the stylus: about half as many dots and one shorter line at 12 o'clock.](figs/record-maps.png)

Side B of Hazlett's *last night you said you missed me*, played twice on October 27: with fuzz on the stylus, then after I brushed it off. Each dot is a click on the record seen from above, and the orange ones are louder. A line is a mark: a click that comes back at the same spot every revolution.

## Mapping the clicks

The Pi keeps the audio now, a FLAC file per side. Every night at 3:40 my Mac mini copies the new ones off, cuts them into side plays and draws each one as the record seen from above.

```mermaid
flowchart LR
    DECK["deck's\nUSB audio"] --> PI["Pi 3\nFLAC files"]
    PI -->|"every night\n3:40 AM"| MAC["Mac mini\ncut into sides"]
    MAC --> CLICKS["find clicks\nand marks"]
    CLICKS --> MAP["draw the record\nfrom above"]
```

Claude wrote the click detector. Music is predictable from the samples just before it, and a click isn't, so a sample that misses its prediction by 20 times the usual error around it starts a click. It looks at left, right and their difference: music mixed to the center cancels in the difference, and on this deck most clicks push the two channels in opposite directions, so they stand out there. Music has sharp edges too, but they come in trains, one per cycle of a distorted note, while a click comes alone, so a spike with close neighbors gets thrown out.

![Two panels of click dots by their peak level. Top: a minute of Portal, side 2, with the music level as a grey band, blue ticks between -45 and -35 dBFS and orange pops above -35, with dashed lines at both. Bottom: 20 seconds of an end groove, where the same click comes round every 1.8 seconds.](figs/clicks.png)

Clicks from October 25, each at its own peak with the music under it filled in and subtracted. Pops peak at -35 dBFS or louder, ticks between -45 and -35, and anything quieter is crackle, which isn't counted. In the end groove (bottom) the same click comes round every revolution.

On clean music it found about 9 clicks a minute that weren't there, and it catches most clicks in the quiet but only about half of the ones as loud as the music. So the number I trust is clicks a minute in the quiet stretches.

A scratch sits at one spot on the record, so it clicks once a revolution. The code folds every click onto one 1.8-second revolution and looks for a slice of it with more clicks than chance would put there. That's a mark. On the map, the angle is where in the revolution a click fell, with the strongest mark at 12 o'clock, and the radius is how far into the side it came, estimated from the side's length. Grey rings are where songs start, and the label is the album cover.

The same geometry works for the music itself. Each point on the disc is a moment in the side, so the whole groove can be drawn with brightness for loudness:

![Side B drawn as its spiral groove on a dark disc: teal bands that get brighter where the music is loud, thin dark rings at the quiet stretches, song numbers 1 to 5 at 9 o'clock, and the click dots on top, piling up at 12 o'clock.](figs/groove.png)

Side B with fuzz on the stylus, all 650 turns, the same play as the left map at the top. Dark rings are quiet stretches, like the gaps between songs, and the dots are its clicks.

## Fuzz on the stylus

The maps at the top are one side played twice. On October 27, at the end of side B, the stylus didn't catch the end groove. It slid across the record to the edge, about 3 seconds of scraping, and rode the edge for 33 minutes until I lifted it. A skid like that could scratch the record, and a fresh scratch from a stylus dragged across turning grooves would show up as a spiral of new clicks. Claude looked for one in the next play and found nothing stronger than random clicks make.

{{< video src="figs/click-map.mp4" poster="figs/click-map-poster.jpg" caption="The play with fuzz on the stylus, 19 minutes at 65 times speed: the groove fills in behind the stylus and each click appears when it happened. The ones at 12 o'clock pile up into the mark." >}}

The stylus had fuzz on it. I brushed it off without touching the record and played the side again, and this time it locked into the end groove. In the quiet stretches the clicks went from 48 a minute to 20, and over the whole side from 1,142 to 613. The strongest mark went from 197 clicks to 64 and the weaker one dropped out, which I didn't expect from cleaning the stylus. It's one pair of plays, though, and dust moves between plays anyway: more than half the clicks in the second play were in new places. I'd want a few more pairs before I believed the half.

## The shelf so far

The nightly job draws every side I play, so after a month there's a shelf of them:

![Six click maps in a grid, each with its album cover as the label, ranked from 20 to 159 clicks a minute in the quiet: Hazlett side B, Balu Brigada's Portal sides B and A, Vacation Manor's Girl, Say sides A and B, and Hazlett side A.](figs/record-wall.png)

One clean play of each side, ranked by clicks a minute in the quiet. Most of these rest on under a minute of quiet, so close ones could swap places, and Hazlett's side A was played the morning of the fuzz, before I brushed it off. The new Hayden Everett record isn't here, since every play of it so far was during the mic tests below.

## Listening for the smoke alarm

Smoke and CO alarms beep in standard patterns: three half-second beeps and a pause for smoke, four quick beeps and a longer pause for carbon monoxide. Mine is a combination unit, and both come out of the same horn at about 3 kHz, which I measured on October 29.

![A spectrogram of 20 seconds of room sound: a tone near 3 kHz in two groups of three long beeps, each labeled smoke, then two short groups labeled CO.](figs/alarm.png)

My alarm's test button, recorded with the room mic on October 29: two smoke cycles, then carbon monoxide. At this scale each group of four quick CO beeps blurs into one mark.

Claude wrote a second service for the Pi, the room listener, with its own process and its own sound card, so it couldn't disturb the turntable listener. That part didn't go to plan, but not because of anything in the code. It doesn't listen for a frequency. It looks for a tone standing well above its neighbors in the spectrum, anywhere from 400 Hz to 5 kHz, that starts and stops with the timing of one of those patterns.

```mermaid
flowchart LR
    MIC["USB mic on\nthe speaker"] --> RL["room listener\non the Pi"]
    RL -->|"MQTT"| HA["Home Assistant"]
    HA -->|"critical push"| PHONE["my phone"]
```

I had it wait for two cycles in a row. Over about 10 hours of my records, music made a single smoke- or CO-like cycle a few times an hour, but never two in a row. Two cycles means an alarm gets reported about 8 seconds after it starts, and Home Assistant sends a critical push that sounds through silent mode and Do Not Disturb. On my alarm's recording mixed under music, it caught smoke and CO in 18 of 18 clips down to 10 dB under the music, and nothing in the 10 hours of records set it off.

## The mic that broke the recordings

The room listener ran for a day. Then I blew the dust off the platter, put on a brand-new record and asked whether the clicks had gone down. They'd gone up, a lot. The same side of Vacation Manor's *Girl, Say* EP went from 29 and 38 pops a minute over the music with the mic idle to 166 while Claude was testing the mic and 452 with the room listener on. Claude switched the room listener off, then switched the mic on and off in phases while I played one side of the new record. That's the top chart.

![Two bar charts of clicks per minute in seven phases. October 31, before the fix: about 20 with the mic off, and 419, 636 and 469 with the mic open, in orange. December 5, with the fix: 186 to 475 in every phase, mic open or not.](figs/mic-test.png)

Every click the detector found, crackle included, so these don't compare with the quiet-stretch numbers above. Orange is the mic open, alone or with the room listener running.

The rate jumped within 30 seconds of each switch, and a plain `arecord` of the mic, with none of the listener's Python, did it too. So it wasn't the record, the platter or the CPU. It was the mic being open at all. Here are 5 seconds from quiet passages of the new record, both turned up by the same amount so the clicks are easy to hear:

{{< audio src="audio/mic-off.mp3" caption="Mic off: 3 clicks in 5 seconds." >}}

{{< audio src="audio/mic-on.mp3" caption="Mic on, with the room listener running: 31 clicks in 5 seconds." >}}

Moving the mic to my other Pi would have avoided it, but two USB devices on one Pi should work, so I wanted the cause. With the mic recording, `arecord` needed 60.9 seconds to capture 60 seconds from the deck: about 15ms of audio lost every second. [usbmon](https://docs.kernel.org/usb/usbmon.html) showed the deck's audio endpoint coming back empty 145 times in 8 seconds. Each empty packet is a missing millisecond of audio, which the detector hears as a click. The driver resubmitted each transfer within about 6µs, so it wasn't software being slow.

```mermaid
flowchart LR
    DECK["deck's codec\n12 Mbit/s"] --> HUB["Pi 3's built-in\nUSB hub"]
    MIC["room mic\n12 Mbit/s"] --> HUB
    HUB -->|"480 Mbit/s"| CTRL["Pi 3's USB\ncontroller"]
```

Both are full-speed devices behind the Pi 3's built-in hub, which runs at high speed to the USB controller, so their traffic goes through split transactions. My guess is that's where the deck's packets get dropped. `dwc_otg.fiq_fsm_mask=0x3` did nothing. Forcing the whole USB tree to full speed with `dwc_otg.speed=1` in `cmdline.txt` fixed it: no empty packets, and with the room listener running the deck captured 180 seconds of audio in 180.048 seconds. The cost is the Pi's Ethernet, which drops to USB 1.1 speed. This Pi is on Wi-Fi, so I don't mind.

## Back on

On December 5, with the fix in, I played side A of the Hazlett record while the Pi ran the same seven phases: the bottom chart. That side pops a lot on its own, and the mic-on phases sit in the same range as the mic-off ones, with no jump at any switch. The dropped packets also had a fingerprint, since a lost packet takes out both channels at once. In October about two thirds of the clicks in the mic phases hit both channels, against 10 to 24% with the mic off. This time it was 17 to 34% in every phase.

Then I pressed the alarm's test button with the room listener running, set to report after one cycle for the test. It called smoke, then carbon monoxide a second later, and both pushes reached my phone. The press gave one full smoke cycle and two CO cycles, so with the normal two-cycle rule it would only have reported the carbon monoxide. A real alarm doesn't stop after one cycle. The room listener has been on since, back on the two-cycle rule.

## Smaller fixes

- **The green LED was never wired backwards.** A blink test on October 26 looked inverted, so Claude flipped it. On October 29 I noticed the idle blip showing as solid green with a short blink off, which was the flip. It's gone now. I don't know why the first test looked inverted.
- **Wi-Fi.** On October 28 the Pi dropped off Wi-Fi for 31 hours, and the system log lived in RAM, so there was nothing to read after I power-cycled it. Now the connection retries forever with power saving off, a watchdog restarts the network after 6 minutes without the router and reboots after 20, and the log stays on disk. It's dropped ten times since, mostly for about 2 minutes, and came back each time without a reboot.
- **A limit on idle recording.** The skid kept a file open for all 33 minutes. Sound with the deck idle now stops recording after 5 minutes.
- **Music on the bookshelf speakers looked like a record.** The speakers' two inputs are tied together, so music cast to the Chromecast Audio on the other input leaks into the turntable's USB codec, even with the deck off. The "Side's over" and still-spinning pushes now skip while the speakers play. The wind-down and the stylus hours don't check yet.
- **Song-length lookups on a full side.** On November 25 it named every song on a side of Balu Brigada's *Portal* about 15 seconds in, a 77-second interlude included.

## Future work

- **IR.** The IR LEDs came; I haven't wired them yet.
- **More fuzz pairs.** The stylus result is one before and after.
- **Low-battery chirps.** The room listener already flags them; a push for them comes later.
- **45s.** Still only tested at 33⅓.

---

*[How this was built](/how-i-work/): Claude Code wrote the recorder, the nightly sync, the click detector and its tests, the record maps, the room listener and its tests, the Wi-Fi watchdog and the Home Assistant automations, read the USB traces, and did the installs over SSH. I asked for the record maps, picked the smoke alarm as the mic's job, played the records, brushed the stylus, pressed my alarm's test button for the recording and again for the live test, measured its pitch, chose to wait for two beep cycles, caught the LED showing the wrong pattern, asked whether the clicks had gone down, which turned up the mic problem, and had it fixed on this Pi instead of moving the mic. Tested: the click detector on clean music and with real clicks mixed in, one side played before and after brushing the stylus, the room listener on a recording of my alarm, on that alarm mixed under music and on about 10 hours of my records, the mic switched on and off during a played side before and after the fix, the USB fix with no record playing, and one press of the alarm's test button through to my phone. Not tested: a real fire or carbon monoxide alarm, the two-cycle rule on my alarm itself (only on its recording), low-battery chirps from a real alarm, IR (not wired yet) and 45s.*
