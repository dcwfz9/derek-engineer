---
title: "One ESP32 Per Room: an IR Blaster That Also Tracks My Phone"
date: 2026-12-22
draft: false
tags: ["esp32", "home-assistant", "hardware-in-the-loop", "home-lab"]
specs:
  device: "ESP32 DevKit (ESP-WROOM-32), BC337-25, CHANZON 940 nm IR LED, Flipper Zero"
  os: "ESPHome 2026.11.3, Home Assistant, Bermuda 0.8.7 with one patch"
  tools: "Claude Code, ngspice 45.2 (KiCad's), a Flipper Zero as the IR test receiver"
description: "A freeform IR blaster on an ESP32 that also works as a Bluetooth room-presence scanner. Simulated before soldering, tested with a Flipper, and it put my phone on the floor plan."
---

I wanted my fan and speakers in Home Assistant, and I wanted to finally try room presence. One cheap ESP32 per room can do both: send IR to whatever is in that room and listen for my phone's Bluetooth. Most of this already existed as parts. What was new for me was putting the two jobs on one board and seeing how far the pictures could carry the build. So far that's one IR head, one board that only listens, and the Bluetooth in the mini PC that runs Home Assistant.

{{< iframe src="/ir-blaster/head3d.html" height="440" title="IR Head Model" caption="The finished head: the BC337 flat face up, the IR LED against its top end, the 470 Ω and 22 Ω resistors on its legs, three wires back to the ESP32. Drag to spin, pinch or scroll to zoom." >}}

{{< blocks caption="One board, two jobs: Bluetooth in from my phone, infrared out to the devices, both through Home Assistant." >}}
box phone 0 0 iPhone | private BLE address
box esp 1 0 ESP32 | ESPHome
box head 2 0 IR head | BC337 + 940 nm LED
box ha 1 1 Home Assistant | Bermuda, floor plan
box dev 2 1 Fan, speakers | Rowenta, Edifier
bt phone esp adverts
wire esp head GPIO4
ir head dev 38 kHz
wifi esp ha <> ESPHome API
{{< /blocks >}}

## The circuit

The IR side is the standard low-side switch. GPIO4 drives a BC337-25 through 470 Ω, and 5 V from USB runs through 22 Ω and the IR LED into the collector. I pulled the BC337 out of a transistor kit I've had since 2020 and the LEDs are a 100-pack of CHANZON 940 nm parts.

![Schematic: VIN 5 V through R2 22 Ω and the IR LED to the BC337 collector, emitter to ground, GPIO4 through R1 470 Ω to the base, and an optional TSOP38238 receiver on GPIO14.](figs/schematic.png)

I didn't want it on a breadboard. The agent drew a freeform layout where the leads solder to each other: the transistor lies flat face up with its legs pointing back toward the cable, the LED sits against its top end, and the 22 Ω rides above the gap between the base and emitter legs. The 3D model shows the finished shape, but it's not what you solder from. My first round of 2D drawings were just the 3D model viewed from the side, which didn't help. The second round spread everything out so every joint shows:

![Exploded wiring view: yellow GPIO4 wire to the 470 Ω (J5) to the B leg (J4); black GND wire to the E leg (J6); short LED leg to the C leg (J1); long LED leg to the 22 Ω (J2) to the red 5 V wire (J3).](figs/exploded-wiring.png)

## Simulating before soldering

I asked for a SPICE run before I picked up the iron. PSpice isn't on my Mac, but KiCad ships ngspice as a library, so the agent drove it from Python:

```python
ng = ctypes.CDLL("/Applications/KiCad/KiCad.app/Contents/Frameworks/libngspice.0.dylib")
ng.ngSpice_Init(send_char, send_stat, on_exit, None, None, bg_running, None)
ng.ngSpice_Circ(netlist_lines)       # the circuit below, as a C string array
ng.ngSpice_Command(b"tran 20n 1.25m")
```

```text
R1 gpio b 470
Q1 c b 0 QBC337_25
R2 vin a 22
D1 a c IR940
* GPIO: 38 kHz, 50 % carrier gated by one 560 us NEC mark
BG gp 0 V = 3.3 * (v(car) > 0.5 ? 1 : 0) * (v(env) > 0.5 ? 1 : 0)
```

![Two plots from the simulation. Top: LED current during one NEC mark, 38 kHz pulses up to about 150 mA for 560 µs, then off. Bottom: three carrier cycles, GPIO4 swinging 0 to 3.3 V and the collector dropping to 0.10 V when on.](figs/spice-mark.png)

The plan was 27 Ω. My kit had every value around it but no 27, so R2 changed in one line and everything re-ran. That's the part I liked: once the sim exists, a parts-drawer problem takes a minute to check.

| | 27 Ω (planned) | 22 Ω (built) |
|---|---|---|
| LED peak | 124 mA | 149 mA |
| average inside a burst | 65 mA | 78 mA |
| average over a whole NEC frame | about 26 mA | about 31 mA |
| Vce(sat) | 0.08 V | 0.10 V |

The bag only says 20 mA, which is the current the forward voltage is quoted at, not a limit. Similar 940 nm LEDs allow 100 mA continuous and 1 A in short pulses, and remote-control duty is short and rare. Worst case, I have 99 spares.

One caveat on the numbers: I couldn't download a manufacturer SPICE model for the BC337-25, so that one is fitted to the datasheet. A standard 2N2222A model lands within 4 mA and 0.1 V, because the resistors set the current, not the transistor.

## First light, then a walk

With the head soldered and on the board, a Home Assistant button sent a test NEC code and the Flipper on my Mac decoded it, first try:

| | Measured by the Flipper | NEC spec |
|---|---|---|
| header | 8982 / 4517 µs | 9000 / 4500 µs |
| bit marks | 527 to 555 µs | 562 µs |
| 0 / 1 spaces | 575 to 581 / 1689 to 1711 µs | 562 / 1687 µs |

Then I walked the board around on a battery pack while the Flipper recorded. My first walk was wasted: I pressed the carrier-test button instead of the NEC one, so the Flipper heard raw 38 kHz and nothing it could decode. Second walk, 15 of 15 presses arrived and 14 decoded:

| Spot | Decoded |
|---|---|
| where the projector sits | 3 of 3 |
| back corner, pointed down behind a dresser | 2 of 3 |
| record player, outside the bedroom door | 3 of 3 |
| bedroom door, bounced off the projector wall | 3 of 3 |
| back wall of the living room | 3 of 3 |

So one LED at 149 mA reaches anything in line of sight and survives bounces. It still needs to roughly face the device, which means one board per room, but placement can be generous: on top of a cabinet, behind a speaker. Mine sits on the turntable, powered from the turntable's Raspberry Pi.

## Flashing over Wi-Fi through Home Assistant

The first flash was over USB from the Mac. After that, the agent found it couldn't reach the board over Wi-Fi from the Mac, but Home Assistant could, and its ESPHome add-on exposes the same build-and-upload API its Install button uses. A short script now builds and flashes any board through it:

```python
ws = connect(f"{ha}/api/hassio_ingress/{entry}/compile", additional_headers={"Cookie": f"ingress_session={session}"},
             ping_interval=None)   # HA's proxy doesn't answer keepalive pings mid-build
ws.send(json.dumps({"type": "spawn", "configuration": "ir-bedroom.yaml"}))
```

That `ping_interval=None` cost one failed build. The first build on the add-on also downloads the ESP32 toolchain; after that it's about 30 seconds to build and 15 to flash. The remotes are plain ESPHome buttons:

```yaml
remote_transmitter:
  pin: GPIO4               # never inverted: true, idle would mean LED on
  carrier_duty_percent: 50%

button:
  - platform: template
    name: "Speakers volume up"
    on_press:
      - remote_transmitter.transmit_nec: {address: 0xE710, command: 0xC33C}
```

The speaker codes are my own Flipper capture. The [VU5670 fan codes](https://github.com/Lucaslhm/Flipper-IRDB/tree/main/Fans/Rowenta) came from the public Flipper IR database, as raw timings. Both work. The projector stays on the Flipper bridge I already had: from where the board sat, its power code didn't reach it.

## The kitchen air sensor caught the soldering

My [VINDRIKTNING](/posts/ikea-vindriktning-esp8266/) in the kitchen picked up the soldering from the other end of the apartment. The soldering shows up as short spikes that fall back in minutes. The litter box clean cycle and my shower (steam reads as particles) are bigger.

![Kitchen PM2.5 from 18:30 to 03:00 with soldering, heater, litter box and shower marked, over living room temperature and humidity. Soldering spikes at 19:33, 21:22 and 22:06; a litter box spike at 22:53; a shower spike to 60 at 00:41; the baseline doubles from 22:15 and stays up.](figs/kitchen-air.png)

The level doubled at 22:15 and stayed up all night. It isn't the heater: the living room temperature shows the heater cycling through the evening and off overnight while the level stayed high. My best guess is damp outside air through the cracked kitchen windows, but that's a guess.

## Bluetooth presence on the floor plan

Both boards run as Bluetooth proxies for [Bermuda](https://github.com/agittins/bermuda), which turns signal strength into a distance to each scanner and calls my room the room of the closest one. iPhones randomize their Bluetooth address, so Bermuda needs the phone's IRK through [Private BLE Device](https://www.home-assistant.io/integrations/private_ble_device). On my Mac it wasn't where the guides said. It was in the System keychain, under the entry whose account is `Public` plus the phone's Bluetooth address from Settings.

The agent added a Presence tab to my floor plan dashboard: the room Bermuda picks lit up, a ring around each scanner sized by its distance, and a marker where they meet.

![Floor plan Presence tab with me in bed: the bedroom highlighted, a ring around the kitchen, turntable and Beelink scanners, and a marker in the bedroom.](figs/presence-bed.png)

Getting the rings right took most of a morning:

| Problem | Fix |
|---|---|
| distances read 1.5 to 2.5x too far | reference strength set from my bed and shower spots |
| Home Assistant reports the distances in feet (US units); we read them as metres for a while | caught when the rings didn't match the numbers |
| near was right, far read about half | attenuation 3 to 2 |
| the kitchen board is mounted up high and hears everything | its 1 m calibration made it win from 7 m away, so that correction came back out, and I later moved the board lower |

Then I tested it properly. The agent made a page for my phone with ten marked spots. I stood at each one for about a minute with the phone in my pocket and tapped when I arrived and left, while a script recorded every reading.

![Floor plan of the walk: ten numbered spots, each joined by a dashed line to where the marker landed. All eight spots in the living room, kitchen and bedroom got the right room. The hall and shower spots were both placed in the living room.](figs/walk.svg)

| | Result |
|---|---|
| rooms with a scanner | right room at 8 of 8 spots |
| hall and shower, no scanner | 0 of 2, both called the living room |
| marker to where I stood | 1.9 m off on average, 0.3 to 3.0 m |

It works for rooms, if the room has a scanner. It does not work for where in a room. The marker is held inside the room Bermuda picked, so even that 1.9 m flatters it, and a phone lying still read anywhere from 1 to 18 m from one scanner. That's what signal strength gives you.

The agent also read through Bermuda's code and found that a scanner that stops hearing the phone can hold on to the room for up to 30 seconds. The fix is one condition, open as [a pull request](https://github.com/agittins/bermuda/pull/932). I've been running it at home since December 22, after the walk, so I don't have a before and after yet.

## What would actually fix the distances

Bluetooth Channel Sounding measures distance from phase and timing instead of strength. iOS 27 supports it on iPhones with Apple's N1 chip, with the phone doing the measuring to small beacons ([Apple's docs](https://developer.apple.com/documentation/nearbyinteraction/nidevicecapability/supportsbluetoothchannelsounding.md)). The ESP32 can't: Espressif lists it as [unsupported on the whole family](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32/api-guides/ble/ble-feature-support-status.html), and it lives in the radio, not in code I could write. The beacon chips that can do it, like Nordic's nRF54L15, don't have iPhone support yet.

## What's next

None of this is done yet:

- **A scanner in the hall.** It's the gap the walk found, and it sits right next to the shower.
- **More IR heads.** Same circuit and the same shared config, with a different remote in each room.
- **The Roomba, as a control.** It broadcasts over Bluetooth too, and Bermuda already tracks it on its dock. It does the same job on repeat: it moves slowly, starts and ends in the same place, and can't go through walls. It won't drive the exact same path every time, but it should be close enough to compare one run with the next. So when I add a scanner, move one, change a setting or try a new Bermuda version, I can send it out again and see if the track got better or worse. If its dot goes through a wall, I know the tracking is wrong.

---

*[How this was built](/how-i-work/): Claude Code wrote the SPICE scripts, the build page with the 3D model and diagrams, the ESPHome configs, the Wi-Fi flashing script, the Bermuda calibration math and patch, the walk page and its analysis, and the floor plan Presence tab. I picked the parts from my kit, asked for the simulation before soldering, soldered the head, placed the boards, walked the range tests, held the phone for calibration, walked the ten spots, and called out what was wrong (the side-view drawings, unclear LED legs, rings that were too short). Tested: the Flipper decoding the test code from five spots, the fan and speaker codes on the real devices, flashing over Wi-Fi, Bermuda's room at ten marked spots. Not tested: the simulated currents and voltages against a meter, and what the Bermuda patch changes.*
