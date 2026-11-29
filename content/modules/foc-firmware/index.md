---
title: "Open FOC Firmware"
weight: 20
url: "/modules/foc-firmware/"
---

**Status:** in development

We are writing firmware for cheap field-oriented control boards, tuned for e-bike hub motors, so that a kW-class drive can be commanded and instrumented.

We expect this to be the project's longest-lasting contribution.

---

## Why not just buy it?

*[Barriers 2 and 3](/missing-layer/): sold but not usable as delivered, too expensive, or sold only as a closed system.*

The commercial path is a bundle: motor, battery, display, and throttle, matched by the vendor and speaking a closed protocol. Everything works as long as you stay inside the bundle, but communication between components is undocumented, there is no supported way to add a function the vendor did not anticipate, and integrating anything custom means an OEM agreement and volume commitments. For a project whose method is *change one variable and measure what happens*, that's a dealbreaker.

The cheap FOC boards, meanwhile, are sold into adjacent markets with thin documentation and firmware that does not anticipate an e-bike hub motor: high pole count, high inductance, low Kv, hall-sensored, and operated at low electrical frequency under high load. Turning one into a working drive takes weeks of work, and we are willing to do it once so that everybody else can benefit.

---

## Why this is the highest-leverage gap

Unlike a mechanical part, firmware costs nothing to replicate. One team writes it once, and every team afterwards gets it for the price of a download.

It also addresses the obsolescence problem described in [Chapter 7](/missing-layer/): a vehicle with open drive electronics keeps working when a vendor discontinues a display.

---

## Relationship to VESC

[VESC](https://vesc-project.com/) already did this for electric skateboards and light EVs, and remains the reference for what open motor control should look like.

We want to show that the cheapest available hardware is enough for this application once the software exists.

---

## What we built

Still in progress. You can follow it on our [GitHub](https://github.com/projectneodrive/powertrain).


## Open questions

- Do the cheap boards survive sustained kW-class load thermally, or only in bursts?
- How far can hall-sensored low-speed control be pushed before sensorless is required?

**Do you like motor control? [Get in touch.](/join/)**

{{< social >}}
