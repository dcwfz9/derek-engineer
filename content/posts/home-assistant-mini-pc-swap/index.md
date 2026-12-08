---
title: "Moving Home Assistant to a Used Mini PC: A Third of the Power, Faster at Everything"
date: 2026-12-09
draft: true
tags: ["home-assistant", "home-lab", "hardware-in-the-loop", "claude-code"]
specs:
  device: "A used Beelink Mini S13 Pro (Intel N150, 16 GB, 512 GB SATA SSD), replacing a 2011 i7-2700K mini-ITX box"
  tools: "Home Assistant OS 18.4, a Kasa HS300 power strip for metering, Python, Claude Code"
description: "I replaced the 2011 desktop that ran Home Assistant with a used $249 mini PC. It idles at 8.6 W instead of 28 W and beat the old box on every test I ran."
---

Home Assistant ran on a desktop I built in 2011. It now runs on a used mini PC that idles at a third of the power and is faster at everything I measured.

The old box: an i7-2700K, 8 GB of DDR3 and a 500 GB, 5400 rpm hard drive, all from 2011. It drew about 28 W around the clock, which is roughly $83 a year at what PG&E charges me, and it booted from a 15-year-old drive. I wanted lower power, an SSD, and enough headroom for things like local voice later.

## Measuring the old box first

I put the old box on outlet 6 of a [Kasa HS300](https://www.home-assistant.io/integrations/tplink/) power strip, which meters each outlet, and let Home Assistant log it for the 110 hours before the swap. It averaged 28.3 W. Claude Code wrote a small benchmark (pure-Python loops, SHA-256, a disk write with fsync, then one core and all cores busy for 40 seconds each) and a poller that read the strip once a second while it ran. Same script, same strip, on both boxes.

## What I looked at

Prices are from the week I bought, before tax. Running costs use $0.335/kWh, what PG&E actually charged me over the last 12 months ($985 for 2,936 kWh, pulled into Home Assistant with the [Opower integration](https://www.home-assistant.io/integrations/opower/)). Anything with a ~ is an estimate, not a measurement.

| | Keep the old box | Beelink Mini S13 Pro (bought, used) | [Home Assistant Green](https://www.home-assistant.io/green/) | Raspberry Pi 5 8 GB + NVMe | Used Dell OptiPlex Micro |
|---|---|---|---|---|---|
| CPU | i7-2700K, 4 cores / 8 threads | Intel N150, 4 cores | Rockchip RK3566 | BCM2712 | 8th gen i7, 6 cores |
| RAM | 8 GB DDR3 | 16 GB DDR4 | 4 GB | 8 GB | 16 GB |
| Storage | 500 GB HDD (2011) | 512 GB SSD | 32 GB eMMC | NVMe via HAT | 512 GB SSD |
| Idle power | 28.3 W with 3 USB radios (measured) | 7.9 W bare, 8.6 W with 3 USB radios (measured) | 1.7 W (spec, nothing plugged in) | ~3.5 W | ~9 W |
| Price | $0 | $215 offer + $15 shipping + $10 adapter | $199 | ~$255 | ~$220 |

The Green looks cheapest to run, though Nabu Casa's 1.7 W is with nothing plugged in, and I'd have at least two USB radios on it. It's also no longer the cheap option: it launched at $99 in 2023 and lists at $199 now, after two price increases this year blamed on memory costs. And 4 GB is the real problem. Home Assistant and its apps were already using about 2.5 GB in containers, around 3 GB with the OS. Core alone was 1.1 GB, Matter Server 323 MB, Supervisor 238 MB, Tailscale and AdGuard about 145 MB each. That leaves no room for local speech-to-text or ESPHome builds. The Pi 5 was fine on paper, and I already have one, but I have other plans for it.

What decided it was room to grow. I keep adding things to Home Assistant, and I want to keep tinkering without hitting a wall. The last few watts matter less to me than that, and after how easy this migration turned out to be, I'm not afraid to replace the box again in a couple of years.

A used Beelink was listed on eBay at $240. I offered $215, about what a Green costs, for four times the memory, and it was accepted. Shipping ($15) and tax ($18.54) took it to $248.54, plus $10 later for the power adapter it didn't come with.

## Swap day

1. **No power adapter.** The listing said so in the seller notes. I missed it. It's 12 V on a 5.5 mm barrel, so I got into the BIOS on a 12 V 1 A adapter I had lying around, then borrowed my turntable's 12 V 3 A adapter until a $10 one arrived.
2. **Something rattled.** I opened it up and found a black screw loose on the board. It was the mounting screw from the empty hole next to the DC jack, so it went back in. Everything else (16 GB of RAM, the SSD, the Wi-Fi card) looked right.
3. **BIOS.** Secure Boot was already off, which Home Assistant OS needs. I set it to power back on after an outage (State After G3, under Chipset and PCH-IO Configuration) and turned off Wi-Fi (Wi-Fi Core, under Advanced and CNVi Configuration), since it's on Ethernet. Neither change stuck the first time: Wi-Fi still showed up, and the box stayed off when I moved its plug. Two days later, with its own adapter, I set both again and saved with F4, and this time they held. My guess is that I left with Esc the first time, which exits without saving. To check, I pulled the plug and plugged it back in without touching the button: it booted on its own and Home Assistant came back. Home Assistant's network settings then listed only the wired port. (Wi-Fi went back on later for a power test: no measurable difference.)

   ![The Beelink's AMI Aptio BIOS main page: BIOS version MINISF003 from March 2025, an Intel N150 with 4 cores and 4 threads, and 16384 MB of memory at 3200 MHz.](figs/bios-main.png)

   ![The BIOS Security page: Secure Boot disabled and not active, Secure Boot mode Custom.](figs/bios-security.png)

   ![The BIOS PCH-IO Configuration page under Chipset: State After G3 set to S0 State, so the box powers back on when power returns after an outage.](figs/bios-pch-io.png)

   *All three recreated from photos of the screen, with the serial number hidden.*

4. **Install media without a password prompt.** Flashing a stick on the Mac needs my admin password, so Claude Code copied the ISO's files onto a stick that was already FAT32 instead. Ubuntu 26.04's largest file is 3.4 GB, under FAT32's 4 GB limit, and all 948 files matched Ubuntu's checksums when read back off the stick. The Home Assistant OS image went on a second stick.
5. **No Disks app.** The plan was to restore the image onto the internal SSD with Ubuntu's Disks app. The 26.04 live session doesn't have it, and typing a long `dd` line on my tiny keyboard wasn't happening, so Claude Code put a script on the old Home Assistant box's web folder and I ran one short command on the Beelink:

   ```bash
   wget 10.0.4.53:8123/local/h && sudo bash h
   ```

   The script checked that the target was the internal SATA drive, wrote the image, read it back to confirm the SHA-256, and powered off. The core of it:

   ```bash
   xzcat haos_generic-x86-64-18.4.img.xz | dd of=/dev/sda bs=4M conv=fsync status=progress
   ```

6. **Backup and restore.** A full backup on the old box took 16 seconds (369 MB). Claude Code uploaded it to the new box through the onboarding API and started the restore. Home Assistant was back up about 2.5 minutes later with all 12 apps.
7. **DNS lives on this box.** AdGuard on the Home Assistant box is the whole house's DNS, so the old box kept running AdGuard while the new one set up and restored. Then the old box shut down and the new one took its address. AdGuard apparently held on to the temporary address and needed a restart before it answered on the old one. The house had no DNS for about 2 minutes. That outage is why a second AdGuard now runs on my Raspberry Pi 5 with the same block lists, set as the eero's secondary DNS, so the house keeps DNS whenever Home Assistant restarts.

## What broke: the Zigbee network

I plugged the Zigbee, Thread and Bluetooth radios into the Beelink before the restore. The fresh install saw the Zigbee stick during onboarding, set up ZHA on its own, and formed a brand new network on it. After the restore, [ZHA](https://www.home-assistant.io/integrations/zha/) refused to start: "Network settings do not match most recent backup." The stick was on channel 20 with a new key; my devices were still on channel 25 with the old one.

The fix was Home Assistant's own repair, "restore old settings", which wrote the network from the backup back onto the stick. The devices came back by themselves. Next time: restore first, then plug in the radios.

```mermaid
flowchart TD
  A["Old box\ni7-2700K, 2011 HDD"] -->|"full backup\n16 s, 369 MB"| B["Mac mini"]
  C["Ubuntu live USB"] -->|"xzcat into dd"| D["Beelink SSD\nHome Assistant OS"]
  B -->|"upload + restore\n~2.5 min"| D
  E["Zigbee, Thread,\nBluetooth radios"] -->|"plug in after\nthe restore"| D
  D -->|"takes the old IP\nhouse DNS"| F["Old box off"]
```

## Results

| | Old box | Beelink |
|---|---|---|
| Python, one core (best of 3) | 0.448 s | 0.251 s |
| Python, 16 jobs, all cores | 2.73 s | 1.95 s |
| SHA-256 | 310 MB/s | 2,169 MB/s |
| Disk write, 512 MB with fsync | 104 MB/s | 438 MB/s |
| Idle | 28.3 W | 8.6 W |
| One core busy | 52 W | 21 W |
| All cores busy | 99 W (115 W peak) | 28 W (29 W peak) |
| ZHA startup | 18.3 s | 14.2 s |
| Nightly full backup | 16 s | 13 s |

![Hourly average power from the Kasa strip, the same number of hours on each side of the swap: the old box flat at about 28.4 W, then the Beelink flat at about 8.5 W, a gap for the BIOS fix, and a small step up the next night. A dashed line marks the swap at 1:46 PM on Dec 5. A close-up of Dec 7 and 8 in 15-minute averages shows the Beelink at about 8.3 W before the BIOS fix, about 9.3 W after it while the keyboard's dongle was still plugged in, and back to about 8.3 W once it was unplugged at 7:54 AM on Dec 8, labeled +1 W, 12%.](figs/power.png)

The chart shows the same number of hours on each side of the swap. Over its whole log the old box averaged 28.3 W across 110 hours, and the Beelink stayed between 8.2 and 8.7 W in every one of its first 49 hours, up to the BIOS fix, with the 5 AM backup barely showing. The gap is the BIOS fix and a test of the two power adapters. The step after it is my fault: the 2.4 GHz dongle of the keyboard I used in the BIOS stayed plugged in overnight, and the box drew 1 W more. That's 12% for a keyboard I wasn't using. Claude Code found it the next morning by listing the box's USB devices when I asked why it was still high, and when I pulled the dongle the box dropped from 9.2 to 8.2 W within minutes.

To compare fairly with the spec numbers for the other boxes, I pulled the radios one at a time, 10 minutes each, while the strip logged. The bare Beelink idles at 7.9 W. Zigbee and Thread were worth about 0.1 W each and the Bluetooth dongle about 0.2 W, so the radios add roughly 0.4 W together. Pulling the Thread stick also crashed the Thread app, which didn't restart when the stick went back in, so my IKEA Thread bulbs stayed offline until it was started by hand. The Bluetooth dongle didn't go back in at all: my two SwitchBot curtains are the only Bluetooth devices, they're in the same room as the box, and the built-in Bluetooth moves them fine. Flat out, the Beelink draws about what the old box drew doing nothing.

I don't expect to notice much day to day: lights and automations wait on the Zigbee radio, not the CPU. History graphs and the logbook should load faster with the database on an SSD, though I haven't timed them, and the 2011 drive is out of the loop. With 16 GB and about 3 GB in use, I bumped history from the default 10 days to 90.

At $0.335/kWh, the Beelink costs about $25 a year to run, which saves about $58 a year. With the $10 adapter it pays for itself in about 3.1 years if the old box sells whole (~$80), 2.5 years if I part it out (~$115), or about 4.5 years if I keep it.

The strip moves under the TV stand next, to see what else in the house is on all the time.

---

*[How this was built](/how-i-work/): Claude Code wrote the benchmark and power poller, made both USB sticks, wrote the install script, ran the backup, restore and IP cutover over SSH and the Home Assistant API, fixed the Zigbee network, set up the backup DNS on the Pi, and found the forgotten keyboard dongle. I picked the box and made the offer, opened it and found the loose screw, set the BIOS, ran the install on the Beelink, moved the radios and power, and decided each step. Tested: both boxes on the same power strip and benchmark, the restore, the Zigbee recovery. Also tested: the Beelink powering itself back on after its plug was pulled, and the dongle's 1 W, pulled while the strip logged. Not tested: a full week on the Beelink; its first 49 hours averaged 8.5 W.*
