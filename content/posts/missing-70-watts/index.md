---
title: "The Missing 70 Watts: Two Fans I Forgot to Turn Off"
date: 2026-12-22
draft: false
tags: ["home-assistant", "home-lab", "hardware-in-the-loop"]
series: ["Power hunt"]
description: "My apartment's overnight power jumped about 70 W on October 17 and stayed there. It was two fans I turned on for a heat wave and never turned off."
---

![Nightly floor from PG&E data, October 7 to December 20: median 247.5 W before October 17 and 316 W after, back near 200 W after the fans went off December 9](figs/post-1-floor.svg)

*Each dot is one night's quietest hour, from PG&E's hourly data. The dashed lines are the medians before and after October 17.*

It took me until December to notice that my apartment had started using 70 more watts overnight, back on October 17. You can't improve what you don't measure, and I wasn't measuring.

My previous utility, back in Seattle, used to email me that I used less power than my neighbors, and I'd taken that as a fact about me. When PG&E's emails here said the opposite, I blamed the older building, the appliances and my projects: assumptions, not measurements.

So I set out to build a power model of my place. Most of my devices are on Home Assistant, which already records what's on and when, so measuring each device once should let me predict the whole-home number without a meter on everything.

Building it, I noticed a step. The quietest hour of each night, a decent read on what's always on, had jumped about 70 W in one night and stayed there: about $205 a year. I couldn't explain it until I lined it up with San Francisco's temperatures, and then it was obvious.

## Lining it up with the weather

![October 7 to November 6: the nightly floor stepped up after the October 15 to 17 heat wave, highs 83, 87 and 84°F, and stayed up](figs/post-1-heat.svg)

*Top: the nightly floor. Bottom: each day's high. The step came at the end of a three-day heat wave.*

The new gadgets I'd added that month only came to 10 to 20 W. The step landed on the last night of a three-day heat wave, and I'd turned on two fans for it and never turned them off. I didn't need the cooling anymore, but I liked the airflow.

## Measuring the fans

![The two fans drew 24 W and 46 W, 70 W together, against a 68.5 W step in the floor](figs/post-1-fans.svg)

*Each fan on a Kill A Watt, set the way I'd left it, next to the step in the floor.*

The fan on top of the fridge draws 24 W on its quietest setting, about half its full power. Together the two came to 70 W, against a step of 68.5 W.

## Why so much

![Lowest versus highest setting on a Kill A Watt: the AC Rowenta drops only to 24 W of 45.6 W, the DC Vornado to 5.4 W of 47.8 W](figs/post-1-acdc.svg)

*The fridge Rowenta and my Vornado, each at its lowest and highest setting.*

I was surprised how much they drew. The Rowentas have AC motors, so even the quietest setting pulls about half of full power, while my Vornado's DC motor drops to about a tenth.

## Turning them off

![The last three nights with the fans on averaged 300 W; the first three without them, 220 W](figs/post-1-fans-off.svg)

*The last three nights with the fans on, and the first three without them.*

I switched both off around midnight on December 9, and the next three nights came in about 80 W lower. The floor has stayed down since.

## What it cost

![Dollars a year: the mini PC saves $58 and cost $259; the two forgotten fans cost $205 and cost nothing to fix](figs/post-1-dollars.svg)

*Dollars a year at the $0.335 a kWh PG&E has averaged me, before taxes.*

The same hunt turned up a second always-on load: the Home Assistant box I'd built years ago from parts I already had. It felt free until I measured it, so I spent $259 on a used mini PC that saves about $58 a year, a story for [its own post](/posts/home-assistant-mini-pc-swap/). Two fans I'd forgotten about cost more than three times that, and the fix was a switch.

I'd like the nights under 200 W and to know where every watt goes, so next I put a meter on everything I could.

## Lab notes

*The full record, for me and anyone curious. Each part opens on a tap.*

{{< details summary="How the floor is measured" >}}
- Home Assistant's [Opower integration](https://www.home-assistant.io/integrations/opower/) pulls PG&E's hourly usage, but only the past two months, so my data starts on October 7. For each night I take the quietest of the six hours after midnight and turn its kWh into average watts: the floor. Claude wrote the script and found the step.
- Before October 17: 10 nights, median 247.5 W (range 233 to 286). After, through December 4: 48 nights, median 316 W (lowest 281). The step is 68.5 W, with a bootstrap 95% range of 51 to 78 W. The 17th itself is left out.
- It shows in the daytime too: the quietest hour between 9 AM and 4 PM went from 274 W to about 360 W. That's about 17 W more than the night step, and I haven't chased it.
- The two tall nights, October 25 and 27, are probably the first backups to a new 4 TB drive. That's a guess.
- "About three quarters": the median night floor (311 W) over my 60-day average use (413 W).
{{< /details >}}

{{< details summary="The suspects" >}}
- New gadgets that month: 10 to 20 W, added up by Claude from my list.
- The [Vornado](/posts/vornado-fan-on-home-assistant/), on Home Assistant a week before the step: the nights after stayed low, and on speed 1, where I keep it at bedtime, it draws 5.4 W.
- The heat: highs of 83, 87 and 84°F on October 15 to 17, after 74°F or less the week before and 61°F on the 18th. Claude's guess was a fan switched on for the heat and left running, which reminded me of my two Rowentas: a small one on top of the fridge and a [stand fan](https://www.rowentausa.com/HOME-COMFORT/FANS/TURBO-SILENCE-EXTREME-16%22-STAND-FAN/p/1830006168) by the cat window.
{{< /details >}}

{{< details summary="The fan readings" >}}
- Fridge fan, on a Kill A Watt: Silent Night 24 W, speed 1 31 W, speed 2 39.2 W, turbo 45.6 W.
- Floor fan, as I'd left it: 46 W, one reading.
- The Vornado, for comparison: 5.4 W on speed 1 to 47.8 W on speed 10. The Rowentas have AC motors and the Vornado a DC one, which is why it scales down so much further.
{{< /details >}}

{{< details summary="Turning them off" >}}
- Fans on, December 6 to 8: 301, 300 and 299 W (mean 300). Fans off, December 9 to 11: 215, 244 and 202 W (mean 220.3). That's 79.7 W apart, but a night bounces around by about 17 W on its own.
- Against the 14 nights before, the drop is 76 W, with a 95% range of 53 to 95 W. The mini PC was already in for all six nights.
- Every night since, through December 20, has stayed between 190 and 235 W, with other changes mixed in.
- Not tested: turning the fans back on to watch the floor climb.
{{< /details >}}

{{< details summary="The dollars" >}}
- 70 W around the clock is 613 kWh a year. At $0.335 a kWh ($985 over 2,936 kWh, my last twelve months, before taxes), that's $205 a year. On my tiered rates with taxes and fees, it's about $195 to $250.
- Paid before I found them: about 89 kWh over 53 days, roughly $30, assuming they ran around the clock. No plug logged them.
- The mini PC: $248.54 delivered plus about $10 for an adapter, $259; it draws 19.9 W less, about $58 a year.
{{< /details >}}

---

*[How this was built](/how-i-work/): Claude Code pulled PG&E's hourly data out of Home Assistant, found the step, matched it to the weather and drew the charts. I told it the step was what to root-cause, remembered the fans, measured them and the Vornado with my Kill A Watt, and switched the fans off. Tested: the fan readings on the Kill A Watt, and PG&E's hourly data for the nights after. Not tested: turning the fans back on to watch the floor climb.*
