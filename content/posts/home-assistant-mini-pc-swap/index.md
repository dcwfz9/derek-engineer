---
title: "Moving Home Assistant to a Used Mini PC: A Third of the Power, Faster at Everything"
date: 2026-12-22
draft: false
tags: ["home-assistant", "home-lab", "hardware-in-the-loop"]
description: "Home Assistant ran on a 2011 desktop I'd built from spare parts. A used $259 mini PC idles at 8.6 W instead of 28 W and beat it on every test I ran."
---

![Hourly power of the Home Assistant box, December 1 to 8: the old box about 28 W, the mini PC about 8.5 W after the swap on December 5](figs/minipc-power.svg)

*The same power strip outlet, before and after the swap. The gap after it is a BIOS fix.*

Home Assistant ran on a desktop I built in 2011 from parts I already had, so it felt free. Then I measured it: 28 W around the clock, about $83 a year at what PG&E charges me, booting off a 15-year-old hard drive.

I found it while hunting for [where my always-on watts go](/posts/missing-70-watts/). I wanted lower power, an SSD, and room to grow, so I replaced it.

## Choosing the box

![Memory per option: Home Assistant Green 4 GB, Raspberry Pi 5 8 GB, the old box 8 GB, the mini PC 16 GB, against about 3 GB already in use](figs/minipc-ram.svg)

*Memory per option, against what Home Assistant was already using.*

The [Home Assistant Green](https://www.home-assistant.io/green/) draws less, but its 4 GB is nearly full before I add anything like local voice. A used Beelink Mini S13 Pro with 16 GB came to $259 all in, after a $215 offer on eBay.

## Swap day

![The Beelink's BIOS PCH-IO Configuration page: State After G3 set to S0 State, so the box powers back on when power returns after an outage](figs/bios-pch-io.png)

*The one BIOS setting that matters for a server: power back on after an outage. It took two tries to stick.*

A full backup from the old box restored onto the new one in about 2.5 minutes, with all 12 apps. The only thing that broke was Zigbee, because I plugged the radio in before the restore: restore first, then plug in the radios.

## A third of the power

![Power at idle, one core and all cores busy: the old box 28.3, 52 and 99 W; the mini PC 8.6, 21 and 28 W](figs/minipc-load.svg)

*Same strip, same benchmark, both boxes.*

Flat out, the mini PC draws about what the old box drew doing nothing. That's about $58 a year saved, so it pays for itself in roughly three years.

## Faster at everything

![How many times faster the mini PC was: SHA-256 7.0x, disk write 4.2x, Python one core 1.8x, all cores 1.4x, Zigbee startup 1.3x, nightly backup 1.2x](figs/minipc-speed.svg)

*How many times faster the mini PC was on each test.*

Day to day I don't expect to notice much, since lights wait on the Zigbee radio, not the CPU. But the history is on an SSD now, and with 16 GB I raised it from 10 days to 90.

## Lab notes

*The full record, for me and anyone curious. Each part opens on a tap.*

{{< details summary="The options I looked at" >}}
Prices from the week I bought, before tax. Running costs at $0.335 a kWh, what PG&E charged me over the last 12 months ($985 for 2,936 kWh, from the [Opower integration](https://www.home-assistant.io/integrations/opower/)). A ~ is an estimate.

| | Old box | Beelink Mini S13 Pro (bought, used) | Home Assistant Green | Raspberry Pi 5 8 GB + NVMe | Used Dell OptiPlex Micro |
|---|---|---|---|---|---|
| CPU | i7-2700K, 4 cores / 8 threads | Intel N150, 4 cores | Rockchip RK3566 | BCM2712 | 8th gen i7, 6 cores |
| RAM | 8 GB DDR3 | 16 GB DDR4 | 4 GB | 8 GB | 16 GB |
| Storage | 500 GB HDD (2011) | 512 GB SSD | 32 GB eMMC | NVMe via HAT | 512 GB SSD |
| Idle | 28.3 W, 3 USB radios (measured) | 7.9 W bare, 8.6 W with 3 radios (measured) | 1.7 W (spec, nothing plugged in) | ~3.5 W | ~9 W |
| Price | $0 | $215 + $15 shipping + $18.54 tax + $10 adapter | $199 | ~$255 | ~$220 |

- Home Assistant and its apps were already using about 2.5 GB in containers, about 3 GB with the OS: Core 1.1 GB, Matter Server 323 MB, Supervisor 238 MB, Tailscale and AdGuard about 145 MB each.
- The Green launched at $99 in 2023 and lists at $199 now, after two price increases this year blamed on memory costs. The Pi 5 was fine on paper, but I have other plans for mine.
{{< /details >}}

{{< details summary="Swap day, step by step" >}}
1. **No power adapter.** The listing said so in the seller notes, and I missed it. It's 12 V on a 5.5 mm barrel: I borrowed my turntable's adapter until a $10 one arrived.
2. **Something rattled.** A loose mounting screw from the empty hole next to the DC jack. It went back in.
3. **BIOS.** Secure Boot was already off, which Home Assistant OS needs. I set State After G3 to power on after an outage and turned off Wi-Fi (it's on Ethernet). Neither stuck the first time; two days later, saving with F4, both held. I pulled the plug to check: it booted on its own.
4. **Install media without a password prompt.** Flashing a USB stick on the Mac needs my admin password, so Claude Code copied the Ubuntu ISO's files onto a stick that was already FAT32 and checked all 948 against Ubuntu's checksums.
5. **No Disks app** in the Ubuntu 26.04 live session, so Claude Code put a script on the old box's web folder and I ran one command on the Beelink: `wget 10.0.4.53:8123/local/h && sudo bash h`. It checked the target drive, wrote the image with `xzcat haos_generic-x86-64-18.4.img.xz | dd of=/dev/sda bs=4M conv=fsync`, verified it and powered off.
6. **Backup and restore.** A full backup on the old box took 16 seconds (369 MB). Claude Code uploaded it through the onboarding API; Home Assistant was back about 2.5 minutes later with all 12 apps.
7. **DNS.** AdGuard on the Home Assistant box is the whole house's DNS, so the house had no DNS for about 2 minutes while the new box took the old address. A second AdGuard now runs on my Raspberry Pi 5 as the backup.
8. **Zigbee.** The fresh install found the Zigbee stick during onboarding and formed a new network on it (channel 20, new key). After the restore, ZHA refused to start: "Network settings do not match most recent backup." Home Assistant's own repair, "restore old settings", put channel 25 and the old key back, and the devices came back by themselves.
{{< /details >}}

{{< details summary="The full results" >}}
| | Old box | Mini PC |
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

- Claude Code wrote the benchmark (pure-Python loops, SHA-256, a disk write with fsync, one core then all cores busy for 40 seconds) and a poller that read the [Kasa HS300](https://www.home-assistant.io/integrations/tplink/) outlet once a second while it ran.
- Over its whole log the old box averaged 28.3 W across 110 hours; the mini PC stayed between 8.2 and 8.7 W in each of its first 49 hours.
{{< /details >}}

{{< details summary="Watts I didn't expect" >}}
- **A keyboard dongle: 1 W, 12%.** The 2.4 GHz dongle of the keyboard I used in the BIOS stayed plugged in overnight. Claude Code found it by listing the box's USB devices when I asked why the power was still high; pulling it took the box from 9.2 to 8.2 W within minutes.
- **The radios: about 0.4 W together.** Pulled one at a time for 10 minutes each: Zigbee and Thread about 0.1 W each, the Bluetooth dongle about 0.2 W. The bare box idles at 7.9 W. The Bluetooth dongle stayed out, since the built-in Bluetooth reaches my two SwitchBot curtains fine. Pulling the Thread stick also crashed the Thread app until I restarted it by hand.
- **Payback:** about $25 a year to run, $58 a year saved. With the adapter, it pays for itself in about 3.1 years if the old box sells whole (~$80), 2.5 years if I part it out (~$115), or about 4.5 years if I keep it.
{{< /details >}}

---

*[How this was built](/how-i-work/): Claude Code wrote the benchmark and power poller, made both USB sticks, wrote the install script, ran the backup, restore and IP cutover over SSH and the Home Assistant API, fixed the Zigbee network, set up the backup DNS on the Pi, found the forgotten keyboard dongle, and drew the charts. I picked the box and made the offer, opened it and found the loose screw, set the BIOS, ran the install on the mini PC, moved the radios and power, and decided each step. Tested: both boxes on the same power strip and benchmark, the restore, the Zigbee recovery, the mini PC powering itself back on after its plug was pulled. Not tested: whether history and the logbook load faster day to day.*
