---
title: "Getting a Heltec V4 Onto the Bay Area Meshtastic Mesh"
date: 2026-12-03
draft: false
tags: ["meshtastic", "lora", "rf", "esp32", "networking", "hardware", "hardware-in-the-loop", "claude-code"]
specs:
  device: "Heltec WiFi LoRa 32 V4 (ESP32-S3, SX1262, 28 dBm front end)"
  os: "Meshtastic 2.7.22"
  tools: "Meshtastic Python CLI, meshview.bayme.sh, Claude Code"
description: "A $27 LoRa board came with Meshtastic already on it and heard almost nothing. Where it sat and what powered it mattered more than any setting."
---

I put a $27 [Heltec WiFi LoRa 32 V4](https://heltec.org/project/wifi-lora-32-v4/) on the [Bay Area Meshtastic mesh](https://bayme.sh/) the day it arrived. Meshtastic radios pass short text messages to each other over LoRa with no internet or cell network in the loop, and the Bay Area's mesh is big: a few hundred nodes active in any given hour, some of them solar boxes on rooftops and ridges. I wanted a way to send short messages, and eventually reach Home Assistant, when the internet or cell service is down.

## It arrived already running Meshtastic

[Rokland](https://store.rokland.com/) shipped it with Meshtastic 2.7.22 on it. Plugged into the Mac mini it showed up as an Espressif USB serial port, and the console said what it was and why it wasn't transmitting:

```
INFO  | ??:??:?? 1 S:B:110,2.7.22.96dd647,heltec-v4,meshtastic/firmware
WARN  | ??:??:?? 32 [NodeInfo] send - lora tx disabled: Region unset
```

Meshtastic keeps the radio quiet until you set a region. That's a good default on a board rated for 28 dBm: the antenna was on before I set one.

## Settings

The Bay Area mesh publishes [recommended settings](https://bayme.sh/docs/getting-started/recommended-settings/): region US, the Medium Fast preset, the default primary channel (which puts it on slot 45, 913.125 MHz), role Client and a hop limit of 6 for a personal node. Claude set those over USB with the [Meshtastic CLI](https://meshtastic.org/docs/software/python/cli/), plus transmit power 0, which means the most the region allows:

```bash
meshtastic --port /dev/cu.usbmodem21101 --set lora.region US --set lora.modem_preset MEDIUM_FAST \
  --set lora.channel_num 0 --set lora.hop_limit 6 --set lora.tx_power 0
```

The boot log shows what the V4 does with that:

```
Set radio: region=US, name=MediumFast, config=4, ch=44, power=30
Requested Tx power: 30 dBm; Device LoRa Tx gain: 7 dB
Final Tx power: 22 dBm
```

The SX1262 runs at its 22 dBm maximum and the front end adds the rest.

That was the second try. Claude's first script wrapped the changes in the Python library's begin/commit edit transaction, and nothing stuck: after the reboot the log said `Could not open / read /prefs/config.proto` and the radio was back on LongFast with no region. The CLI writes one config section at a time, and that worked. The name (derek.engineer, short name DRK) and Wi-Fi went on the same way. With Wi-Fi on, Meshtastic turns Bluetooth off; it's one or the other. It joined the network within about 10 seconds of booting.

## 38 minutes of nothing

Then it heard nothing. Not a packet in 38 minutes, and not even a corrupted one: the node's airtime counters count those too, and they stayed at zero.

That wasn't a quiet channel. [meshview](https://meshview.bayme.sh/), the Bay Area mesh's monitor, logs what MQTT gateways around the region hear, and it showed 254 nodes on Medium Fast that hour. Ten were within 2 km (a little over a mile) of me, and three of those were gateways. None of the gateways had heard my node either.

At that point the antenna was lying flat on my desk with cables nearby. I moved it closer to the window, and the first packet showed up at 4:21 p.m. Three readable ones came in around 4:44, from nodes up to six hops away.

While I was trying to figure out why it heard nothing, I noticed two empty pads next to the antenna connector marked 868 and 915, and asked Claude whether I should bridge one with a blob of solder to select the band. Heltec's FAQ answers it: no parts on either pad means "simultaneous support for both 868 MHz and 915 MHz frequency bands." One board covers both.

## The PoE splitter

The plan was to power it from a [UCTRONICS PoE splitter](https://www.amazon.com/dp/B087F4QCTR) (802.3af in, 5V USB-C and gigabit Ethernet out) on the Mac mini's Ethernet line, so the node could hang behind the Mac mini at the window without another power cable. On the splitter, antenna up against the glass, it heard nothing for 25 minutes.

I changed one thing: same spot, same antenna, the splitter's USB-C swapped for the Mac mini's cable. It heard a packet 84 seconds after booting. The splitter's 48V-to-5V converter is the likely culprit. I didn't chase it further and ran the node on plain USB for the rest of this.

## Three windows

Even on USB, that window wasn't great. It faces south into the breezeway, and every packet came in at about -80 to -86 dBm whether it came from 2 km away or six hops away, which I read as the receiver mostly hearing noise from the electronics around the Mac mini. So I tried three windows:

| Window | Faces | What it heard |
|---|---|---|
| A, behind the Mac mini | south, into the breezeway | about 1 packet a minute, noisy |
| B, other side of the bedroom | north, into the back of the breezeway | about 10 dB quieter, but nothing for 14 minutes after its first minute |
| C | north, straight into the backyard | 7.4 readable packets a minute from 22 nodes, through 4 different relays |

Window C is where it lives now. The numbers come from the node's airtime counters and a logger Claude wrote that saves every packet the node passes over its API as a line of JSON. Window C's are from its first three minutes.

## On the monitor

For two hours nothing my node sent showed up on meshview, and I assumed nobody could hear it. Then a traceroute came back. At 6:35 p.m., from window A, it went out through a node called JK | Roof and W6SRR's node on Sunol Ridge to the node I'd aimed it at, and came back through those two plus a third, answered in 11 seconds. meshview logged it, and every hop recorded the SNR it heard the packet at, so the reply is a history of the trip:

![Diagram of a traceroute's round trip, hop by hop, with the SNR each node heard it at. Out: derek.engineer to JK | Roof at -7.75 dB (+4.25 dB from window C on December 3), JK | Roof to W6SRR Sunol Ridge at -12.75 dB, at the limit, and Sunol Ridge to meshveins at -4.5 dB. Back: meshveins to Bismarck Palace G2 at +11 dB, Bismarck Palace to Sunol Ridge at -7.5 dB, Sunol Ridge to JK | Roof at +1 dB, and JK | Roof to derek.engineer at -12.5 dB, at the limit. Medium Fast decodes down to about -12.5 dB.](figs/traceroute.png)

Two hops sat right at the edge of what LoRa decodes at these settings, about -12.5 dB: JK | Roof to the router on Sunol Ridge on the way out, and my node hearing JK | Roof on the way back. On December 3, from window C, JK | Roof heard a traceroute from me at +4.25 dB, 12 dB better than from window A.

Meshtastic also has a setting called OK to MQTT. It's off by default, and per [Meshtastic's docs](https://meshtastic.org/docs/configuration/radio/lora/) turning it on means the user "approves their packets to be uplinked to MQTT." bayme.sh says to turn it on if you want your public messages on meshview and in their Discord, so I did. It wasn't the whole story: with it on, a hello from window A and another from window B never showed up, and the traceroute had shown up with it off. What got messages out was window C.

```mermaid
flowchart TD
    N["Heltec V4\nwindow C"] -->|"LoRa, 913.125 MHz"| R["Neighbor relays\nJK Roof and others"]
    N -->|"Wi-Fi"| L["Mac mini logger"]
    R --> H["W6SRR\nSunol Ridge"]
    R --> G["MQTT gateways"]
    H --> G
    G --> M["meshview\nmonitor"]
    G --> D["Discord\nlogger"]
```

From window C, with OK to MQTT on, the node's own announcement showed up on meshview at 8:15 p.m. At 8:33 it sent "derek.engineer here, new node in San Francisco. Can anyone hear me?" and meshview logged it 18 seconds later. It showed up in the Bay Area mesh's Discord too. Nobody answered in the next 20 minutes. It's [on meshview](https://meshview.bayme.sh/node/2455033416) now.

## How far it reaches

Every Meshtastic node relays what it hears. A gateway is a node that also uploads what it hears to the mesh's MQTT server, and meshview records which gateways uploaded each packet and how many relays it took to get there. Over the node's first three days at window C, 69 different gateways uploaded something it sent. None of them heard it directly; every one got it after at least one relay. The farthest were a roof node near Chico, 142 miles (228 km) north, after 3 relays, and a router near King City, 129 miles (208 km) south, after 5.

![Map of Northern California from Chico down to King City, with a dot for each of the 56 gateways that reported hearing my node and share a location, shaded by how many relays the packet took: dark for 1 to 2, medium for 3 to 4, light for 5 or more. Most sit around the Bay Area. Labeled: Minds Roof near Chico, 142 miles, 3 relays; Sutter Buttes Router, 104 miles, 2 relays; Fremont Peak, 86 miles, 2 relays; Salinas Valley South near King City, 129 miles, 5 relays.](figs/who-heard-me.png)

Every packet carries a hop limit, and every relay uses one up. Mine is 6, the Bay Area mesh's number for a personal node. Meshtastic's default is 3, and it allows up to 7. Trying each setting live would compare different nights, a handful of announcements each, on a mesh whose paths change from one packet to the next. The fair comparison is inside the announcements themselves: meshview records how many relays each gateway's copy took, so for the same packet I can count the gateways it had reached by relay 3, 5 or 6. For the seven announcements at 6 that got out between Thursday and Saturday:

| After this many relays | Gateways reached | Reached the Chico roof (142 miles) |
|---|---|---|
| 3 | 19 (14 to 37) | 1 of 7 |
| 5 | 45 (42 to 54) | 1 of 7 |
| 6 | 52 (49 to 55) | 5 of 7 |

The middle column is the median, with the range in parentheses. A gateway uploads only the first copy it hears, so the 3 and 5 rows may undercount a little. Stopping at 5 would have cost about 7 gateways and, in 4 of the 7, the farthest one. Going to 7 added nothing: the one announcement I sent at 7 reached 50 gateways, and none of them needed the seventh relay. A night at 5 agreed, with its better announcement reaching 34 gateways, but it ran on a different night, so it's a check rather than the comparison. 6 is the right number from here.

How far each relay gets depends on where it sits: the city nodes around me are about a mile apart, while the routers on the Sutter Buttes and Fremont Peak cover tens of miles in one jump. That's how 2 relays got a packet to the Sutter Buttes, 104 miles (168 km) north.

Listening goes farther. In the same three days the logger heard 818 different nodes, the farthest near Redding, 203 miles (326 km) north, after 3 relays. Seven it hears directly with no relay, at SNRs of +7.75 to +9.5 dB, including a node that, going by its name, sits on Mt. Diablo. The radio only keeps 250 of them in memory; past that the log says "Node database full with 250 nodes" and drops the oldest.

## What's still open

Sending is still spotty. Before window C, one of the seven things the node sent (two check-ins, two hellos, three traceroutes) was confirmed. At window C both traceroutes still failed while the node was hearing 22 other nodes, though its announcement and the hello got out. It also announces itself every 3 hours, and from Thursday afternoon to Saturday morning 6 of those 15 announcements reached meshview, each through about 50 gateways. The other 9 reached none. On paper this board transmits at about 28 dBm, and most common boards top out around 22, so I suspected the amplifier.

The firmware works out which front-end chip a V4 has by reading a pin at boot (Heltec used a GC1109 on V4.2 and a KCT8103L on V4.3), and it only switches on the amplifier for the chip it detected. A wrong guess would leave the amplifier in bypass every time the node transmits, with receive unaffected, which is what this looked like. With the node on the Mac mini's USB at transmit power 25, the boot log said:

```
Requested Tx power: 25 dBm; Device LoRa Tx gain: 13 dB
Final Tx power: 12 dBm
```

13 dB is the KCT8103L's table, and the back of the board reads HTIT-WB32LAF V4.3, so the firmware guessed right.

That still doesn't show the amplifier adds anything, so I pointed an RTL-SDR at another window at the node's channel and switched the node from full power to 25. The firmware's tables say a working amplifier makes that a drop of about 4 dB; bypassed, it would be about 10.

![Dot plot of 46 bursts from the node as heard by an RTL-SDR, level relative to full power against minutes from the switch. Before the switch the bursts sit at 0 dB, within half a dB. After the switch to power 25 they sit at -4.3 dB. A dashed line at -10 dB marks where power 25 would land if the amplifier were bypassed.](figs/transmit-step.png)

It dropped 4.3 dB, steady to a few tenths of a dB across 46 bursts, so the amplifier works. From window C the first hop looked healthy too: JK | Roof heard the December 3 traceroute at +4.25 dB, nearly 17 dB above the limit. So why some announcements never reach a gateway is still open.

What I didn't get to: having Home Assistant answer a direct message sent from a handheld radio.

## The weekly net

The Bay Area mesh runs a net every Wednesday: you check in from your radio with your node's name, your city and #BayMeshNet. The Discord event says 4 p.m. and the website says 5 to 6, so on December 2 I sent mine at 4:56: "derek.engineer - San Francisco #BayMeshNet". By then the node had started rebooting every 20 to 60 minutes, so the logger ran only for the check-in. That turned out to be my own doing: an old copy of the logger on my MacBook had started connecting again on Sunday evening, and with two programs connected at once the node kept rebooting. With just one connected, it went the whole next night without a reboot.

Nineteen seconds after sending, the node marked the check-in as failed: it never heard a neighbor repeat it. Six seconds after that, the first gateway uploaded it to meshview. In all, 44 gateways uploaded it, the farthest the router on the Sutter Buttes, 104 miles (168 km) north, after 6 relays. So it got out even though the node never heard it repeated. Two more check-ins came in at 5, from Clayton and San Rafael. Nobody replied to mine on the public channel.

![Dot plot of the 34 gateways, out of 44, that uploaded the December 2 check-in and share a location. Across: how many relays the check-in took before that gateway heard it, 1 to 6. Up: miles away, 0 to about 100. The gateways that heard it after 1 or 2 relays are all within 3.4 miles. After 5 or 6 relays they range from about 6 to 104 miles. Labeled: Sutter Buttes Router, 104 miles, 6 relays, and PurpleMonkey Home G2, 85 miles, 3 relays.](figs/checkin-gateways.png)

Relays aren't miles. Gateways about 6 miles away heard the check-in only after 5 or 6 relays, while one 85 miles away heard it after 3.

---

*[How this was built](/how-i-work/): Claude Code set the node up over USB with the Meshtastic CLI, wrote the scripts (settings, boot-log capture, the packet logger and its supervisor, the window measurements, the reach map), read the firmware source for the V4's front-end logic, pulled the gateway reports from meshview's API, ran the amplifier tests (the boot log and the SDR step), ran the hop limit 5 and 7 tests, traced the reboots to a second copy of the logger on my MacBook, and ran the traceroutes and sent the messages after I approved each one. I picked the board and the splitter, did the physical setup, called the one-change power test that caught the splitter, chose the windows and moved the node between them, picked the message, decided to turn on OK to MQTT, asked for the tests at 7 and 5, and read the board's label that settled which chip it has. Tested: on the node, reception at three windows, the splitter against USB, one traceroute, the announcement and the hello reaching meshview, three days of gateway reports for the reach, announcements at hop limits 5 and 7, the December 2 check-in reaching meshview, the front-end detection and the amplifier's 4.3 dB step. Not tested: whether a person read the hello or the check-in (no reply to either), the transmitter's absolute power (the SDR isn't calibrated), battery or solar power.*
