---
title: "CAN Commodo"
weight: 40
url: "/modules/commodo-can/"
---

**Status:** in development, expected for January 2027

This module puts the handlebar controls and throttle on a CAN bus, so that a single bus and a single connector can carry any number of inputs.

---

## Why not just buy it?

*[Barrier 3](/missing-layer/): sold only as a closed system.*

E-bike controls are the visible end of the closed drive system. They are cheap and plentiful, as long as you want exactly what the vendor imagined. A throttle is an analogue signal into a controller that expects exactly that throttle. Displays speak undocumented protocols to a specific motor controller. Adding an input the vendor did not anticipate (a mode selector, a turn indicator stalk, a regeneration control, a data logger) becomes a reverse engineering project.

Car suppliers partially solved this decades ago with CAN, but there you are still stuck with NDAs and missing documentation for each module.

Buttons are trivially available. What is missing is **a documented bus that anything can join.**

## Why a bus, on a vehicle this small

A bus looks like over-engineering for a handlebar with a few buttons. It pays off once inputs start being added.

Every input added to an analogue harness is another wire the length of the vehicle, another connector, another failure point and another change to the controller. On a bus, an input is a node: it joins, announces itself, and every further change is made in software.

The bus is also what makes the vehicle **measurable**. The logbook-and-GPS validation method described in [Chapter 2](/approach/) needs vehicle data, and a bus means a logger is just another node rather than a wiring harness modification.

---

## What happens when the bus fails

The obvious objection to putting controls on a bus is the failure mode: bus down, everything down. On this vehicle that objection does not hold, because **nothing safety-critical is on the bus in the first place.**

**Braking and steering are mechanically independent.** Both are mechanical paths from the rider's hands to the wheel, with no electronics anywhere in the load path. The bus can fail completely and the rider retains full braking and full steering authority.

**Propulsion fails safe on a watchdog.** The motor controller expects a throttle command at a regular interval. If none arrives within roughly one second, it cuts power. This is standard practice on electric vehicles. The vehicle stops accelerating and coasts, and the rider keeps every control they need to bring it to a stop.

So the worst case of a total bus failure is **a vehicle that will not accelerate**, on the roadside, with working brakes and steering.

---

**[Tell us we're wrong.](/join/)**

{{< social >}}
