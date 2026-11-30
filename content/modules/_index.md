---
title: "Modules"
weight: 30
url: "/modules/"
---

Every module on this page exists because **buying it turned out to be blocked.** The part itself usually exists but is sold only to businesses ordering hundreds, or it arrives undocumented and needs weeks of work before it runs, or it comes locked inside a system not made to be modified.

[Chapter 7](/missing-layer/) explains these barriers and how we try to get past them.

We try to document each module so that someone else can build it without talking to us (but this is a work in progress so please be patient).

---

### {{< icon "disc" >}} [Corner Module](/modules/corner-module/)
Hub motor, disc brake, and suspension fork as a single self-contained corner unit. Lets us change vehicle topology without redesigning the drivetrain. This should work for 25 and 45 km/h architecture.

### {{< icon "navigation" >}} [Steer by Cable](/modules/steer-by-cable/)
Capstan-and-cable steering using a mechanical brake line, thus decoupling the steering column from the chassis so the corner module drops into almost any frame. 

### {{< icon "cpu" >}} [Open FOC Firmware](/modules/foc-firmware/)
Firmware for ~30 CHF MKS Odrive clone field-oriented control boards, tuned for e-bike hub motors.

### {{< icon "battery-charging" >}} [Battery Pack](/modules/battery/)
15S3P LiFePO4, 2.88 kWh, Daly BMS built cell-up with bolted bus bars. Serviceable at cell level. The principle seems sound, but it needs some refinement as it turned out too heavy.

### {{< icon "toggle-left" >}} [CAN Commodo](/modules/commodo-can/)
Handlebar controls and throttle over CAN. A single bus and connector carry any number of inputs. That one is still in development. At first we made an analog harness but that proved unmanageable in the long run.

### {{< icon "footprints" >}} [Pedal-by-Wire Generator](/modules/pedal-by-wire/)
Chainless pedal generation. Makes assistance level a software parameter instead of a mechanical one. It greatly simplifies the mechanical requirements on the chassis, as there is no chain to route. While pedalling doesn't produce much of the energy needed to move the vehicle, we believe its public health benefit greatly outweighs the added complexity.

---

## Design rules

The following principles guide the development of the modules:

- **Reproducible** — commodity parts, published BOM, no unobtainable components

- **Serviceable** — repairable in the field with common tools, at the level of the part that failed

- **Instrumentable** — open protocols, logged data, no black boxes

- **Reusable** — designed to be carried over from one prototype generation to the next

- **Documented** — mass, cost, and interfaces published

{{< social >}}
