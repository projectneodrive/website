---
title: "Corner Module"
weight: 10
url: "/modules/corner-module/"
---

**Status:** first iteration working · in redesign

The corner module is a self-contained unit: a hub motor, a disc brake and a suspension fork, bolted together as one replaceable assembly.

---

## Why not just buy it?

*[Barrier 4](/missing-layer/): not sold as a product at all.*

We could buy every part of this module off the shelf, and did. Suspension forks, disc brakes, and hub motors are all mature bicycle commodities, available in quantity one, with datasheets, from suppliers who will still exist in ten years. Nothing here was hard to source.

What nobody sells is the **assembly**. Car suppliers sell corner modules, but they are still not mainstream, none exist at this scale, and none are designed to be moved between chassis. This module combines parts that are already standard into a unit that is easy to fit to chassis we haven't designed yet.

---

## What we built

We built a bike fork with a front hub motor and a standard disc brake. Our first attempt used classical pushrod steering, but that needs adapting for every chassis. We are now working on a custom part that uses a brake line to transmit the steering input and turn the fork.

## Why it is built this way

The module exists to make vehicle topology cheap to change.

Number of wheels, track width, wheelbase, and seat layout are all questions we do not yet know the answers to, and all of them normally require redesigning suspension and drivetrain together. By fixing the corner as a unit and standardising how it bolts to a chassis, those become **frame questions only**. We can build a new chassis in weeks without touching anything that moves, brakes, or carries current.

The choice also happens to satisfy the repairability requirement from [Making It Viable](/economic/): every wearing part in the module is a bicycle part, serviceable by any bike shop.

---


## Open questions

- Does a bicycle fork survive the loads of a vehicle several times a bicycle's mass, over years rather than seasons?
- How much does unsprung mass from the hub motor cost us in comfort and grip?
- How can we improve the interface to the chassis? (The current one is suboptimal.)

**Interested in any of these? [Come talk to us.](/join/)**

{{< social >}}
